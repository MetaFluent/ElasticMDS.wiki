# Architecture: Advanced

Advanced topics for architects and operators, beyond the [[Architecture: Basics|Architecture-Basics]] mental model. More sections will be added; it covers how the system is deployed, how it stays available, and how components report their health.

**Audience:** Architect, Operator.

---

## Deployment topologies

Elastic MDS runs the **same set of services** in every deployment. What changes is how those services are *packaged* into containers - from all-in-one to one-per-service. These are the three representative topologies; each is the identical service catalog arranged differently.

### Consolidated

![Consolidated topology](./topology-consolidated-brand.svg)

- The entire client-facing and control surface collapses into a single container - gateway, session, pub/sub, SQL, push, refresh, and a data-tier projector, all co-resident.
- Clients reach it through published host ports. The simplest to stand up - ideal for development, labs, and small footprints.

### Fine-grained, multi-homed

![Fine-grained multi-homed topology](./topology-finegrained-brand.svg)

- Every service runs in its own container - the most decomposed arrangement - across separate role networks (control, private, client).
- Maximum isolation, and it lets each service be scaled or made redundant independently. This is what a redundant production cluster looks like.

### Scalable, multi-homed

![Scalable multi-homed topology](./topology-scalable-multihomed-brand.svg)

- Core services (session / pub/sub / SQL) sit together in one container; the **projectors** are a separate, scalable tier that the container manager (`mf-dcm`) fans out to replicas on demand.
- The arrangement for elastic content ingest - grow and shrink the data tier with load.

### From operations, they are the same

This is the point that matters for running the system: **operationally, the topologies are interchangeable.** They expose the identical service catalog behind the identical gateway API surface, so every query on the [[Operations: Monitoring & Diagnostics|Operations-Monitoring]], [[Operations: Logging|Operations-Logging]], and [[REST API|REST-API]] pages runs unchanged against any of them. Topology is a deployment decision, not an operational one.

Only three things actually differ when you operate one versus another:

- **How many containers you watch** - one (consolidated) versus many (fine-grained).
- **Whether services are redundant.** A redundant deployment runs active/standby pairs (below); those show up as two same-named instances, one `ACTIVE` and one `STANDBY`. **Not every deployment is redundant** - many run a single instance of each service.
- **Whether the projector tier scales** - a scalable topology adds and removes projector replicas through `mf-dcm`.

Choosing a topology is covered in [[Deployment: Basics|Deployment-Basics]]; how to network and deploy each topology - flat vs segmented, bind vs advertise, and the substrate-by-substrate recipes - is in [[Deployment: Advanced|Deployment-Advanced]].

---

## High availability: active/standby

The functional services that must behave as a single logical instance - the session, pub/sub, and SQL query servers, and the orchestration coordinator - can be run as **two or more physical instances** for availability. At any moment one instance is **ACTIVE** (serving clients) and the others are **STANDBY**.

**A standby is hot, not idle.** A standby instance maintains the same live view of the system as the active one, so its state stays current. It simply holds back from serving - it does not bind its servers or register its endpoints - until it is promoted.

**Failover is automatic and fast.** If the active instance stops or fails, a standby is promoted to ACTIVE and begins serving, with no operator intervention. Because the standby was already hot, takeover happens in a configurable interval **on the order of seconds** - not a cold restart.

**Projectors are different.** The projectors that ingest content all run **active together** - there is no idle standby. Where exactly one instance must own a piece of shared work, that coordination is handled internally, so nothing is duplicated and nothing is left unserved.

**Infrastructure components** - the API gateway and admin services - are *not* run active/standby. They rely on the deployment environment (Docker or Kubernetes) to restart them if they fail, and the functional services tolerate their brief absence.

### How it manifests

Every instance reports its **role** over the gateway - `ACTIVE`, `STANDBY`, or `NEGOTIATING` while an election is in progress. The role is per-container, so a redundant pair shows up as two instances of the same service, one `ACTIVE` and one `STANDBY`:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/*/name,role,state"
```

`role` is distinct from `state`: `state` is the instance's operational health (is it working), while `role` is its active/standby standing (is it the one serving). During a failover you would see a `STANDBY` instance become `ACTIVE`. Watching these is covered in [[Operations: Monitoring & Diagnostics|Operations-Monitoring]].

---

## Component state

Every component - and each constituent inside it - reports an operational **state** that says where it is in its lifecycle: starting up, healthy, degraded, or failed. A container's state is the **worst** of its constituents' states, so a container is `FULLY_OPERATIONAL` only when all of its parts are.

A component moves through two phases:

- **Startup** - `INITIALIZING` (acquiring resources and connections) to `RESOURCE_COMPLETE` (ready) to `FULLY_OPERATIONAL`. A startup that cannot complete ends in `INITIALIZATION_ERROR`.
- **Runtime** - from `FULLY_OPERATIONAL`, a component may become `STRESSED` (degraded but still serving) or `RECOVERING` (restoring a resource it lost), returning to `FULLY_OPERATIONAL` once it clears. An unrecoverable runtime failure ends in `NON_FUNCTIONAL`.

```mermaid
stateDiagram-v2
  [*] --> INITIALIZING : component created

  INITIALIZING --> RESOURCE_COMPLETE : resources acquired / connected
  INITIALIZING --> INITIALIZATION_ERROR : startup failed
  RESOURCE_COMPLETE --> FULLY_OPERATIONAL : activated

  FULLY_OPERATIONAL --> STRESSED : degraded, still serving
  STRESSED --> RECOVERING : restoring a resource
  RECOVERING --> FULLY_OPERATIONAL : resource restored
  FULLY_OPERATIONAL --> NON_FUNCTIONAL : irrecoverable failure
  STRESSED --> NON_FUNCTIONAL : irrecoverable failure
  RECOVERING --> NON_FUNCTIONAL : irrecoverable failure

  INITIALIZATION_ERROR --> [*]
  NON_FUNCTIONAL --> [*]
```

You read these states on a running system over the gateway - see [[Operations: Monitoring & Diagnostics|Operations-Monitoring]].

---

## Where to go next

- [[Architecture: Basics|Architecture-Basics]] - the core model this builds on.
- [[Operations: Monitoring & Diagnostics|Operations-Monitoring]] - seeing role and state on a running system.
- [[Deployment: Advanced|Deployment-Advanced]] - running the redundant instances that make active/standby possible.
- [[Glossary]] - definitions of the terms used here.
