# Configuration: Basics

[[Deployment: Basics|Deployment-Basics]] showed that a base image is stock and unconfigured, and that the deployment project is where you configure it. This page is about that configuration: where you set values, how changes take effect, and how to see exactly what a running system is using.

**Audience:** administrators and operators configuring a deployment. It assumes you have read [[Deployment: Basics|Deployment-Basics]].

---

## Where configuration lives

Everything you configure lives in your **deployment project**, under `deployment-config/`:

- **`deployment.properties`** - the settings for this deployment. This is the file you edit.
- **`resources/`** - files that settings refer to (for example, a user list for authentication). You add or adapt these as your deployment needs.

A base image already ships with sensible defaults for everything, so a deployment runs without your having to set much. You change only what your environment actually requires; the rest is left at its default.

Changes take effect when the service starts, so after editing you restart it - `scripts/start` again (see [[Deployment: Basics|Deployment-Basics]]).

---

## Setting values

`deployment.properties` is organised to make the common cases obvious. It has three kinds of entry:

**Required values.** Some deployments have settings you *must* supply - they ship empty, grouped under a REQUIRED heading. Fill them in before you start.

**Tunable values.** The settings you are most likely to adjust are listed with a short description and their default value, ready to change. For example:

```
# Property: ...simpleAuthentication.failureLogLevel
# Description:
#   The log level for unsuccessful authentication checks.
#   One of "INFO", "FINE", "FINER", "FINEST"
# [Default: INFO]
...simpleAuthentication.failureLogLevel=INFO
```

Change the value on the last line and restart, and it takes effect.

**Modes.** Some choices are made by selecting a **mode** rather than setting individual values. The file lists the modes available for this image, with the default marked. For example, a session server offers a choice of how it authenticates clients:

```
session-authn/none.properties   (*) no authentication - any client is accepted
session-authn/dacs.properties       clients are authenticated against your DACS daemon
```

The default is marked `(*)`. To authenticate against DACS instead, replace the current mode file with `session-authn/dacs.properties`, then restart.

Some values are written as `$(NAME)` or `$(NAME:default)`. These read from an environment variable (with an optional fallback), so the same `deployment.properties` can be driven by the environment it runs in - useful when the same configuration is used across several hosts.

---

## There is more than what you see

`deployment.properties` contains the settings you are most likely to need, so the file stays readable. A running system has many more settings than appear there; each of them has a default, which is why the file can stay short. When you need to see the complete picture - every setting actually in effect, not just the ones you changed - use the reports below.

---

## Seeing the configuration in effect

There are two ways to see exactly what a running system is configured with.

**Reports in the log directory.** At startup, each component writes its configuration to its log directory as two reports:

- a **full** report - every setting in effect (file ending `-FullPropertiesReportXMLFile.xml`), and
- a **modified** report - only the settings that differ from their defaults (file ending `-ModifiedPropertiesReportXMLFile.xml`).

Each entry shows the component, the property, its default, and the value in effect. The modified report is the quick answer to "what has this deployment actually changed?"

**From a running system, over the gateway.** The same information is available live through the gateway's `config` API. Ask for just the non-default settings - the "what has this deployment changed?" view - across all components:

```
curl -s "http://mf-api-gateway:9090/api/config/v1/*/allModifiedProperties?bundleName=.*"
```

The response lists each component and the properties it has changed, showing both the default and the value in effect (one entry per component):

```json
{
  "bundleName": "com.metafluent.blueprint.core.utilities",
  "bundleVersion": "6.8.0",
  "properties": [
    { "name": "restServer.standAlone",
      "default": "false",
      "actual": "true" },
    { "name": "centralizedLogging.gatewayHost",
      "default": "$(METAFLUENT_API_GATEWAY_HOST:mf-api-gateway)",
      "actual": "mf-api-gateway" }
  ]
}
```

Use `fullProperties` in place of `allModifiedProperties` for every setting in effect, not just the changed ones. The exact calls, and how to turn a report into a version-accurate reference for your release, are covered in [[Configuration Reference|Configuration-Reference]].

---

## Where to go next

- [[Configuration: Advanced|Configuration-Advanced]] - the configuration a non-trivial deployment needs beyond the defaults.
- [[Configuration Reference|Configuration-Reference]] - getting the exact, version-accurate settings for your release.
- [[Deployment: Basics|Deployment-Basics]] - the deployment project these settings live in.
- [[Operations: Monitoring & Diagnostics|Operations-Monitoring]] - querying a running system through the gateway.
- [[Glossary]] - definitions of the terms used here.
