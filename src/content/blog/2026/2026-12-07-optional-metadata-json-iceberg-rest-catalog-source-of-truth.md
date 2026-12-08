---
title: "Optional metadata.json in Apache Iceberg: What Changes When the REST Catalog Becomes the Source of Truth"
description: "An Iceberg proposal makes metadata.json optional and lets the REST catalog own table state. What the shorter commit path costs in backups and portability."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Iceberg
  - REST Catalog
  - Table Metadata
slug: "optional-metadata-json-iceberg-rest-catalog-source-of-truth"
draft: false
---

Apache Iceberg writes a new metadata.json file to object storage on every commit. A proposal restarted on December 1, 2026, makes that file optional and treats the REST catalog's response as the table's source of truth. That removes storage I/O from the commit path, but shifts migration, backup, and portability onto catalog endpoints.

The metadata.json file has been the anchor of Iceberg since the beginning. Every table state is a JSON document in storage. The catalog's job has been small: hold a pointer to the current file and swap that pointer atomically. If you lost your catalog, you found the newest metadata file in the table's `metadata/` directory, register it somewhere else, and keep going. Iceberg users have treated that as a safety net for years.

Kevin Liu's [DISCUSS] thread on the Iceberg dev list asks whether that safety net still earns its cost. The cost is real. Every commit writes a full JSON document, which grows with schema history and snapshot count. Every conflicting commit writes one and throws it away. Encrypted tables still write it in plaintext. And with Iceberg v4 moving toward single-file commits, the metadata.json write becomes one of the few remaining storage round trips on the commit path.

This article covers what the proposal changes, why several long-time contributors have moved from "no" to "yes," what the skeptics still want answered, and what engines, catalogs and operators need to do if it lands.

## What metadata.json Does in Today's Commit Protocol

Start with the mechanism, because the proposal only makes sense against it.

An Iceberg table's state lives in a tree of files. At the top sits the table metadata file, `metadata.json`. It holds the schema history, partition specs, sort orders, table properties, the list of snapshots, the snapshot references (branches and tags), and a log of earlier metadata files. Each snapshot points to a manifest list, which points to manifests, which point to data and delete files. The format of that file is covered field by field in [Iceberg metadata.json Explained: Fields and Commits](https://iceberglakehouse.com/iceberg/iceberg-metadata-file/).

A commit today works like this:

1. The writer produces new data files and the manifests that describe them.
2. It writes a new manifest list for the new snapshot.
3. It builds the next table metadata in memory: the old metadata plus the new snapshot, any schema or property changes, and an updated metadata log.
4. That new metadata is serialized to a new metadata.json file in storage, with a name like `00042-<uuid>.metadata.json`.
5. The catalog atomically swaps its pointer from the old file's location to the new one. If another writer swapped first, the commit fails, and the writer retries from step 3 against the new base.

With a REST catalog, steps 3 through 5 move server-side. The client sends the catalog a list of requirements ("the current snapshot must still be X") and updates ("add this snapshot, set this ref"). The catalog checks the requirements, applies the updates, writes the new metadata.json, and swaps its own pointer. The REST response, `CommitTableResponse`, returns both the new `metadata-location` and the full `metadata` object.

So under the REST protocol, the catalog already computes the new table state and already sends it back in full. The metadata.json write in storage is, in a sense, a second copy. The proposal asks whether that second copy has to exist.

## The Proposal and Its Four Motivations

Kevin's December 1 message, which continues discussions from several earlier threads and from the `loadTableV2` work in PR #17642, proposes that commits no longer require writing a new metadata.json to storage on every commit, "as long as the catalog guarantees atomic commits and a linear history." The REST catalog's response becomes the authoritative source of table metadata.

He lists four benefits.

**Faster high-frequency commits.** Streaming writers and frequent small commits pay the metadata.json write on every commit. Iceberg v4's single-file commits aim to cut the number of files a commit writes. In the current v3 design, appending a data file takes several metadata writes, and v4 lets the root of the metadata tree point to data files directly. Once that lands, the metadata.json write is a large share of what remains. For the cost of small commits today, see [The Hidden Cost of Tiny Iceberg Commits](https://iceberglakehouse.com/posts/hidden-cost-of-tiny-iceberg-commits/). For the v4 tree design, see [Iceberg v4's Adaptive Metadata Tree, Explained From First Principles](https://iceberglakehouse.com/posts/iceberg-v4-adaptive-metadata-tree/).

**Cheaper commit retries.** When two writers conflict, the loser's catalog request fails. Under the current protocol a catalog that writes the file before the pointer swap leaves a metadata.json from the losing attempt behind as garbage. Without the requirement, a conflict costs a database check and nothing in storage.

**Encrypted tables stop leaking metadata.** Iceberg supports table encryption, but the metadata.json file stays in plaintext. Xander Bailey's reply called this a core reason for the change, not a side benefit. A plaintext metadata file exposes column names like `diagnosis_code` or `salary` to anyone who can list the bucket. If the catalog holds the metadata and serves it only to authorized callers, that leak closes.

**Catalogs control access to metadata.** Clients that read metadata.json straight from storage bypass every access rule the catalog enforces. A catalog that owns the metadata can redact sensitive fields per caller. Xander added that this opens the door to branch-level or version-level permissions later, which are hard to enforce when any reader with storage access can open the file.

Amogh Jahagirdar added a fifth benefit. Wide tables that have gone through many schema evolutions carry large metadata.json files, because the file holds the full schema history. A catalog can store and serve that history more efficiently than a monolithic JSON document rewritten on every commit.

## Why Contributors Changed Their Minds

The most striking reply came from Amogh, who wrote that his position had changed. Almost three years earlier, in a thread on the REST and table specs, he had argued against this exact idea, mostly over interoperability and lock-in. At the time, the metadata file in storage was the most reliable way to move a table between catalogs.

His reasoning for the change: there are now many Iceberg REST catalog implementations, open source and commercial, that speak the same protocol. Users have real choice among catalogs. In his words, the protocol is now the mechanism that makes tables portable, and the spec should reflect that.

That is a significant shift in how the project thinks about portability. The original Iceberg design made the files the contract. Any engine reads any table once it finds the files. The REST catalog spec added a second contract on top. This proposal says the second contract has matured enough to carry the weight alone, for tables whose catalog guarantees atomic commits and linear history.

Renjie Liu and Gang Wu both supported the direction. Gang asked for one thing in return, a REST API path to retrieve or materialize a metadata.json for anyone who still needs one, either through a dedicated endpoint or as an option on `loadTable` or `unregisterTable`.

For the background on how the REST protocol got here, see [Iceberg REST Catalog Spec: Endpoints, Auth, and Polaris](https://iceberglakehouse.com/apache-iceberg-rest-catalog/). For how the v4 discussion first raised this question, see the section "The Quieter Metadata Question" in [The State of Apache Iceberg v4 in July 2026](https://iceberglakehouse.com/posts/iceberg-v4-state-july-2026/).

## Lock-In: unregisterTable, snapshots=all, and the Missing Export

The skeptic's question is simple. If the metadata lives only in the catalog, what happens when you want to leave the catalog?

The proposal points to `unregisterTable`, a REST endpoint added in Iceberg 1.12.0. When a table moves to another catalog, the source catalog can materialize the final metadata.json, write it to storage, and return its location along with the table metadata. The destination catalog then registers that file. That covers clean migration. The upgrade considerations for 1.12.0, including the new endpoint, are in [Upgrading to Apache Iceberg 1.12.0 Without Breaking Your Engines](https://datalakehousehub.com/blog/upgrading-apache-iceberg-1-12-0/).

Kevin named the gap himself: `unregisterTable` is destructive. It removes the table from the source catalog. It does not help with backup, disaster recovery or debugging, where you want a copy of the metadata without giving up the table. Two partial answers exist today:

- `loadTable` with the `snapshots=all` query parameter returns the full table metadata, including every snapshot, not just the ones the current refs need.
- A dedicated export endpoint, which does not exist yet and needs its own proposal.

Péter Váry pressed on three points in two replies.

First, is `unregisterTable` mandatory? The REST spec cannot force every catalog to implement every endpoint. If it is optional, portability depends on users choosing catalogs that support it. Amogh's answer was that portability is a major reason people pick an open table format, so catalogs have a strong reason to offer a way out, and that market pressure works better than anything the spec can enforce. Péter only partly agreed. Catalog vendors also have a reason not to make leaving easy unless users demand it. His request: call the implication out prominently in the spec, so users know when portability depends on catalog capabilities rather than files in storage.

Second, there is no matching `registerTable` that accepts a `loadTable` response. Amogh noted that the full metadata in a `loadTable` response is enough for anyone to write a metadata.json themselves. Péter's reply: possible, but not straightforward.

Third, the distributed execution model. That one gets its own section below.

I side with Péter on the documentation point. The proposal is sound on technical grounds, and the lock-in risk is manageable, but only if users understand it. A table whose state exists only inside one service is portable when that service cooperates. That is a different guarantee from "the files are the truth," and the spec should say so in plain language.

### What portability looks like under each model

| Question                                | Today (metadata.json required)                             | Proposed (metadata.json optional)                                                           |
| --------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Where is the authoritative table state? | A metadata.json file in storage, pointed to by the catalog | The catalog's response to `loadTable`                                                       |
| Recover if the catalog is lost          | Find the newest metadata file, register it elsewhere       | Restore the catalog's own backup, or rely on an earlier export                              |
| Move to another catalog                 | Register the current metadata file in the new catalog      | Call `unregisterTable` on the source if it supports it, then register the materialized file |
| Back up without moving                  | Copy the metadata directory                                | Call `loadTable?snapshots=all` and write a file, or use an export endpoint if one is added  |
| Who can read schema and properties      | Anyone with storage list and read access                   | Only callers the catalog authorizes                                                         |

## Engines and Executors: The Distributed Execution Question

Péter's most technical concern is about how engines share table state with their workers. Today, some engine code paths hand workers a metadata.json location and let each worker read the file. If the file does not exist, workers need another way to see the same table state.

Amogh went through the Java reference implementation's Spark and Flink integrations to see how much this matters. His findings, from the thread:

- **The dominant case.** Workers receive a `SerializableTable`, a read-only copy of the table carrying a subset of its metadata such as the schema, partition specs and FileIO. That is all Spark reads and writes and Flink sink writers and source readers need. They never read the metadata file and never call the catalog.
- **Operators that need the latest state.** Flink committers, split enumerators and maintenance tasks already load the table from the catalog.
- **The exception.** Flink's data file rewrite in table maintenance reads the full metadata file from storage. Without the file, it can either broadcast the full metadata or load it from the catalog.

Péter accepted the analysis but questioned the conclusion that there is "not much of a tradeoff." Broadcasting full metadata gets expensive for streaming ingest tables with long snapshot histories. Hive also used `SerializableTable` to make sure workers saw one table state during a query. And Trino, Impala and other engines need checking, not just the Java reference code.

He framed the real decision as a design question for the spec: should `SerializableTable` carry the full `TableMetadata`? Should the spec represent a table pinned to a version and let executors fetch that version from the catalog? Or do workers only ever need a small subset like schema, FileIO and encryption configuration? Each answer has different effects on metadata size, catalog load and consistency.

That is the right framing. The commit-path benefit is clear. The read-path design is the part that needs work before a spec change, because every engine makes its own choices about how workers see a consistent snapshot of table state.

## What Has to Change: Spec, REST API and Code

Kevin's message lists the work in three parts.

**1. The table spec.** Commits stop requiring a new metadata.json in storage, conditional on the catalog guaranteeing atomic commits and linear history.

**2. The REST spec.** `metadata-location` becomes optional in more places. Today it is optional in `LoadTableResult` only for staged creates, and required in `CommitTableResponse`. The spec also needs to state the portability contract for `unregisterTable` and `loadTable?snapshots=all`.

**3. Code that assumes the file exists.** Yufei Gu started tracking these. Amogh listed the Java implementation's current dependencies for REST tables:

- `RESTTableOperations` skips applying new metadata on refresh and commit when there is no metadata location, so it needs a different way to compare versions.
- `SerializableTable` reads the metadata file in the Flink rewrite case. It can carry the loaded `TableMetadata` instead, which `StaticTableOperations` already supports, or the rewrite can load from the catalog.
- The `history`, `snapshots`, `refs`, `metadata_log_entries` and `partitions` metadata tables do not read the file, but use its path to name their scan tasks. They need a different name.
- Spark `purgeTable`, `DeleteReachableFiles`, `RewriteTablePath` and orphan file removal start from or walk metadata file paths. Amogh noted the metadata file part of these is mostly moot when the catalog does not produce metadata files.

### The REST responses, before and after

Here is the shape of a `CommitTableResponse` today, trimmed to the relevant fields:

```json
{
  "metadata-location": "s3://lake/warehouse/sales/orders/metadata/00042-6f1c...metadata.json",
  "metadata": {
    "format-version": 2,
    "table-uuid": "9c12...",
    "location": "s3://lake/warehouse/sales/orders",
    "current-snapshot-id": 3051729675574597004,
    "snapshots": ["..."],
    "metadata-log": [
      {
        "timestamp-ms": 1764633600000,
        "metadata-file": "s3://lake/warehouse/sales/orders/metadata/00041-0b7e...metadata.json"
      }
    ]
  }
}
```

Under the proposal, `metadata-location` becomes optional in this response. A catalog that does not write files returns only `metadata`. The client treats `metadata` as authoritative.

Two fields in that object show how deep the file assumption runs. `metadata-log` records earlier metadata file locations, and the `metadata_log_entries` metadata table exposes it to SQL users. If no files are written, the log has nothing to point at. The spec change needs to say what that field means for catalog-only tables. A user who runs a query against `metadata_log_entries` today expects file paths, and tooling that walks the log for rollback or debugging expects those paths to exist.

To get a full copy of the metadata without the file, a client calls `loadTable` with all snapshots:

```bash
# Load the full table metadata, including every snapshot,
# from an Iceberg REST catalog. {prefix} comes from GET /v1/config.
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  "https://catalog.example.com/v1/{prefix}/namespaces/sales/tables/orders?snapshots=all" \
  | jq '.metadata' > orders-metadata-backup.json
```

That file holds the same content a metadata.json would. What it lacks is the registration path. No REST call today takes that document and registers a table from it. Adding one, or adding an export endpoint, is the gap Péter and Gang both pointed to.

## The Scope Question: v4 Only, or Any Table Through loadTableV2

Kevin flagged one open question as central. Should optional metadata.json apply only to v4 tables, or to any table loaded through `loadTableV2`?

The argument for v4 only is compatibility. Existing clients expect `metadata-location` in `CommitTableResponse`. A v3 table served by a catalog that stops returning a location breaks every client that has not been updated. Tying the change to v4, which already breaks backward compatibility for readers, puts all the breakage in one upgrade.

The argument for wider scope is that the benefits do not depend on v4. Encrypted v2 and v3 tables leak column names today. Commit retries cost the same on any version. A catalog that can serve metadata safely through a newer endpoint, with clients that opt in, can offer the benefit without waiting for v4 adoption.

The likely middle ground is an opt-in signal. A client that calls `loadTableV2` declares it can handle a missing `metadata-location`, and the catalog only skips the file for those clients. That is my reading of the direction, not a decision from the thread. Watch for it when the spec PR appears.

## What Operators Should Do Now

Nothing in the spec has changed yet. This is a discussion thread, not a vote. But the direction has broad support, so plan for it.

**Inventory what reads metadata files directly.** Backup scripts that copy the `metadata/` directory, disaster recovery runbooks that register the newest metadata file, debugging tools that open metadata.json, and data catalogs that crawl storage for Iceberg tables all assume the file exists. List them. Each one needs a catalog-based replacement before you adopt a catalog that stops writing files. The tiered recovery patterns in [Disaster Recovery for Iceberg Tables: Replication, Backup, and Restore](https://iceberglakehouse.com/posts/disaster-recovery-for-iceberg-tables/) show where file-based recovery shows up in practice.

**Test your catalog's exit path.** Does your catalog implement `unregisterTable`? Does it support `snapshots=all` on `loadTable`? Try both on a test table. If either is missing, you know where your portability depends on the catalog vendor today, and the gap only matters more if the file goes away.

**Back up the catalog itself.** If table state moves into the catalog, the catalog's database becomes the thing you cannot lose. A catalog backup has always been important. It becomes the primary recovery artifact.

**Treat encrypted tables as the first use case.** If you run Iceberg table encryption for regulated data, the plaintext metadata.json is a real exposure today. This proposal is the cleanest fix on the table, and it is worth commenting on the thread with your requirements.

**Weigh in on catalog choice.** The portability argument rests on a healthy market of REST catalogs that interoperate. Catalog choice already carries lock-in risk, which is covered in [Polaris vs Unity Catalog vs Glue: Pick an Iceberg Catalog](https://iceberglakehouse.com/posts/2026-05-24-choosing-iceberg-control-plane/). Under this proposal, a catalog's support for export and unregister becomes a first-order selection criterion.

## Failure Modes to Plan For

If the proposal lands as described, these are the ways deployments break.

**Catalog loss without a catalog backup.** Today a lost catalog is an inconvenience. You re-register tables from their newest metadata files. With catalog-only metadata, a lost catalog with no backup means the table's snapshot history, schema history and refs are gone, even though every data file is intact. The data is still in storage, but nothing describes how it fits together.

**Mixed fleets.** An old client that reads `metadata-location` and opens the file will fail on a table that has none. The failure is loud, which is good. The risk is in tools that check for the file and silently skip tables without one, such as a crawler that only registers tables it can find metadata for.

**Orphan file removal.** Orphan cleanup walks reachable files starting from metadata. If a cleanup tool assumes metadata files exist and builds its reachable set from them, a catalog-only table can look like it has no reachable files at all. Run any orphan removal tool against a test table under the new model before trusting it in production.

**Executor drift.** If an engine resolves table state on each worker from the catalog, workers can see different versions mid-query unless the engine pins one. That is the consistency issue Péter raised. Engines that ship `SerializableTable` or an equivalent are safe. Engines that re-resolve per worker are not.

**Rollback tooling.** Some operators roll back by pointing the catalog at an older metadata file. Without files, rollback goes through Iceberg's snapshot and ref operations instead. Those already work through the REST API, but runbooks written around file paths need rewriting.

## A Worked Migration Under Both Models

A concrete walk-through makes the difference easier to see. Take a team moving a table named `sales.orders` from catalog A to catalog B.

Under today's model, the steps are short. Someone reads `metadata-location` from catalog A's `loadTable` response. Writers stop. Catalog B registers that file location. Readers and writers switch their configuration to catalog B. Catalog A drops its entry without purging data. Every step uses a file that already exists in storage, and catalog A only has to answer one read.

Under the proposed model, the steps change in two places. Catalog A has to produce a file that does not exist yet, which is what `unregisterTable` does when it materializes the final metadata.json. That call also removes the table from catalog A, so there is no dry run against the real source. If catalog A does not implement `unregisterTable`, the team falls back to `loadTable?snapshots=all`, writes the JSON to storage itself, and registers that file in catalog B. That fallback works, but it depends on the team's script producing a file that matches the spec exactly, which is the "possible, but not straightforward" path Péter described.

The lesson for operators is to rehearse the move on a copy before you need it. Create a scratch table in catalog A, run the full migration to catalog B, and confirm that time travel, branches and tags survive. A migration you have never run is not an exit path.

## Where This Goes Next

The thread is a discussion, and the next step is a concrete spec pull request. Expect it to cover the table spec sentence on optional metadata files, the REST changes to `metadata-location` in `LoadTableResult` and `CommitTableResponse`, and portability language for `unregisterTable` and `snapshots=all`.

Several follow-ups are already visible from the thread:

- A non-destructive export or materialize endpoint, which Gang Wu and Kevin both raised.
- A register path that accepts loaded metadata rather than a file location, which Péter pointed out is missing.
- A decision on what `SerializableTable` and equivalent structures carry to executors.
- Spec language on what `metadata-log` means for catalog-only tables.
- A scope decision tying the change to v4, to `loadTableV2`, or to an opt-in flag.

The broader shift is worth naming. Iceberg started as "the files are the table." The REST catalog made the catalog a participant in commits. This proposal makes the catalog the owner of table state, with files as an export format. That is a better fit for high-frequency writes, encrypted tables and fine-grained access control. It also puts more weight on catalog interoperability than Iceberg has carried before. Catalogs built on open specifications, like [Apache Polaris](https://iceberglakehouse.com/apache-iceberg-rest-catalog/), are the reason this change is safe to consider at all.

## Conclusion

The proposal to make metadata.json optional starts from a simple observation. Under the REST protocol, the catalog already computes and returns the full table metadata on every commit, so the file in storage is a second copy. Dropping that copy shortens the commit path for streaming and high-frequency writes, makes conflicting commits cheaper, stops encrypted tables from leaking column names, and lets catalogs control who sees what.

The cost is that portability moves from files to the REST protocol. Contributors like Amogh Jahagirdar argue that the protocol has matured enough to carry that weight. Contributors like Péter Váry agree with the direction but want the tradeoffs stated plainly in the spec, an export path that does not destroy the source table, and a clear model for how executors see consistent table state.

Both sides are right about something. Plan for the change by inventorying every tool that reads metadata files, testing your catalog's export and unregister support, and treating your catalog's database as the most important backup you run.

## Keep Going

If this piece was useful, I have written a lot more on Iceberg's metadata design and the catalogs that manage it. _Apache Iceberg: The Definitive Guide_ walks through the metadata tree and commit protocol in depth, and _Apache Polaris: The Definitive Guide_ covers how an open REST catalog manages tables in production. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [[DISCUSS] Making metadata.json optional in storage](https://lists.apache.org/thread/tmtd2vobcwsqkgosobbdsl8rsytvmypw), Iceberg dev list, December 1 to 3, 2026
- [apache/iceberg PR #17642](https://github.com/apache/iceberg/pull/17642) (`loadTableV2` discussion)
- [Apache Iceberg releases](https://github.com/apache/iceberg/releases) (1.12.0 adds the unregister-table REST endpoint)
