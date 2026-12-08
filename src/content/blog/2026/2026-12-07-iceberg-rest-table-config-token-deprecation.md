---
title: "Table-Scoped Tokens in Iceberg REST LoadTableResult Config Are Being Deprecated: What Client and Catalog Authors Should Change"
description: "Iceberg is deprecating the table-scoped token keys in LoadTableResult config. Why they exist, why they are going, and what catalogs and clients must check."
pubDatetime: 2026-12-07T09:00:00Z
author: "Alex Merced"
category: "Apache Iceberg"
tags:
  - Apache Iceberg
  - REST Catalog
  - Authentication
slug: "iceberg-rest-table-config-token-deprecation"
draft: false
---

The Iceberg REST spec lets a catalog return a bearer token, or an RFC 8693 token-type key, inside the config of LoadTableResult and LoadViewResult. A discussion opened November 27, 2026, proposes deprecating those keys: they keep catalogs issuing tokens and give clients a third credential source with no precedence rule. The OAuth2 auth manager v2 does not support them.

Most people who work with Iceberg REST catalogs know about two kinds of credentials. There are the credentials a client uses to call the catalog, usually an OAuth2 access token. And there are storage credentials, which the catalog can vend so the engine can read and write files. Those second ones get most of the attention, and they deserve it.

There is a third kind that almost nobody uses and many people do not know exists. When a catalog answers a `loadTable` call, the response includes a `config` map. The REST spec allows that map to carry a token, scoped to that table, that the client then uses for later requests about that table. It sits in the spec, it has code paths in the Java client, and according to the people who designed it, nobody uses it the way it was intended.

Sung Yun's [DISCUSS] thread on the Iceberg dev list proposes deprecating those keys. This article explains what they do, why they exist, why the community wants them gone, and what catalog and client authors should check before the deprecation lands.

## The Three Sessions a REST Client Juggles

Start with how the Java reference client thinks about authentication, since that is where the problem shows up.

Since Iceberg 1.8, authentication in the Java REST client runs through a pluggable `AuthManager`. The `RESTSessionCatalog` asks its AuthManager for up to three kinds of sessions:

- **A catalog session.** The credentials the client uses for catalog-level calls like `GET /v1/config` and listing namespaces. Usually created from the catalog properties at startup.
- **A contextual session.** Credentials tied to a `SessionContext`, which an engine uses to represent a specific end user or request. Engines that run queries for many users switch contexts per query.
- **A table session.** Credentials tied to one table, created from the `config` returned by `loadTable`.

Each AuthManager decides how these rank against each other. The legacy `OAuth2Manager` handles all three. The newer OAuth2 auth manager, introduced as v2 in PR #18756, does not support the table session keys at all.

That is the core of Sung's argument. Whether a table token takes effect depends on which AuthManager the client happens to run. Two engines talking to the same catalog, loading the same table, can end up authenticating differently.

For the endpoint list and auth flow of the protocol as a whole, see [Iceberg REST Catalog API: Endpoints and Auth Flow](https://iceberglakehouse.com/iceberg/iceberg-rest-catalog-api/).

## What the Table Config Token Keys Do Today

The REST spec's OpenAPI document describes the `config` field of `LoadTableResult` as a map of string keys to string values. Among the keys it documents for that map are:

- **`token`.** A bearer token to use for requests about this table.
- **RFC 8693 token type keys.** Keys named after token type URNs from RFC 8693, the OAuth 2.0 Token Exchange standard, such as `urn:ietf:params:oauth:token-type:access_token` or `urn:ietf:params:oauth:token-type:jwt`. The value is a token of that type.

`LoadViewResult` carries the same `config` map, with the same keys, for views.

In the Java client, the legacy `OAuth2Manager` reads them like this, per Sung's summary and the code he linked:

- If the table config holds `token`, the client uses it as the bearer token for that table's requests.
- If it holds a token type key, the client performs an RFC 8693 token exchange, presenting that token with the caller's session as the actor, and uses the resulting token for the table's requests.

Here is a trimmed `LoadTableResult` showing where these keys sit, next to the storage credentials most readers know:

```json
{
  "metadata-location": "s3://lake/warehouse/sales/orders/metadata/00042-6f1c.metadata.json",
  "metadata": { "format-version": 2, "...": "..." },
  "config": {
    "token": "eyJhbGciOiJSUzI1NiJ9.table-scoped-token...",
    "s3.region": "us-east-1"
  },
  "storage-credentials": [
    {
      "prefix": "s3://lake/warehouse/sales/orders/",
      "config": {
        "s3.access-key-id": "ASIA...",
        "s3.secret-access-key": "...",
        "s3.session-token": "..."
      }
    }
  ]
}
```

The two credential channels look alike and do completely different jobs. The `token` in `config` authenticates the client to the catalog for later API calls about this table. The entries in `storage-credentials` authenticate the engine to object storage so it can read files. The deprecation covers only the first. Storage credential vending stays exactly as it is.

That distinction is the most common source of confusion around this change. Teams that rely on vended storage credentials have nothing to migrate. For how storage credential vending works across clouds, see [How Iceberg Catalogs Hand Engines Storage Access](https://iceberglakehouse.com/posts/iceberg-vended-credentials/). For opting out of vending altogether, see [Turning Off Credential Vending with X-Iceberg-Access-Delegation: none](https://datalakehousehub.com/blog/iceberg-access-delegation-none-credential-vending-opt-out/).

## Inside the Legacy Token Exchange Path

The RFC 8693 keys are the less familiar half of the feature, so it helps to walk through what the legacy client does with them.

RFC 8693, OAuth 2.0 Token Exchange, defines a way to trade one token for another at an authorization server. The request names a subject token, the identity the new token is about, and optionally an actor token, the party acting on the subject's behalf. The server returns a new token that reflects both. Delegation scenarios use this pattern: a service acting for a user gets a token that says "service X, acting for user Y."

In the Iceberg legacy client, a token type key in table config supplies the subject token. The caller's existing session becomes the actor. The client calls the token exchange endpoint and gets back a token it then uses for that table's requests. In effect, the catalog hands the client a table-level identity and asks it to combine that identity with its own before continuing.

That design has a logic to it. It lets a catalog express "requests about this table should carry this table's grant plus the caller's identity," which suits fine-grained delegation. It also has three costs that made it hard to adopt.

First, it needs a token exchange endpoint that understands both tokens. Historically that pointed at the catalog's own `/v1/oauth/tokens`, the same endpoint the project deprecated in 1.6.0. Second, every table load can trigger an extra round trip to exchange a token, which works against the efficiency goal. Third, the resulting identity is invisible from the engine's configuration. An operator reading the Spark catalog properties cannot tell that some tables run under an exchanged identity.

None of those costs is fatal, but together with no real adoption, they explain why the community prefers to remove the path rather than fix it.

## Why the Keys Exist: Daniel Weeks on the Original Intent

Daniel Weeks, who has worked on the REST spec from the start, replied on November 30 with the history, and it changes how you read the keys.

His point: people tend to think of this token as an OAuth token, and that is not what it was meant to be. It was intended as an access token the catalog mints for the table. It shares traits with an OAuth token but is a different thing.

The idea was that a catalog mints a scoped API token carrying extra information about the original access decision. The catalog then checks later requests for that table more cheaply, without repeating the full authorization. Daniel pointed to endpoints with very high request rates, like remote signing, where an engine asks the catalog to sign every storage request. There, skipping a full authorization check per call saves real work.

Then the key line: to his knowledge, nobody uses it that way. Catalogs that support OAuth rely on it for all API access and do not use this feature. So he supports deprecating it unless someone makes a case to keep it.

That is a useful pattern to recognize in spec work. A feature designed for a real optimization never got adopted, while it kept costing something in client complexity and confusion. The right move is to remove it before someone builds on it by accident.

## Why They Are Being Deprecated

Sung's message gives two reasons. Both are about the shape of the protocol, not about bugs.

### Catalogs should not be in the token business

The first reason has precedent. In Iceberg 1.6.0, the community deprecated the `/v1/oauth/tokens` endpoint. That endpoint let a REST catalog act as an OAuth2 token issuer, and one reason it was deprecated was that it pushed catalog operators into running an authorization service. Most organizations already run an identity provider. A catalog that issues its own tokens duplicates that service and has to secure it.

Sung's observation is that table config is another token channel on the same API. Deprecating the token endpoint while leaving a second token-issuing path in table config is inconsistent. Both put the catalog in the job of minting credentials, which the project decided catalogs should leave to dedicated identity systems.

### A third credential source with no precedence rule

The second reason is about clients. A client already has a catalog session and, in multi-user engines, a contextual session. A table token adds a third source, and the spec says nothing about which one wins. Each AuthManager decides. So the answer to "which identity made this request" depends on client implementation details.

Sung put the engine-side cost plainly. An engine that decides which credentials apply to which user already reasons about the catalog session and the `SessionContext` credentials. A table credential means it also has to inspect the config of every `LoadTableResult` to know who it is acting as. That is a lot of hidden state for a feature nobody uses.

There is a security angle too. If a client switches identities per table based on a value the server returns, a reviewer auditing the engine's access model has to read every table response to know what happened. Credential flows that only change through explicit configuration are easier to reason about and easier to audit.

## What the Deprecation Changes

The spec change lives in [apache/iceberg PR #19165](https://github.com/apache/iceberg/pull/19165), where the exact wording is still being worked out. Based on the thread, expect it to:

- Mark the `token` key and the RFC 8693 token type keys in `LoadTableResult.config` and `LoadViewResult.config` as deprecated in the OpenAPI document.
- Leave the `config` map itself in place, since it carries other legitimate per-table settings.
- Leave `storage-credentials` untouched.

A deprecation in the spec does not remove the keys immediately. It signals that servers should stop returning them and clients should stop depending on them. Removal, and any change to client behavior when a server still returns them, comes later. The OAuth2 auth manager v2 already ignores them, so clients moving to it are effectively living in the post-deprecation world now.

Sung asked the list two questions that decide how fast this moves:

1. Does anyone know of a server that returns these keys today?
2. Is the community supportive of deprecating them?

Daniel's answer to the second was yes. Attendees at the catalog community sync on November 25 had already supported it. The first question is the one catalog operators and vendors should answer on the thread if they have any doubt.

## Related Spec Cleanup in the Same Window

The token deprecation is part of a broader cleanup of the REST OpenAPI document. Just before it, from November 22 to 25, the community voted on [replacing OpenAPI `nullable` with type arrays](https://lists.apache.org/thread/s81w8429v2xm4x9d24nbk5j0mypgch7z), which moves the REST spec's schema definitions toward OpenAPI 3.1 conventions.

That change matters for anyone who generates REST clients from the OpenAPI document. In OpenAPI 3.0, a nullable field is written as `type: string` with `nullable: true`. In OpenAPI 3.1, which aligns with JSON Schema, the same field is `type: [string, "null"]`. Code generators handle these differently, and an older generator that only understands 3.0 can produce different types from a 3.1-style document. If you generate clients from the spec, regenerate after both changes land and diff the output.

The two changes have something in common. Both make the spec say what it means more precisely, so independent implementations converge instead of interpreting it differently. A recent example of the same theme, about what `GET /v1/config` should and should not expose, is in [What GET /v1/config Should Expose](https://datalakehousehub.com/blog/rest-catalog-v1-config-exposure/).

## Who Is Affected

The honest answer is very few people, which is why the deprecation is uncontroversial. But "very few" is not zero, so check.

**Catalog servers that return the keys.** If your catalog, open source or in-house, returns `token` or a token type key in `LoadTableResult.config` or `LoadViewResult.config`, you are affected. Plan to stop. Reply on the thread if you have a use case.

**Clients on the legacy OAuth2Manager talking to such a server.** These clients currently honor the table token. When the server stops returning it, they fall back to the catalog or contextual session. That fallback has to authorize the same requests, or table operations start failing with 401 or 403.

**Clients on the OAuth2 auth manager v2.** Already ignoring the keys. If your server returns them and your client runs v2, your table operations already run on the catalog or contextual session. Nothing changes.

**Custom AuthManager implementations.** If you wrote your own AuthManager and it reads table config tokens, plan to remove that path.

**Engines with per-user sessions.** Multi-user engines that pass end-user identity through `SessionContext` gain the most. Their identity model gets simpler, because no server value can silently swap the identity used for a table.

**Everyone using vended storage credentials only.** Not affected.

## How to Check Your Own Stack

Here are concrete checks for both sides.

### On the server side

Look at your catalog's `loadTable` and `loadView` responses for the keys. A quick check against a running catalog:

```bash
# Load one table and print any config keys that look like table tokens.
# {prefix} comes from GET /v1/config. Adjust namespace and table.
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  "https://catalog.example.com/v1/{prefix}/namespaces/sales/tables/orders" \
  | jq '.config
        | with_entries(select(.key == "token"
                              or (.key | startswith("urn:ietf:params:oauth:token-type:"))))'
```

An empty object `{}` means this table's response carries no table token keys. Run it across a sample of tables and views, since some catalogs vary config by table. Then search the catalog's source or configuration for the string `token-type` and for code that sets `token` in table config.

### On the client side

Check which AuthManager your engines use. In Spark with the Iceberg runtime, REST catalog auth is set with catalog properties like these:

```properties
spark.sql.catalog.lake=org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.lake.type=rest
spark.sql.catalog.lake.uri=https://catalog.example.com
spark.sql.catalog.lake.warehouse=analytics
spark.sql.catalog.lake.rest.auth.type=oauth2
spark.sql.catalog.lake.oauth2-server-uri=https://idp.example.com/oauth2/token
spark.sql.catalog.lake.credential=client-id:client-secret
spark.sql.catalog.lake.scope=catalog
```

Each line has one job. `type=rest` selects the REST catalog. `uri` and `warehouse` say where it is and which warehouse to use. `rest.auth.type=oauth2` selects the OAuth2 AuthManager. `oauth2-server-uri` points token requests at your identity provider rather than the catalog's deprecated token endpoint. `credential` and `scope` are the client credentials and scope for the catalog session. Pointing `oauth2-server-uri` at a real identity provider is already the recommended setup since the 1.6.0 deprecation of `/v1/oauth/tokens`.

Then test the fallback. Configure a test catalog to stop returning table token keys, or point a client at a catalog that never returned them, and run the operations you care about: load, scan planning, commit, and remote signing if you use it. Anything that fails with 401 or 403 was depending on the table token.

## Migration Steps

### For catalog operators and vendors

1. **Inventory.** Use the server-side check above. Confirm whether any table or view response carries the keys.
2. **Answer the thread.** If you return the keys, say so on the dev list and explain why. That is exactly the input Sung asked for.
3. **Move authorization to the catalog session.** Make sure every per-table operation authorizes correctly against the caller's OAuth2 identity, without a table-scoped token.
4. **Handle high-rate endpoints another way.** If you used table tokens to cheapen authorization on endpoints like remote signing, replace that with server-side caching of authorization decisions keyed on the caller and table. That keeps the optimization without a second token channel.
5. **Stop returning the keys.** Ship it behind a flag first, then make it the default.

### For engine and client authors

1. **Move to the OAuth2 auth manager v2** if you are on the legacy `OAuth2Manager`. It already ignores the keys, so your behavior stops depending on what servers return.
2. **Remove table-token handling from custom AuthManagers.**
3. **Stop inspecting `LoadTableResult.config` for identity.** Identity comes from catalog properties and `SessionContext`. Table config is for table settings.
4. **Regenerate clients** from the updated OpenAPI document after the spec PRs land, and diff the generated types.
5. **Test with and without the keys** present, to confirm behavior does not change.

## Keeping High-Rate Endpoints Fast Without Table Tokens

Daniel's point about remote signing deserves a real answer, because the optimization the table token targeted is still worth having. A catalog that signs every storage request for an engine sees request rates far above normal catalog traffic. Running a full authorization check, with role resolution and policy evaluation, on every signing request is expensive.

Catalogs can get the same benefit without a second token channel. Three approaches work with plain OAuth2 sessions.

**Cache authorization decisions on the server.** Key the cache on the caller's identity, the table and the operation, and expire entries on a short interval or when grants change. The first signing request pays for the full check. The rest hit the cache. The client sends the same OAuth2 token it uses everywhere else, and nothing new crosses the wire.

**Use the token's own claims.** If the identity provider issues tokens with stable subject and group claims, the catalog validates the signature once per token and reuses the parsed claims for its lifetime. That removes repeated token parsing from the hot path.

**Prefer vended credentials where policy allows.** Remote signing exists for environments that cannot hand out storage credentials. Where vended, scoped, short-lived credentials are acceptable, they remove per-request signing load entirely. For when each model fits, see [Iceberg Remote Signing for Regulated Datasets](https://datalakehousehub.com/blog/iceberg-remote-signing-regulated-datasets/).

All three keep identity in one place, the caller's OAuth2 session, which is the property the deprecation is protecting.

## A Timeline to Plan Against

Spec deprecations in Iceberg move through predictable stages. Use them to set your own deadlines.

1. **Discussion.** The dev-list thread, open since November 27, 2026. Catalog operators who return the keys should reply here.
2. **Spec change merged.** PR #19165 marks the keys deprecated in the OpenAPI document. Nothing breaks at this stage.
3. **Client releases follow.** The Java client and other implementations document the deprecation in release notes. Clients on the OAuth2 auth manager v2 already behave as if the keys are gone.
4. **Removal.** A later spec version removes the keys, and clients stop reading them. Servers that still send them are ignored.

The safe plan is to finish your migration before stage 3 reaches your engines, so that no upgrade changes which identity your requests run under.

## Failure Modes to Watch For

**Silent identity changes.** A client on the legacy manager, talking to a server that returns table tokens, acts as the table token's identity for that table. Audit logs on the catalog side record that identity, not the end user's. When the server stops sending tokens, the logged identity changes. Expect audit dashboards to shift, and do not mistake that for a security event.

**Permission gaps after the switch.** If a principal was allowed to act on a table only through the table token's scope, removing the token exposes missing grants on the principal itself. Find these in a test environment, not in production.

**Remote signing load.** If a catalog relied on table tokens to keep remote signing cheap, removing them raises per-request authorization cost. Measure signing latency before and after.

**Mixed client fleets.** During migration, some engines run v2 and some run legacy. A server that still returns tokens produces different behavior across the fleet. Plan a cutover window rather than leaving the mix in place.

**Confusing the two credential types.** Someone reads "token keys in LoadTableResult are deprecated" and turns off storage credential vending. Engines then fail to read files. The deprecation covers only the `token` and token type keys in `config`. Say that clearly in your internal change notes.

## How This Fits the Direction of the REST Spec

The REST catalog spec has been moving in one direction for a while. Catalogs authorize. Identity providers issue identities. Storage credentials are vended, scoped and short-lived. Each channel has one job.

The 1.6.0 deprecation of `/v1/oauth/tokens` took catalogs out of issuing OAuth tokens. Pluggable AuthManagers gave clients a clean place to decide how they authenticate. The OAuth2 auth manager v2 simplified the client side. Deprecating table config token keys closes the last side channel where a catalog hands a client a credential for talking to the catalog itself.

Catalogs like [Apache Polaris](https://iceberglakehouse.com/apache-iceberg-rest-catalog/) already follow this model, relying on an external or internal identity provider for API access and on vended storage credentials for data access. For Polaris's approach when an external identity provider owns credentials, see [Polaris External Credential Mode: Identity Federation With OPA and Ranger](https://iceberglakehouse.com/posts/polaris-external-credential-mode-identity/).

## Questions to Ask Your Catalog Vendor

If you run a managed or commercial REST catalog, you cannot read its source. Ask these instead, and keep the answers with your platform documentation:

1. Does any `loadTable` or `loadView` response include `token` or an RFC 8693 token type key in `config`?
2. If yes, which features depend on it, and what replaces them?
3. Does every table operation authorize correctly against the caller's OAuth2 session alone?
4. Is the catalog tested against clients running the OAuth2 auth manager v2?
5. For remote signing, how does the catalog keep per-request authorization fast?
6. When will the catalog adopt the spec revisions from PR #19165 and the OpenAPI 3.1 type-array change?

Clear answers to the first three tell you whether the deprecation touches you at all. The last three tell you how the vendor tracks the spec.

## Conclusion

The `token` and RFC 8693 token type keys in `LoadTableResult` and `LoadViewResult` config were designed for a real optimization: letting a catalog mint a scoped table token so high-rate endpoints like remote signing skip repeated authorization. Daniel Weeks confirmed that, as far as he knows, nobody uses them that way. Meanwhile they keep catalogs in the token-issuing business the project left behind in 1.6.0, and they give clients a third credential source with no precedence rule, so behavior depends on which AuthManager a client runs.

The deprecation in PR #19165 removes that ambiguity. For most teams it changes nothing, because storage credential vending stays and the OAuth2 auth manager v2 already ignores the keys. Catalog operators should confirm they do not return the keys, or speak up on the thread if they do. Client authors should move to v2, stop reading identity from table config, and regenerate clients once the OpenAPI changes land.

## Keep Going

If this piece was useful, I have written a lot more on Iceberg REST catalogs, their security model and how they run in production. _Apache Polaris: The Definitive Guide_ covers catalog authentication, authorization and credential vending in depth. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).

### Sources

- [[DISCUSS] Deprecate table and view credential config keys in the REST spec](https://lists.apache.org/thread/d5v1gtzwhs29rfzs3dlr3n01pw5rvg3b), Iceberg dev list, November 27 to 30, 2026
- [apache/iceberg PR #19165](https://github.com/apache/iceberg/pull/19165)
- [Vote: replace OpenAPI nullable with type arrays](https://lists.apache.org/thread/s81w8429v2xm4x9d24nbk5j0mypgch7z), Iceberg dev list, November 22 to 25, 2026
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)
