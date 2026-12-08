---
title: "Parquet's Security Model: What the Format Promises About Untrusted Files, and What It Leaves to Engines"
description: "Parquet's new security model treats every file as untrusted input. What it promises about malformed files, and why resource limits stay the engine's job."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Parquet
  - Security
  - Data Lakehouse
slug: "parquet-security-model-untrusted-files"
draft: false
---

Apache Parquet's new security policy, merged December 1, 2026, tells implementations to treat a file's contents as untrusted input and validate it before use. A non-conforming file can produce errors or wrong data, but never memory corruption, code execution or disclosure beyond the file. Resource exhaustion is explicitly out of scope, so engines must set their own limits.

That paragraph sounds obvious until you look at how Parquet files actually move. A vendor drops a nightly extract into a shared bucket. A data science team pulls a public dataset from a research site. A web app lets customers upload Parquet instead of CSV because it is smaller. An AI agent fetches a file it found through a search tool and hands it to DuckDB. In every one of those cases, a program you did not write produced bytes that your reader parses with native code.

Before December 1, the Parquet project had a page telling people where to report vulnerabilities. It did not say what counts as one. Is a crash on a corrupt footer a vulnerability? Is a 40 GB allocation from a 1 KB file a vulnerability? Is returning garbage values a vulnerability? Each implementation answered those questions on its own, and users had no shared baseline to judge a reader against.

Andrew Lamb's proposal, discussed on the Parquet dev list and merged into the project site, sets that baseline. This article walks through what the policy says, where the attack surface in a Parquet file sits, why resource exhaustion was left out, and what engine builders and platform teams should do about it.

## Why a File Format Needed a Written Security Policy

A file format is a specification, not a program. Nobody executes the Parquet spec. They execute parquet-java, Parquet C++ inside Apache Arrow, the arrow-rs `parquet` crate, and a long list of other readers. So it is fair to ask why the format project needs a security policy at all.

The answer is that every implementation needs a definition of correct behavior on bad input, and only the format can give one that applies to all of them. Without a shared statement, three things happen.

First, triage is inconsistent. A researcher who finds that a malformed file crashes reader A and reader B gets different answers from each project. One calls it a bug. The other assigns a CVE. Users comparing engines cannot tell whether one is safer or just stricter about labels.

Second, file producers get blamed for reader behavior. When a file written by one tool crashes another tool's reader, the discussion often turns to whether the writer violated the spec. Under the new policy, that question matters for correctness but not for safety. A reader must not corrupt memory on any file, conforming or not.

Third, users over-trust the format. Parquet feels like data, not code. People who refuse to run an unknown executable load unknown Parquet files without a second thought. A written policy that opens with "treat the contents as untrusted input" corrects that instinct at the source.

The policy also does something useful for the ecosystem's credibility. Parquet sits under Apache Iceberg, Delta Lake, Apache Hudi and almost every lakehouse engine. When the format project states plainly what readers must guarantee, every engine built on it inherits a clear standard to meet. The broader state of the format in 2026, including the footer and versioning work, is covered in [The State of Apache Parquet in 2026](https://iceberglakehouse.com/posts/state-of-apache-parquet-2026/).

## The Three Promises and the One Exclusion

The security model section is short. Here is its substance, paraphrased closely:

- Parquet files are often exchanged between systems and organizations.
- Implementations should treat the contents of a Parquet file as untrusted input and validate it before use.
- The behavior of reading a file that does not match the specification is undefined.
- Reading such a file can result in errors or unexpected data, but must not result in memory corruption, code execution, or disclosure of information from outside the file.
- Resource exhaustion, while good to prevent, is not considered a security issue.

The policy then notes that Parquet is read and written by many independent implementations, so most security issues are specific to an implementation rather than the format. It points readers to the security pages for parquet-java, Parquet C++ (part of Apache Arrow), arrow-rs, and Hardwood.

Read that list carefully, because each line does real work.

**"Undefined" behavior on non-conforming files.** The spec does not promise anything about what a reader returns for a bad file. An error is fine. A partial result is fine. Wrong values are fine. That frees implementations from trying to recover sensibly from every possible corruption. It also means you cannot treat "the reader did not error" as proof that the data is correct.

**No memory corruption.** A malformed file must not cause buffer overflows, use-after-free, out-of-bounds writes or similar faults. In memory-safe languages most of this comes for free. In C++ readers, which run inside many engines, it means every length, offset and count from the file must be checked before use.

**No code execution.** No field in a Parquet file can lead a reader to run code. That sounds like a memory-safety point, and partly it is. It also covers logic paths, such as metadata that gets deserialized into objects in ways that trigger behavior.

**No disclosure from outside the file.** This is the subtle one. Parquet metadata is full of offsets: where a column chunk starts, where the page index lives, where a bloom filter sits. A reader that trusts an offset pointing past the end of the file, or into a buffer it shares with other data, can return bytes that did not come from the file. In a multi-tenant engine, those bytes belong to someone else.

**The exclusion: resource exhaustion.** A file that makes a reader allocate huge amounts of memory, spin through enormous loops, or decompress far more data than its size suggests is not a security issue under this policy. The policy calls prevention good practice. It does not make it a guarantee.

After merging the policy, Andrew opened a second pull request, [parquet-site PR #227](https://github.com/apache/parquet-site/pull/227), for an implementer threat model, following a reviewer's suggestion. That document, if it lands, will describe in more detail what attackers can control and what implementations should defend. The model above is the floor. The threat model is meant to be the checklist.

## Format Issues Versus Implementation Issues

The policy's claim that most issues are implementation-specific is worth testing against history, because it decides where you look for fixes.

The clearest recent example is CVE-2025-30065 in parquet-java, disclosed in April 2025. The flaw sat in the `parquet-avro` module, which reads an Avro schema embedded in Parquet metadata. Deserializing that schema let the file author choose classes to instantiate, which opened a path to code execution. The fix landed in parquet-java 1.15.1. Nothing in the Parquet format was wrong. A specific module in a specific implementation trusted a string from the file too much.

That pattern is typical. The format defines fields. Implementations decide what to do with them. Vulnerabilities come from trusting those fields: a length used to size a buffer, an offset used to seek, a count used to drive a loop, or an embedded schema handed to a deserializer.

Here is where that leaves each layer:

| Layer                    | Who owns it                     | What goes wrong                                                                           | Where to report                                         |
| ------------------------ | ------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| The format spec          | Apache Parquet (parquet-format) | Ambiguity that lets readers disagree on valid files                                       | Parquet dev list, or security@apache.org if exploitable |
| parquet-java             | Apache Parquet                  | Memory, deserialization and allocation bugs in Java readers and modules like parquet-avro | parquet-java SECURITY.md, then security@apache.org      |
| Parquet C++              | Apache Arrow                    | Bounds checks in native decoding, Thrift parsing, decompression                           | Apache Arrow security process                           |
| arrow-rs `parquet` crate | Apache Arrow                    | Panics and allocation in Rust decoding, any `unsafe` code paths                           | arrow-rs SECURITY.md                                    |
| Your engine              | You                             | Feeding untrusted files to readers without limits or isolation                            | Your own process                                        |

The last row matters most for most readers of this article. Even a perfect reader leaves resource limits to you. The policy says so directly.

Report suspected vulnerabilities privately to the ASF security team at security@apache.org. The policy asks people not to open public GitHub issues for suspected vulnerabilities, since that discloses the problem before a fix exists. For how vulnerabilities in lakehouse dependencies get tracked once they are public, see [Lakehouse Dependency CVE Ledger, November 2026](https://datalakehousehub.com/blog/lakehouse-dependency-cve-ledger-november-2026/).

## Where the Attack Surface Sits Inside a Parquet File

To harden a reader, you need a map of what an attacker controls. In a Parquet file, the answer is every byte. Here are the parts that carry the most risk, roughly in the order a reader touches them.

**The footer length.** A Parquet file ends with a 4-byte little-endian footer length, followed by the magic bytes `PAR1`. A reader seeks to the end, reads the length, then reads that many bytes of footer. A length larger than the file, or large enough to force a huge allocation, is the first thing a hostile file will try. For how the footer is laid out, see [Parquet Metadata Explained: Footer, Row Groups, Statistics](https://iceberglakehouse.com/posts/2024-10-all-about-parquet-part-07/).

**Thrift-encoded metadata.** The footer is a `FileMetaData` structure encoded with Thrift's compact protocol. It holds the schema, row group descriptions and key-value metadata. Thrift lists and strings carry their own lengths. Deeply nested structures and very long strings or lists are classic ways to make a parser allocate or recurse far more than the file's size suggests.

**The schema.** Parquet schemas are trees. Very deep nesting, very wide schemas, and schemas whose declared types conflict with the physical data all stress readers. A column declared as one type but encoded as another is a common source of reader bugs.

**Key-value metadata.** Writers store arbitrary key-value pairs in the footer. Tools put things like an Avro schema, an Arrow schema or Spark schema JSON there. A reader that parses these strings, as `parquet-avro` did, inherits their risks. This is where deserialization bugs live.

**Offsets to column chunks, page indexes and bloom filters.** Each column chunk records its file offset and size. The optional column index and offset index, and bloom filters, have their own offsets. Every one of these needs a bounds check against the actual file length before a seek and read. This is the "disclosure from outside the file" surface.

**Page headers.** Each data page starts with a Thrift `PageHeader` holding compressed and uncompressed sizes, the number of values, and the encoding. A reader that allocates the declared uncompressed size before decompressing gives the file author control over memory.

**Encodings.** Dictionary pages, run-length and bit-packed hybrid encoding, delta encodings and byte stream split all decode counts and widths from the data. A dictionary index past the end of the dictionary, a bit width larger than 32, or a run length larger than the page's value count are standard malformed-input cases.

**Repetition and definition levels.** Nested and nullable columns encode levels that tell the reader how values fit into records. Inconsistent levels can make a reader write past the end of its output buffers if it does not check.

**Compression.** Snappy, Gzip, Brotli, LZ4 and Zstandard all decompress untrusted bytes. A small compressed page that expands to gigabytes is the classic decompression bomb. Under this policy that is resource exhaustion, so it is your job to cap it.

**Statistics.** Min and max values, null counts and distinct counts are hints. A hostile or buggy writer can lie. Lying statistics do not corrupt memory, but they can make an engine skip row groups that actually contain matching rows. That is a correctness problem, and in some systems it is an access control problem too, as discussed below.

**Modular encryption.** Parquet's modular encryption protects column data and optionally the footer. Encrypted files add key metadata and authentication tags to parse. Readers must verify authentication before trusting decrypted structures.

## Why Resource Exhaustion Was Left Out

The exclusion of resource exhaustion will surprise some readers, so it deserves a fair explanation.

The practical reason is that it is unbounded. A valid Parquet file can legitimately describe billions of rows, a page that decompresses to hundreds of megabytes, or a schema with thousands of columns. There is no line in the format where "large" becomes "malicious." Any limit the spec picked breaks some real workload. If every allocation a file can trigger counted as a vulnerability, every implementation faces an endless backlog of CVEs that are really configuration questions.

The second reason is where the knowledge sits. The reader does not know whether it runs on a laptop with 8 GB of memory or a cluster node with 512 GB. It does not know whether a 2 GB page is reasonable for this workload. The engine and the platform know those things. So the policy puts the decision there.

The exclusion does not mean resource exhaustion is harmless. A file that makes a shared query engine run out of memory takes down every tenant's queries on that node. In a service that accepts uploads, that is a denial-of-service attack. The policy calls prevention good practice for a reason. It just declines to call it a format-level vulnerability.

For engine builders, the takeaway is that resource limits are a product feature you ship, not a bug the format project will fix for you.

## Where Untrusted Parquet Enters a Lakehouse

The phrase "untrusted input" can feel abstract in a lakehouse, where most files are written by your own pipelines. In practice, untrusted Parquet arrives through more doors than most teams track:

- **Partner and vendor drops.** Files delivered to an inbound bucket by a third party, then registered into tables or loaded by a pipeline.
- **User uploads.** Product features that accept Parquet from customers, including self-service data import in SaaS tools.
- **Public datasets.** Open data portals, research datasets, benchmark files and model training corpora pulled from the internet.
- **Shared buckets.** Data shared across organizational boundaries through cross-account bucket access, where another team or company controls the writer.
- **Table registration.** Registering existing files into an Iceberg table with operations such as `add_files` or a migration procedure. The files keep whatever bytes their original writer produced.
- **Agent tool calls.** AI agents with tools that fetch a URL and query it with an embedded engine. The agent chose the file, and nobody reviewed it.

Iceberg adds one more consideration. An Iceberg table's manifests list data files and their column statistics. When a writer you do not control commits to your table, both the Parquet files and the Iceberg statistics about them are untrusted. Engines prune files based on those statistics. If statistics claim a file has no rows where `region = 'EU'` but the file does contain them, an engine skips rows a user was entitled to see. If a row filter or masking policy depends on pruning, and pruning trusts the metadata, a lying file can expose rows the filter was meant to hide. Policies should be enforced on the data actually read, not on metadata claims about it.

## Reader Hardening: A Worked Example

Here is a concrete pattern for a service that accepts Parquet uploads and loads them into a lakehouse. It uses PyArrow, which wraps Parquet C++, and Python's standard library. The idea is to inspect the file cheaply, reject anything outside your limits, and only then read data, with resource caps in place.

```python
import os
import resource
import pyarrow.parquet as pq

MAX_FILE_BYTES = 2 * 1024**3          # 2 GiB upload limit
MAX_FOOTER_BYTES = 16 * 1024**2       # reject footers over 16 MiB
MAX_COLUMNS = 2_000
MAX_ROW_GROUPS = 10_000
MAX_ROWS = 500_000_000
ALLOWED_TYPES = {"int32", "int64", "double", "string", "large_string",
                 "bool", "date32[day]", "timestamp[us]", "timestamp[us, tz=UTC]"}

def footer_length(path: str) -> int:
    # The last 8 bytes are a 4-byte little-endian footer length
    # followed by the magic bytes PAR1.
    with open(path, "rb") as f:
        f.seek(-8, os.SEEK_END)
        tail = f.read(8)
    if tail[4:] != b"PAR1":
        raise ValueError("missing PAR1 magic (encrypted footers use PARE)")
    return int.from_bytes(tail[:4], "little")

def inspect(path: str) -> pq.ParquetFile:
    size = os.path.getsize(path)
    if size > MAX_FILE_BYTES:
        raise ValueError("file too large")
    flen = footer_length(path)
    if flen > MAX_FOOTER_BYTES or flen + 8 > size:
        raise ValueError("footer length out of bounds")

    pf = pq.ParquetFile(
        path,
        thrift_string_size_limit=8 * 1024**2,
        thrift_container_size_limit=1_000_000,
    )
    md = pf.metadata
    if md.num_columns > MAX_COLUMNS:
        raise ValueError("too many columns")
    if md.num_row_groups > MAX_ROW_GROUPS:
        raise ValueError("too many row groups")
    if md.num_rows > MAX_ROWS:
        raise ValueError("too many rows")
    for field in pf.schema_arrow:
        if str(field.type) not in ALLOWED_TYPES:
            raise ValueError(f"type not allowed: {field.name} {field.type}")
    return pf

def read_with_limits(path: str, mem_bytes: int = 4 * 1024**3):
    # Run this in a separate worker process so the cap does not
    # affect the rest of the service.
    resource.setrlimit(resource.RLIMIT_AS, (mem_bytes, mem_bytes))
    pf = inspect(path)
    for batch in pf.iter_batches(batch_size=65_536):
        yield batch
```

Each part has a job.

**The size and footer checks** run before any Thrift parsing. They read 8 bytes from the end of the file and confirm the footer fits inside the file and under your cap. A plain-footer Parquet file ends with `PAR1`. A file with an encrypted footer ends with `PARE`, and this example rejects those, since an upload path usually has no keys.

**The Thrift limits** are real `ParquetFile` options in PyArrow. They cap the size of strings and containers the Thrift decoder accepts while parsing the footer. The defaults are generous. For untrusted input, set them to values that fit your data.

**The metadata checks** use the parsed footer to reject files whose shape is outside what your pipeline expects. They cost almost nothing and stop a large class of resource attacks before a single data page is decoded.

**The type allowlist** keeps unexpected nested or exotic types away from downstream code that has never been tested with them.

**The memory cap** uses `RLIMIT_AS` on Linux to bound the worker's address space. A decompression bomb or oversized allocation now kills one worker process with a memory error instead of the whole service. Run it in a short-lived subprocess or a container with its own limits.

**Batch iteration** reads the file in bounded slices instead of materializing it all at once.

The same ideas apply in any language. Readers expose different knobs. Check what your library offers for footer limits, page size limits and decompression limits, and set them deliberately rather than relying on defaults tuned for trusted data.

## Testing a Reader Against Malformed Files

Limits only help if they hold up against real malformed input, and the only way to know is to test. You do not need a security team to start.

Build a small corpus of bad files from good ones. Take a valid file and produce variants: truncate it at several points, set the footer length to zero and to a value larger than the file, flip random bytes inside the footer, replace a page's compressed bytes with random data, and set a page header's uncompressed size to a huge value. Each variant takes a few lines of Python with `open(path, "r+b")` and `seek`. Add files written by every tool that produces Parquet for you, since real-world oddities often come from writers, not attackers.

Run your ingestion path against that corpus in CI. The pass condition follows the policy directly. Every file either reads or fails with an error. No process crashes from a segmentation fault, no worker gets killed for exceeding its memory cap on a file under your size limit, and no run hangs past your time limit. A crash means a reader bug to report. A memory kill on a small file means your limits are in the wrong place.

The major implementations also run their own fuzzing. Arrow C++, which includes Parquet C++, has fuzz targets that run through Google's OSS-Fuzz service. That covers the reader library. It does not cover how your engine wires that library together with caches, thread pools and type conversions, which is why your own corpus still earns its keep.

## Engine and Platform Checklist

For teams that run engines or platforms that read Parquet from outside their trust boundary, the policy translates into a short checklist.

1. **Know your readers.** List every Parquet implementation in your stack, with versions. Engines often embed one directly, and Python services pull one in through PyArrow or Polars. You cannot track advisories for readers you do not know you run.
2. **Track their security pages.** The policy links each major implementation's security page. Subscribe to announcements for the ones you use. For release verification practices, see [Verifying Lakehouse Release Artifacts](https://datalakehousehub.com/blog/verifying-lakehouse-release-artifacts-atr-sbom-vex/).
3. **Patch on the reader's schedule, not the format's.** Security fixes ship in implementation releases. The format spec rarely changes for security reasons. For an example of a library upgrade driven by a codec CVE, see [Arrow 26.0.1 Upgrade Guide](https://datalakehousehub.com/blog/arrow-26-0-1-upgrade-brotli-cve/).
4. **Set resource limits at every entry point.** Footer size, page size, decompressed size, row count, column count and wall-clock time. The format will not do it for you.
5. **Isolate parsing of untrusted files.** Use separate processes, containers or serverless functions with tight limits for inbound files. Do not parse partner uploads inside the same process that serves interactive queries.
6. **Turn off what you do not need.** If you do not read Avro schemas from Parquet metadata, do not load modules that parse them. Every optional parser is attack surface.
7. **Do not trust statistics for security decisions.** Use statistics for pruning performance, but enforce access policy on the data actually read.
8. **Validate before registering.** Before adding external files to an Iceberg table, read and verify them in an isolated step. Registration makes them visible to every engine that queries the table.
9. **Rewrite at the boundary when you can.** Read inbound files in an isolated step and write new Parquet with your own writer. Downstream engines then only ever see files your pipeline produced.

That last item is the strongest defense available. It turns untrusted files into trusted files at one controlled point, so the rest of the platform does not need special handling.

## What Changes for Engine Builders

If you build an engine, the policy gives you something useful: a clear statement of what your users should expect, and a basis for your own security page.

Every engine that reads Parquet should state whether it meets the three promises for all supported readers and code paths. If it embeds parquet-java, Parquet C++ or arrow-rs, it should say which versions and how quickly it picks up security releases. If it offers resource limits, it should document them, with defaults and maximums. If it does not, users need to know that so they can isolate reads themselves.

Engines that serve multiple tenants have extra work. The "no disclosure from outside the file" promise only holds if the engine does not share buffers across queries in ways a malformed offset can reach. Memory pools, caches and spill files all need attention. Engines that let users register arbitrary files into shared tables should validate them first, since one tenant's file becomes every tenant's input.

## What to Watch Next

The policy is a starting point. Two threads to follow:

**The implementer threat model.** [parquet-site PR #227](https://github.com/apache/parquet-site/pull/227) proposes a more detailed description of attacker capabilities and expected defenses. If it merges, it becomes the practical checklist for implementations, and a useful reference for engine security reviews.

**Implementation security pages.** The policy links security pages for each major implementation. Expect those pages to align their language with the format policy over time, especially on how they treat resource exhaustion. Some implementations will choose to treat certain allocation bugs as security issues anyway, which the format policy does not forbid.

The format work underway in Parquet also has security implications. Changes to the footer, such as the modular footer proposals, change what a reader parses first and how large that first read is. Each new structure is another place where lengths and offsets need bounds checks. Reviewers of format proposals now have a written policy to test them against.

## Conclusion

Parquet's security model is four sentences long, and every one of them matters. Treat every file as untrusted. Bad files can produce errors or wrong data. They must never corrupt memory, run code, or leak bytes from outside the file. Resource exhaustion is your problem, not the format's.

For most teams, the actionable part is the last line. Readers will keep getting safer as implementations align with the policy. The limits on how much memory, time and compute a single file can consume belong to the engine and the platform. Inspect before you read, cap what a reader can allocate, isolate untrusted parsing, rewrite files at the boundary, and never treat statistics as proof of what a file contains.

## Keep Going

If this piece was useful, I have written a lot more on Parquet, Iceberg and the lakehouse storage layer. _Architecting an Apache Iceberg Lakehouse_ covers how files, metadata and catalogs fit together, including where trust boundaries sit in a production lakehouse. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [Apache Parquet security policy](https://parquet.apache.org/docs/asf/security/#security-model), last modified December 1, 2026
- [[PARQUET] Proposed Security Posture for the Format](https://lists.apache.org/thread/bqkx46g6ks7cyjxlxgxv4z18kr0q78lz), Parquet dev list
- [parquet-site PR #227: implementer threat model](https://github.com/apache/parquet-site/pull/227)
- [ASF security process](https://www.apache.org/security/)
