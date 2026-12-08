---
title: "The Apache Ossie REST API Beta: Model CRUD, If-Match Concurrency and the ETag Versus Version Field Debate"
description: "The Ossie REST API ships beta in 0.3.0: model CRUD with ETag and If-Match, structured errors, and the review debate over a dedicated version field."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Ossie
  - REST API
  - Semantic Layer
slug: "ossie-rest-api-beta-etag-if-match"
draft: false
---

Apache Ossie's 0.3.0-incubating release is set to ship a beta REST API for semantic models: create, read, update and delete with ETag and If-Match concurrency, plus validation and discovery, with converter endpoints deferred. An open debate over ETags versus a dedicated version field decides how reliably clients can update models through proxies and gateways.

Until now, an Ossie semantic model was a YAML file. You wrote it, committed it to a repository, and every tool that wanted it read the file. That works for a small team with one BI tool. It stops working once a semantic layer, a data catalog, two BI tools and a fleet of AI agents all need the same model, and some of them want to change it.

Two people editing the same file in Git get a merge conflict. Two services updating the same model through an API with no concurrency control get a silent lost update. The second writer wins, and the first writer's change disappears without an error. For a semantic model, that means a metric definition someone fixed quietly reverts.

The REST API spec in pull request #573 is Ossie's answer. It gives every tool the same way to read, write and validate models, and it makes concurrent updates safe from day one. This article covers what the beta includes, how the concurrency contract works, the review debate that shaped it, and the breaking spec changes shipping alongside it in 0.3.0-incubating.

Disclosure: I work at Dremio, which participates in Apache Ossie and Apache Polaris. Jean-Baptiste Onofré, who is driving this release, is a Dremio colleague.

## Why a Semantic Model Spec Needs Its Own API

Apache Ossie (incubating) is the Open Semantic Interchange specification. It describes semantic models: datasets, fields, metrics, relationships and the expressions that compute them. The core spec defines the document. It says nothing about how a program fetches that document from a server, saves a new version, or checks it against the schema.

Without a standard API, every product that stores Ossie models invents its own. A catalog exposes models one way, a semantic layer another, a BI tool a third. Converters and agent toolkits then need an adapter per product. That defeats the point of an interchange format. The document is portable, but the way you reach it is not.

Apache Iceberg went through the same transition. Iceberg tables started as files in storage with a pointer held by a Hive metastore or a custom catalog. The Iceberg REST catalog spec gave every engine one protocol for loading and committing tables, and it became the reason catalog choice stopped locking you into an engine. For that history, see [Iceberg REST Catalog Spec: Endpoints, Auth, and Polaris](https://iceberglakehouse.com/apache-iceberg-rest-catalog/).

Ossie is taking the same step much earlier in its life. The REST spec lives in the Ossie repository as `rest/openapi.yaml`, an OpenAPI document any server can implement and any client can generate code from.

## What the Beta Covers

Jean-Baptiste Onofré's release-prep message on November 29, 2026 summarized the scope. The REST API spec ships as beta in 0.3.0-incubating. It covers three areas.

**Models.** Create, read, update and delete for semantic model documents, with ETag and If-Match concurrency. A list call returns summaries of models.

**Validation.** Clients can submit a document and get back diagnostics telling them whether it conforms to the core spec schema and rules.

**Discovery.** A configuration endpoint tells clients what the server supports, including the media types it serves.

Converter endpoints, which translate Ossie models to and from other formats like dbt or vendor semantic layers, are left for a second phase. Converter work continues asynchronously in the converters repository.

The review on the dev list also settled a set of details that shape every client:

- **JSON only in v1.** The API serves `application/vnd.ossie+json`. YAML stays the authoring format, and clients convert locally. Adding YAML later is backward compatible, since servers advertise media types through `/config`. Removing a format later breaks clients, so v1 starts small.
- **The body is the bare document.** The `vnd.ossie` media types carry the core-spec document itself, with no wrapper object. The schema root sets `additionalProperties: false`, so a wrapped body fails validation as an Ossie document. The `/import` path dropped its wrapper for the same reason.
- **Model names are restricted.** Names must match `^[A-Za-z0-9_-]+$` and are case-sensitive. An invalid name returns 400. On PUT, a name in the path that differs from the name in the document returns 400.
- **Servers mount the API anywhere.** The OpenAPI `servers` entry becomes a single `{base_url}` variable, defaulting to `http://localhost:8080`. Each catalog mounts the API under its own prefix and namespace hierarchy. A namespace level can be added later without breaking clients.
- **Errors are structured.** The PR adds 403 and 5XX responses, 413 for oversized bodies, a Diagnostic type for errors, and a beta marker on the spec.

That last point is easy to skip and important to keep. A beta marker tells client authors that paths and fields can still change before the API is declared stable. Build against it, but pin your client to the release you tested.

## Optimistic Concurrency: ETag and If-Match

The core design decision in the API is how it prevents lost updates. The spec uses HTTP's own mechanism for this, conditional requests, defined in RFC 9110.

Here is how it works in four steps:

1. A client reads a model with GET. The response carries an `ETag` header, an opaque value that identifies this revision of the model.
2. The client changes the document locally.
3. The client sends PUT with the new document and an `If-Match` header holding the ETag it read.
4. The server compares the `If-Match` value to the model's current revision. If they match, nobody changed the model since the client read it, so the server applies the update and returns a new ETag. If they differ, someone else updated it first, and the server rejects the write.

This is optimistic concurrency control. Clients do not lock the model while they work. They assume no conflict, and the server catches the conflict at write time.

Review on the dev list made the contract strict:

- **If-Match is required on PUT and DELETE.** A request with no `If-Match` returns 428 Precondition Required. A request with a stale value returns 412 Precondition Failed.
- **The ETag is a strong, opaque model revision.** One value per revision, never reused.
- **The same value appears in the list response.** `ModelSummary.etag` exposes it, so a client can get it from the list call without a separate GET.

Requiring `If-Match` is the decision that matters most. Many APIs support conditional requests but make them optional, and most clients never send the header. An optional precondition protects nobody. A required one means every update is safe, and a client that forgets the header fails loudly on its first write instead of silently overwriting someone's work months later.

JB made the case for shipping it now on the thread. Shipping v1 without concurrency control and adding a mandatory precondition later breaks every v1 client. Starting strict costs a few lines in each client today and avoids a breaking change later.

### A full update cycle

Here is what the exchange looks like on the wire. The base path is an example, since each server mounts the API under its own prefix. Check `rest/openapi.yaml` in the release for exact paths.

```http
GET /api/ossie/v1/models/retail_sales HTTP/1.1
Host: catalog.example.com
Authorization: Bearer eyJhbGciOi...
Accept: application/vnd.ossie+json

HTTP/1.1 200 OK
Content-Type: application/vnd.ossie+json
ETag: "r-000042"

{ "name": "retail_sales", "datasets": [ ... ], "metrics": [ ... ] }
```

The client edits a metric and writes it back with the revision it read:

```http
PUT /api/ossie/v1/models/retail_sales HTTP/1.1
Host: catalog.example.com
Authorization: Bearer eyJhbGciOi...
Content-Type: application/vnd.ossie+json
If-Match: "r-000042"

{ "name": "retail_sales", "datasets": [ ... ], "metrics": [ ... ] }

HTTP/1.1 200 OK
ETag: "r-000043"
```

If another writer updated the model between the GET and the PUT, the server answers differently:

```http
HTTP/1.1 412 Precondition Failed
Content-Type: application/json

{ "diagnostics": [ { "message": "model revision has changed" } ] }
```

The error body above is illustrative. The spec defines a Diagnostic type for errors, and its exact fields are in the OpenAPI document.

Each part carries one guarantee. The `Accept` and `Content-Type` headers say the body is the bare Ossie document in JSON. The `ETag` on the GET names the revision. The `If-Match` on the PUT says "only apply this if the model is still at that revision." The new `ETag` on success lets the client make its next change without another read. The 412 tells the client to read again, merge its change against the new revision, and retry.

## Why Proxies and Compression Complicate Strong ETags

The debate on the dev list came from Yufei Gu's review. His point was technical and correct: HTTP ETags describe a representation, not an entity.

RFC 9110, section 8.8.1, says a strong ETag identifies one exact sequence of bytes. The same model served as JSON with gzip and without gzip is two representations, so a strict server gives them different strong ETags. If the API later serves YAML too, the JSON and YAML forms of one model revision need different strong ETags as well, even though they describe the same revision.

The bigger problem sits between the client and the server. TLS often terminates at a reverse proxy, a load balancer or an API gateway. If that intermediary changes the compression of a response, it changes the bytes. Some intermediaries respond by turning a strong ETag into a weak one, written with a `W/` prefix. Cloudflare documents this behavior for its cache. A weak ETag cannot satisfy a strong `If-Match` comparison. The client sends back the tag it received, and the server rejects the update with 412, even though nobody changed the model.

That failure is nasty because it looks like a conflict. A client that retries on 412 reads again, gets another weakened tag, and fails again. It loops without ever writing, and the logs say "concurrent modification" the whole time.

JB's first answer was that with bearer authentication the API runs over TLS, where intermediaries cannot rewrite headers. Yufei's reply covered the case that breaks that argument. TLS can terminate at the proxy, and the proxy is then free to re-compress. Corporate gateways, CDNs and Kubernetes ingress controllers all sit in that position.

## The Resolution: Keep ETag, Document the Gateway Rule, Add a Version Field

Yufei proposed a dedicated entity version field for concurrency control, independent of HTTP representation. The question a client needs answered is simple: has anyone changed the model since I read it? A version number answers it directly. It does not care about compression, media type or intermediaries.

The thread converged on a combination, captured in JB's November 25 reply and Yufei's November 29 answer:

1. **Keep ETag and required If-Match in v1.** Removing concurrency control now and adding it later breaks clients, so it stays.
2. **Document the per-representation rule.** `rest/openapi.yaml` states that strong ETags are per representation under RFC 9110. That is simple in v1 with JSON only. If YAML arrives, each representation gets its own strong ETag.
3. **Document the gateway requirement.** Any ETag a client receives through a gateway or reverse proxy must work on a later `If-Match` update. TLS-terminating gateways and proxies must preserve strong ETags on these endpoints and not weaken them through re-compression.
4. **Add a dedicated entity version field.** Yufei agreed to keep the ETag as long as the API also has a version field, which he called the essential field for optimistic concurrency.

JB also noted that Apache Polaris can keep its own internal entity version and expose it as the ETag. That ties into how catalogs host Ossie models, which is covered in [Apache Ossie and Apache Polaris: Putting Semantic Models in the Open Catalog](https://iceberglakehouse.com/posts/apache-ossie-polaris-semantic-models/).

On November 29, Yufei wrote in the release thread that several essential pieces were still missing from #573 and that he wanted them addressed before merge, pointing to his notes on the REST API discussion. As of December 7, those notes are the remaining gate on the PR. Watch the PR for the final shape before you treat any field name as settled.

### Which mechanism to rely on

| Concern                                  | ETag with If-Match                       | Dedicated version field                |
| ---------------------------------------- | ---------------------------------------- | -------------------------------------- |
| Standard HTTP semantics                  | Yes, RFC 9110 conditional requests       | No, application-level                  |
| Survives re-compression by a proxy       | Only if the proxy preserves strong ETags | Yes                                    |
| Same value across JSON and YAML          | No, strong ETags are per representation  | Yes                                    |
| Works with generic HTTP caches and tools | Yes                                      | No                                     |
| Visible in list responses                | Yes, through ModelSummary.etag           | Depends on the final schema            |
| Best use                                 | The precondition the server enforces     | The revision clients store and compare |

The practical reading for client authors: send `If-Match` on every write, because the server requires it. Store the version field, once it lands, as your record of which revision you based a change on. If you run behind a gateway, test the full cycle through it before you ship.

## The Breaking Spec Changes Riding Along

The REST API is not the only thing in 0.3.0-incubating. JB's release message listed several open spec pull requests, some breaking, that should land or be deferred before the release candidate. His position, which Gareth and others supported on the thread: breaking changes are easier for users to absorb in this release than in the next one.

The list, with status from the thread as of December 7:

- **#817, rename `expression.dialects` to `nonportable_dialects`.** Breaking. Targeted for 0.3.0. It makes explicit that the list holds forms Ossie does not guarantee.
- **#868, the follow-up to #817.** Breaking. An `OSSIE_SQL_2026` entry in `nonportable_dialects` loses its special status, and the top-level `sql` becomes the only portable form. Minghuang Li raised it as Apache Gravitino adopts Ossie 0.3. JB agreed to target it.
- **#778, name a dataset-scoped metric's column by its reference.** Breaking. Targeted for 0.3.0.
- **#794, make relationship cardinality explicit.** For background on why this matters, see [Relationship Cardinality and Join Types in Semantic Models](https://datalakehousehub.com/blog/semantic-model-relationship-cardinality-join-types-ossie/).
- **#827, multi-file models.** Lets a model span several files.
- **#704, table sources with optional identifier levels.** John DaCosta asked on December 7 that it be listed as in flight for 0.3.0. The deployment documents PR, #869, builds on it.
- **#698, reject a query written as a portable expression and parse query sources.** Gareth reported it mergeable with all suites passing, waiting on re-review.

Kyoung Min Kim's December 3 message added validator and tooling items: #856 for the validator's drift check, #839 for six REQUIRED functions the `ost` expander failed to run, #870 for the portability report no longer counting ANSI_SQL as portable, and a version mismatch where parts of the `ost` package still said 0.2.0.dev0 while the schema and SDK said 0.3.0.dev0.

These matter for API clients because the API serves the document. A client that PUTs a model using the old `dialects` key against a 0.3.0 server fails validation. The REST API and the document schema version together, so pin both.

For the function-level semantics changes landing in the same window, including NULL handling in GREATEST and LEAST and ISO day numbering, see [The OSSIE_SQL_2026 Function Semantics Ledger, December 2026](https://iceberglakehouse.com/posts/ossie-sql-2026-function-semantics-ledger-december-2026/).

## The Release Process: ATR and the Path to RC1

JB's plan for the release itself:

1. Collect feedback in the release thread until Sunday, December 6.
2. Merge the agreed pull requests. After that, only fixes go to main until the release.
3. Prepare 0.3.0-incubating RC1 and start the vote on the Ossie dev list.
4. Follow with the Incubator PMC vote on general@incubator, which every incubating project release needs.

PR #690 adds tooling to build and verify source releases with Apache Trusted Releases, the ASF's newer release platform. JB planned to merge it first and use it for this release. Chris Eubank proposed a list of in-flight spec changes and their status on December 6, which the thread is using to decide what makes the cut.

If you consume Ossie releases in a regulated environment, the switch to ATR is worth knowing about. It changes how signatures and checksums are produced and where you verify them. The verification workflow is covered in [Verifying Lakehouse Release Artifacts: ATR, SBOMs, and VEX](https://datalakehousehub.com/blog/verifying-lakehouse-release-artifacts-atr-sbom-vex/).

## How the API Relates to Catalog-Hosted Models

A fair question at this point is how the Ossie REST API relates to catalogs that already host semantic models. Apache Polaris has been working on hosting Ossie models alongside Iceberg tables, with its own API surface.

The two fit together. The Ossie REST API is the vendor-neutral contract, defined by the spec project, for any server that stores Ossie models. A catalog like Polaris can implement it, mounting it under its own prefix and namespace hierarchy. The `{base_url}` design exists for exactly that. Internally, the catalog keeps its own storage, permissions and entity versioning. JB's note that Polaris can expose its internal entity version as the ETag shows the intended mapping.

For clients, the payoff is the same one Iceberg users got from the REST catalog spec. A BI tool, an agent framework or a converter writes one client. It works against any server that implements the spec, whether that server is a standalone model registry, an open catalog or a commercial semantic layer.

For the query side of the same picture, meaning what agents and BI tools can ask a semantic layer once they have the model, see [How Apache Ossie Is Deciding What Agents and BI Tools Can Ask a Semantic Layer](https://iceberglakehouse.com/posts/ossie-semantic-query-interface-agents/).

## A Minimal Client With a Safe Retry Loop

The update cycle is simple enough to write by hand. Here is a small Python client using the `requests` library. The base URL is a placeholder, and the paths follow the example above, so adjust both to match your server's `/config` and the release's OpenAPI document.

```python
import requests

BASE = "https://catalog.example.com/api/ossie/v1"
MEDIA = "application/vnd.ossie+json"
MAX_RETRIES = 3

def update_model(session: requests.Session, name: str, change):
    """Apply `change` (a function that edits a dict) with optimistic concurrency."""
    for attempt in range(MAX_RETRIES):
        r = session.get(f"{BASE}/models/{name}", headers={"Accept": MEDIA})
        r.raise_for_status()
        etag = r.headers["ETag"]
        if etag.startswith("W/"):
            raise RuntimeError(f"weak ETag {etag}: a proxy is rewriting responses")

        doc = change(r.json())
        if doc["name"] != name:
            raise ValueError("document name must match the path name")

        w = session.put(
            f"{BASE}/models/{name}",
            json=doc,
            headers={"Content-Type": MEDIA, "If-Match": etag},
        )
        if w.status_code == 412:
            continue          # someone else wrote first: re-read and re-apply
        w.raise_for_status()
        return w.headers.get("ETag")
    raise RuntimeError(f"gave up after {MAX_RETRIES} conflicting writes")
```

Three details in that function carry the safety. The change is a function, not a finished document, so each retry re-applies the edit to the latest revision instead of overwriting it with stale data. The weak-ETag check turns the proxy loop described below into one clear error. And the retry count is bounded, so a hot model under heavy contention fails visibly instead of spinning. The name check catches the 400 case before it reaches the server.

## Failure Modes to Plan For

A beta API with strict preconditions breaks in predictable ways. Plan for these before you ship a client.

**Missing If-Match.** The client gets 428 on every write. This is the easy one, and you find it on day one.

**The weakened-ETag loop.** A gateway re-compresses responses and weakens the ETag. Every write returns 412, and a client that retries automatically loops forever. Guard against it: cap retries, log the ETag you received and the one you sent, and treat a `W/` prefix on a response ETag as a configuration error to report, not a conflict to retry.

**Read-modify-write against a stale cache.** A client that caches GET responses and writes based on the cached copy hits 412 constantly under contention. That is the API working correctly. Re-read before retrying the merge.

**Schema version drift.** A client built for 0.2 documents writes `dialects`. A 0.3 server rejects it. Pin the client to the schema version the server advertises.

**Name mismatch on PUT.** The path says `retail_sales` and the document says `Retail_Sales`. Names are case-sensitive, so this returns 400. Generate the path from the document name, not from user input.

**Assuming YAML.** The v1 API serves only JSON. A client that sends YAML because that is how models are authored gets a media type error. Convert locally.

**Treating beta as stable.** Paths and fields can change before the API leaves beta. Generate clients from the OpenAPI document of the exact release you target, and regenerate on upgrade.

## What Client and Converter Authors Should Build Against Now

Here is a short plan for anyone writing a client, a converter or an agent tool against the API.

1. **Generate from the spec.** Use `rest/openapi.yaml` from the 0.3.0-incubating release, not from main. OpenAPI code generators produce typed clients in most languages.
2. **Always send If-Match on writes.** Read first, keep the ETag, send it back. Handle 412 by re-reading, re-applying your change to the fresh document, and retrying a bounded number of times.
3. **Store the version field when it lands.** Use it as your own record of which revision a change was based on, separate from HTTP headers that intermediaries can touch.
4. **Test through your real network path.** Run the full GET, PUT and conflict cycle through the same gateway, proxy and CDN your production traffic uses. That is the only way to catch ETag weakening.
5. **Validate before you write.** Call the validation endpoint with the document before PUT. It returns structured diagnostics and keeps invalid models out of the server.
6. **Read `/config` on startup.** It tells you which media types the server supports. Fail fast if your client needs something the server does not offer.
7. **Keep YAML as the authoring format.** Convert to JSON at the API boundary. Keep the YAML in version control if your team reviews model changes as code.
8. **Wait for phase two on converters.** Converter endpoints are deferred. Keep converter logic in your own code or in the converters repository for now.

## Conclusion

The Ossie REST API beta gives semantic models what Iceberg tables got from the REST catalog spec: one protocol every tool can use to read, write and validate models, with optimistic concurrency required from the first release. The v1 scope is deliberately small. JSON only, the bare core-spec document as the body, model CRUD, validation and discovery, with converter endpoints left for later.

The review that shaped it is a good example of an Apache project getting a detail right before it ships. Required `If-Match` avoids a future breaking change. Yufei Gu's point about RFC 9110 and TLS-terminating proxies led to documented rules on representation-specific ETags and gateway behavior, plus a dedicated version field that does not depend on HTTP intermediaries. Build clients that always send the precondition, test them through your real gateways, and pin to the 0.3.0-incubating schema alongside the breaking spec changes shipping in the same release.

## Keep Going

If this piece was useful, I have written a lot more on semantic layers, open catalogs and the lakehouse. _Apache Polaris: The Definitive Guide_ covers how an open REST catalog manages tables and other assets, which is the same pattern Ossie now applies to semantic models. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [[HEADS UP] Release resources prep](https://lists.apache.org/thread/nrgfvp22lzwdxtdzp532v84bwqbjcb4j), Ossie dev list, November 29 to December 7, 2026
- [[PROPOSAL] Introduce Ossie REST API spec](https://lists.apache.org/thread/m8m077xd1skty3dq22r7dg7xbcvknyj0), Ossie dev list, November 2026
- [apache/ossie PR #573](https://github.com/apache/ossie/pull/573)
- [RFC 9110, section 8.8.1: ETag](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8.1)
- [Cloudflare documentation: ETag headers](https://developers.cloudflare.com/cache/reference/etag-headers/)
