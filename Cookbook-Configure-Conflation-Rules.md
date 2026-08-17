# Configuration Cookbook: Configure Conflation Rules

[[Automatic conflation|Architecture-Advanced#slow-consumer-protection-and-auto-conflation]] protects a struggling consumer without any tuning of its own - it decides on its own when a connection needs help and eases off the moment it doesn't. Conflation rules let you shape that protection per session: what a collapsed update looks like, and how eagerly the platform reaches for it. This page is the rules file itself - the settings behind that mechanism.

**Audience:** Operator.
**Prerequisites:** a running deployment with a push distribution server serving client sessions.

---

## Before you start

Conflation rules live in one file, `deployment-config/resources/conflation-rules/rules.json`. A `rules.json.txt` ships alongside it with copy-ready examples - the ones in this page.

The file has three parts:

- **`expressions`** - a named library of conflation formulas: what to collapse, and what to always let through.
- **`policies`** - a named library of presets that tune how eagerly automatic conflation engages for a matching session.
- **`rules`** - the list that ties it together: which sessions a rule matches, and which expression and policy it applies.

A rule matches sessions by fields such as `ApplicationId` or `UserId`. A rule can also carry no match fields at all, in which case it matches every session - the catch-all pattern in the first example below.

---

## The three shipped policies

Each policy is a preset for how soon automatic conflation engages to protect a consumer:

| Policy | Behavior |
|--------|----------|
| `conservative` | Engages earliest - protects a slower or bandwidth-limited consumer sooner. |
| `default` | A balanced starting point. |
| `aggressive` | Waits until a consumer is close to its limit before conflating. |

A rule picks one of these by name in `ConcernLevelPolicy`. Their tuning parameters - the water-mark fractions behind each preset - are in the combined example below.

---

## Worked examples

### 1. The everyday catch-all - start here

```json
{ "Expression": "250msORtrade", "ConcernLevelPolicy": "default", "Priority": 100 }
```

With no match fields, this rule applies to every session. It collapses updates to at most one every 250 ms, but always passes a trade (`TRDPRC_1`) straight through, under the balanced `default` policy. Its priority number is deliberately high (100) so any more specific rule below takes precedence over it - see [How priority resolves overlaps](#how-priority-resolves-overlaps).

### 2. Turn conflation off for one application

```json
{ "ApplicationId": "algo-execution", "Priority": 10 }
```

A rule with no `Expression` means matched, but not conflated - sessions from this application receive raw ticks. The catch-all above also matches these sessions, but this rule wins because its priority number (10) is lower than the catch-all's (100): lower priority numbers win. A rule with no `Priority` at all defaults to `0`, the highest precedence there is, which is why a catch-all needs a deliberately high number - otherwise it would win every match it should lose.

### 3. A gentler cadence for one consumer

```json
{ "UserId": "wan-consumer", "Expression": "1000msORtrade", "ConcernLevelPolicy": "conservative", "Priority": 50 }
```

This user gets a one-second-or-trade cadence under the `conservative` policy, which engages early to protect a bandwidth-limited link. Priority 50 beats the catch-all (100) but yields to the application rule above (10).

Put together, these three rules resolve to: ordinary sessions get the catch-all (250 ms, `default`); `algo-execution` sessions get no conflation at all; `wan-consumer` gets one second, `conservative`.

---

## A complete rules.json

The three examples above combine into one file, with the `expressions` and `policies` libraries they reference:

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

Copy this - or the individual rules from `rules.json.txt` - into `deployment-config/resources/conflation-rules/rules.json` and adjust the match fields, expressions, and policies for your deployment.

---

## How priority resolves overlaps

More than one rule can match the same session - a catch-all and an application-specific rule both matched `algo-execution` above. When that happens, the rule with the **lowest** `Priority` number wins. A rule with no `Priority` field defaults to `0`, the highest precedence of all, so give a broad catch-all a high number and reserve the low numbers for the exceptions that need to override it.

---

## Verify

Ask the gateway to confirm the rules loaded the way you expect - for example, that the catch-all is present and each rule shows the policy you gave it:

```
curl -s "http://mf-api-gateway:9090/api/conflation-rules/v1/rules"
```

Every active rule appears here, each showing its `policyName`. To look up a named policy's full tuning parameters, or a named expression's formula:

```
curl -s "http://mf-api-gateway:9090/api/conflation-rules/v1/policies"
curl -s "http://mf-api-gateway:9090/api/conflation-rules/v1/policies/conservative"
curl -s "http://mf-api-gateway:9090/api/conflation-rules/v1/expressions"
curl -s "http://mf-api-gateway:9090/api/conflation-rules/v1/expressions/250msORtrade"
```
