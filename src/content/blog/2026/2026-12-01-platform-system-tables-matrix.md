---
title: "The Platform System Tables Matrix: Which Platforms Publish Lineage, Usage and Table Metrics as Open Tables"
description: "Several platforms now publish operational metadata as queryable tables."
pubDatetime: 2026-12-01T09:00:00Z
author: "Alex Merced"
category: "Data Platforms"
tags:
  - system tables
  - lineage
  - governance
  - data platforms
  - comparison
slug: "platform-system-tables-matrix"
draft: false
canonicalURL: https://datalakehousehub.com/blog/platform-system-tables-matrix/
---

> **Cross-posted.** This article's canonical home is [Data Lakehouse Hub](https://datalakehousehub.com/blog/platform-system-tables-matrix/).

Several platforms now publish operational metadata as queryable tables. On Nov 29, 2026, AWS Glue 6.1 began writing lineage and job-run metadata to read-only Iceberg system tables. Databricks made its table metrics history system table generally available on Nov 25. The open questions are format, retention, which engines can read them, and who governs access.

Operational metadata used to live in consoles. You opened a query history page, filtered by user, and exported a CSV when finance asked who spent what. Lineage lived in a separate tool with its own database. Table sizes came from a storage report run once a month. Each answer took a different interface, and none of them joined with anything else.

That's changing quickly. In November 2026 alone, three AWS services and one Databricks feature moved operational metadata into tables you query with SQL. More interesting, several of them chose Apache Iceberg as the format. When platform metadata lands in an open table format, any engine that reads Iceberg reads your platform's history. That's a different architecture from "export to CSV," and it deserves a careful look.

This article defines what a system table is, separates it from the Iceberg metadata tables you already know, and lays out a matrix of what each platform publishes and how open it is. I work at Dremio, which also exposes system tables in its own engine. The matrix sticks to platforms that announced or documented published tables, and it judges them on openness criteria that apply to everyone, Dremio included.

## Two Things Called "Metadata Tables"

The vocabulary causes confusion, so start by separating two ideas.

**Iceberg metadata tables** describe one table. Every Iceberg table exposes virtual tables such as `snapshots`, `history`, `files`, `manifests`, and `partitions`. Engines generate them on demand from the table's own metadata files. They answer questions like "when did this table last change" and "how many small files does this partition hold."

**Platform system tables** describe the platform. They record what happened across many tables, jobs, and users. Who ran which query, how long it took, which job wrote which table, how much storage each table uses each day. The platform writes these records as a side effect of operating.

Here's the difference in practice. This Spark SQL query reads Iceberg metadata tables for one table:

```sql
-- Iceberg metadata tables: facts about one table, generated from its metadata
SELECT committed_at, snapshot_id, operation,
       summary['added-records']  AS added_records,
       summary['total-data-files'] AS total_files
FROM lake.analytics.events.snapshots
ORDER BY committed_at DESC
LIMIT 20;

SELECT partition, COUNT(*) AS files, AVG(file_size_in_bytes) AS avg_bytes
FROM lake.analytics.events.files
GROUP BY partition
ORDER BY files DESC
LIMIT 20;
```

The first query lists recent commits with their operation type and record counts from the snapshot summary. The second finds partitions with the most files and their average file size, the standard small-file check. Both read only the `events` table's own metadata.

Neither query can tell you who issued the commits, which upstream job produced the data, or what the queries against `events` cost last month. Those answers live in platform system tables. The two kinds complement each other, and a good observability design uses both.

## Why Publishing System Tables as Open Tables Matters

A platform can expose operational metadata in three ways.

1. **A console or API.** You see the data in a UI or page through an API. Joining it with anything else means exporting it first.
2. **Proprietary views.** You query the data with SQL, but only inside that platform's engine. The storage format is internal.
3. **Open-format tables.** The platform writes the data as tables in an open format, such as Iceberg, that outside engines can read.

The third option changes what you can build. Usage data from one platform can join with cost data from another and with your own business tables, in whichever engine you prefer. Retention follows your storage policy instead of a vendor's fixed window. And an AI agent that answers "which jobs drove spend last week" queries the same tables as your dashboards, with the same access controls.

It also changes the risk. Query history holds SQL text, user names, and sometimes literal values from filters, such as customer IDs or email addresses. Once that history sits in an open table, anyone with read access to the bucket or catalog reads it. Openness moves governance work onto you.

## The November 2026 Announcements

Four announcements set off this matrix.

**Amazon Athena system tables, November 9.** Athena now offers service-managed, read-only Iceberg tables on Amazon S3 Tables that record usage for every query across workgroups. AWS names a `query_executions` table and suggests cost allocation by workgroup, user, or table. Data shows up within minutes of query completion. Retention is configurable. AWS says any Iceberg-compatible engine can read the tables and mentions DuckDB, Amazon Redshift, and Amazon EMR.

**Databricks table metrics history, November 25.** `system.storage.table_metrics_history` became generally available. It tracks the daily storage size of Unity Catalog managed tables, for cost attribution and cleanup. A week earlier, on November 18, Databricks made configurable retention for supported system tables generally available, from 30 to 3,650 days, with the first 395 days free.

**AWS Glue 6.1 lineage, November 29.** Glue 6.1 jobs automatically emit OpenLineage events to the Glue Data Catalog for every table write. Lineage and job run metadata can be published as read-only Iceberg system tables on S3 Tables, queryable from Athena, Redshift, or any Iceberg-compatible engine. AWS suggests using them to audit activity, monitor job health, and find the jobs driving spend.

**Glue Data Catalog automatic metadata ingestion, November 29.** The catalog now pulls metadata automatically from several AWS data services and stores it, with business context like glossary terms and owners, in fully managed Iceberg tables that engines such as DuckDB and Athena can read.

Three of the four use Iceberg as the storage format. That's the trend worth naming.

## The Matrix

Each row is a published set of system tables. Columns follow the questions that decide whether the data is useful outside its home platform. "Not documented" means I couldn't confirm the value from public documentation, not that the answer is no.

| Platform and table set                                                                   | Domain                                          | Storage format                       | Readable by outside engines                                    | Retention control                     | Latency                        |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------------ | -------------------------------------------------------------- | ------------------------------------- | ------------------------------ |
| Amazon Athena system tables (Nov 9, 2026)                                                | Query usage (`query_executions`)                | Iceberg on S3 Tables                 | Yes, any Iceberg engine                                        | Configurable                          | Minutes after query completion |
| AWS Glue 6.1 lineage system tables (Nov 29, 2026)                                        | Lineage, job runs                               | Iceberg on S3 Tables                 | Yes, any Iceberg engine                                        | Not documented in announcement        | Not documented                 |
| Glue Data Catalog ingested metadata (Nov 29, 2026)                                       | Catalog and business metadata                   | Managed Iceberg tables               | Yes, named engines include DuckDB and Athena                   | Not documented                        | Not documented                 |
| Databricks system tables, incl. `system.storage.table_metrics_history` (GA Nov 25, 2026) | Billing, usage, storage metrics, lineage, audit | Delta tables in the `system` catalog | Through Databricks sharing mechanisms, not as plain open files | 30 to 3,650 days for supported tables | Varies by table                |
| Snowflake `ACCOUNT_USAGE`                                                                | Query history, usage, access history            | Internal, exposed as views           | Only through Snowflake queries                                 | Fixed by Snowflake                    | Varies by view                 |
| BigQuery `INFORMATION_SCHEMA` jobs views                                                 | Query jobs, slot usage                          | Internal, exposed as views           | Only through BigQuery queries                                  | Fixed by Google                       | Near real time                 |

Sources: [Athena system tables](https://aws.amazon.com/about-aws/whats-new/2026/11/athena-system-tables/), [Glue 6.1](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/), [Glue Data Catalog metadata ingestion](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/), [Databricks November 2026 release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/november). Snowflake and BigQuery rows reflect their long-standing documented designs.

Read the "readable by outside engines" column first. It splits the matrix into two groups. The AWS tables are written in an open format and meant to be read from anywhere that reads Iceberg. The Databricks, Snowflake, and BigQuery tables are rich, but you query them through their home platform or its sharing features.

Neither group is "better" in general. Proprietary views often carry more detail, because the vendor controls the engine that produces and reads them. Open tables trade some of that for portability. Which one you need depends on whether your observability work happens inside one platform or across several.

## What Each Domain Answers

The matrix groups tables into domains. Each domain answers a different question and has a different owner inside most companies.

**Query usage.** Who ran what, when, and what it cost. Finance uses it for chargeback. Platform teams use it to find expensive queries and idle warehouses. Security uses it to see who touched which tables.

**Lineage.** Which job read which inputs and wrote which outputs, sometimes down to columns. Data engineers use it to assess the impact of a schema change. Governance teams use it to trace sensitive data.

**Table metrics.** Size, file counts, and growth over time. Platform teams use it to find tables that need compaction or cleanup and to attribute storage cost.

**Catalog metadata.** What exists, who owns it, and what it means. Analysts and agents use it to find data.

When all four domains live in queryable tables, you can answer cross-domain questions with one query. Which tables grew fastest last month, who queries them, and which job feeds them? That question used to take three tools. With open system tables, it's a join.

## Building a Cross-Platform View

Most companies run more than one platform. The value of open system tables shows up when you combine them. The pattern is a normalized layer: one set of views with your own column names, fed by each platform's tables.

Column names and types differ by platform and change over time, so check each platform's documented schema before mapping. The shape looks like this:

```sql
-- A normalized query-usage view across platforms.
-- Left side: your stable column names. Right side: each platform's columns,
-- mapped after checking that platform's current documented schema.
CREATE OR REPLACE VIEW observability.query_usage AS
SELECT
  'athena'            AS platform,
  a.<query_id_col>    AS query_id,
  a.<user_col>        AS principal,
  a.<start_time_col>  AS started_at,
  a.<bytes_col>       AS bytes_scanned,
  a.<workgroup_col>   AS compute_pool
FROM s3tables_catalog.<athena_system_namespace>.query_executions a
UNION ALL
SELECT
  'internal_engine'   AS platform,
  q.query_id,
  q.user_name,
  q.start_time,
  q.bytes_read,
  q.queue_name
FROM lake.ops.engine_query_log q;
```

The angle-bracket names are placeholders, on purpose. Copying column names from a blog post into a production view is how you end up with a broken dashboard after the next platform release. Map them from the current schema, and keep the mapping in version control so changes show up in review.

The view gives every consumer, from a BI dashboard to an AI agent, one stable schema. When a platform renames a column, you fix one mapping instead of every report.

Two rules keep this layer healthy. First, keep the raw system tables untouched and read-only, and build only on top. Second, record the platform's table version or a schema hash with each load if you materialize the view, so you can detect drift.

## Governance: Query History Is Sensitive Data

This is the part teams underestimate. Query usage tables usually hold the SQL text of each query. SQL text holds literals. A support analyst's `WHERE email = 'someone@example.com'` lands in the history verbatim.

Once system tables live as Iceberg tables in a bucket, three questions need answers before anyone else gets access.

1. **Who can read the raw tables?** Treat them like any table with personal data. Restrict raw access to the platform team.
2. **What does everyone else see?** Build views that drop or mask the SQL text column and expose only aggregates, such as cost by team per day.
3. **How long do you keep it?** Configurable retention is a feature, and also a decision. Longer history helps trend analysis and increases exposure. Align it with your data retention policy, not with the default.

Read-only system tables help here. Users can't alter the history, which protects its value as an audit record. They don't protect confidentiality. That's still your job.

## Agents and System Tables

AI agents are a growing reason to care about this matrix. An agent asked "why did our Athena bill go up" needs usage data. An agent asked "what breaks if I drop this column" needs lineage. With system tables in an open format, the agent queries them through the same catalog and the same access controls as any other table.

That only works safely if the governance layer above is in place. Give agents the masked, aggregated views, not the raw tables. An agent that reads raw query history reads other people's literals, and it can repeat them in an answer. The rule for agents is the rule for people: least privilege, and views designed for the question.

## Lineage Tables and the OpenLineage Model

The Glue 6.1 lineage tables matter partly because of where the data comes from. Glue emits OpenLineage events. OpenLineage is an open specification for lineage metadata, hosted by the LF AI & Data Foundation, and it already has integrations for Spark, Airflow, Flink, dbt, and other tools.

The model is simple once you see it. A **run event** says that a run of a job started, completed, or failed. The event names the **job**, a stable identity such as a pipeline name. It lists input and output **datasets**, each identified by a namespace and name. Extra detail rides along as **facets**: schema facets for column lists, column lineage facets for which input columns fed which output columns, and job facets for things like the SQL text.

Why does this matter for system tables? Because a lineage table built from OpenLineage events has a known shape. Jobs, runs, datasets, and edges between them. If you already collect OpenLineage events from Airflow or Spark elsewhere, Glue's lineage tables use the same concepts. You can combine them in one lineage graph without inventing a mapping for every tool.

The practical caution is identity. OpenLineage identifies datasets by namespace and name, and different tools sometimes name the same physical table differently. One tool reports a catalog-qualified table name, another reports the storage path. Before you join lineage from several sources, decide on one canonical identifier per table and map the others to it. Otherwise your lineage graph shows two disconnected nodes for one table and the impact analysis misses half the consumers.

## A Chargeback Walkthrough

Here's how a platform team turns open usage tables into a monthly chargeback report. The steps apply to any platform that publishes query usage as tables.

**Step 1: Pick the cost driver.** For scan-priced engines, bytes scanned drives cost. For capacity-priced engines, compute time or slot time drives it. Use the platform's documented pricing model, not a guess.

**Step 2: Map principals to teams.** Usage tables record users, roles, or workgroups. Finance thinks in cost centers. Keep a small mapping table, owned by the platform team, from principal or workgroup to cost center. Workgroups or compute pools per team make this much easier, which is a good reason to create them.

**Step 3: Aggregate daily.** Build a daily aggregate of the cost driver by cost center and by top tables. Daily aggregates are small, fast to query, and safe to share, because they carry no SQL text.

**Step 4: Reconcile with the bill.** Compare the aggregate's computed cost against the actual invoice for the month. Expect some gap from rounding, minimum charges, and services that don't appear in the usage table. If the gap is large, you're missing a cost source.

**Step 5: Publish the aggregate, not the raw table.** Finance, team leads, and agents read the aggregate. Only the platform team reads raw history.

None of this is new as a practice. What's new is that the raw input now arrives as an open table you can process with any engine and keep as long as your policy allows.

## Combining Table Metrics With Iceberg Metadata

Table metrics history, like the new Databricks table, tells you how big a table is each day. Iceberg metadata tables tell you why. The combination is how you target maintenance work.

The pattern has two steps. First, use daily size metrics to find tables that grew faster than expected or never shrink. Second, inspect those tables' own metadata to find the cause: too many small files, snapshots that never expire, or orphaned data from failed writes.

For an Iceberg table, the second step looks like this:

```sql
-- Why is this table large? Check snapshot retention and file sizes.
SELECT COUNT(*) AS snapshots,
       MIN(committed_at) AS oldest_snapshot,
       MAX(committed_at) AS newest_snapshot
FROM lake.analytics.events.snapshots;

SELECT COUNT(*) AS data_files,
       SUM(file_size_in_bytes) / POWER(1024, 3) AS total_gib,
       SUM(CASE WHEN file_size_in_bytes < 32 * 1024 * 1024 THEN 1 ELSE 0 END) AS files_under_32mib
FROM lake.analytics.events.files;
```

The first query shows how many snapshots the table keeps and how far back they go. Many snapshots over a long window means expiration isn't running, so old data files stay referenced and storage keeps growing. The second query counts current data files, their total size, and how many sit under 32 MiB. A high share of small files points to compaction.

Platform metrics find the suspects. Table metadata explains them. Neither one alone gets you to a fix.

## Questions to Ask Any Platform

When a vendor announces system tables, these ten questions tell you how useful they are outside the vendor's own tools.

1. What format are the tables stored in, and can I read the files directly?
2. Which catalog registers them, and does it speak the Iceberg REST protocol?
3. Which engines does the vendor test against?
4. What is the documented latency from event to row?
5. What is the retention, and can I change it?
6. What does retention beyond the default cost?
7. Is the schema documented and versioned, with a change policy?
8. Does the usage table include SQL text, and can I turn that off or mask it?
9. Can I grant access to individual system tables, or only to all of them?
10. Are the tables read-only for every principal, including admins?

A vendor that answers all ten clearly has thought about system tables as a product. A vendor that answers only the first two has shipped a data dump. Both are useful. Only the first is something to build on.

## Failure Modes and Warning Signs

**Schema drift from the platform.** The platform adds, renames, or retypes a column. Warning sign: a normalized view fails or a dashboard shows nulls after a platform release. Fix: version your mappings and add a schema check before each refresh.

**Retention surprise.** Data older than the retention window disappears and a year-over-year report breaks. Warning sign: row counts drop at a fixed age. Fix: set retention explicitly, or copy the data you need for long-term trends into your own tables.

**Exposure through the bucket.** Someone grants broad read access to the storage location that holds system tables. Warning sign: access logs show readers outside the platform team. Fix: restrict at both catalog and storage level, and use credential vending so engines never hold broad storage keys.

**Double counting across platforms.** One job shows up in two platforms' tables, for example as a Glue job run and as the Athena queries it issued. Warning sign: totals exceed the bill. Fix: decide which platform is the source of record for each cost type.

**Treating latency as zero.** Some system tables lag by minutes. Warning sign: alerts fire on incomplete data. Fix: read the documented latency and build alerts with a buffer.

## A Reference Layout for System Tables in Your Lakehouse

Once you have more than one source of operational metadata, give it a home with clear rules. Here's a layout that works with any Iceberg catalog.

**Raw zone, one namespace per source.** Each platform's system tables stay where the platform writes them, or appear in your catalog through federation, under a namespace such as `ops_raw.athena` or `ops_raw.glue_lineage`. Nothing writes here except the platform. Only the platform team reads here.

**Normalized zone.** Views or tables such as `ops.query_usage`, `ops.lineage_edges`, `ops.table_size_daily`, and `ops.job_runs`, each with your own stable column names. This is where mapping logic lives, in version control.

**Published zone.** Aggregates and masked views for wider audiences, such as `ops_published.cost_by_team_daily` and `ops_published.table_growth_weekly`. Finance, team leads, dashboards, and agents read only from here.

**Policy.** Access grants follow the zones: platform team on raw, data engineers on normalized, everyone else on published. Retention follows the zones too. Raw keeps the platform's window, normalized keeps what your policy allows, and published aggregates keep long history because they're small and carry no sensitive text.

This layout is deliberately boring. That's the point. Operational metadata becomes one more data product with the same zones, owners, and controls as your business data. When a new platform publishes system tables next quarter, you add one raw namespace and one set of mappings, and every consumer downstream keeps working.

## Revision Policy

I'll update this matrix when a platform publishes new system tables, changes the format of existing ones, or documents a value currently marked "not documented." Each revision updates the date at the top and adds a line below.

**Changelog**

- December 1, 2026: first version, covering the November 2026 AWS and Databricks announcements plus Snowflake and BigQuery reference rows.

## Where This Is Heading

The direction is clear even if the details aren't. Platforms are learning that customers want operational metadata where their data lives, in formats their other tools read. AWS moved three sources into Iceberg in one month. Others will follow, because a lakehouse that stores every table in Iceberg except its own history is an odd design.

The next step is shared schemas. Today every platform names its columns differently, which forces each company to build its own normalized layer. OpenLineage already standardizes lineage events. If query usage and table metrics get similar conventions, cross-platform observability becomes a query instead of a project. Until then, the normalized view pattern is the practical answer.

## Conclusion

Platform system tables answer questions that Iceberg metadata tables can't: who did what, which job fed which table, and what it all cost. The November 2026 announcements pushed a lot of that data into Iceberg, which means any Iceberg-capable engine now reads platform history alongside business data.

Use the matrix to see which of your platforms publish open tables and which keep their history in proprietary views. Build one normalized layer on top. Treat query history as sensitive data from the first day, and give people and agents masked, aggregated views instead of the raw tables.

For the per-table side of this picture, see the [Iceberg snapshots metadata table](https://iceberglakehouse.com/iceberg/iceberg-metadata-table-snapshots/), how [Iceberg data lineage](https://iceberglakehouse.com/iceberg/iceberg-data-lineage/) works, why [OpenLineage is the spine of observability](https://iceberglakehouse.com/posts/2026-05-24-openlineage-observability/), the [difference between lineage and provenance](https://datalakehousehub.com/knowledgebase/data-lineage-vs-data-provenance/), and the [catalog federation matrix](https://datalakehousehub.com/blog/iceberg-catalog-federation-matrix-2026-11/) for how platforms read each other's tables.

## Keep Going

If this piece was useful, I have written a lot more on operating open lakehouses. _Architecting an Apache Iceberg Lakehouse_ (Manning) covers catalogs, governance, and observability as parts of one design. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
