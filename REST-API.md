# REST API

The REST API is Elastic MDS's **control-plane** interface: it reads operational state and statistics from a running deployment, and controls a few runtime settings. It is **not** a content-access interface - applications consume market data through JMS, JDBC, and SQL (see [[JMS Application Development|Develop-JMS]] and [[JDBC Application Development|Develop-JDBC]]). REST is for **monitoring** a deployment and for **building tooling** around it.

For most operators, the **[[Dashboard]]** is the recommended way to watch a deployment - it presents these same signals in a browser, live, with no `curl`. This page is for when you want to query a deployment directly, script a check, or integrate it with your own monitoring.

**Audience:** operators; developers building monitoring or tooling.

The pages that use these calls - [[Operations: Monitoring & Diagnostics|Operations-Monitoring]] and [[Operations: Logging|Operations-Logging]] - show the *what*; this page is the *how*: the grammar every one of those URLs is built from.

---

## The gateway

Every REST call goes to one place - the **API gateway**, which aggregates every component in the deployment behind a single host:

```
http://mf-api-gateway:9090
```

Plain HTTP, port `9090`, on every deployment. `mf-api-gateway` is a DNS name that must resolve to the gateway from wherever you run the command - see [[Deployment: Basics#setting-up-a-dns-entry-for-your-api-gateway|Setting up a DNS entry for your API Gateway]]. (`localhost` does not reach it - the cluster runs behind the gateway alias.)

The gateway exposes the **same set of APIs in every deployment**, regardless of topology. A deployment is just a physical arrangement of one identical set of services, so what you learn here works unchanged from a single consolidated container to a large Kubernetes cluster - only *which* container a service runs in differs, and that is invisible from the gateway.

Calls are **read-mostly**: the great majority are `GET`s that change nothing. The few that mutate the running system are called out under [[#controlling-the-running-system|Controlling the running system]] below.

---

## Discover before you query

Do not guess paths - ask the gateway what it offers. Discovery is two steps.

**1. List the registered APIs.** The catalog names every API in the deployment:

```
curl -s "http://mf-api-gateway:9090/api/gateway/v1/apis/*/properties/name"
```

```json
["application-state","push-distribution-server","log-service","config","projector",
 "eta-client","session-server","orchestration","conflation-rules","log","gateway", ...]
```

**2. Read one API's `apidoc`.** Each API publishes an OpenAPI 3.0.3 document describing every path, verb, and field it exposes:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/apidoc"
```

```json
{
  "openapi": "3.0.3",
  "info": { "title": "Application State", "version": "v1", "x-type": "application-state" },
  "servers": [
    { "url": "http://.../api/application-state/v1/*" },
    { "url": "http://.../api/application-state/v1/0982160d-...", "x-instance": "0982160d-..." },
    { "url": "http://.../api/application-state/v1/13ee295e-...", "x-instance": "13ee295e-..." }
  ],
  "paths": { "": { ... }, "/constituents": { ... }, ... }
}
```

Two things to read from it:

- **`paths`** - every resource and sub-resource the API offers, and the verbs on each. This is the authoritative list of what you can ask for; **read it for the exact path rather than reusing another API's shape** - each API's resources are its own.
- **`servers`** - the live **instances** of that API. Each entry is one instance's URL, and `x-instance` is its id. This is how you discover the instance ids to address (below).

Every API answers at the fixed pattern `/api/<api-name>/v1/...`. The rest of this page is what goes after that.

---

## Addressing: which instance

Most APIs have several instances (one per container, per adapter, and so on). The segment after `.../v1/` chooses which.

**All instances - the wildcard `*`:**

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/*/name,role,state"
```
```json
[ { "name": "mf-mds-consolidated", "role": "ACTIVE",  "state": "FULLY_OPERATIONAL" },
  { "name": "mf-eta-simulator",    "role": "ACTIVE",  "state": "FULLY_OPERATIONAL" } ]
```

**One instance by id** - the `x-instance` value from the `apidoc` `servers` block:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/0982160d-.../name,role,state"
```

**One (or several) instances by predicate** - `<attribute>=<value>`, matching on any scalar field the resource exposes, not just its id:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/name=mf-mds-consolidated/name,role,state"
```
```json
[ { "name": "mf-mds-consolidated", "role": "ACTIVE", "state": "FULLY_OPERATIONAL" } ]
```

A predicate **genuinely filters**: a value that matches nothing returns an empty list, `[]`. This is the same mechanism used to pick out a broken component - `.../v1/state=RECOVERING/name` returns only the containers currently recovering.

---

## Selecting inside a collection

Many resources are **collections** - a container's `constituents`, a server's `shards`. Append the collection name, then pick an element.

**Every element:**

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/0982160d-.../constituents/*/name,state"
```

**One element by name** - the bare name works for any name that has no `/` in it, spaces and dots included:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/0982160d-.../constituents/Memory%20Monitor/name,state"
```
```json
[ { "name": "Memory Monitor", "state": "FULLY_OPERATIONAL" } ]
```

**Names with grammar characters** - some component names contain `=`, `[`, `]` (e.g. `PacketProtocolServer [protocol=SessionProtocol]`), which the selector grammar would otherwise try to interpret. The **literal-match** operator `name:value` takes the value verbatim:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/0982160d-.../constituents/name:PacketProtocolServer%20%5Bprotocol=SessionProtocol%5D/name,state"
```

(Collections can contain collections - a constituent can have its own `constituents`. Follow the same path down.)

---

## Projection: shaping the response

By default a resource returns its whole object. Add a trailing field spec to get back only what you want - fewer bytes, and exactly the shape your script expects.

**One field:**

```
curl -s "http://mf-api-gateway:9090/api/log/v1/*/level"
```

**Several fields - a comma list** (one round trip, returns an object per instance):

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/*/name,role,state,info"
```

**A nested field - a dot-path token.** Reach into a sub-object without fetching the whole thing. The **verbatim dotted name is the JSON key** in the result (it is not re-nested):

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/*/name,system.summary.systemID"
```
```json
[ { "name": "mf-mds-consolidated", "system.summary.systemID": "0982160d-..." },
  { "name": "mf-eta-simulator",    "system.summary.systemID": "13ee295e-..." } ]
```

A projection token that names nothing **fails loudly** - the response is an error naming the token, not a silent empty field - so a typo is easy to spot.

### Shallow vs deep

Whether nested collections are expanded is controlled by a **trailing slash**:

- **No trailing slash - shallow.** Nested collections are suppressed; you get the object's own fields.
- **Trailing slash - deep.** The gateway recurses into nested collections and returns them too.

```
curl -s "http://mf-api-gateway:9090/api/push-distribution-server/v1/*/shards/"   # deep: every shard, expanded
```

Reach for deep when you want a whole sub-tree in one call; stay shallow when you just want the top level.

---

## Controlling the running system

A few endpoints **change** the running deployment. These are the exception, and because they alter live behavior you should note the previous value and restore it when you are done.

The common one is **raising a component's log level** to investigate it - a `PATCH` on the `log` API:

```
curl -X PATCH "http://mf-api-gateway:9090/api/log/v1/<component>/level?level=FINE"
```

Set it back (usually `INFO` or `CONFIG`) once you have what you need. Retrieving log *records* is a separate, read-only API - see [[Operations: Logging|Operations-Logging]].

---

## Putting it together

The whole flow, end to end - discover, then query:

```
# 1. What APIs are here?
curl -s "http://mf-api-gateway:9090/api/gateway/v1/apis/*/properties/name"

# 2. What does the push server expose?
curl -s "http://mf-api-gateway:9090/api/push-distribution-server/v1/apidoc" | less

# 3. Ask a real question: which shards are engaging conflation right now?
curl -s "http://mf-api-gateway:9090/api/push-distribution-server/v1/*/shards/autoConflationEngaged=true/shardID,offeredUpdates"
```

That last line reads as: on every push-distribution-server instance (`*`), take the `shards` collection, keep the elements where `autoConflationEngaged` is `true`, and return each one's `shardID` and `offeredUpdates`. Every URL on the Operations pages is assembled from exactly these pieces.

---

## Quick reference

| You want... | Form |
|-------------|------|
| List all APIs | `/api/gateway/v1/apis/*/properties/name` |
| Describe an API | `/api/<api>/v1/apidoc` |
| All instances | `/api/<api>/v1/*` |
| One instance by id | `/api/<api>/v1/<id>` |
| Instances by attribute | `/api/<api>/v1/<attr>=<value>` |
| A collection element by name | `/.../collection/<name>` |
| ...name with special chars | `/.../collection/name:<verbatim value>` |
| One field | `/.../<id>/field` |
| Several fields | `/.../<id>/field1,field2` |
| A nested field | `/.../<id>/field,parent.child` |
| Expand nested collections | trailing `/` (deep) |
| Change a log level | `PATCH /api/log/v1/<id>/level?level=FINE` |

---

## Where to go next

- [[Operations: Monitoring & Diagnostics|Operations-Monitoring]] - health, the broken constituent, and resource stats, built on these calls.
- [[Operations: Logging|Operations-Logging]] - querying the log service.
- [[Dashboard]] - the same signals in a browser (user guide to follow).
- [[Glossary]] - definitions of the terms used here.
