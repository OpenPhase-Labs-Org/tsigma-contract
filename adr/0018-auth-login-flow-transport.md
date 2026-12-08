# 0018. Auth login-flow transport over the gRPC wire (HTTP-over-gRPC)

- Status: Proposed (leaning shape a)
- Date: 2026-06-27

## Context

An auth provider owns a login flow that is inherently **HTTP-shaped**: a local form
post (`POST /login`), and for OIDC a redirect out to the identity provider
(`GET /oidc/login`) plus the callback it returns the browser to
(`GET /oidc/callback`). These are browser-facing routes, mounted by the host under
`/api/v1/auth/`. The plugin connection is **gRPC**, and the provider is a separate
process, so the host cannot simply mount the provider's routes.

## Decision

**Proposed - leaning shape (a)**, a generic HTTP tunnel:
`HandleHttp(HandleHttpRequest) -> HandleHttpResponse`. The host forwards the browser
request (method, path, query, headers, body) for any route under `/api/v1/auth/`,
and the provider returns status, headers and body, plus the resolved `Principal` on
success. The host still mints the session (`SessionService`) and owns `Set-Cookie`.

Two alternatives are kept as flagged drafts:

- **(b)** semantic per-step RPCs (`BeginLogin` / `CompleteLogin`) with the host owning
  the routes - cleaner, but it **moves route ownership** from the provider to the
  host, which changes the boundary rather than choosing a transport for it.
- **(c)** the provider listens on its own address and the host reverse-proxies -
  closest to a native HTTP handler, but the provider would serve a port, which the
  plugin connection does not allow ([0007](0007-every-plugin-dials-the-host.md)).

## Rationale

Shape (a) keeps route ownership with the provider, which is what makes an auth
provider replaceable: a provider that brings its own login flow can be swapped in
without the host learning that flow's steps. (b) would require the host to model
every provider's flow. Under (a), the host-served callbacks (session, provisioning,
audit) are needed, and the provider validates CSRF through the host.

## Consequences

- `HandleHttp`, `HandleHttpRequest` and `HandleHttpResponse` are provisionally
  **active** in `auth.proto`; shapes (b) and (c) are kept as flagged drafts.
- To be confirmed or revised while a host implements it.
- Related: [0010](0010-no-host-data-to-plugins.md), [0011](0011-trust-tiers.md).
