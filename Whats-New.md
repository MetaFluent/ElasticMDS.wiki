# What's New in Elastic MDS

This page is for existing MetaFluent v5 users, and architects in particular. It sets out what
Elastic MDS adds beyond the v5 platform you already run.

**Audience:** Architect, existing MetaFluent v5 user.

Compatibility is the starting point, not a feature: **v5 application code is fully compatible and
runs unchanged.** Nothing below requires you to rewrite an application to adopt it. Where a new
capability does touch application code, the change is small and opt-in; where it does not, it is a
property of the platform your existing applications inherit. The v5 compatibility details are in
[[JMS Application Development#compatibility-with-v5|Develop-JMS]].

Three areas are worth an architect's attention.

---

## 1. Automatic slow-consumer management

A distribution server fans the same updates out to many independent consumer connections. When one
consumer - its application, its network, or a downstream system - cannot keep pace, its unread data
backs up on the server and, left unmanaged, degrades delivery for the other consumers sharing that
server. Elastic MDS manages this **automatically**, and it does so from within the standard
distribution infrastructure:

- **No code changes.** Slow-consumer handling is a property of the platform. Applications adopt it
  by doing nothing.
- **Transparent to applications.** A consumer that falls behind is kept current without being
  disconnected and without an error it has to handle.
- **One infrastructure.** There is no separate slow-consumer tier or add-on product to deploy and
  operate. The same distribution servers that deliver your content also protect it.

The protection is **multi-level**. The platform continuously profiles each consumer connection and
responds in order of least disruption first:

- **Redistribute before conflate.** Where it can, the platform first rebalances which server
  handles a connection, or **splits** a consumer's stream across additional shards so it is served
  within capacity. This mitigation is transparent and carries **no data loss**.
- **Conflate only when it must.** A connection that still cannot sustain the offered rate has
  **conflation** engaged for that connection alone: updates arriving in a short window are coalesced
  into a single update carrying the current value. The slow consumer receives fewer messages but
  always the latest data - never stale, never silently dropped - and consumers keeping up are left
  untouched. Conflation is **disengaged automatically** when the connection recovers.

The mechanism, including how each connection's capacity ceiling is learned rather than fixed, is
described in [[Architecture: Advanced#slow-consumer-protection-and-auto-conflation|Architecture-Advanced]].

---

## 2. JMS selectors

Elastic MDS implements the JMS message **selector** for content subscriptions. A subscription can
carry a selector that controls what the application receives, so an application sees **only the
fields it wants** - which reduces the bandwidth used and the CPU consumed on both the server and the
client.

- **A very minor application change.** Adopting a selector is a single string passed when the
  subscriber is created; the rest of the application is unchanged.
- **Selectors work under the v5 context.** You do not have to move to the new MarketData context to
  use them - a v5 application on `com.metafluent.jms_context.mds` can adopt selectors on their own.

A selector does more than choose fields - it can rename a field with `AS`, compute a derived field
from an expression, and constrain the update stream with a `WHERE` clause so an update is delivered
only when a condition holds. The full grammar and examples are in
[[JMS Application Development#selectors|Develop-JMS]].

---

## 3. System-wide monitoring and control

Elastic MDS gives an operator a **centralized, fine-grained line of sight to the entire
deployment** from a single vantage point, regardless of how many containers the deployment spreads
across. Every component reports its health, role, and live statistics through one API surface, and
the same view drives both a dashboard and direct programmatic access:

- **REST API.** Every operational query - component health, active/standby roles, shard and
  consumer statistics, whether conflation is currently engaged on a connection - is available over
  a standard REST interface, addressed through the API gateway. It is the control and observation
  interface for the whole cluster and the foundation the other tooling is built on. See
  [[Monitoring & Diagnostics|Operations-Monitoring]] and the [[REST API|REST-API]] reference.
- **Dashboard.** A graphical [[Dashboard]] presents the same system-wide state visually for
  operators who want an at-a-glance view rather than issuing queries directly.

REST is a management and control interface, not a content-access path; applications continue to
consume content over JMS, JDBC, and SQL.

---

## Where to go next

- [[Architecture: Basics|Architecture-Basics]] - the model these capabilities build on, then
  [[Architecture: Advanced|Architecture-Advanced]] for the deployment, resilience, and
  slow-consumer detail.
- [[JMS Application Development|Develop-JMS]] - selectors, contexts, and how v5 code carries over.
- [[Monitoring & Diagnostics|Operations-Monitoring]] - seeing a running deployment through the
  gateway.
- [[Quick Start|Quick-Start]] - stand up a deployment and watch data flow.
