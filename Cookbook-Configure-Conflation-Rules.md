# Configuration Cookbook: Configure Conflation Rules

Conflation rules control per-session conflation on the push distribution server: which updates are collapsed, and the thresholds at which automatic conflation engages. Rules are read from a single JSON file. This page documents that file and its fields.

For the mechanism behind automatic conflation, see [[Automatic conflation|Architecture-Advanced#slow-consumer-protection-and-auto-conflation]].

**Prerequisites:** a running deployment with a push distribution server serving client sessions.

## File location

Rules are read at startup from:

```
deployment-config/resources/conflation-rules/rules.json
```

A `rules.json.txt` in the same directory holds the examples below. It is not loaded at runtime; only `rules.json` is read.

## File format

The file is a JSON object with three members:

| Member | Type | Purpose |
|--------|------|---------|
| `expressions` | name to string | Named conflation expressions. |
| `policies` | name to object | Named engagement policies. |
| `rules` | array | Match criteria plus references to one expression and one policy. |

`expressions` and `policies` are reusable libraries; a rule references entries by name. Unreferenced entries are permitted. Referencing a name that is not defined is a configuration error and fails at load.

### expressions

An expression defines the contents of a conflated update. Any valid SQL function expression can be used.

| Name | Expression | Effect |
|------|-----------|--------|
| `250ms` | `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'))` | At most one update per 250 ms. |
| `250msORtrade` | `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'), TRDPRC_1)` | At most one update per 250 ms; always emit on a `TRDPRC_1` change. |

### policies

A policy holds the thresholds at which automatic conflation engages and disengages for a matching session. Three are shipped:

| Policy | `highWaterFraction` | Engagement |
|--------|---------------------|------------|
| `conservative` | 0.35 | earliest |
| `default` | 0.65 | balanced |
| `aggressive` | 0.85 | latest |

- `highWaterFraction` - fraction of a consumer's estimated capacity at which conflation engages. Lower engages sooner.
- `lowWaterFraction` - fraction at which conflation disengages.
- `orchestrationMarkFraction` - fraction at which the consumer is reported as approaching its limit.

Full values are in the [complete file](#complete-file) below.

### rules

Each rule is an object:

| Field | Required | Meaning |
|-------|----------|---------|
| `ApplicationId`, `UserId`, `PositionPrefix`, `Catalog`, `Schema`, `TableName` | no | Match criteria. An omitted field matches any value. A rule with no match fields matches every session. |
| `Expression` | no | Name of an entry in `expressions`. Omit to match a session without conflating it. |
| `ConcernLevelPolicy` | no | Name of an entry in `policies`. |
| `Priority` | no | Integer; lower wins. Omitted defaults to `0` (highest precedence). |

## Examples

### Catch-all

```json
{ "Expression": "250msORtrade", "ConcernLevelPolicy": "default", "Priority": 100 }
```

No match fields, so it applies to every session: at most one update per 250 ms, trades always emitted, `default` policy. `Priority` is set to 100 so more specific rules override it.

### Disable conflation for an application

```json
{ "ApplicationId": "algo-execution", "Priority": 10 }
```

No `Expression`, so matching sessions are not conflated. `Priority` 10 is lower than the catch-all's 100, so this rule applies to `algo-execution` sessions.

### Different expression and policy for a user

```json
{ "UserId": "wan-consumer", "Expression": "1000msORtrade", "ConcernLevelPolicy": "conservative", "Priority": 50 }
```

All sessions for the user `wan-consumer` get a one-second cadence under `conservative`. `Priority` 50 is below the catch-all (100) and above the application rule (10).

Resolution for these three rules: ordinary sessions get 250 ms / `default`; `algo-execution` is not conflated; `wan-consumer` gets 1000 ms / `conservative`.

## Priority

When more than one rule matches a session, the rule with the lowest `Priority` applies. An omitted `Priority` is `0`, the highest precedence. Set a high number on broad rules and low numbers on the exceptions that override them.

## Complete file

```json
{
  "expressions": {
    "250ms":         "MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'))",
    "250msORtrade":  "MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS') ,TRDPRC_1)",
    "1000ms":        "MFUtil.UPDATED(MFUtil.TIMER(1000, 'MILLISECONDS') ,TRDPRC_1)",
    "1000msORtrade": "MFUtil.UPDATED(MFUtil.TIMER(1000, 'MILLISECONDS') ,TRDPRC_1)"
  },
  "policies": {
    "conservative": { "highWaterFraction": 0.35, "lowWaterFraction": 0.15, "orchestrationMarkFraction": 0.25 },
    "default":      { "highWaterFraction": 0.65, "lowWaterFraction": 0.35, "orchestrationMarkFraction": 0.50 },
    "aggressive":   { "highWaterFraction": 0.85, "lowWaterFraction": 0.50, "orchestrationMarkFraction": 0.65 }
  },
  "rules": [
    { "Expression": "250msORtrade", "ConcernLevelPolicy": "default", "Priority": 100 },
    { "ApplicationId": "algo-execution", "Priority": 10 },
    { "UserId": "wan-consumer", "Expression": "1000msORtrade", "ConcernLevelPolicy": "conservative", "Priority": 50 }
  ]
}
```

Copy this file, or individual entries from `rules.json.txt`, into `deployment-config/resources/conflation-rules/rules.json`.

## Verify

List the loaded rules:

```
curl -s http://mf-api-gateway:9090/api/conflation-rules/v1/rules
```

Each rule reports its `policyName`. Inspect the named libraries and individual entries:

```
curl -s http://mf-api-gateway:9090/api/conflation-rules/v1/policies
curl -s http://mf-api-gateway:9090/api/conflation-rules/v1/policies/conservative
curl -s http://mf-api-gateway:9090/api/conflation-rules/v1/expressions
curl -s http://mf-api-gateway:9090/api/conflation-rules/v1/expressions/250msORtrade
```
