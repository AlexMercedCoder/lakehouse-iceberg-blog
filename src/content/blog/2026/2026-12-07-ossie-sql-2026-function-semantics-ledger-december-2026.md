---
title: "The OSSIE_SQL_2026 Function Semantics Ledger, December 2026: NULLs in GREATEST and LEAST, ISO DAYOFWEEK and Portable Expressions"
description: "A dated ledger of OSSIE_SQL_2026 function rulings on the Ossie dev list: NULLs in GREATEST and LEAST, ISO DAYOFWEEK, and the rewrites engines need."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Ossie
  - Semantic Layer
  - SQL
slug: "ossie-sql-2026-function-semantics-ledger-december-2026"
draft: false
---

OSSIE_SQL_2026 is the one SQL dialect Apache Ossie defines as portable, yet engines disagree on basic functions. This ledger records each function-semantics ruling on the Ossie dev list, from NULL handling in GREATEST and LEAST to ISO numbering for DAYOFWEEK, and lists which engines already comply and which need a converter rewrite.

Here is the problem in one field. A semantic model defines "last activity" as `GREATEST(last_order_date, last_login_date)`. A customer who has never logged in has a NULL login date. On Snowflake, BigQuery, MySQL and Trino that customer's last activity is NULL. On PostgreSQL, Databricks, SQL Server and DuckDB it is the last order date. Same model file, same expression, two answers. Nothing errors and nothing warns.

A semantic model standard exists to stop exactly that. If a metric means one thing in the BI tool and another thing when an agent asks the warehouse, the standard has failed at its only job. So the Ossie community is going through the REQUIRED functions of OSSIE_SQL_2026 one at a time and pinning down what each one returns where engines split.

This article is the ledger for that work as of December 7, 2026. It covers what was decided, what is still open, which engines need a rewrite, and what model authors and converter authors should do before the 0.3.0-incubating release. The ledger is built to be reissued each month as rulings land, so the table near the top is the part to bookmark.

## Why a Portable Dialect Still Needs Function-by-Function Rulings

Apache Ossie (incubating) is the Open Semantic Interchange specification, formerly OSI, now an Apache Software Foundation project. It describes semantic models in YAML: datasets, fields, metrics, relationships and the expressions that compute them. The point is interchange. A model written once should load into a BI tool, a semantic layer, a catalog or an agent toolkit and mean the same thing everywhere.

Expressions are where interchange gets hard. A field or metric carries SQL, and SQL is not one language. Every engine ships its own dialect with its own function names, argument orders and edge-case behavior. Ossie's answer is a portable dialect called OSSIE_SQL_2026. The spec lists the functions an implementation must support, marked REQUIRED, and a converter translates portable expressions into whatever the target engine speaks.

A list of function names is only half a specification. The spec described GREATEST as "Maximum of arguments" and LEAST as "Minimum of arguments." That sentence is true on every engine and tells you nothing about the case that matters, a NULL argument. The DAYOFWEEK part of EXTRACT was listed as supported with no word on how days are numbered. MILLISECOND was listed with no word on whether it means the millisecond component or the whole seconds field scaled up.

The Ossie community settled an earlier round of these the same way. The proposals in this ledger cite precedent from ROUND, the division operator and DATEDIFF. The pattern is consistent. When a REQUIRED construct has a meaning the spec left to the engine, the spec picks one meaning, and an engine with a different default evaluates an equivalent expression that a converter emits.

That pattern has a cost. Converters get more complex, and some engines get wrapped in CASE expressions or MOD arithmetic. The alternative is worse. A portable dialect whose functions return different results on different engines is portable in name only, and nobody finds out until two dashboards disagree.

Transpilers do not save you here either. Several Ossie converters rely on sqlglot, the Python SQL transpiler, to move expressions between dialects. The threads show that sqlglot passes function names through and does not change their semantics. For Snowflake it rewrites GREATEST into GREATEST_IGNORE_NULLS, which skips NULLs, and leaves it alone for BigQuery, MySQL and Trino, which return NULL. A transpiler translates syntax. It does not decide meaning. The spec has to.

## The Ledger, as of December 7, 2026

This table is the core of the article. Each row is one function or date part where engines disagree and the Ossie dev list has a ruling, a proposal or an open question. Status reflects the threads and pull requests on December 7, 2026.

| Construct                            | Proposed or settled rule                                                                               | Status on Dec 7, 2026                          | Already match the rule                                                                                                                                  | Need a rewrite                                                                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| GREATEST, LEAST                      | Follow SQL:2023 feature T054: NULL if any argument is NULL                                             | Lazy consensus open until Dec 9                | Snowflake (plain GREATEST), BigQuery, MySQL, Trino                                                                                                      | PostgreSQL, Databricks, SQL Server, DuckDB                                                                                             |
| DAYOFWEEK (EXTRACT, DATE_PART)       | ISO 8601 day number, Monday 1 to Sunday 7                                                              | No objections, PR #848 open                    | Engines with an ISO form: Snowflake DAYOFWEEKISO, PostgreSQL ISODOW, DuckDB isodow, Databricks DAYOFWEEK_ISO, Trino day_of_week, ClickHouse toDayOfWeek | Default Sunday-first forms in Snowflake, PostgreSQL DOW, DuckDB dayofweek, Redshift, BigQuery, Databricks dayofweek, MySQL, SQL Server |
| MILLISECOND, MICROSECOND, NANOSECOND | Fraction of the second truncated to the unit, counting within the second (MILLISECOND 0 to 999)        | PR #873 revised Dec 5, clock restarted         | BigQuery, SQL Server, Trino, ClickHouse                                                                                                                 | PostgreSQL, DuckDB (return seconds times 1000), Spark and Databricks (no such field)                                                   |
| SECOND (EXTRACT, DATE_PART)          | Includes the fraction, as the SQL standard defines it                                                  | Folded into PR #873 on Dec 5                   | PostgreSQL, Spark, Databricks                                                                                                                           | BigQuery, ClickHouse, DuckDB, MySQL, Snowflake, SQL Server, Trino                                                                      |
| Portable form location               | Top-level `sql` is the only portable form. An OSSIE_SQL_2026 entry in `nonportable_dialects` is opaque | Revised in PR #868, open until Dec 9 12:00 UTC | Converters that already write `sql`                                                                                                                     | Documents and converters that put portable text in `nonportable_dialects`                                                              |
| WEEK                                 | Not yet proposed. ISO week needs an ISO year                                                           | Deferred to its own thread                     | none yet                                                                                                                                                | none yet                                                                                                                               |
| CONCAT with NULL                     | Not yet proposed. No standard rule to lean on                                                          | Deferred to its own thread                     | none yet                                                                                                                                                | none yet                                                                                                                               |

Two caveats on reading it. First, "already match" means the engine returns the ruled answer using the function a converter emits, not that every spelling in that engine matches. Snowflake matches on GREATEST but not on GREATEST_IGNORE_NULLS. DuckDB has both a Sunday-first and an ISO day-of-week function. Second, these engine lists come from the proposers' surveys on the dev list, several of which were run against named engine versions. Where a reviewer corrected the survey, the table uses the correction.

## GREATEST and LEAST With NULL Arguments

Ashwin Ramesh Kumar opened the thread on December 2, 2026. The proposal was one sentence: GREATEST and LEAST return NULL if any argument is NULL, so `GREATEST(1, NULL, 3)` is NULL.

The case for that rule rests on three points from the thread. PostgreSQL's own documentation says its NULL-skipping behavior is "a deviation from the SQL standard" and that the standard returns NULL. NULL propagation is the general SQL rule for functions and operators like `+` and `||`. And a model that wants to skip NULLs can still say so explicitly. For two arguments, `GREATEST(COALESCE(a, b), COALESCE(b, a))` skips a NULL on either side.

Julian Hyde, who created Apache Calcite, pushed on the form of the rule. His point: the default assumption is already that a function returns NULL when any argument is NULL. Under a minimal-specification approach, the spec does not need to restate that for GREATEST and LEAST. PostgreSQL's documentation has to be explicit because PostgreSQL overrides the default. Ossie does not need to justify differing from PostgreSQL inside the spec.

Chris Eubank found the reference that settled the wording. SQL:2023 defines GREATEST and LEAST as optional feature T054. The agreed compromise is a single line in the spec saying that Ossie supports GREATEST and LEAST as defined by T054, with the SQL:2023 reference, plus compliance tests. The non-normative comments in those tests can note where engines differ.

The thread also produced the most useful data point in this ledger. Kyoung Min Kim ran the expression through the repository's own tooling. The `ost` expander writes GREATEST and LEAST through to DuckDB unchanged, and DuckDB skips NULLs. On the classic `scott` sample schema, `GREATEST(sal, comm)` for employee 7369 returns 800.00 even though `comm` is NULL on that row. Over the whole table, `COUNT(GREATEST(sal, comm))` returns 14, while only 4 of the 14 rows have a commission. With the NULL-propagating form, the count is 4.

That one example shows how a semantics gap becomes a wrong metric. A count of "employees with a known total pay ceiling" reports 14 instead of 4. No test in the repository caught it, because no compliance script called either function. Ashwin's plan, as of December 7, is to land the spec line, a compliance script built from the `scott` example, and the expander fix in one pull request after the thread closes on December 9.

### The rewrite converters emit

For engines that skip NULLs, a converter wraps the call. The thread's equivalent for PostgreSQL, Databricks, SQL Server and DuckDB looks like this for two arguments:

```sql
-- Portable OSSIE_SQL_2026 expression
GREATEST(last_order_date, last_login_date)

-- Equivalent a converter emits for engines that skip NULLs
-- (PostgreSQL, Databricks, SQL Server, DuckDB)
CASE
  WHEN last_order_date IS NULL OR last_login_date IS NULL THEN NULL
  ELSE GREATEST(last_order_date, last_login_date)
END

-- Snowflake: emit plain GREATEST, never GREATEST_IGNORE_NULLS
GREATEST(last_order_date, last_login_date)
```

The CASE form is verbose, and it grows with every argument, since each one needs its own `IS NULL` check. That cost is the price of a single meaning. A converter that emits the short form for a NULL-skipping engine silently changes the metric.

Model authors who want "most recent non-NULL date" should write that intent directly with COALESCE. Under the ruled semantics, a model that relied on NULL skipping without saying so was already non-portable. It just did not know.

## DAYOFWEEK as the ISO Day Number

Egor Kraev opened the DAYOFWEEK thread on November 29, 2026. The spec listed DAYOFWEEK as a supported part of EXTRACT and DATE_PART but never said how days are numbered. Engines use three schemes:

- **Monday 1 to Sunday 7 (ISO 8601).** Snowflake DAYOFWEEKISO, Snowflake DAYOFWEEK under WEEK_START = 1, PostgreSQL EXTRACT(ISODOW), DuckDB isodow, Databricks EXTRACT(DAYOFWEEK_ISO), Trino day_of_week, ClickHouse toDayOfWeek in its default mode.
- **Sunday 0 to Saturday 6.** Snowflake DAYOFWEEK under the default WEEK_START = 0, PostgreSQL EXTRACT(DOW), DuckDB dayofweek, Redshift DATE_PART(dayofweek).
- **Sunday 1 to Saturday 7.** BigQuery EXTRACT(DAYOFWEEK), Databricks dayofweek, MySQL DAYOFWEEK, SQL Server DATEPART(weekday) under the default DATEFIRST 7.

A field like `DATE_PART('dayofweek', order_date) IN (6, 7)`, meant as "weekend," selects Saturday and Sunday under ISO numbering. Under Sunday-zero numbering it selects only Saturday, because no day is numbered 7. Under Sunday-one numbering it selects Friday and Saturday. Three numbering schemes give three different weekends, and every one of them looks plausible.

Implementers had already hit this. The thread lists the ossie-clickhouse implementation, which pinned DAYOFWEEK as ISO. The ThoughtSpot converter translated an `is_weekend` field assuming Monday = 1 and attached a warning code saying the spec does not fix a base. The Tableau converter marked DATEPART as approximated because weekday numbering differs. A proposed Snowflake converter treated EXTRACT(DAYOFWEEK) as not portable at all.

The strongest argument for ISO comes from the spec itself. Ossie already defines `DATE_TRUNC('week', d)` as starting the week on Monday, and a related change makes DATEDIFF count Monday week boundaries. Under ISO numbering, day 1 is the day DATE_TRUNC('week', d) returns. Under either Sunday-first scheme, the first number in the range is the last day of the spec's own week. ISO is also session-independent. Snowflake's DAYOFWEEK follows the WEEK_START session parameter and SQL Server's follows DATEFIRST, so even within one engine the Sunday-first answer can change from session to session.

Jean-Baptiste Onofré checked the converter equivalents across engines and confirmed they produce ISO numbers. He also flagged the trap: sqlglot passes DAYOFWEEK through by name without renumbering it. A converter that relies on transpilation will emit each engine's native Sunday-first numbering once the ISO rule lands, and PostgreSQL rejects the call outright because it only accepts DOW and ISODOW. The PostgreSQL failure is loud. The others return a number that looks right, which is worse.

Two follow-ups came out of the thread. An `is_weekend` field, `EXTRACT(DAYOFWEEK FROM order_date) IN (6, 7)`, goes into the portability fixtures with a Saturday, a Sunday and a Monday in the test rows, so each numbering scheme produces a visibly different result. And an issue against the converters repository will check dbt, OrionBelt, Sigma and Cube against the ruled numbering. Under ISO, the ThoughtSpot `IN (6, 7)` translation is already correct, so its warning can go away.

WEEK stays out of this ruling. JB and Egor agreed that the ISO week number only makes sense together with the ISO year, and Ossie's list of date parts has no ISO year today. For December 30, 2024, the ISO week is 1 while EXTRACT(YEAR) returns 2024. That needs its own thread, and this ledger will pick it up when it opens.

## MILLISECOND, SECOND and the Rule for Every Date Part

The MILLISECOND thread started narrow and ended up rewriting how Ossie defines every date part. It is the best example in this ledger of a review process catching a bad first draft.

Egor's November 29 proposal: MILLISECOND is the millisecond component, the fractional second truncated to whole milliseconds, 0 to 999. For `TIMESTAMP_NTZ '2024-12-30 10:15:42.1239'`, MILLISECOND is 123. Engines split two ways. BigQuery, SQL Server, Trino and ClickHouse return the component, 123. PostgreSQL and DuckDB return the whole seconds field scaled to milliseconds, 42123.

The difference is not a constant factor. An expression like `AVG(EXTRACT(MILLISECOND FROM event_ts))` differs between engines by an amount that depends on the seconds value of each row. No post-hoc correction fixes that.

Review changed the proposal three times:

1. **Spark and Databricks have no MILLISECOND field.** JB checked the current documentation and found that EXTRACT on those engines accepts only YEAR through SECOND for timestamps. Egor confirmed it on Spark 4.3, which rejects MILLISECOND, MICROSECOND and NANOSECOND alike. They moved out of the "42123" group, and the converter equivalent changed to arithmetic on EXTRACT(SECOND).
2. **One rule instead of one sentence per part.** Julian Hyde asked for an overarching theory rather than a series of narrow cases. Do micros and nanos work like millis? What about intervals, which can be negative? Should years stop at 100? JB proposed a general rule. A date part returns one field of the value as written in ISO 8601 form. The sub-second parts are the fraction of the second, read at the unit's precision and truncated, each counting within the second. Ossie has no interval type today, so no part is negative. Centuries and decades are not fields of the value.
3. **SECOND keeps its fraction.** The first general rule said SECOND is whole seconds, 0 to 59. Chris Eubank pointed out that the SQL standard's EXTRACT(SECOND) includes the fraction. Egor revised PR #873 on December 5 to follow the standard. For the example timestamp, SECOND is 42.1239 and MILLISECOND is 123, the first three digits of SECOND's fraction.

The December 5 rule, as it now reads in the pull request, says YEAR, MONTH, DAY, HOUR and MINUTE are whole numbers. SECOND includes the fraction as an exact number. MILLISECOND runs 0 to 999, MICROSECOND 0 to 999999, and NANOSECOND 0 to 999999999, each truncated and counting within the second. A digit finer than the value's precision is zero. QUARTER, WEEK, DAYOFWEEK and DAYOFYEAR are derived from the date rather than fields of it.

The third revision flipped which engines need work for SECOND. PostgreSQL, Spark and Databricks already follow the standard. BigQuery, ClickHouse, DuckDB, MySQL, Snowflake, SQL Server and Trino return a whole 42 and need the fraction added back. Egor tested each equivalent on named versions, including a value at `:59.999999` to make sure nothing rounds up into the next second.

### Sub-second equivalents from the thread

These are the MILLISECOND equivalents from the thread, which did not change with the SECOND revision:

```sql
-- MILLISECOND as the component, 0 to 999
-- BigQuery
EXTRACT(MILLISECOND FROM ts)
-- SQL Server
DATEPART(millisecond, ts)
-- Trino
millisecond(ts)
-- ClickHouse
toMillisecond(ts)
-- MySQL
EXTRACT(MICROSECOND FROM ts) DIV 1000
-- Snowflake
FLOOR(DATE_PART(nanosecond, ts) / 1000000)
-- PostgreSQL
MOD(CAST(FLOOR(EXTRACT(MILLISECONDS FROM ts)) AS INTEGER), 1000)
-- DuckDB
millisecond(ts) % 1000
-- Spark and Databricks (no MILLISECOND field)
CAST(FLOOR(EXTRACT(SECOND FROM ts) * 1000) AS INT) % 1000
```

One trap from the thread deserves its own line. On MySQL, `EXTRACT(MICROSECOND FROM ts) / 1000000` returns 0.1239 because division rounds to `div_precision_increment`, which defaults to 4 decimal places. The SECOND equivalent on MySQL has to multiply by 0.000001 rather than divide. A converter author who reaches for division gets a value that is almost right, which is the hardest kind of wrong to catch.

Julian closed the week with a broader point that is not a proposal yet. Every vendor has a slightly different set of time units, and BI users want custom ones, such as a 15-minute period or a 4-4-5 retail calendar. He suggested a single function that names its lower and upper units explicitly, with Apache Calcite's custom time frames as a template. It is not a proposal yet. If it becomes one, it will reshape this part of the ledger.

## Where the Portable Form Lives: sql Versus nonportable_dialects

The last ruling in this edition is structural rather than functional, but it decides where every expression above is written.

An Ossie expression carries a top-level `sql` value, which is the portable OSSIE_SQL_2026 form, and a list of dialect-specific variants. PR #817 renamed that list from `dialects` to `nonportable_dialects` to make its meaning explicit: these are the forms Ossie does not guarantee. That rename left a question open. Should an entry tagged `OSSIE_SQL_2026` still be allowed inside `nonportable_dialects`?

Minghuang Li's December 1 proposal said no. OSSIE_SQL_2026 is the one dialect Ossie does define, so listing it under "nonportable" contradicts the name. Two places for the same form also need a precedence rule (`sql` wins) and a policy for when the two texts differ. The validator already warns on that. Minghuang raised the issue because Apache Gravitino is adopting Ossie 0.3 for semantic model import and export and hit the ambiguity while deciding how to validate and store expressions.

Chris Eubank suggested a cleaner approach, and Minghuang revised the proposal on December 2 to follow it. PR #868 does not reject the entry. It removes its special status:

- An OSSIE_SQL_2026 entry in `nonportable_dialects` becomes opaque, like any other entry. Ossie does not validate dialect names.
- The top-level `sql` is the only portable form and the only place where Ossie expression semantics apply.
- The "sql is authoritative" precedence rule and the validator warning go away.
- The extension document is renamed to describe non-portable dialects only and no longer lists OSSIE_SQL_2026.
- Documents that use such an entry still validate. Converters switch to writing `sql` at their next version pin.

The migration is mechanical, and the proposal notes some converters already do it. The Databricks converter moves such an entry into `sql` and drops it when it equals `sql`. The thread stays open until December 9, 12:00 UTC.

For this ledger the consequence is simple. Every ruling above applies to text in `sql`. A function written in a `nonportable_dialects` entry means whatever that engine says it means. If you want the T054 GREATEST semantics or the ISO DAYOFWEEK guaranteed, the expression has to live in `sql`.

## What Model Authors and Converter Authors Should Do Before 0.3.0

JB's release-prep thread for 0.3.0-incubating collected feedback until December 6. After that, the agreed pull requests merge and only fixes go to main until the release candidate. Breaking changes are cheaper to absorb in this release than the next, so expect most of this ledger to ship in 0.3.0.

**If you write semantic models:**

1. Move every portable expression into `sql`. Do not rely on an OSSIE_SQL_2026 entry in `nonportable_dialects`.
2. Search your models for GREATEST and LEAST. Where any argument can be NULL, decide whether you meant "NULL if any input is unknown" or "largest known value." Write the second one explicitly with COALESCE.
3. Search for DAYOFWEEK. Any `IN (...)` list or CASE mapping on day numbers needs checking against ISO numbering, Monday 1 to Sunday 7.
4. Search for MILLISECOND and SECOND. A duration built as `SECOND * 1000 + MILLISECOND` double-counts under the revised rule, because SECOND now includes the fraction. Use one or the other.

**If you maintain a converter:**

1. Do not trust a transpiler to carry semantics. Test each ruled function on the target engine with the edge-case rows from the threads: a NULL argument, a Saturday, Sunday and Monday, and a timestamp with sub-second digits including `:59.999999`.
2. Emit the thread equivalents for engines whose native function disagrees. Keep them in one place in your code so a later ruling changes one function, not fifty call sites.
3. Pin to the 0.3.0 schema when it ships and write `sql` for portable output.
4. Add the portability fixtures to your CI. The `is_weekend` field and the `scott` GREATEST script are designed so that a wrong numbering or a NULL-skipping engine fails visibly.

**If you run a query engine or BI tool that reads Ossie:**

Read the compliance tests, not just the spec text. The spec line for GREATEST will be one sentence pointing at T054. The tests carry the examples and the notes on where engines differ.

## Why This Work Matters More Than It Looks

Function semantics sound like a detail. They are the difference between a semantic model and a list of SQL snippets.

The agentic use case raises the stakes. An AI agent asked "how many customers were active last week" will run whatever the semantic layer gives it, on whatever engine the platform routes the query to. The agent cannot notice that DAYOFWEEK means something different on the second engine. A person reading two dashboards that disagree eventually asks why. An agent does not. The only defense is a spec whose functions mean one thing, plus converters that enforce it.

Iceberg is working through the same class of problem from the storage side. Stored expressions in Iceberg metadata, such as default values and future constraint and view definitions, have to evaluate identically across engines. The Iceberg community is debating whether to define function semantics itself or reference a shared definition like Substrait. That discussion is covered in [Should Iceberg Define Function Semantics With Substrait?](https://datalakehousehub.com/blog/iceberg-function-semantics-substrait/). The two efforts are solving the same problem at different layers, and readers who maintain engines should follow both.

Ossie's semantic work outside functions is moving in parallel. [How Apache Ossie Is Deciding What Agents and BI Tools Can Ask a Semantic Layer](https://iceberglakehouse.com/posts/ossie-semantic-query-interface-agents/) covers the query side. Portability tests for specific modeling problems live in [Semi-Additive Measures Across Semantic Model Formats](https://datalakehousehub.com/blog/semi-additive-measures-semantic-model-portability/) and [Relationship Cardinality and Join Types in Semantic Models](https://datalakehousehub.com/blog/semantic-model-relationship-cardinality-join-types-ossie/). For how Ossie models sit next to an open catalog, see [Apache Ossie and Apache Polaris: Putting Semantic Models in the Open Catalog](https://iceberglakehouse.com/posts/apache-ossie-polaris-semantic-models/). Format-level ambiguities in Iceberg and Parquet get the same ledger treatment in [The Iceberg and Parquet Spec Ambiguity Ledger, November 2026](https://iceberglakehouse.com/posts/iceberg-parquet-spec-ambiguity-ledger-november-2026/).

## How This Ledger Will Be Maintained

Each edition of this ledger covers one month of dev-list activity and carries a dated status column. The rules for an entry are the same every month:

- A row appears when a dev-list thread proposes a specific semantics for a REQUIRED construct, or when a reviewer documents an engine disagreement with an example.
- Engine lists come from the thread and the reviewers' corrections. When a proposer and a reviewer disagree on an engine's behavior, the row uses the version tested on a named engine release.
- A row moves to "settled" when the pull request merges into the spec, not when the lazy-consensus clock runs out.
- Deferred items, like WEEK and CONCAT, stay in the table as open rows so readers can see what is not yet safe to treat as portable.

The open rows for January 2027 are already visible. WEEK needs an ISO year to go with it. CONCAT with a NULL argument splits engines (PostgreSQL, DuckDB and SQL Server skip NULL, while Snowflake, BigQuery and MySQL return NULL) with no standard rule to lean on. And Julian's custom time frame idea, if it becomes a proposal, will change how every date part in this ledger is expressed.

## Conclusion

Ossie's first incubating releases are doing the unglamorous work that makes a standard real. GREATEST and LEAST will follow SQL:2023 feature T054 and propagate NULLs. DAYOFWEEK will use ISO numbering, Monday 1 to Sunday 7, matching the spec's Monday-start week. Every date part will follow one rule, with SECOND keeping its fraction as the SQL standard defines it and MILLISECOND counting 0 to 999 within the second. The top-level `sql` value becomes the only place portable semantics apply.

None of these rulings is dramatic on its own. Together they decide whether a metric defined once returns the same number on eight engines. Every one of them came from an implementer who hit a real disagreement, a reviewer who checked the engines, and a thread that changed its mind when the evidence said so. Model authors should fix their GREATEST, DAYOFWEEK and MILLISECOND expressions now, while 0.3.0 is still absorbing breaking changes.

## Keep Going

If this piece was useful, I have written a lot more on semantic layers, open standards and the lakehouse. _Architecting an Apache Iceberg Lakehouse_ covers how the semantic layer, the catalog and the table format fit together in one architecture. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [GREATEST and LEAST thread](https://lists.apache.org/thread/p1n6k6orocfslyk4cb3hsl35whmzo803) (Dec 2 to 7, 2026)
- [DAYOFWEEK thread](https://lists.apache.org/thread/y5yzky8gyymtjg7tmb46sg5jswqh11ct) (Nov 29 to 30, 2026) and [PR #848](https://github.com/apache/ossie/pull/848)
- [MILLISECOND thread](https://lists.apache.org/thread/s89lfn1p9f2tm0vsy1ol0t4y0kwkwdz2) (Nov 29 to Dec 6, 2026) and [PR #873](https://github.com/apache/ossie/pull/873)
- [nonportable_dialects thread](https://lists.apache.org/thread/2rkh7wq4lyfwgpo30t6jy86fby8m14zh) (Dec 1 to 2, 2026) and [PR #868](https://github.com/apache/ossie/pull/868)
- [0.3.0-incubating release prep thread](https://lists.apache.org/thread/nrgfvp22lzwdxtdzp532v84bwqbjcb4j) (Nov 29 to Dec 7, 2026)
