# API Token Administration

> **In preparation.** This page will be completed once the token administration interface and its UI are finalized.

Operators issue, grant, and revoke the **API tokens** that authenticate callers of the REST control plane, and users sign in - through **SAML2 single sign-on** - to obtain their own tokens. Both are handled through a token administration interface hosted by the **API Gateway** container.

This page will cover:

- Signing in (single sign-on) and obtaining a token.
- Issuing a token and choosing its scope - read-only (`*:read`), full (`*:*`), or a fine-grained `<api>[.<object>]:<action>` scope.
- Granting within the subset of access an operator holds, and setting an expiry.
- Revoking and reissuing a token.

For the concepts - what tokens are, how scopes work, and how a token authenticates a REST call - see **[[Security & Entitlements|Security]]**.

**Audience:** Operator.
