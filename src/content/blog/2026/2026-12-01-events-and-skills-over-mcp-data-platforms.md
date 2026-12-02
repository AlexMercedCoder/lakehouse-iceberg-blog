---
title: "Events and Skills Over MCP: What the Beta Extensions Change for Data Platform MCP Servers"
description: "Two MCP extensions reached beta in November 2026. Events lets an agent react when something happens, such as a commit to a table, without polling."
pubDatetime: 2026-12-01T09:00:00Z
author: "Alex Merced"
category: "AI & Agents"
tags:
  - MCP
  - Model Context Protocol
  - AI agents
  - data platforms
  - extensions
slug: "events-and-skills-over-mcp-data-platforms"
draft: false
canonicalURL: https://datalakehousehub.com/blog/events-and-skills-over-mcp-data-platforms/
---

> **Cross-posted.** This article's canonical home is [Data Lakehouse Hub](https://datalakehousehub.com/blog/events-and-skills-over-mcp-data-platforms/).

Two MCP extensions reached beta in November 2026. Events lets an agent react when something happens, such as a commit to a table, without polling. Skills over MCP lets a server ship guidance on how to use its tools. For data platforms, that means event-driven agents, and tool documentation that is versioned with the server.

The Model Context Protocol (MCP) started as request and response. A user or a model asks, and a server answers. That fits a lot of data work: run this query, describe this table, list these files. It doesn't fit work that starts when something changes. A table receives a bad batch, a schema change lands, a data quality check fails at 3 a.m. Until now, an agent learned about those events only if someone asked, or if a polling loop asked on their behalf.

The second gap was knowledge. An MCP server exposes tools, each with a name, a description, and an input schema. What it couldn't ship was the know-how around those tools. Which tool to call first, how to page through results, which filters keep a query cheap. That guidance lived in client-side prompt files, copied by hand and drifting out of date.

MCP's November 24, 2026 anniversary post marked both gaps closing. Events reached beta earlier in the month. Skills over MCP is also in beta. The post put the next core specification release in March 2027. This article explains both extensions as they're documented today, then works through what each one means for an MCP server in front of a lakehouse.

Disclosure: I work at Dremio, which ships an MCP Server for its platform. Everything here applies to any data platform's MCP server, and the examples are generic.

## How MCP Extensions Work

Both features are extensions, not part of the core specification. That distinction matters for planning.

The core spec defines what every MCP client and server must support. Extensions add optional capabilities on top. A server advertises the extensions it supports during discovery. A client declares the extensions it supports in its request capabilities. Neither side uses an extension unless both sides opted in.

Both extensions require protocol revision 2026-07-28 or later. That revision was MCP's largest so far, and it made the protocol stateless. If your server or your clients still run an older revision, upgrading the core protocol comes first.

Extensions also move at their own pace. Events is in beta, with its design document, SEP-3415, marked Final. Skills has its specification, SEP-2640, marked Final, with SDK and host support still being implemented. "Final" means the design is settled. "Beta" means implementations are still catching up and details can shift. Build pilots now and production integrations with an eye on the client support matrix.

## Events: The Problem It Solves

MCP already had notifications, such as `notifications/resources/updated` and the `list_changed` family. The Events documentation explains why those don't cover event-driven agents, and the reasons map directly to data platform needs.

**No parameters or payload.** A resource notification says a URI changed. It can't express "a commit to table `sales.orders` added more than a million rows," because there are no subscription arguments and no payload.

**A live connection is required.** Notifications arrive only on an open stream. An agent that isn't connected receives nothing.

**No resumption.** There's no cursor, so anything that happens during a disconnect is lost, and the client can't tell it missed something.

Data events are exactly the kind that need all three. You want to subscribe to specific tables with specific conditions. You want events to reach an agent that runs only on a schedule. And you can't afford to miss a failed quality check because a connection dropped overnight.

## How Events Work

The flow has six steps.

1. **Capability negotiation.** The server advertises `io.modelcontextprotocol/events` in its `server/discover` capabilities.
2. **Discovery.** The client calls `events/list`. Each event type has a `name`, an `inputSchema` for subscription arguments, a `payloadSchema` for the data it delivers, and the `delivery` modes it supports.
3. **Subscription.** The client subscribes with an event name and arguments. A `null` cursor means "start from now."
4. **Delivery.** Each event arrives as an occurrence with `eventId`, `name`, `timestamp`, `data`, and `cursor`. The client stores the cursor after each delivery.
5. **Resumption.** After a disconnect, the client resubscribes with its stored cursor. If the server can't serve from that position, it says so with `truncated: true`.
6. **Reaction.** The client hands each event to the agent runtime, which decides what to do, for example by starting a new agent turn.

There are three delivery modes, and an event type lists whichever ones it supports.

| Mode    | Method             | How it works                                                                                        | Good fit                                             |
| ------- | ------------------ | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Poll    | `events/poll`      | Client asks for new events at the interval the server recommends. Server keeps no per-client state. | Stateless and serverless servers                     |
| Push    | `events/stream`    | Client holds a long-lived request open, server sends events on it.                                  | Local servers, clients that stay connected           |
| Webhook | `events/subscribe` | Client registers an `https` callback, server POSTs signed events under a renewable TTL.             | Remote servers, clients that can't hold a connection |

Delivery guarantees are explicit. Cursors are opaque positions defined by the server. They make delivery at-least-once when the upstream source is durable and the client resumes from its last cursor. `eventId` is stable for an upstream event, so clients drop duplicates. Poll and push deliver in order within a subscription. Webhook ordering is best effort, with `timestamp` to sort by. A client can pass `maxAgeMs` with a stale cursor to cap replay, so a host offline for a week doesn't wake up to a week of events.

## Events a Lakehouse Can Emit

A lakehouse is full of natural events. The question for a server author is which ones deserve to be event types. Here are the strongest candidates, with the upstream source that makes each one durable.

**Table commits.** Every Apache Iceberg commit creates a snapshot with an ID and a summary of what changed. A `table.committed` event with arguments for namespace, table, and minimum added rows covers many downstream triggers. The snapshot ID is a natural `eventId`, and the snapshot sequence gives you a resumable cursor.

**Schema changes.** A column added, dropped, renamed, or retyped. Agents that maintain documentation, semantic models, or downstream views need this one.

**Data quality failures.** A check failed on a table or a pipeline step. This is the 3 a.m. case, and the reason webhook delivery exists.

**Pipeline run outcomes.** A job finished, failed, or ran past its usual duration.

**Access changes.** A grant added or revoked on a sensitive table. Governance agents care about these, and the security rules below apply with extra force.

Here's how a server describes a table commit event type in its `events/list` response. Field names follow the documented event type shape. The specific schemas are illustrative and belong to your server's design:

```json
{
  "name": "table.committed",
  "description": "A new snapshot was committed to an Iceberg table.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "namespace": { "type": "string" },
      "table": { "type": "string" },
      "minAddedRecords": { "type": "integer", "minimum": 0 }
    },
    "required": ["namespace", "table"]
  },
  "payloadSchema": {
    "type": "object",
    "properties": {
      "snapshotId": { "type": "string" },
      "operation": {
        "type": "string",
        "enum": ["append", "overwrite", "delete", "replace"]
      },
      "addedRecords": { "type": "integer" },
      "committedAt": { "type": "string", "format": "date-time" }
    }
  },
  "delivery": ["poll", "webhook"]
}
```

The `inputSchema` lets a client narrow the stream to one table and to commits above a size threshold. Without arguments, a busy lakehouse floods every subscriber. The `payloadSchema` carries just enough to triage: which snapshot, what kind of operation, how many rows, and when. It deliberately carries no data rows. The `delivery` list offers poll for simple clients and webhook for remote agents. It leaves out push, which suits local servers better than a shared catalog service.

## Keep Payloads Minimal

The Events documentation tells servers to send enough to identify and triage an event, and to let the client fetch full content with tools. For data platforms, follow that advice strictly.

The temptation is to include rows. "A commit added these 50 rows, here they are." Don't. Rows contain data the subscriber isn't always allowed to read in full, they inflate every delivery, and they put raw data into a model's context without the access checks your query tools apply.

Send identifiers instead. A snapshot ID, a table name, an operation type, and counts. An agent that wants to see the new rows calls your query tool, which applies row filters, column masks, and audit logging like any other query. Receiving an event never authorizes the agent to act. Its follow-up tool calls go through normal MCP authorization.

## Events Security for Data Platforms

The documented security model has four parts, and each one has a specific data platform reading.

**Payloads are untrusted data.** Event payloads can carry prompt injection. In a data platform, payload fields often contain user-controlled strings, such as a table comment, a job name, or a failed check's message. An attacker who controls a job name controls text that lands in an agent's context. Treat payloads like tool results. Sanitize them, and don't let them steer agent behavior.

**Authorization at every step.** The server checks permission at subscribe time, re-checks at delivery time, and ends the subscription if access is revoked. For a lakehouse, the right check is the same one your catalog applies to reading table metadata. If a principal can't see a table, it can't subscribe to its commits.

**Re-check on delivery.** Grants change. An analyst moves teams and loses access to finance tables on Tuesday. Their Monday subscription must stop delivering on Tuesday. Build the delivery path to check current permissions, not the permissions captured at subscribe time.

**Webhook hardening.** Deliveries are signed with Standard Webhooks HMAC signatures. Callback URLs must use `https`. The server verifies an endpoint before delivering and validates destination IPs to prevent server-side request forgery. If your server runs inside a private network, that last rule keeps a malicious subscriber from pointing webhooks at internal services.

## Fan-Out and Cost

Events change the cost model of an MCP server. Request and response cost scales with requests. Events cost scales with subscriptions times event volume.

A table that commits every minute, with 200 subscriptions, means 288,000 deliveries a day from that table alone. Each delivery is cheap. Each agent turn triggered by a delivery is not. If every event starts a model call, the event volume becomes the model bill.

Three controls keep this sane.

1. **Arguments that filter at the source.** `minAddedRecords`, specific operations, specific tables. Filtering on the server is far cheaper than delivering and discarding.
2. **Batching on the client.** An agent that receives ten commits in a minute can process them in one turn instead of ten.
3. **Commit cadence awareness.** Streaming tables commit constantly. Offer event types for those tables at a coarser grain, such as an hourly rollup, or exclude them.

Poll mode helps on the server side, because the server holds no per-client state and tells clients how often to poll with `nextPollMs`. Webhooks help on the client side, because clients don't wake up to find nothing new. Pick per event type.

## Skills: The Problem It Solves

Skills address the second gap: guidance about how to use a server's tools.

A skill, as the Agent Skills specification defines it, is a directory containing a `SKILL.md` file and optional supporting files. `SKILL.md` starts with YAML frontmatter containing a `name` and a `description`, followed by instructions. Supporting files hold references, examples, or templates the instructions point to.

Until now, skills lived on the client side, in a folder an agent host loaded. If you wanted every analyst's agent to follow your data platform's query conventions, you distributed a skill folder and hoped people updated it. When the platform changed a tool, the skill went stale on every laptop.

Skills over MCP moves the skill to the server that it describes. The server exposes skills, clients discover them, and the host loads them when the model or the user picks one. Change a tool and its skill in the same release, and every client sees the new version on its next read.

## How Skills Over MCP Work

The mechanics reuse MCP's existing Resources primitive.

A server that supports skills declares both the `resources` capability and the `io.modelcontextprotocol/skills` extension. It must implement `skills/list` and `skills/get`, and it serves the files through `resources/read`.

`skills/list` returns entries with three fields. `uri` points to the skill's `SKILL.md`, conventionally with a `skill://` URI. `frontmatter` carries every frontmatter field unchanged. `resources` is the full file manifest, with each file's URI, SHA-256 digest, and byte size, or the value `"dynamic"` for generated content.

The design leans heavily on integrity. Hosts must verify each file's size and digest before use, compare frontmatter field by field, and restrict reads to URIs in the manifest. Persisted user approval binds to the full set of file URIs and digests. Change, add, or remove a file, and approval is revoked until the user approves again. Hosts must not fetch files ahead of need, so listing skills doesn't download them.

Servers should keep each skill under 512 files and 16 MiB. Hosts must support skills up to those limits.

## What a Data Platform Skill Looks Like

Good data platform skills encode the knowledge a new engineer gets in their first month. Which tables are authoritative, how to filter partitioned tables, which queries are expensive. Here's an example skill directory and its `SKILL.md`:

```markdown
---
name: query-sales-tables
description: Query the sales Iceberg tables correctly and cheaply. Use when asked about orders, revenue, or customers.
---

# Querying sales tables

1. Use `sales.orders_clean` for revenue questions. Never use `sales.orders_raw`.
2. Always filter `order_date`. The table is partitioned by day, and unfiltered
   scans read years of data.
3. Revenue is `SUM(amount)` where `status = 'shipped'`. Read
   `references/metric-definitions.md` before computing any other metric.
4. Use the `run_query` tool with `max_rows` set. Use `describe_table` first if
   a column name is uncertain.
5. If a question needs customer-level detail, check `references/pii-rules.md`
   before selecting columns.
```

The frontmatter `name` must match the skill's directory name, so this file lives at `query-sales-tables/SKILL.md`. The description tells the host and model when the skill applies. The body names tools by their real names on this server, which is the advantage of shipping the skill from the server. When `run_query` gains a new parameter, the skill changes in the same release. The two reference files load only when the instructions send the model to them.

## Skills Security for Data Platforms

The Skills specification is strict about trust, and data platforms should be stricter.

Hosts must treat skill content as untrusted input. Permission grants such as `allowed-tools` require explicit per-skill user approval. Hosts must prevent skills with the same name from silently replacing each other, and they must tag loaded content with its originating server.

That last rule matters in data stacks, where an agent often connects to several MCP servers at once: a catalog, a query engine, a BI tool. A skill from one server must not instruct the model to read files from another server without an explicit, per-call approval naming both servers. The specification requires exactly that.

For server authors, two rules follow. First, never put secrets, connection strings, or sample data rows in skills. Skills are served to anyone who can list them. Second, keep skills about how to use your tools, not about what data exists. Data discovery belongs in governed tools with access checks, not in static text.

## Server-Side Skills vs Client-Side Skill Files

Client-side skill folders won't disappear. The two serve different owners.

**Server-side skills** belong to whoever runs the service. They describe that service's tools and conventions, and they change when the service changes. A platform team owns them.

**Client-side skills** belong to the user or their team. They describe personal workflows that span several services, such as "my weekly revenue report." The user owns them.

A healthy setup uses both. The platform ships skills for correct, cheap use of its tools. Teams write their own skills for their workflows, and those skills reference platform tools by name. When the platform changes, its own skills update automatically, and team skills fail loudly when a tool they reference changes shape.

## A Worked Flow: From Quality Failure to Agent Action

Here's how the two extensions combine in one realistic flow. A nightly pipeline loads `sales.orders_clean`, and a data quality check on it fails at 3 a.m.

**1. The event fires.** The platform's MCP server emits a `quality.check_failed` occurrence. The payload names the table, the check, the snapshot ID it ran against, and a failure count. No rows.

**2. Delivery reaches an unattended agent.** The on-call agent subscribed via webhook with arguments limiting it to tables in the `sales` namespace. The server checks, at delivery time, that the agent's principal can still read metadata for that table. It signs the POST, and the agent's endpoint verifies the signature.

**3. The agent dedupes and stores the cursor.** It discards the event if it has already seen the `eventId`, which happens after retries. Then it stores the cursor so a restart resumes from here.

**4. The agent loads a skill.** The host sees the agent working on a quality failure in a sales table and loads the platform's `triage-quality-failures` skill. The host verifies digests and frontmatter against the manifest the user approved earlier. The skill tells the agent which tools to call, in which order, and when to stop and page a human.

**5. The agent investigates with governed tools.** Following the skill, it calls `describe_table`, then `run_query` with a filter on the failed snapshot, then a lineage tool to find the upstream job. Each call goes through normal authorization, so row filters and masks apply.

**6. The agent reports.** It writes a summary to the incident channel with the failing check, the likely upstream cause, and the snapshot ID to roll back to if a human approves. The rollback itself stays a human decision, because the skill says so.

Notice what each extension contributed. Events woke the agent at the right moment, with enough context to start and no data it wasn't cleared to see. Skills told it how this platform wants failures investigated, in instructions maintained by the platform team. Neither replaced the normal tool authorization, which is where data access is actually decided.

## Governance: Who Can Subscribe, Who Can Load

Both extensions add new surfaces to govern. Map each to an existing control instead of inventing a new one.

| Surface              | Question                                  | Map it to                                      |
| -------------------- | ----------------------------------------- | ---------------------------------------------- |
| Event subscription   | Can this principal watch this table?      | Catalog read-metadata permission on the table  |
| Event delivery       | Can this principal still watch it?        | Same check, at delivery time                   |
| Follow-up tool calls | Can the agent read the data?              | Normal query authorization, row filters, masks |
| Skill listing        | Can this principal see this skill?        | Server-level access, or skill groups by role   |
| Skill approval       | Did the user approve this exact manifest? | Host approval bound to digests                 |

If you run an agent gateway in front of MCP servers, both extensions are new traffic types for it. Events webhooks flow from server to client, which reverses the usual direction. Check that your gateway policy covers callback registration and delivery, not only tool calls.

## Where These Land Relative to the March 2027 Spec

Neither extension waits on the March 2027 core release. They require protocol revision 2026-07-28 or later and move on their own schedules. What the March release brings is a new core revision, and extensions will need to track it.

For planning, that gives you a simple order. Upgrade servers and clients to the 2026-07-28 revision if you haven't. Pilot Events and Skills on the current revision now. Plan to retest both against the 2027-03-30 revision when its SDK betas arrive.

## An Adoption Checklist

For a data platform MCP server, in order:

1. Confirm protocol revision 2026-07-28 or later on the server and target clients.
2. Check the client support matrix for Events and Skills in the hosts your users run.
3. Ship one skill first: the query conventions for your most-used tables.
4. Add one event type: `table.committed` with table arguments and a row threshold, poll delivery only.
5. Wire authorization for subscribe and delivery to your catalog's metadata permission.
6. Keep payloads to identifiers and counts. No rows.
7. Measure deliveries per subscription per day and agent turns per delivery.
8. Add webhook delivery once signing, endpoint verification, and IP validation are in place.
9. Add schema-change and quality-failure events after the first one proves stable.
10. Retest against the March 2027 core revision.

## Failure Modes and Warning Signs

**Event floods.** Warning sign: deliveries per day grow with commit rate, model costs follow. Fix: server-side filters, coarser event types for streaming tables, client batching.

**Stale authorization.** Warning sign: a user still receives events for a table after a revoked grant. Fix: check permissions at delivery, not just at subscribe.

**Missed events after outages.** Warning sign: `truncated: true` responses after a client restart. Fix: retain upstream history long enough for your clients' longest offline window, and treat truncation as a signal to re-read state with tools.

**Injection through payloads.** Warning sign: agent behavior changes after events with unusual text fields. Fix: minimal payloads, sanitization, and no free-text fields from user-controlled sources where avoidable.

**Skill drift.** Warning sign: skills reference tools or parameters that no longer exist. Fix: test skills in CI against the server's current tool list, and release them together.

**Skill sprawl.** Warning sign: dozens of overlapping skills with similar descriptions. Fix: fewer, sharper skills with descriptions that state exactly when each applies.

## Conclusion

Events and Skills fill the two biggest gaps a data platform MCP server had. Events lets agents react to commits, schema changes, and failures without polling and without losing events during disconnects. Skills lets the platform ship the knowledge of how to use its tools, versioned with the tools themselves.

Both come with real obligations. Events need authorization at subscribe and delivery, minimal payloads, and fan-out control. Skills need clean content, no secrets, and tests that keep them in sync with the tools. Start with one skill and one event type, measure, and grow from there.

For the surrounding pieces, see the [MCP upgrade calendar for data platforms](https://datalakehousehub.com/blog/mcp-upgrade-calendar-data-platforms/), the [MCP file transfer extension](https://datalakehousehub.com/blog/mcp-file-transfer-extension-data-platforms/), the [MCP SDK tier matrix](https://datalakehousehub.com/blog/mcp-sdk-tier-matrix-data-teams-2026-07-28/), what an [agent gateway enforces](https://datalakehousehub.com/blog/agent-gateway-control-matrix/), and the basics of [what MCP is and how tools connect](https://iceberglakehouse.com/posts/2026-03-context-mcp-deep-dive/).

**Sources:** [MCP turns two, Nov 24, 2026](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) · [Events extension](https://modelcontextprotocol.io/extensions/events/overview) · [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview)

## Keep Going

If this piece was useful, I have written a lot more on agents and the open lakehouse. My books on AI and data architecture cover how agents, semantic layers, and governed data fit together. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
