---
title: "Decimal Division in Apache Arrow: Truncation vs Rounding Before arrow-rs 61, With a Cross-Implementation Conformance Table"
description: "arrow-rs truncates decimal division and a breaking fix is due in 61.0.0. A reproducible conformance table across Arrow C++, arrow-rs, Spark and DuckDB."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Arrow
  - DataFusion
  - Type Systems
slug: "arrow-decimal-division-truncation-vs-rounding"
draft: false
---

arrow-rs currently truncates the quotient when dividing decimals rather than rounding it. A dev-list thread opened November 30, 2026, asks the community to settle the behavior before arrow-rs 61.0.0, scheduled for January, because changing it alters results. Pipelines that compare decimal outputs across Rust and C++-based engines should test for drift now.

Decimal types exist for one reason: exact arithmetic. You use `DECIMAL(10, 2)` for money because floating point turns 0.1 plus 0.2 into 0.30000000000000004. Finance teams, billing systems and reconciliation jobs depend on decimals behaving the same way every time, in every engine.

Division breaks that expectation. Two divided by three has no exact decimal answer. Every engine has to pick a result scale, meaning how many digits to keep after the point, and then pick what to do with the digits it drops. Truncate them? Round them? Round half up, half even, or half away from zero? Each choice is defensible. Different choices give different answers.

Matt Butrovich raised the arrow-rs version of this question on the Apache Arrow dev list on November 30, 2026, pointing to arrow-rs issue #12426, filed by Andy Grove. arrow-rs decimal division truncates. Changing that to rounding is a breaking change, so it needs consensus before the next major release. This article explains the mechanics, shows a conformance table with results reproduced on named versions, and lays out what to pin and test before arrow-rs 61.0.0 ships.

## How Arrow Stores Decimals

Arrow decimal types are fixed-point numbers. Each value is a scaled integer: an integer plus a scale that says where the decimal point goes. The type carries two parameters.

- **Precision** is the total number of significant digits.
- **Scale** is the number of those digits after the decimal point.

The value 12.34 as `Decimal128(10, 2)` is stored as the integer 1234 with scale 2. Arrow defines `Decimal32`, `Decimal64`, `Decimal128` and `Decimal256`, named for their storage width in bits. `Decimal128` holds up to 38 digits of precision and `Decimal256` up to 76.

Addition and subtraction on decimals are exact as long as the result fits. Align the scales, add the integers, done. Multiplication is exact too: multiply the integers and add the scales. Division is the odd one out. Dividing two scaled integers rarely produces an integer, so the implementation scales up the dividend, does integer division, and gets a quotient at some chosen result scale. Whatever is left over gets thrown away or rounded.

That leaves each implementation two decisions:

1. **The result type.** What precision and scale does `Decimal(p1, s1) / Decimal(p2, s2)` produce?
2. **The rounding rule.** What happens to the digits past the result scale?

Engines disagree on both. That is why two correct engines return different answers for the same query.

## Truncation Versus Rounding, With Worked Examples

Truncation, also called rounding toward zero, drops the extra digits. Rounding looks at the first dropped digit and adjusts the last kept digit. Rounding itself has several variants, and three of them come up in real engines:

- **Half away from zero.** A dropped 5 or more rounds the magnitude up. 0.125 at two digits becomes 0.13, and -0.125 becomes -0.13. Java's `RoundingMode.HALF_UP` behaves this way.
- **Half even, or banker's rounding.** An exact half rounds to the nearest even digit. 0.125 becomes 0.12 and 0.135 becomes 0.14. Python's `decimal` module uses this by default.
- **Half up toward positive infinity.** Some libraries use this name for a rule that treats negatives differently. Check the documentation rather than trusting the name.

Here is what the choice does to a few divisions at a result scale of 6 digits:

| Expression   | Exact value    | Truncate  | Half away from zero |
| ------------ | -------------- | --------- | ------------------- |
| 2.00 / 3.00  | 0.666666...    | 0.666666  | 0.666667            |
| -2.00 / 3.00 | -0.666666...   | -0.666666 | -0.666667           |
| 1.00 / 6.00  | 0.1666666...   | 0.166666  | 0.166667            |
| 5.00 / 8.00  | 0.625          | 0.625000  | 0.625000            |
| 1.00 / 7.00  | 0.142857142... | 0.142857  | 0.142857            |

Two things stand out. First, the difference is one unit in the last place, so it hides easily. Second, it is not always there. Exact quotients like 5/8 and quotients whose next digit is small like 1/7 agree under both rules. A test suite built from round numbers passes under either rule and catches nothing.

One unit in the sixth decimal place sounds harmless. It stops being harmless when you sum it. Divide a total across a million line items, sum the shares, and compare against the original total. Under truncation, the sum comes in low by up to one unit per row. A reconciliation job that requires an exact match fails, and the error grows with row count.

## The Conformance Table

This table is the reproducible part of the article. Each engine available as a Python package was run on December 7, 2026, dividing `Decimal(10, 2)` columns. Rows marked "documented" come from the source code references in the Arrow dev-list thread or from engine documentation, not from a run.

| Implementation and version                            | How checked                   | Result type for Decimal(10,2) / Decimal(10,2) | 2.00 / 3.00        | -2.00 / 3.00        | Rule                       |
| ----------------------------------------------------- | ----------------------------- | --------------------------------------------- | ------------------ | ------------------- | -------------------------- |
| Arrow C++ compute kernel, PyArrow 26.0.1              | Run, `pyarrow.compute.divide` | decimal128(21, 11)                            | 0.66666666666      | -0.66666666666      | Truncate toward zero       |
| arrow-rs, through DataFusion 55.0.0                   | Run, DataFusion SQL           | Decimal128(16, 6)                             | 0.666666           | -0.666666           | Truncate toward zero       |
| Gandiva (Arrow C++ expression compiler), 128-bit path | Documented in thread          | Not checked                                   | Not run            | Not run             | Half away from zero        |
| DuckDB 2.0.1                                          | Run, SQL                      | DOUBLE                                        | 0.6666666666666666 | -0.6666666666666666 | Converts to floating point |
| Apache Spark                                          | Documented                    | Scale max(6, s1 + p2 + 1), so decimal(23, 13) | Not run            | Not run             | Half up (Java HALF_UP)     |

Several findings come out of five rows.

**Arrow C++ and arrow-rs agree on the rule and disagree on the type.** Both truncate. But C++ returns scale 11 and arrow-rs returns scale 6, so the same division produces different digits even before rounding enters the picture. The C++ result scale follows `max(4, s1 + p2 - s2 + 1)`, as Matt's message cites from the Arrow C++ compute documentation. For our inputs, that is max(4, 2 + 10 - 2 + 1), which is 11, and the run confirms it. arrow-rs added 4 digits of scale to the dividend's scale of 2, for a result scale of 6.

**Arrow C++ has two answers of its own.** Matt pointed out that the compute kernel divide uses `BasicDecimal128::operator/`, which rounds toward zero, while Gandiva's Divide rounds half away from zero on its 128-bit path. Two code paths in one project disagree. That was his evidence that "what other Arrow implementations do" is not a clean tiebreaker.

**DuckDB sidesteps the question.** DuckDB 2.0.1 returns DOUBLE for decimal division, so the result is a floating-point approximation. That avoids choosing a decimal rounding rule, at the cost of exactness. Code that moves results from DuckDB into a decimal column rounds them again on the way in, with whatever rule the writer uses.

**Spark rounds.** Spark follows the decimal division rules it inherited from Hive and SQL Server, with a result scale of at least 6 and rounding through Java's `HALF_UP`. That is the most important row for the arrow-rs discussion. Andy Grove and Matt Butrovich both work on Apache DataFusion Comet, which runs Spark SQL plans on DataFusion and arrow-rs. Comet has to return the same answers as Spark. A truncating kernel underneath means Comet has to patch around it or produce different results from Spark.

### The script behind the table

Here is the script behind the rows marked "Run." It installs with `pip install pyarrow datafusion duckdb` and runs anywhere Python does.

```python
import decimal
import pyarrow as pa
import pyarrow.compute as pc
import datafusion
import duckdb

D = decimal.Decimal
num = [D("2.00"), D("-2.00"), D("1.00"), D("5.00")]
den = [D("3.00"), D("3.00"),  D("6.00"), D("8.00")]

# Arrow C++ compute kernel, through PyArrow
a = pa.array(num, pa.decimal128(10, 2))
b = pa.array(den, pa.decimal128(10, 2))
r = pc.divide(a, b)
print("pyarrow", pa.__version__, r.type, r.to_pylist())

# arrow-rs, through DataFusion SQL
rows = ", ".join(
    f"(CAST({n} AS DECIMAL(10,2)), CAST({d} AS DECIMAL(10,2)))"
    for n, d in zip(num, den)
)
ctx = datafusion.SessionContext()
df = ctx.sql(
    f"SELECT arrow_typeof(x / y) AS t, x / y AS v FROM (VALUES {rows}) AS t(x, y)"
)
print("datafusion", datafusion.__version__)
print(df.to_pandas())

# DuckDB
print("duckdb", duckdb.__version__)
print(duckdb.sql(
    f"SELECT typeof(x / y), x / y FROM (VALUES {rows}) t(x, y)"
).fetchall())
```

Each block does the same thing in a different engine. Build two `Decimal(10, 2)` inputs. Divide them. Print the result type alongside the values, because the type explains half of any difference you see. The DataFusion block uses `arrow_typeof` and the DuckDB block uses `typeof` for that purpose.

Add a row for every engine in your stack. If you run Trino, Snowflake, a warehouse or a BI tool's extract engine, send the same four divisions through it and record the result type and values. That table, filled in for your own stack, is the cheapest insurance against decimal drift you will ever buy.

## Why the Fix Is a Breaking Change

Changing truncation to rounding fixes a semantic problem and creates a compatibility problem. Any output that depends on the last digit of a decimal quotient changes on upgrade.

That affects more than displayed numbers:

- **Stored results.** Tables written by arrow-rs-based engines before the change hold truncated values. Rows written after hold rounded values. A query that compares old and new rows, or that recomputes historical values, finds differences.
- **Golden tests.** Test suites with expected outputs captured from the current behavior fail after the upgrade, even when the new answer matches more engines.
- **Hash and equality checks.** Deduplication, change detection and checksums over decimal columns treat a one-digit difference as a different value.
- **Downstream comparisons.** Teams that reconcile a DataFusion-based pipeline against a Spark or warehouse pipeline see their mismatch rate change, in either direction.

Matt's position on the thread follows from that. He is optimizing arrow-rs division for 61.0.0 and wants the rounding behavior decided first, because a behavior change belongs in a major release with a clear changelog entry, not in a minor release users treat as safe.

The open questions for the community are the ones this article's table raises. Should arrow-rs round, and if so, with which rule? Should the result scale change at the same time, and should it match C++, Spark or the SQL standard's implementation-defined freedom? Should the behavior be configurable, so engines like Comet choose Spark semantics and other engines choose their own?

## Choosing a Rounding Rule for Money

Engineers often treat rounding as a technical detail. For financial data it is a policy decision, and someone outside engineering usually owns it.

Accounting and billing rules frequently name a rounding method. Some require half away from zero on each line item. Some require half even to avoid systematic bias across many roundings. Tax calculations in some jurisdictions specify when to round, per line or on the total, and that choice changes results by more than any engine difference in this article. Currency conversions often follow rules set by the provider of the rates.

None of those policies is "whatever the engine does by default." If your pipeline computes money and relies on a default, the rule in effect today is an accident of which engine and version you run. An arrow-rs major release is a good moment to replace that accident with a decision.

Write the rule down. Then implement it explicitly in SQL or in your semantic layer's metric definitions, so it survives engine changes. If your semantic layer supports portable expressions, define the rounding inside the metric rather than leaving it to each consumer. And when you allocate a total across rows, compute the rounding residual and assign it deliberately, for example to the largest line, so the parts always sum to the whole.

## Who Is Exposed

You are affected if any of these describe your stack.

**You run an engine built on arrow-rs.** DataFusion and the engines built on it, including DataFusion Comet, Ballista and a long list of products, inherit arrow-rs kernels unless they override them. If arrow-rs 61.0.0 changes the rule, those engines change behavior when they upgrade.

**You compare results across engines.** Migration validation, dual-running pipelines during a cutover, or a Spark job checked against a DataFusion job all compare outputs. A one-digit difference in the last place shows up as a mismatch.

**You compute ratios on money.** Allocations, unit prices, tax shares, currency conversions and percentage-of-total calculations divide decimals. Rounding rules for these often come from accounting policy, not engineering preference.

**You store division results.** Materialized views, aggregate tables and feature tables that persist decimal quotients lock in whatever rule was in effect when they were written.

**You move data between Arrow-based systems.** Arrow's value is that data moves between engines without conversion. That promise covers memory layout, not arithmetic. Two systems that exchange Arrow decimal arrays perfectly can still compute different quotients from them.

For the general version of this problem, where engines disagree on the semantics of functions stored in shared metadata, see [Should Iceberg Define Function Semantics With Substrait?](https://datalakehousehub.com/blog/iceberg-function-semantics-substrait/). Decimal division is a small, concrete instance of the same gap.

## Decimal Semantics Across the Lakehouse Stack

Arrow is not the only layer where decimal behavior matters. Here is how decimals pass through a typical Iceberg lakehouse, and where each layer makes a decision.

**Storage.** Parquet stores decimals as integers with a logical type annotation carrying precision and scale. Parquet does no arithmetic. It just preserves values exactly.

**Table format.** Iceberg defines `decimal(P, S)` and allows widening precision during schema evolution, but not changing scale. The rules are in [Iceberg Decimal Type Widening](https://iceberglakehouse.com/iceberg/iceberg-decimal-type-widening/). Iceberg also does no arithmetic in the data path, but stored expressions in metadata, such as default values, raise the same function-semantics questions.

**Memory format.** Arrow defines how decimal values sit in memory, which every Arrow-based engine shares. The layout is covered in [What is Apache Arrow? Columnar Memory for Analytics](https://iceberglakehouse.com/posts/2026-03-07-apache-arrow/).

**Compute.** Kernels in Arrow C++, arrow-rs and each engine's own code decide result types and rounding. This is where the disagreements in the conformance table live.

**Semantic layer and BI.** Metric definitions specify divisions, and BI tools format results for display. Display rounding can hide a stored difference, which makes the difference harder to find later.

The broader state of the Arrow project in 2026, including the compute and format work beyond decimals, is in [The State of Apache Arrow in 2026](https://iceberglakehouse.com/posts/state-of-apache-arrow-2026/).

## What to Pin, Test and Watch Before arrow-rs 61.0.0

Here is a practical plan for the weeks before the January release.

1. **Pin arrow-rs and DataFusion versions.** If you build on arrow-rs, pin the exact version in `Cargo.toml`. If you consume DataFusion through Python or another binding, pin that package. Do not let a major version arrive through a loose dependency range.
2. **Fill in the conformance table for your stack.** Run the script above, adding every engine that computes decimal division in your pipelines. Record result types and values. Commit the output next to your tests.
3. **Add boundary cases to tests.** Include divisions whose next digit is 5 or more, negative values, exact halves at the result scale, and quotients that hit the precision limit. Avoid tests built only from round numbers.
4. **Find stored division results.** Search your models, views and jobs for decimal division whose output is persisted. Decide whether a change in rounding requires backfilling.
5. **Write down your policy.** Decide which rounding rule your business logic expects for money. If an engine's default does not match, round explicitly in SQL with the function and scale you want, instead of trusting the default.
6. **Follow the issue.** Comment on [arrow-rs issue #12426](https://github.com/apache/arrow-rs/issues/12426) with your requirements, especially if you need Spark-compatible behavior or the current behavior for compatibility.
7. **Read the 61.0.0 changelog before upgrading.** If the behavior changes, the changelog is where it shows up. Re-run your conformance script against the new version before rolling out.

Explicit rounding in SQL is the most reliable defense of the lot, and the next section shows why.

## Writing Division SQL That Survives the Change

The useful property here is simple. Truncation at the engine's result scale moves a value down by less than one unit in that last place. If you round explicitly to fewer digits than the engine keeps, that tiny shift almost never crosses a rounding boundary. So `ROUND(x / y, 2)` gives the same answer on an engine that truncates at scale 6 as it does on an engine that rounds at scale 6. The digits that differ get rounded away.

A test on DataFusion 55.0.0 and DuckDB 2.0.1 used three rows, including an exact half and a negative exact half:

```sql
SELECT
  x / y                                     AS default_div,
  ROUND(x / y, 2)                           AS round_after_default,
  ROUND(CAST(x AS DECIMAL(20, 10)) / y, 2)  AS round_after_widen
FROM (VALUES
  (CAST( 2.00 AS DECIMAL(10,2)), CAST(3.00 AS DECIMAL(10,2))),
  (CAST( 1.00 AS DECIMAL(10,2)), CAST(8.00 AS DECIMAL(10,2))),
  (CAST(-1.00 AS DECIMAL(10,2)), CAST(8.00 AS DECIMAL(10,2)))
) AS t(x, y);
```

| Row          | DataFusion default_div | DataFusion rounded | DuckDB default_div | DuckDB rounded |
| ------------ | ---------------------- | ------------------ | ------------------ | -------------- |
| 2.00 / 3.00  | 0.666666               | 0.67               | 0.6666666666666666 | 0.67           |
| 1.00 / 8.00  | 0.125000               | 0.13               | 0.125              | 0.13           |
| -1.00 / 8.00 | -0.125000              | -0.13              | -0.125             | -0.13          |

The unrounded column differs between the engines in type and digits. The rounded columns match, and both engines round exact halves away from zero here. The widened form gives the same answer and adds headroom: casting the dividend to a higher scale first makes the engine keep more digits before your ROUND applies. DataFusion reports the widened, rounded result as `Decimal128(26, 2)`, so check that the wider type still fits your target column.

Three rules follow from that test.

1. **Round explicitly, at the scale your business logic needs.** Do not store or compare an engine's default division result. Store `ROUND(x / y, n)`.
2. **Widen before dividing when n is close to the engine's default scale.** If you need 6 digits and the engine keeps 6, widen the dividend so the engine keeps more, then round to 6.
3. **Check the ROUND rule too.** Explicit ROUND moves the question from the division kernel to the ROUND function. Some engines and languages round exact halves to even. Run the exact-half rows above through every engine you use.

## Failure Modes and Warning Signs

These are the symptoms that point to decimal division drift, roughly in the order teams notice them.

**Reconciliation off by a few cents.** A sum of allocated amounts misses the total it was allocated from. The gap is small, always in the same direction, and grows with row count. Truncation produces exactly this pattern.

**A migration validation that will not go to zero.** Two engines run the same SQL over the same data, and a small fraction of rows differ in the last decimal place. Teams often chase data issues for days before checking arithmetic.

**Different results after a minor upgrade.** A dependency bump changes results without any change to your code. Check whether arrow-rs, DataFusion or an engine built on them moved to a new major version underneath you.

**Exact matches in tests, mismatches in production.** Tests use round numbers that divide evenly. Production data does not.

**Results that change when a query plan changes.** An engine that sometimes computes in decimal and sometimes in floating point, depending on plan shape or pushdown, returns slightly different values for the same query. DuckDB's DOUBLE result for decimal division is one way floating point enters a pipeline that looks fully decimal.

**Averages that disagree while sums agree.** An AVG over a decimal column divides a sum by a count, so it goes through the same division kernel. Two engines can agree on SUM and COUNT for every group and still disagree on AVG in the last digit. If a dashboard shows matching totals and mismatched averages, look at division first.

**A half-even exception.** The explicit-ROUND defense in this article holds when every engine rounds exact halves the same way. An engine that rounds half to even turns a truncated 0.125000 into 0.12 while the exact quotient 0.12500001 rounds to 0.13 everywhere else. Exact halves after truncation are rare in real data, but test for them if you use a half-even engine.

When you see any of these, run the four-division script against each engine in the path before debugging anything else. It takes a minute and rules arithmetic in or out.

## Where This Is Heading

The thread is a request for consensus, and arrow-rs maintainers will decide on the issue. Matt offered to write the fix once the community agrees on the behavior, alongside his division performance work for 61.0.0.

Three outcomes look plausible from the discussion so far. arrow-rs adopts rounding, likely half away from zero to match Spark and Gandiva, as the default in 61.0.0. arrow-rs keeps truncation as the default and adds an option for rounding, which engines like Comet enable. Or the result-type rules change along with the rounding rule, bringing arrow-rs closer to one of the other implementations. Each has costs for someone. The first breaks golden tests. The second leaves the default inconsistent with most SQL engines users compare against. The third changes result types, which affects schemas downstream.

Whatever the outcome, the episode shows why conformance tables matter. Arrow implementations agree on memory layout down to the byte. They do not automatically agree on arithmetic. As more of the lakehouse runs on Arrow-native engines, compute semantics deserve the same written specification and cross-implementation testing that the format already gets. The Iceberg and Parquet communities track similar gaps in [The Iceberg and Parquet Spec Ambiguity Ledger, November 2026](https://iceberglakehouse.com/posts/iceberg-parquet-spec-ambiguity-ledger-november-2026/).

## Conclusion

Decimal division has no single correct answer, only a chosen result type and a chosen rounding rule. arrow-rs truncates and returns a result scale 4 digits above the dividend's scale. The Arrow C++ compute kernel also truncates but returns a different scale. Gandiva rounds half away from zero. Spark rounds half up. DuckDB returns floating point. Every one of those is a reasonable design, and together they mean the same query returns different digits on different engines.

The arrow-rs community wants to settle its behavior before 61.0.0 in January, because any change is breaking. Use the time. Run the conformance script against every engine in your stack, add boundary cases to your tests, pin your versions, round explicitly where money is involved, and tell the maintainers on issue #12426 what your workloads need.

## Keep Going

If this piece was useful, I have written a lot more on Apache Arrow, Parquet and Iceberg, and how they fit together in a lakehouse. _Architecting an Apache Iceberg Lakehouse_ covers the storage, table, memory and compute layers this article walks through, and where each one makes decisions that affect your results. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [[DISCUSS][RUST] Decimal division truncates the quotient instead of rounding it](https://lists.apache.org/thread/73c9pso2golf2n2f9mn0fngx3nvhr8bf), Arrow dev list, November 30, 2026
- [arrow-rs issue #12426](https://github.com/apache/arrow-rs/issues/12426)
- Conformance runs: PyArrow 26.0.1, DataFusion 55.0.0 (Python package), DuckDB 2.0.1, executed December 7, 2026
