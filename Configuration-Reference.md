# Configuration Reference

This is a reference you **generate**, not one this guide ships. [[Configuration: Basics|Configuration-Basics]] covers setting values and the configuration reports; [[Configuration: Advanced|Configuration-Advanced]] covers how a final value is assembled. This page is how to produce the exact, version-accurate list of settings for the release you are running, and how to read it.

**Audience:** Administrator, Operator.

---

## Why there is no master list here

A printed table of "every setting and its default" would be wrong almost immediately. The complete set of settings, and their shipped defaults, depends on the **version** you run and on which **components** your deployment includes. A release that changes a default, adds a setting, or drops one would leave any static table quietly out of date.

So the authoritative reference is the **running system itself**. Every component reports each of its settings, the default shipped for its version, and the value that setting resolved to - and each entry is stamped with the component's version. That is always exactly right for what you are actually running.

---

## Generate your configuration reference

One call produces a complete, version-accurate reference for a deployment - every setting in effect across every component, each with its default and its resolved value. Save it as an artifact for the release:

```
curl -s "http://mf-api-gateway:9090/api/config/v1/*/fullProperties?bundleName=.*" \
  > elastic-mds-config-6.8.0.json
```

Each entry pins a component and its **version**. The outer array holds one element **per container** - a single consolidated container here - and each element lists that container's components:

```json
[
  [
    { "bundleName": "com.metafluent.blueprint.rtc.session.server.tcpip", "bundleVersion": "6.3.0",
      "properties": [
        { "name": "server.default",       "default": "8900",  "actual": "8900" },
        { "name": "server.networks",      "default": "$(METAFLUENT_CLIENT_NETWORKS:)", "actual": "" },
        { "name": "server.portRange",     "default": "1",     "actual": "1" } ] },

    { "bundleName": "com.metafluent.blueprint.core.utilities", "bundleVersion": "6.8.0",
      "properties": [
        { "name": "restServer.standAlone", "default": "false", "actual": "true" } ] }
  ]
]
```

This is the same content each component writes to its startup **full report** on disk (the file ending `-FullPropertiesReportXMLFile.xml`, see [[Configuration: Basics|Configuration-Basics]]) - the gateway call just gathers it across the whole deployment in one request. On a multi-container deployment the outer array has one element per container, which is why you narrow to a single one with `image=` (below).

**Reading an entry:**

| Field | Meaning |
|-------|---------|
| `bundleName` | The component the setting belongs to. |
| `bundleVersion` | The component's version - what makes the entry a reference for *this* release. |
| `name` | The setting. |
| `default` | The value shipped for this version - the reference value. |
| `actual` | What it resolved to in this deployment: the default, unless an override changed it (see [[Configuration: Advanced#how-a-deployments-configuration-is-assembled|how values are assembled]]). |

To scope the dump - by component with the `bundleName` regex, or to a single container with the `image=` predicate - see [[Configuration: Advanced#inspecting-the-effective-configuration-in-depth|inspecting the configuration in depth]].

---

## Tunable settings vs the full configurable surface

Not every setting reported above is one you are expected to touch. There are two levels:

- **Tunable settings** are the curated subset surfaced in **`deployment.properties`**, each with a description and its default (see [[Configuration: Basics#setting-values|setting values]]). These are the settings a deployment is expected to adjust - your starting point.
- The **full configurable surface** is everything the self-report reveals: every setting that has a default, including many that never appear in `deployment.properties` because a deployment rarely needs them.

The rule of thumb: **tune from `deployment.properties`; use the self-report as the exhaustive reference behind it.** When you need a setting that is not among the tunables, the self-report gives you its exact name, its default, and its current value - everything required to override it.

---

## Keeping the reference accurate across upgrades

Because every entry carries `bundleVersion`, a saved dump is pinned to a specific release. When you upgrade:

1. Regenerate the dump against the new release.
2. Diff it against the one you saved for the previous release.

The diff shows exactly which defaults changed and which settings were added or removed between versions - the version-to-version configuration delta, straight from the product rather than from release notes.

---

## Where to go next

- [[Configuration: Basics|Configuration-Basics]] - setting values, and the on-disk configuration reports.
- [[Configuration: Advanced|Configuration-Advanced]] - how a final value is assembled, and scoping the self-report by component or container.
- [[REST API|REST-API]] - the query grammar behind the `config` calls.
- [[Deployment: Basics|Deployment-Basics]] - the deployment project where `deployment.properties` lives.
