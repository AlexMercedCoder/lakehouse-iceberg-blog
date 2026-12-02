---
title: "Multiple Storage Configurations per Catalog in Apache Polaris: Named Configs, Namespace Mappings and Staged Creates"
description: "Apache Polaris gives each catalog one storage configuration today. A proposal discussed on Nov 24, 2026 adds named, immutable storage configurations per catalog."
pubDatetime: 2026-12-01T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Polaris
  - REST catalog
  - storage configuration
  - Iceberg
  - catalog design
slug: "polaris-multiple-storage-configurations"
draft: false
canonicalURL: https://datalakehousehub.com/blog/polaris-multiple-storage-configurations/
---

> **Cross-posted.** This article's canonical home is [Data Lakehouse Hub](https://datalakehousehub.com/blog/polaris-multiple-storage-configurations/).

Apache Polaris gives each catalog one storage configuration today. A proposal discussed on Nov 24, 2026 adds named, immutable storage configurations per catalog. Namespace or table mappings choose between them, and a polaris.storage-configuration table property lets Spark pick one without Polaris-specific calls. Nothing is implemented yet, and it ships behind a flag.

Every Polaris catalog has a `storageConfigInfo`. It says which storage system the catalog uses, which locations are allowed, and which cloud identity Polaris assumes when it vends credentials to engines. One catalog, one configuration. For a lot of deployments, that's enough.

It stops being enough when a catalog's tables don't all live in the same place. Hot tables sit in one bucket and archives in another. EU customer data sits in a European region, US data in a US region. A data product team brings its own bucket and its own IAM role. Today, each of those cases pushes you toward more catalogs, splitting tables that belong together just because their storage differs.

On November 24, 2026, Srinivas Rishindra posted a detailed design to the Polaris dev list for multiple storage configurations per catalog. It came at the request of Dmitri Bourlatchkov, who asked for a concrete implementation plan. The specification lives in PR #5943. This article walks through the design, why it's shaped the way it is, and the open questions still being argued. I co-wrote _Apache Polaris: The Definitive Guide_, so I'll note where the design builds on how Polaris works today.

## How Storage Works in Polaris Today

Polaris is an Apache Iceberg REST catalog. It doesn't just track table metadata locations. It also controls access to the storage underneath, through credential vending.

When an engine loads a table, Polaris checks that the principal is allowed to read it, then generates short-lived storage credentials scoped to that table's location. On AWS, that means assuming an IAM role and minting a session with a policy limited to the table's path. The engine reads and writes data files with those credentials. It never holds long-lived storage keys.

All of that runs from the catalog's storage configuration. Here's how a catalog is defined today through the Polaris management API:

```json
{
  "catalog": {
    "name": "analytics",
    "type": "INTERNAL",
    "properties": {
      "default-base-location": "s3://acme-lake-prod/analytics"
    },
    "storageConfigInfo": {
      "storageType": "S3",
      "allowedLocations": ["s3://acme-lake-prod/analytics"],
      "roleArn": "arn:aws:iam::123456789012:role/polaris-analytics"
    }
  }
}
```

`type: INTERNAL` means Polaris owns the catalog's metadata, as opposed to an external catalog it federates to. `default-base-location` is where new tables land when no location is given. `storageConfigInfo` names the storage type, the locations tables are allowed to use, and the IAM role Polaris assumes to vend credentials. Every table in the catalog uses that one role and must live under those allowed locations.

That single configuration is simple and safe. It's also rigid. A table that needs a different bucket under a different role doesn't fit, unless you widen the role and the allowed locations to cover everything, which defeats the point of scoping.

## The Problems Multiple Configurations Solve

Here are the use cases the design should be tested against. They come up constantly in multi-team lakehouses.

**Storage tiering.** Hot data in a standard bucket, cold data in a bucket with cheaper storage classes and different lifecycle rules. Same catalog, same namespaces, different storage.

**Data residency.** Tables with EU personal data must stay in EU regions. Tables with US data stay in the US. A single catalog with a single role can't enforce that per table.

**Team-owned buckets.** A data product team owns its bucket, its encryption keys, and its IAM role, and wants its tables in the shared catalog for discovery and governance.

**Role rotation and blast radius.** One role for an entire catalog means one role compromise exposes every table. Separate roles per configuration shrink the blast radius.

**Migrations.** Moving tables from one bucket to another, a namespace at a time, needs two storage configurations to coexist during the move.

The workaround today is more catalogs. That works, at the cost of splitting discovery, governance, and cross-table operations across catalog boundaries.

## The Model: Named Configurations and Mappings

The design introduces three concepts.

**Storage configuration.** A named, immutable entity inside a catalog. The catalog's existing `storageConfigInfo` stays as the default. Immutability matters. To change a configuration, you create a new one and move mappings, which means a configuration referenced by a table never changes under it.

**Storage mapping.** A record saying "the namespace or table with this fully qualified name uses this storage configuration." Mappings are keyed by name, so an admin can create one before the target exists.

**Snapshot.** An ordinary immutable storage configuration that Polaris creates from the catalog's current default. It captures what the default was at a moment in time.

The scope is deliberately narrow. The design applies to internal catalogs only, and the whole feature sits behind a flag that's off by default.

## How Mappings Resolve

The rules differ for tables and for namespaces, and the difference is the core of the design.

**Tables and views always have a mapping.** If an admin mapped the table's name explicitly, that's the mapping. Otherwise, Polaris records an automatic mapping when the table is created. The automatic mapping points to the nearest enclosing namespace's mapping. If no enclosing namespace has one, it points to a snapshot of the catalog default.

**Namespaces have only explicit mappings.** A namespace gets a mapping only if an admin creates one. A namespace mapping sets the default for objects created inside it afterward, including tables, views, and child namespaces. It never moves existing objects. It can be created, replaced, or removed at any time, and it survives the namespace's drop.

**Generic tables get no mappings.** They use storage only to check an explicit base location at creation.

The asymmetry is intentional. A table's storage has to be fixed and visible, because its data files already live somewhere. A namespace mapping is a policy for future objects, not a statement about existing ones. Changing a namespace mapping changes where new tables go, and nothing about tables already there.

Resolution at table load is simple. Polaris reads the table's mapping, loads the storage configuration by ID, and uses it for location checks and credential vending. If the configuration is missing, the request fails, with no fallback. Because configurations are immutable, they load through existing caches. The mapping read is the only new read per table load.

## Why Tables Record Their Configuration

The automatic mapping rule raises a natural question. Why record a mapping for every table, instead of computing the configuration from the namespace tree at load time?

The answer is stability. Suppose Polaris computed a table's configuration from its namespace's current mapping at every load. Then changing the namespace mapping silently moves every table under it to new storage credentials. Their data files stay where they are, so credentials stop matching locations, and reads fail.

Recording the mapping at creation freezes the decision. The table keeps the configuration it was created with until someone changes its mapping on purpose. That also makes storage visible. Listing all tables that use a given configuration becomes a query, which the design supports with an index on configuration ID.

Automatic mappings follow the table on rename and are removed when the table is dropped. That keeps the record tied to the table's identity rather than to a name someone reuses later.

## Creating Tables on a Configuration

The create path has to choose a configuration, check the location, and make sure the configuration can't disappear mid-create. The design does it in four steps.

1. One query fetches the explicit mapping for the table's name and those of its enclosing namespaces. The nearest wins. Otherwise the table gets a snapshot of the default.
2. Polaris checks the requested location against that configuration and writes the mapping record first. Writing the record first blocks deletion of the configuration while the create runs.
3. It writes the first metadata file using that configuration's credentials, creates the table entity, and returns credentials to the client.
4. If the metadata write or the entity create fails, the record is removed.

Writing the mapping before the table is a careful choice. Deleting a storage configuration is refused while any mapping references it. So once step 2 completes, the configuration is pinned for the duration of the create.

## The Table Property Path

Clients need a way to choose a configuration when they create a table. PR #5943 includes a dedicated "create on a storage configuration" endpoint. Endpoints specific to Polaris don't help Spark, Trino, or Flink users, who create tables through the standard Iceberg REST protocol.

The design adds a table property for them: `polaris.storage-configuration`. A client sets it on the create request, and Polaris treats it like the dedicated endpoint, with the same authorization. Here's what that looks like in Spark SQL once implemented:

```sql
-- Proposed: choose a named storage configuration at create time.
CREATE TABLE lake.archive.orders_2019
TBLPROPERTIES ('polaris.storage-configuration' = 'cold-tier')
AS SELECT * FROM lake.sales.orders WHERE order_year = 2019;
```

The `CREATE TABLE ... AS SELECT` creates and fills the table in one statement. The `TBLPROPERTIES` clause carries the configuration name to Polaris through the normal create request. Polaris strips the property before building table metadata, so it never appears in `metadata.json` or in `loadTable` responses. Table commits still can't set `polaris.*` properties, so a client can't move an existing table to another configuration by editing a property.

Stripping the property is a good detail. It keeps catalog internals out of portable table metadata. If the table is later read by another catalog or copied elsewhere, no Polaris-specific property travels with it.

## Staged Creates and CTAS

Staged creates are where the design gets intricate, and where the Iceberg REST protocol's gaps show.

A staged create is how engines implement atomic `CREATE TABLE AS SELECT`. The engine asks the catalog to stage a table, writes data files, then commits the table and its first snapshot together. If the job fails, nothing is visible.

The complication is credentials. Polaris vends credentials at staging time, because the engine needs them to write data files. So the storage configuration must be chosen at staging, before the table exists.

The design records the choice keyed by the table's UUID in the staged metadata. At commit, the Java client sends that UUID back through an `AssignUUID` update. Polaris uses it to find the staged choice, creates the table on that configuration, and swaps the UUID key for the table name. Where the backend supports it, that swap happens in one write. The design lists JDBC and in-memory as supported, NoSQL as likely, and DynamoDB as possible.

Several rules keep it safe. Multiple stagings of one name can coexist, and the first commit wins. A commit is refused if the name's explicit mapping changed since staging, or if the configuration was deleted.

The open edge is cleanup. The Iceberg REST protocol has no expiry or abort for staged creates. So abandoned staging records stay until the configuration or catalog is deleted. The design calls this out as an open question, along with whether Trino and Flink send `AssignUUID` at commit as the Java client does.

## Renames, Drops, and Deletes

The remaining lifecycle operations follow the same principle: never let a record apply to the wrong object.

**Rename.** Insert a record under the new name, rename the table, then delete the old record only if it still belongs to that table. Renaming onto a name explicitly mapped to a different configuration is refused, because the table's data already lives under its current configuration.

**Drop.** Remove the table, then its record, under the same ownership check.

**Interrupted operations.** An interruption leaves at most a record that never applies to another object, because bound mappings carry the entity ID. Explicit leftovers are kept and listed, so they're never silently lost.

**Deleting a storage configuration.** Refused while any mapping references it.

**Deleting a catalog.** Removes its storage configurations, snapshots, and mappings.

The pattern is consistent. Every record that binds to an object carries that object's entity ID, and every operation checks ownership before it changes a record. That's what makes partial failures safe.

## Authorization

The authorization rules separate everyday work from storage decisions.

- **Creating or removing a mapping** requires a privilege on the storage configuration and on the parent namespace.
- **A plain table create** needs only the normal create privilege, even when the table inherits a configuration from its namespace.
- **The create-on-configuration endpoint and the table property** require both privileges, even if the name already has an explicit mapping.

That split matters for governance. Analysts creating tables in a namespace don't need to know storage configurations exist. They inherit whatever the namespace maps to. Choosing storage explicitly is a privileged act, because it decides where data lives and which role guards it.

## The Feature Flag and Its Sharp Edge

The feature flag is off by default. When it's on, snapshots and automatic mappings apply to every internal catalog. When it's off, Polaris reads no mappings at all.

The sharp edge is turning it off after use. With the flag off, tables return to the catalog's live `storageConfigInfo`. Any table created on another configuration then resolves to the wrong storage. The design says plainly to document "don't turn it off after use." Treat it as a one-way switch per environment.

There's a second, subtler consequence. With the flag on, a change to the catalog's `storageConfigInfo`, such as rotating an IAM role, reaches tables without mappings but not tables created between enabling the flag and the edit. Those tables have snapshots of the old default, so they stay on the old role. Role rotation becomes a deliberate per-configuration operation rather than a catalog-wide edit.

## The Open Questions

The design lists four open questions. Each one is a real trade-off.

**Should dropping a table remove its explicit mapping?** The spec says yes, which reverses the author's earlier position. The cost is that drop-and-recreate pipelines must re-map or pass the table property every time, and a drop destroys a mapping someone set up in advance. Keeping mappings avoids that, but leaves records to clean up by hand and blocks deleting configurations.

**Should snapshots be reused while the default is unchanged?** The author prefers reuse, with Polaris naming snapshots by content. Reuse keeps the number of configurations small. Fresh snapshots per table are simpler but multiply entities.

**Is a staging record with no expiry and no abort acceptable?** Iceberg REST has neither mechanism. The alternative is Polaris-side expiry, which risks expiring a slow but legitimate staged create.

**Should tables on the default get a snapshot, or no mapping?** A snapshot gives every table the same model and makes listings complete. No mapping preserves today's behavior, where default-configured tables follow the live default, so a role rotation reaches them. The author proposes snapshots.

The last question is the most consequential for operators. It decides whether "update the catalog's storage config" keeps meaning what it means today.

## A Worked Example: One Catalog, Three Kinds of Storage

Here's how the design plays out for a realistic catalog, step by step. The catalog is `analytics`, with the default `storageConfigInfo` shown earlier pointing at `s3://acme-lake-prod/analytics` under the role `polaris-analytics`.

**Step 1: Enable the flag.** From this point, every new table in every internal catalog gets a mapping. Existing tables created before the flag have no mapping and keep following the live default.

**Step 2: Create two named configurations.** An admin creates `cold-tier`, pointing at an archive bucket with a role limited to that bucket. Then `eu-residency`, pointing at a bucket in an EU region with its own role. Both are immutable once created.

**Step 3: Map namespaces.** The admin maps namespace `archive` to `cold-tier` and namespace `customers_eu` to `eu-residency`. Namespace `sales` gets no mapping.

**Step 4: An analyst creates `sales.daily_summary`.** No explicit mapping for that name, no mapping on `sales`. Polaris gives the table an automatic mapping to a snapshot of the current default. The analyst needed only the normal create privilege.

**Step 5: A pipeline creates `customers_eu.profiles`.** The nearest mapping is on `customers_eu`, so the table gets an automatic mapping to `eu-residency`. Polaris checks the location against the EU configuration's allowed locations and vends credentials from the EU role. The pipeline didn't need to know about storage at all.

**Step 6: An engineer archives old orders with CTAS.** They run the `CREATE TABLE ... TBLPROPERTIES ('polaris.storage-configuration' = 'cold-tier') AS SELECT` statement from earlier, into the `archive` namespace. That namespace already maps to `cold-tier`, so the property agrees with it. Using the property still requires privileges on both the configuration and the namespace.

**Step 7: The platform team rotates the default role.** They update the catalog's `storageConfigInfo` with a new role. Tables created before the flag pick it up. `sales.daily_summary`, created after the flag, holds a snapshot of the old default and stays on the old role. Rotating it means creating a new configuration and remapping that table. This is the open question about default-configured tables in action.

**Step 8: Someone tries to delete `cold-tier`.** Polaris refuses, because `archive` and the tables under it map to it. The admin lists mappings by configuration to see what depends on it.

Every step follows directly from the rules. The interesting ones are steps 4 and 7. They show why the snapshot-or-no-mapping question matters. With snapshots, every table's storage is recorded and visible, and rotations are explicit per configuration. With no mapping for default tables, rotations reach them automatically, and listings can't show which tables use the default.

## Comparing the Options for Mixed Storage

Here's how the proposal compares with what teams do today when tables need different storage.

| Approach                                   | Tables stay in one catalog | Least-privilege roles per storage | Standard engines choose storage              | Operational overhead              |
| ------------------------------------------ | -------------------------- | --------------------------------- | -------------------------------------------- | --------------------------------- |
| One catalog, one widened role              | Yes                        | No, one role covers everything    | No                                           | Low, but large blast radius       |
| One catalog per storage target             | No, split by storage       | Yes                               | Yes, by choosing the catalog                 | Medium, more catalogs to govern   |
| External storage policies outside Polaris  | Yes                        | Partly, enforced elsewhere        | No                                           | High, two systems to keep in sync |
| Proposed named configurations and mappings | Yes                        | Yes                               | Yes, via table property or namespace mapping | Medium, new entities to manage    |

The widened-role approach is common because it's easy. It also means one compromised role reaches every table, and residency rules depend on nobody writing to the wrong path. Separate catalogs fix the security problem and create a discovery and governance problem. The proposal aims to get the security of separate roles without splitting the catalog.

The cost is new entities. Storage configurations, mappings, and snapshots all need naming conventions, ownership, and cleanup. That's real work, and it's the right kind of work, because it makes storage decisions explicit and auditable instead of implicit in bucket policies.

## Planning for It Today

The feature isn't implemented, but you can prepare.

1. **Inventory why you have multiple catalogs.** If any split exists only because of storage differences, note it. Those are candidates to merge once this ships.
2. **Name your storage tiers.** Decide on configuration names now, such as `hot`, `cold-tier`, `eu-residency`, so mappings read clearly later.
3. **Map namespaces to storage on paper.** Decide which namespaces get explicit mappings and which inherit the default.
4. **Check your engines' staged create behavior.** If you rely on CTAS from Trino or Flink, watch the `AssignUUID` question closely.
5. **Plan role rotation per configuration.** With immutable configurations and snapshots, rotation means creating a new configuration and remapping. Write that runbook before you need it.
6. **Decide your flag policy.** Enable it per environment deliberately, test in staging, and document that it stays on.

## Failure Modes to Expect

These come straight from the design's own rules.

**Requests failing after a configuration deletion attempt.** Deletion is refused while mappings reference a configuration, so expect errors when cleaning up. List mappings by configuration first.

**Tables stuck on an old role.** Tables created after enabling the flag hold snapshots of the old default. A catalog-level role change doesn't reach them. Rotate per configuration.

**Lost pre-set mappings.** If drops remove explicit mappings, a drop-and-recreate job loses the mapping an admin set. Pass the table property in the job, or watch for the final answer to that open question.

**Accumulating staging records.** Abandoned staged creates leave records. Track them per configuration.

**Resolution failures after turning the flag off.** Don't do it after use.

## Conclusion

One storage configuration per catalog is simple and safe, and it forces catalog splits whenever tables need different buckets, regions, or roles. The November 24 design gives Polaris named, immutable storage configurations, explicit and automatic mappings that pin each table to its storage, a table property that lets standard engines choose storage at create time, and careful handling of staged creates, renames, and drops.

It's still a proposal, with real open questions about drops, snapshots, staging cleanup, and how default-configured tables behave. The direction fits how lakehouses actually grow. Tables that belong together in one catalog shouldn't have to share one bucket and one role.

For the Polaris background, see [Running Apache Polaris in Production](https://iceberglakehouse.com/posts/apache-polaris-in-production/), the [Apache Polaris catalog reference](https://iceberglakehouse.com/iceberg/apache-polaris-catalog/), the [Polaris 1.9.0 upgrade runbook](https://iceberglakehouse.com/posts/apache-polaris-1-9-0-upgrade-runbook/), and how [credential vending and its opt-out](https://datalakehousehub.com/blog/iceberg-access-delegation-none-credential-vending-opt-out/) work.

**Sources:** [Srinivas Rishindra's design, Polaris dev list, Nov 24, 2026](https://www.mail-archive.com/dev@polaris.apache.org/msg06649.html) · [Polaris PR #5943](https://github.com/apache/polaris/pull/5943)

## Keep Going

If this piece was useful, I have written a lot more on Apache Polaris. _Apache Polaris: The Definitive Guide_ (O'Reilly) covers catalogs, storage configuration, credential vending, and access control in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
