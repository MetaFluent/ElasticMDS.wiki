# Architecture: Advanced

Advanced topics for architects and operators, beyond the [[Architecture: Basics|Architecture-Basics]] mental model. More sections will be added; this page begins with how the system stays available.

**Audience:** Architect, Operator.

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

## Where to go next

- [[Architecture: Basics|Architecture-Basics]] - the core model this builds on.
- [[Operations: Monitoring & Diagnostics|Operations-Monitoring]] - seeing role and state on a running system.
- [[Deployment: Advanced|Deployment-Advanced]] - running the redundant instances that make active/standby possible.
- [[Glossary]] - definitions of the terms used here.
