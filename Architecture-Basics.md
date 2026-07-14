# Architecture: Basics

Elastic MDS gives applications unified, standards-based access to high volumes of real-time and non-real-time data drawn from many sources. This page describes the components the system is built from and how a request flows through them, at a conceptual level. The mechanisms behind distribution, elasticity, and resilience are covered in [[Architecture: Advanced|Architecture-Advanced]].

Elastic MDS is built on the **StreamLens** integration framework.

**Audience:** architects and evaluators assessing fit; developers who want the model behind the APIs.

---

## The problem it addresses

An enterprise holds data across many systems - market-data feeds, databases, files, message buses - each with its own access method, format, and update behaviour. An application that needs to combine that data, and to act on it as it changes, otherwise has to integrate each source directly.

Elastic MDS presents all of that content through a small set of standard interfaces - **JMS, JDBC, SQL, and REST** - regardless of where the content originates or whether it is real-time or static. An application works against one consistent representation of content, using interfaces it already knows.

---

## The components

```mermaid
graph LR
  SRC[Data sources] --> ADP[Content adapters<br/>hosted in projectors]
  ADP --> DIST[Distribution]
  DIST --> APP[Applications<br/>JMS / JDBC / SQL / REST]
  GW[API gateway]
  GW -. monitor and control .- ADP
  GW -. monitor and control .- DIST
```

Reading from the data outward:

- **Content adapters** connect to a data source, bring its content into the platform, and keep it current with the source.
- **Projectors** are the deployable units that host content adapters. A deployment runs one or more projectors, each responsible for some set of content.
- **Distribution** delivers content to applications over the wire, using the protocol appropriate to each application.
- **Applications** connect through the standard client interfaces (JMS, JDBC, SQL, REST).
- The **API gateway** provides a single REST surface for monitoring and controlling every component across the deployment - the surface used in the [[Quick Start|Quick-Start]] to confirm health.

---

## Core concepts

- **Content** - the data itself, whether real-time (continuously updating) or static. Content is organized as tables of fields; each unit of content is identified so that an application can request it and the platform can locate and deliver it.
- **Content adapter** - the component that understands a particular kind of source (a market-data feed, a relational database, a set of files) and represents that source's data as platform content. Each source type has its own adapter; the rest of the system works against content uniformly, without regard to the source.
- **Query** - how an application states what content it wants. Applications use familiar mechanisms - an SQL statement, a topic subscription - and do not need to know which adapter or host holds the data.
- **Distribution** - how content reaches an application once it has been requested. Elastic MDS supports delivery by push (each change is sent as it happens) and by refresh (the application reads current values when it needs them), as well as REST snapshots. The distinctions are covered in [[Architecture: Advanced|Architecture-Advanced]].
- **Session** - an application's authenticated connection and the context under which it accesses content.
- **API gateway** - the deployment's REST control surface, aggregating every component so that a single request can read state or statistics from across the system.

---

## The shape of a request

When an application subscribes to content, the same path is followed each time:

1. The application opens a **session** through a standard interface.
2. It issues a **query** for the content it wants.
3. The platform interprets the request and, because ingestion is **interest-driven**, ensures the relevant content is being brought in by the appropriate adapter.
4. The application receives an **initial image** - the current field values - followed by **updates** as the data changes.
5. When no application is interested in a unit of content, the platform can release the resources holding it.

The [[Quick Start|Quick-Start]] exercised this path directly: the sample subscriber opened a session, asked for one instrument, and received an image followed by updates.

---

## Standard interfaces, existing skills

The client interfaces are the industry standards - **JMS, JDBC, SQL, and REST**; the query language is a subset of **SQL-92**. A developer who knows those already knows how to work against Elastic MDS. Applications written for MetaFluent v5 run unchanged; see [[JMS Application Development|Develop-JMS]] for the one point of difference (topic-context syntax).

---

## Where to go next

- [[Architecture: Advanced|Architecture-Advanced]] - distribution models, state sharing, elasticity, and resilience.
- [[Glossary]] - definitions of the terms used here.
- [[JMS Application Development|Develop-JMS]] - build an application against the model described above.
