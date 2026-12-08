---
title: "Polaris Generic Tables Get Commit Coordination: How Lance Versions Would Flow Through the Catalog"
description: "Polaris would route Lance versions through the catalog: three Namespace endpoints, off by default, and the failure cases reviewers found in the commit flow."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Polaris
  - Lance
  - Catalogs
slug: "polaris-generic-tables-lance-commit-coordination"
draft: false
---

Apache Polaris can register a Lance dataset as a Generic Table, but that entry is only a pointer to a location: Lance clients commit straight to storage, so Polaris cannot authorize, record or audit them. A proposal opened November 30, 2026, adds three Lance Namespace-compatible endpoints for committing, listing and describing versions, off by default.

Picture a catalog that governs your Iceberg tables well. Every commit goes through the catalog. It checks permissions, records the change and vends scoped storage credentials. Then your AI team adds Lance datasets for embeddings and images and registers them in the same catalog. They show up in the table list. Everything looks governed.

It is not. For those Lance tables, the catalog holds a name and a storage location. When a training pipeline writes a new version, it writes straight to object storage. The catalog never hears about it. It cannot block the write, log who made it, or tell you which version was current an hour ago.

Mengna Lin's [DISCUSS] thread on the Polaris dev list, with design comments through December 1, proposes closing that gap for Lance. This article explains what Generic Tables are, how the proposed commit flow works, the failure cases reviewers found, and what it means for catalogs that hold more than Iceberg.

Disclosure: I work at Dremio, which contributes to Apache Polaris. Jean-Baptiste Onofré, one of the reviewers quoted below, is a Dremio colleague.

## Generic Tables in Polaris Today

Apache Polaris is an open source catalog that implements the Apache Iceberg REST catalog specification. It graduated from the Apache Incubator to a Top-Level Project on February 18, 2026. For Iceberg tables, Polaris sits in the commit path. Engines send commits to Polaris through the REST protocol, and Polaris applies them atomically, enforces its role-based access control, and can vend short-lived storage credentials scoped to the table.

Not every table is Iceberg. Teams run Delta Lake, Apache Hudi, Lance and other formats next to Iceberg, and they want one catalog to list and govern all of them. Polaris added the Generic Table API for that purpose. A Generic Table is a catalog entry with:

- a name inside a namespace,
- a `format` string, such as `delta` or `lance`,
- an optional `base-location` in storage,
- an optional `doc` description,
- a map of `properties`.

That is the whole contract. Polaris stores the entry and returns it. It does not parse the format's metadata, does not take part in commits, and does not know what versions exist. A client that loads a Generic Table gets the location and properties, then talks to storage using the format's own library.

That design is intentional and useful. It gives every format a place in the catalog's namespace tree and its role model, so you can grant a role access to a namespace that holds Iceberg and Lance tables side by side. For the production side of running Polaris, including tenancy, roles and persistence, see [Running Apache Polaris in Production](https://iceberglakehouse.com/posts/apache-polaris-in-production/). For the project's overall direction in 2026, see [The State of Apache Polaris in July 2026](https://iceberglakehouse.com/posts/state-of-apache-polaris-july-2026/).

## Why Pointer-Only Registration Is a Governance Gap

A pointer-only entry leaves three gaps, and Mengna's proposal names all three.

**Authorization.** Polaris cannot authorize a write it never sees. For Iceberg tables, Polaris checks a principal's privileges on every commit. For a Lance table, any client with storage credentials for the location can write a new version.

**Recording.** There is no catalog record of a Lance commit. Polaris cannot answer "who wrote version 42" or "what operation produced it." The Lance dataset itself records versions, but nothing ties a version to an authenticated principal in the catalog.

**Audit.** Without a record, there is no audit trail in the catalog. Compliance teams that rely on catalog audit logs for Iceberg tables have no equivalent for Lance tables in the same namespace.

This matters more for Lance than for many formats because of what Lance usually holds. Lance is a columnar format built for AI and machine learning workloads: embeddings, images, audio, documents and the metadata around them, with fast random access and vector indexes. That data feeds model training and retrieval systems. Knowing exactly which version of a dataset trained a model, and who changed it, is a governance requirement, not a nice-to-have. For how Lance and Iceberg divide that work, see [Lance and Iceberg for Multimodal AI Data](https://iceberglakehouse.com/posts/2026-05-24-lance-iceberg-multimodal/).

## How Lance Versions Work

To see what the proposal changes, start with how Lance commits today.

A Lance dataset is a directory in object storage. It holds data fragments and a set of manifests. Each manifest describes one version of the dataset: which fragments make it up, the schema, and the indexes. Versions are numbered, and manifests live under a `_versions/` directory. Committing a new version means writing a new manifest for version N plus one, and making sure no other writer claimed that number first.

That last step is the hard one on object storage. Some stores support atomic "put if absent" writes, which let a writer claim a version number safely. Others did not historically, so Lance supports an external manifest store. In that mode, a writer first writes a staging manifest, then records the version in an external store that does support atomic operations, then copies the staging manifest to its final location. The durable commit point in Lance's `ExternalManifestStore` is the final manifest in storage.

Lance also defines the Lance Namespace specification, an API for catalogs that manage Lance tables. It describes operations for namespaces and tables, including table version operations such as creating, listing and describing versions, and batch deleting them. Catalogs implement the spec, and an adapter in the Lance client connects to them. The Polaris adapter lives in the `lance-format/lance-namespace-impls` repository.

The proposal puts Polaris in the external manifest store role. Polaris becomes the system that records which version is next, so every commit has to go through it.

## The Proposed Flow: Three Endpoints and a Commit Record

Mengna's proposal, tracked in [Polaris issue #6033](https://github.com/apache/polaris/issues/6033) with a linked design document, adds three endpoints for Generic Tables:

- **Commit a version.** The client asks Polaris to commit version N plus one, pointing at a staging manifest it has written.
- **List versions.** Returns the versions Polaris has recorded for the table.
- **Describe a version.** Returns details of one version, including where its manifest lives.

Each commit leaves a record in Polaris with its operation type. The endpoints follow the Lance Namespace specification's version operations.

The scope is narrow on purpose:

- **Off by default.** A server-level feature flag enables it.
- **Lance only, and only when asked.** The endpoints sit at separate paths under `.../generic-tables/{t}/versions`. They work only for a table whose `format` is `lance` and whose properties include `lance.managed-versioning=true`. For any other table, Polaris returns 400.
- **Existing endpoints unchanged.** Generic Table create, load, list and drop behave exactly as they do today. A Delta or Hudi table sees no difference.
- **JDBC persistence first.** The first implementation stores commit records in Polaris's JDBC persistence backend.
- **No Lance core changes.** The changes live in the Lance Polaris adapter, not in Lance itself.

Here is what a table opted into managed versioning looks like at creation time, using the Polaris Generic Table API. The table name and location are examples:

```http
POST /api/catalog/polaris/v1/ml_catalog/namespaces/vision/generic-tables HTTP/1.1
Host: polaris.example.com
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "name": "product_images",
  "format": "lance",
  "base-location": "s3://ml-lake/vision/product_images",
  "doc": "Product photos with CLIP embeddings",
  "properties": {
    "lance.managed-versioning": "true"
  }
}
```

The `format` and `base-location` fields are part of today's Generic Table API. The `lance.managed-versioning` property is the opt-in from the proposal. Without it, the table behaves as a plain pointer, exactly as it does today. The exact path prefix depends on how your Polaris deployment mounts its APIs, so check the generated client for your version.

From reviewer comments on the design document, the commit flow runs roughly like this:

1. The Lance client writes a staging manifest for the new version to storage.
2. The client calls the commit endpoint with the version number and the staging manifest path. Polaris checks the request.
3. Polaris checks that no final manifest already exists for that version.
4. Polaris authorizes the principal for the write.
5. Polaris inserts the commit record. From Polaris's point of view, the commit succeeds here.
6. The staging manifest is copied to its final location under `_versions/`.

The numbering above follows the steps the reviewers referenced. The design document is still changing, so treat the details as the shape of the proposal, not the final spec.

## The Failure Cases Reviewers Found

The review is where this proposal got interesting. Jean-Baptiste Onofré read the design document closely and raised cases that any commit coordinator has to handle. They are worth walking through, because they apply to any catalog that sits in front of a format's own commit mechanism.

### Two commit points that can diverge

For Polaris, a commit succeeds when the record is inserted in step 5. For Lance's `ExternalManifestStore`, the durable commit point is the final manifest in storage. Two systems, two definitions of "committed." JB listed what happens when they disagree:

- **A writer bypasses Polaris.** It creates the final manifest for version N directly in storage. Step 3 now returns 409 for N, and step 5 only accepts N. The table cannot commit anymore.
- **A staging manifest disappears.** If the staging manifest for a pending version is removed before the copy, that version cannot be completed, and it blocks every later commit.

Both need a repair path. A table that stops accepting commits because one client misbehaved is an outage.

### The copy has to be conditional

The step 6 copy must never overwrite an existing file. JB pointed to Lance's directory namespace, which uses `copy_if_not_exists`. The check in step 3 is not enough on its own, because a file can appear between the check and the copy. Any check-then-act sequence on object storage has that race.

### Retries after a timeout

A client sends a commit, times out waiting for the response, and retries with the same staging path. Both requests can pass step 2. The second one gets 409 in step 5. The design said that after a 409 the client deletes its own staging manifest. In this case, that deletes the manifest of a version that did commit, possibly before the copy finished. JB's fix: step 5 compares the staging path again and treats a match as a retry of the same commit, not a conflict.

That is a classic idempotency bug, and it is worth remembering for any commit API. A retry of a successful request must look like success, not like a conflict.

### Readers during a pending commit

A pending version only completes when the client retries or the next commit runs. Until then, list and describe return the staging path. A read-only client that asks for the latest version can fail. The proposal needs an answer for what readers see while a version is pending.

### Branches

Lance sends an optional branch in version requests, and branch manifests live under `tree/{branch}/_versions`. JB was fine leaving branches out of the first version, as long as the spec says so, returns a clear error, and designs the record key now to avoid a schema migration later.

### Smaller points

JB's other comments are the kind that save months later:

- Lance core sends `manifest_path` as an object store path, not a URI as in the design's example. The adapter has to convert both ways.
- Lance cleanup does not remove records from a namespace-backed store. With batch delete out of scope, Polaris keeps listing versions whose manifests are gone.
- When `base-location` is missing, or the `ALLOW_TABLE_LOCATION_OVERLAP` setting is enabled, managed versioning should be rejected at creation time.
- The config endpoint should advertise the new endpoints only when the feature is on.
- The list endpoint should use `page-size`, matching the other Generic Table endpoints, rather than `limit`.

JB asked that the first four points be settled before a spec pull request.

## The Authorization Question

The proposal's goal statement says Polaris authorizes reads, writes, index operations and time travel for Lance tables. JB challenged that directly, and he has a point.

Polaris does not vend storage credentials for Generic Tables today. Lance clients bring their own storage credentials. A client that has credentials for the bucket can read any version and write any file, whatever Polaris says. Polaris only controls the version endpoints. A client that cooperates goes through them. A client that does not, bypasses them.

JB offered two honest options. Make credential vending for Generic Tables a prerequisite for the authorization goal, or reduce the goal to coordination and audit for cooperating clients.

That distinction matters for anyone evaluating the feature. Commit coordination without credential vending gives you a reliable record of what cooperating clients did. It does not stop a client with its own credentials from doing something else. Real enforcement for Iceberg comes from the combination of catalog-mediated commits and vended, scoped credentials. For how that works on each cloud, see [How Iceberg Catalogs Hand Engines Storage Access](https://iceberglakehouse.com/posts/iceberg-vended-credentials/).

The bypass case from the failure section is the same issue seen from another angle. As long as writers hold their own credentials, Polaris needs a repair path for commits made outside it, because they will happen.

## API Scope: Generic Paths, Lance Payloads

Yufei Gu raised the scope question first, and JB agreed with it. The proposed paths are generic: `generic-tables/{t}/versions`. The payloads are Lance-specific, with fields like `manifest-path` and Lance's manifest naming schemes. Once a path is in the spec, it is hard to change.

Yufei asked how the endpoints stay compatible with Delta and Hudi, which also live under Generic Tables. He noted that other catalogs have already built similar features, citing Lakekeeper's implementation of the Delta commit protocol. Mengna's answer was that the commit steps read Lance manifests and transactions, so they are inherently Lance-specific, and that a protocol for other formats belongs in a separate proposal later.

Two ways forward came out of the thread:

- **Make the Lance scope explicit in the path.** Yufei suggested `/{t}/lance/versions`, since Delta handles commits differently.
- **Agree now on what is common to all formats.** Define a format-neutral version record and let format-specific fields live in an extension.

JB also asked that the Lance logic, including the manifest reader and protobuf parsing, sit behind a service provider interface in its own module, rather than inside `PolarisGenericTableCatalog`. That keeps the core catalog format-neutral and makes room for a Delta or Hudi module later.

Yufei asked one more question that will shape the spec: does the Lance Namespace specification define the request and response schemas? If it does, Polaris can reference them instead of inventing its own. Both reviewers supported starting with a spec pull request.

## What a Repair Path Needs to Do

The two divergence cases are the part of the proposal most likely to bite in production, so it is worth sketching what a repair path has to cover. None of this is in the design yet. It is the shape any solution needs, based on the cases the review identified.

**Detect the divergence.** Polaris needs a way to compare its records with what is in storage. That means listing `_versions/` for the table and matching each final manifest against a commit record. Three outcomes are possible for each version: a record and a manifest (healthy), a manifest with no record (written outside Polaris), or a record with no final manifest (pending, or stuck).

**Handle manifests written outside Polaris.** An operator has two choices. Adopt the version, which creates a record after the fact and marks it as unaudited, or reject it, which means removing or quarantining the manifest so the table can move forward. Adopting keeps data. Rejecting keeps the audit trail clean. Different teams will want different defaults, so the choice belongs to an admin operation, not to an automatic rule.

**Handle stuck pending versions.** If the staging manifest still exists, complete the copy. If it is gone, mark the version as abandoned so the next commit can claim the number, or release the number entirely. Either way, the table has to accept commits again without manual database edits.

**Leave a record of the repair.** Every repair action is itself an event an auditor will ask about. It should leave a record with the operator's identity and the reason.

**Run safely while writers are active.** A repair that races a live commit makes things worse. It needs the same conditional writes and record checks as the commit path itself.

Until a repair path exists, the safest operational stance is prevention: make sure only Polaris-coordinated writers can write to managed-versioning tables, and alert on any manifest that appears without a matching record.

## Comparison With Iceberg's REST Commit Protocol

It helps to put the proposed Lance flow next to how Polaris handles Iceberg commits today. For the full Iceberg REST protocol, see [Iceberg REST Catalog Spec: Endpoints, Auth, and Polaris](https://iceberglakehouse.com/apache-iceberg-rest-catalog/).

| Aspect                           | Iceberg tables in Polaris                  | Lance tables under the proposal                                 |
| -------------------------------- | ------------------------------------------ | --------------------------------------------------------------- |
| Who defines the commit protocol  | Iceberg REST catalog spec                  | Lance Namespace spec version operations, implemented by Polaris |
| What the client sends            | Requirements and updates to table metadata | A version number and a staging manifest path                    |
| Where the commit becomes durable | The catalog's atomic metadata swap         | Polaris record insert, then a manifest copy in storage          |
| Single commit point              | Yes                                        | No, two points that can diverge                                 |
| Credential vending               | Yes, scoped per table                      | Not for Generic Tables today                                    |
| Can a client bypass the catalog  | Not without separate storage credentials   | Yes, with its own storage credentials                           |
| Status                           | Production                                 | Proposal, off by default                                        |

The biggest difference is the commit point. Iceberg's REST protocol gives the catalog the single decision. The catalog swaps its own pointer, and that swap is the commit. Lance's model keeps the durable state in storage and uses the coordinator to serialize version numbers. That is why the divergence cases exist and why the repair paths matter.

Neither model is wrong. Lance was designed to work without a catalog, so its commit protocol has to stand on its own in storage. Adding a catalog on top means reconciling two sources of truth. Iceberg made the opposite choice, and recent proposals push even further in that direction, toward the catalog as the only source of truth for table metadata.

## What This Means for Mixed Iceberg and Lance Catalogs

For teams running Iceberg and Lance in one Polaris deployment, here is what the proposal changes and what it does not.

**It gives you a commit record for Lance.** Once enabled, cooperating Lance clients commit through Polaris, and you get a per-version record with an operation type, tied to an authenticated principal. That is the start of an audit trail for AI datasets that matches what you have for Iceberg.

**It gives you consistent version listing.** Clients and tools can ask Polaris which versions exist, instead of listing `_versions/` in storage.

**It does not yet give you enforcement.** Without credential vending for Generic Tables, a client with its own storage access can still write directly. Plan your storage permissions so that only Polaris-coordinated writers hold write credentials for managed-versioning tables.

**It is Lance only.** Delta and Hudi Generic Tables keep working as pointers. Commit coordination for them needs its own proposal.

The broader direction is clear. Catalogs are moving from listing tables to governing them, for every format they hold. Iceberg got there first because its REST protocol put the catalog in the commit path from the start. Other formats are following, each with a protocol shaped by how it was designed. For a look at how the file and table formats in this space compare, see [The File Format Renaissance](https://iceberglakehouse.com/posts/file-formats-renaissance/), and for Lance specifically, the [Lance File Format knowledge base entry](https://datalakehousehub.com/knowledgebase/lance-file-format/).

## Rollout and Open Questions

Here is where things stand on December 7, 2026, and what to watch.

**Next step: a spec pull request.** Yufei and JB both asked for one, and Yufei offered to review it. Expect it to settle the path naming, the request and response schemas, and whether they reference the Lance Namespace spec directly.

**Questions to settle first.** JB's first four points: the divergent commit points and their repair paths, the conditional copy, retries with the same staging path, and what readers see while a version is pending.

**Questions that can wait.** Branch support, batch delete and cleanup of stale records, and protocols for other formats.

**Persistence.** The first version uses JDBC. Other Polaris persistence backends, such as the NoSQL backend, come later.

**Your part.** If you run Lance tables in Polaris, read the design document linked from issue #6033 and comment with how your writers behave. Do they retry on timeout? Do any write outside the catalog? Do you use Lance branches? Those answers decide which failure cases matter most.

## Operating It When It Lands

If the feature ships and you plan to enable it, here is a short checklist.

1. **Restrict write credentials.** Only Polaris-coordinated writers should hold storage write access to managed-versioning tables. That turns the bypass case from a likely event into a misconfiguration.
2. **Opt in per table.** Set `lance.managed-versioning=true` only on tables you want coordinated, and make sure each has a `base-location` that does not overlap other tables.
3. **Update the Lance Polaris adapter.** The client side lives in `lance-namespace-impls`. Writers need the version that speaks the new endpoints.
4. **Monitor 409 rates.** A rising rate of commit conflicts on one table can mean contention, or it can mean a writer is bypassing Polaris. Investigate both.
5. **Watch for blocked tables.** A table whose commits fail repeatedly on the same version number needs the repair path. Know how to run it before you need it.
6. **Plan cleanup.** Until batch delete is supported, Lance cleanup can leave Polaris records pointing at removed manifests. Track that and reconcile it.

## Conclusion

Polaris already lists Lance tables. This proposal starts governing them. Three Lance Namespace-compatible endpoints put Polaris in the commit path for tables that opt in, leaving a record of every version with its operation type and the principal that made it. The feature is off by default, scoped to Lance, and built on JDBC persistence first.

The review made the proposal stronger before a line of spec was written. Two commit points that can diverge need repair paths. Copies need to be conditional. Retries need to be idempotent. Readers need a defined view of pending versions. And authorization claims need credential vending behind them, or a smaller, honest goal of coordination and audit. Those lessons apply to any catalog that coordinates a format designed to commit on its own, and they are worth reading even if you never touch Lance.

## Keep Going

If this piece was useful, I have written a lot more on open catalogs and how they govern lakehouse data. _Apache Polaris: The Definitive Guide_ covers Polaris's architecture, role-based access control, credential vending and the Generic Table API in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [[DISCUSS] Commit coordination for Generic Tables (Lance managed versioning)](https://lists.apache.org/thread/zs0voq7k0nqy2vx949mm2kjtkznpzb87), Polaris dev list, November 30 to December 1, 2026
- [apache/polaris issue #6033](https://github.com/apache/polaris/issues/6033)
- [lance-format/lance-namespace-impls](https://github.com/lance-format/lance-namespace-impls)
