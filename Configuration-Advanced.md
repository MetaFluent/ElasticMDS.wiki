# Configuration: Advanced

This builds on [[Configuration: Basics|Configuration-Basics]]. Basics covers setting values and seeing what is in effect; this page is how a deployment's configuration is actually **assembled** - selecting modes, environment-variable substitution, the layering that decides a final value, and the fuller ways to inspect it.

**Audience:** Operator, Architect.

---

## How a deployment's configuration is assembled

Every component ships with **self-contained defaults**, so in most cases it runs without configuration. A deployment then adjusts those defaults through its **`deployment.properties`** - the single operator entry point. Two things happen there: individual settings are given values, and **modes** are selected.

The effective value of any setting is therefore the shipped **default**, unless `deployment.properties` (or a selected mode) overrides it. Those overrides are operator-authored, and each can be a literal value or an [environment-variable reference](#environment-variable-substitution) resolved at startup. The self-report always shows the `default` and the resolved `actual` side by side, so you can see exactly which won.

---

## Selecting modes

Some choices are not a single value but a pick among prepared alternatives - a **mode**. `deployment.properties` assembles the configuration by *including* one file per mode group, through an `includePaths` list, and each mode group documents its options in place, with the default marked `(*)`:

```
#   session-authn:
#     "dacs" - authenticate clients against DACS
#     "none" - no authentication (default)
#
#         session-authn/dacs.properties
#     (*) session-authn/none.properties

com.metafluent.blueprint.bootstrap.applicationConfig.includePaths=\
    $(METAFLUENT_CONFIG_OVERRIDES)/mf-session.properties,\
    $(METAFLUENT_CONFIG_OVERRIDES)/.../api-gateway/on.properties,\
    $(METAFLUENT_CONFIG_OVERRIDES)/.../session-authn/none.properties
```

To change a mode, point its line at the other option. Selecting DACS changes only the last line:

```
com.metafluent.blueprint.bootstrap.applicationConfig.includePaths=\
    $(METAFLUENT_CONFIG_OVERRIDES)/mf-session.properties,\
    $(METAFLUENT_CONFIG_OVERRIDES)/.../api-gateway/on.properties,\
    $(METAFLUENT_CONFIG_OVERRIDES)/.../session-authn/dacs.properties
```

A deployment typically has several mode groups (client authentication, whether the API gateway is enabled, and so on). [[Configuration: Basics|Configuration-Basics]] walks the DACS choice through as a worked example.

---

## Environment-variable substitution

So that one deployable image adapts to a deployment without editing files per machine, values may reference **environment variables**:

- `$(NAME)` - the value of `NAME`.
- `$(NAME:default)` - the value of `NAME`, or `default` if it is not set.
- `$(NAME:)` - the value of `NAME`, or empty if it is not set.

This is how host- and site-specific values - ports, hostnames, data directories, client networks - are threaded in from the deployment environment rather than hard-coded. For example, a setting may default to `$(METAFLUENT_CLIENT_NETWORKS:)`, taking the value of that environment variable, or empty if the deployment does not set it.

---

## Inspecting the effective configuration in depth

[[Configuration: Basics|Configuration-Basics]] covers the two on-disk reports and the quick "what did I change" extraction. Going deeper, the `config` API answers two questions live over the gateway.

**Every effective setting, with its default.** `fullProperties` returns *all* settings in effect - not only the ones you changed - each with its `default` and resolved `actual`:

```
curl -s "http://mf-api-gateway:9090/api/config/v1/*/fullProperties?bundleName=.*"
```
```json
[ { "bundleName": "com.metafluent.blueprint.rtc.session.server.tcpip", "bundleVersion": "6.3.0",
    "properties": [
      { "name": "server.default",   "default": "8900", "actual": "8900" },
      { "name": "server.portRange", "default": "1",    "actual": "1" } ] } ]
```

The `default` vs `actual` pairing is the point: it tells you what every setting resolved to and, at a glance, which ones differ from their shipped value.

**Narrow by component.** `bundleName` is a regex, so you can focus on one area:

```
curl -s "http://mf-api-gateway:9090/api/config/v1/*/fullProperties?bundleName=com.metafluent.blueprint.rtc.session.*"
```

**Narrow by container.** On a multi-container deployment, select one container's configuration with the `image=` predicate:

```
curl -s "http://mf-api-gateway:9090/api/config/v1/image=mf-mds-consolidated/fullProperties?bundleName=.*"
```

For only the settings that differ from their defaults, use `allModifiedProperties` in place of `fullProperties` (see [[Configuration: Basics|Configuration-Basics]]).

---

## Where to go next

- [[Configuration: Basics|Configuration-Basics]] - setting values and the configuration reports.
- [[Deployment: Basics|Deployment-Basics]] - where `deployment.properties` lives and how a deployment is built.
- [[Security & Entitlements|Security]] - the client-authentication mode this page's example selects.
- [[REST API|REST-API]] - the query grammar behind the `config` calls.
