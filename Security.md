# Security & Entitlements

Elastic MDS's security is best understood as a set of distinct **surfaces**, each secured on its own terms. This page maps them and points to the deeper material.

**Audience:** Architect, Operator.

---

## The security surfaces

- **Client authentication** - how applications authenticate to the session server.
- **Entitlements (authorization)** - what content an identity may read or write.
- **Administrative / REST access** - token-authenticated access to the control plane.
- **Transport security** - encryption in transit.
- **Deployment secrets** - where credentials and configuration secrets live.

---

## Client authentication

The session server authenticates connecting applications according to its configured **authentication domain**, chosen per deployment through the `session-authn` mode (see [[Configuration: Basics|Configuration-Basics]]):

- **None** (`NO-AUTHN`) - no authentication; any client is accepted. The default, appropriate for closed or development networks where the network itself is the boundary.
- **DACS** - clients are authenticated against a Refinitiv **DACS** daemon, the standard choice where DACS governs market-data access.

The authentication framework itself is flexible:

- **Authentication can be refreshed** - a client's authenticated status can change during the life of a connection, not only at login.
- **It is independent of authorization** - the mechanism that authenticates a client is decoupled from the one that entitles it, so the two are chosen separately.
- **It supports multiple principals (Subjects)** - a single connection can be authenticated in more than one domain at once.

Authentication establishes the connection **identity**, and that identity is what the entitlements framework evaluates access against.

---

## Entitlements (authorization)

Where authentication settles *who* is connected, **entitlements** decide *what content* an identity may access. Elastic MDS treats entitlement as a pluggable **access-control service**: the reference integration is **DACS**, and an alternative access-control system can be integrated behind the same abstraction.

Architecturally, each **content adapter** is configured to reach an entitlements service through a common **entitlements service abstraction**. Adapters are bound independently - **not every adapter has to use the same implementation** - so one deployment can govern one source through DACS and another through a different system.

The authorization framework:

1. **Read access** is controlled at the **item / row** level.
2. **Write access** is controlled at the **item / row** level.
3. Access control is **live** - a client's read or write access can be **refreshed at any time**, so entitlements can be granted or revoked while the client stays connected.

*Advanced: within some adapters the entitlements binding is finer still - per table - so different tables served by one adapter can be governed by different entitlements services.*

---

## Transitive entitlement for derived content

Elastic MDS produces **derived content** - values computed from other content, such as a mid price calculated from bid and ask, or a view that joins several tables (see [[Architecture: Basics|Architecture-Basics]]). Access control follows the computation:

> **Read access to a piece of derived content requires access to every input it is derived from - transitively.**

If a client is not entitled to one of the inputs, it is not entitled to the derived result, no matter how deep the derivation chain runs. The entitlement of a result is never weaker than the entitlement of its inputs - so a computed column or a view cannot be used to launder access to content a user is not permitted to see. Entitlement is enforced on the underlying content, not on the presentation of it.

---

## Administrative and REST access

The REST **control plane** - the gateway surface that reads state and statistics and controls runtime settings (see [[REST API|REST-API]]) - is authenticated with **API tokens**. This is the management plane; client access to market data is governed by client authentication and entitlements, above.

**Using a token.** A caller presents its token as a bearer credential on each REST call, and the gateway validates it before serving the request; every endpoint requires one:

```
Authorization: Bearer mft_...
```

**Permissions (scopes).** Most deployments use two levels:

- **read-only** (`*:read`) - read all state and statistics, change nothing.
- **full** (`*:*`) - read and control.

For finer control, a token can be scoped to a specific area and action - for example, a token allowed only to raise logging levels - with a scope of the form `<api>[.<object>]:<action>`. Scopes derive from the existing API structure, so there is nothing to configure per endpoint.

**Issuing and managing tokens.** Tokens are **operator-issued**, one per person or automation, per cluster. The value is shown **once** when the token is minted and stored only as a hash - it cannot be recovered, only reissued - and an operator can grant only the access they themselves hold; tokens carry an expiry. Issuing, granting, revoking, and the single sign-on login are done through the token administration interface, hosted by the API Gateway - see **[[API Token Administration|API-Token-Administration]]**.

---

## Transport security

Within a deployment the services communicate over the deployment's trusted networks (see [[Deployment: Basics|Deployment-Basics]]). TLS for the REST/control plane is being added; until then, keep the gateway on a trusted management network and off client-facing ones.

---

## Deployment secrets

Some deployment settings are genuine secrets - for example the **database username and password** a content adapter uses to connect to its source, such as the RDBMS adapter's JDBC credentials. Secrets like these are supplied through the deployment's configuration and environment variables, and must be kept **out of source control**. See [[Configuration: Basics|Configuration-Basics]] and [[Deployment: Basics|Deployment-Basics]].

---

## Where to go next

- [[API Token Administration|API-Token-Administration]] - issuing and managing REST tokens.
- [[Configuration: Basics|Configuration-Basics]] - selecting the authentication mode.
- [[Deployment: Basics|Deployment-Basics]] - network placement of the gateway.
- [[REST API|REST-API]] - the control-plane surface these protections apply to.
