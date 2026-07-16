# Security & Entitlements

Elastic MDS's security is best understood as a set of distinct **surfaces**, each secured differently. This page maps them and points to the deeper material. Some are established today (client authentication, entitlements); administrative access control is on the near-term roadmap and is marked as such.

**Audience:** Architect, Operator (developers integrating access control - see [[Entitlements Context|Entitlements-Context]]).

---

## The security surfaces

- **Client authentication** - how applications authenticate to the session server.
- **Entitlements (authorization)** - what content an authenticated identity may access.
- **Administrative / REST access** - access to the control plane (the API gateway). *Open today; access control is on the roadmap.*
- **Transport security** - encryption in transit (TLS). *Roadmap.*
- **Deployment secrets** - where credentials and configuration secrets live.

---

## Client authentication

The session server authenticates connecting applications according to its configured **authentication domain**, chosen per deployment through the `session-authn` mode (see [[Configuration: Basics|Configuration-Basics]]):

- **None** (`NO-AUTHN`) - no authentication; any client is accepted. This is the default, appropriate for closed or development networks where the network itself is the boundary.
- **DACS** - clients are authenticated against a Refinitiv **DACS** daemon, the standard choice where DACS governs market-data access. It requires the DACS authentication/authorization controller to be running and configured.

Authentication establishes the connection **identity** - the user name the connection carries - and that identity is what entitlements are evaluated against.

---

## Entitlements (authorization)

Authentication settles *who* is connected; **entitlements** decide *what content* that identity may access. Elastic MDS carries the MetaFluent v5 entitlements model unchanged.

Where DACS is in effect, the server performs **content-based authorization** before delivering data: a client must be entitled to the content it requests, and the server itself must be entitled to the underlying source in order to pass it on. A refusal comes back to the application as a `DENIED` status with an informational reason.

Applications can also **query entitlements directly** over JMS - checking access to a unit of content independently of retrieving it - which is how a proxy application enforces access control on behalf of its own users. That interface, with the self and proxy patterns, is documented in **[[Entitlements Context|Entitlements-Context]]**.

---

## Administrative and REST access

The API gateway is the control plane - the REST surface that reads state and statistics and controls a few runtime settings (see [[REST API|REST-API]]).

**Today the gateway is open.** There is no authentication on the REST interface; it is secured by **network placement** - bind it to a control or management network and keep it off client-facing networks (see [[Deployment: Basics|Deployment-Basics]] and [[Deployment: Advanced|Deployment-Advanced]]). Do not expose the gateway to untrusted networks.

Access control for the control plane is on the near-term roadmap:

### Planned: API tokens

> **Planned - not yet available.** This describes the intended design; it is preliminary and details will change.

API tokens will authenticate callers of the REST **control plane** - operators, scripts, dashboards, and monitoring. (This is the management plane only; client access to market data is governed by [client authentication](#client-authentication) and [entitlements](#entitlements-authorization), which are a separate world.)

**Using a token.** A caller presents its token as a standard bearer credential on each REST call, and the gateway validates it before serving the request; every endpoint requires one:

```
Authorization: Bearer mft_...
```

**Permissions (scopes).** Most deployments will use just two levels:

- **read-only** (`*:read`) - read all state and statistics, change nothing.
- **full** (`*:*`) - read and control.

For finer control a token can be scoped to a specific area and action - for example, a token allowed only to raise logging levels - with a scope of the form `<api>[.<object>]:<action>`. Scopes derive from the existing API structure, so there is nothing to configure per endpoint.

**Issuing and managing.** Tokens are **operator-issued**, one per person or automation, per cluster. The token value is shown **once** when it is minted and stored only as a hash - it cannot be recovered, only reissued. An operator can only grant a token the access they themselves hold. Tokens carry an expiry; at first, revocation is by expiry.

### Planned: SAML2 single sign-on

> **Planned.**

Initially, tokens are operator-issued. **SAML2 single sign-on** is planned as the way a person logs in to **obtain a token themselves**, through a small **login UI** expected to be hosted by the API Gateway container. Single sign-on also applies to the **[[Dashboard]]**, so the interactive tools and the token-issuing login share one path.

### Planned: TLS / HTTPS

> **Planned.**

REST is plain HTTP today. TLS is planned so that control-plane traffic - and token exchange in particular - is encrypted in transit.

---

## Deployment secrets

The credentials and other secrets a deployment needs - DACS connection settings today, token and SSO configuration in future - are supplied through the deployment's configuration resources and environment variables, and are kept **out of source control**. See [[Configuration: Basics|Configuration-Basics]] and [[Deployment: Basics|Deployment-Basics]].

---

## Where to go next

- [[Entitlements Context|Entitlements-Context]] - the developer interface for entitlement checks (self / proxy).
- [[Configuration: Basics|Configuration-Basics]] - selecting the authentication mode.
- [[Deployment: Basics|Deployment-Basics]] - network placement of the gateway.
- [[REST API|REST-API]] - the control-plane surface these protections apply to.
