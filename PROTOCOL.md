# Plugin Wire Protocol

> **Status: draft** ([ADR-0007](adr/0007-every-plugin-dials-the-host.md), proposed).
> Nothing uses this contract yet, and it changes in place. `tsigma.method.v1`,
> `tsigma.metric.v1` and `tsigma.notify.v1` are written to this protocol; the auth and
> storage services are still to be written to it.
> Items marked **[DESIGN-CHECK]** are open and are not to be picked by an implementer.

Every TSIGMA plugin **dials the host**. The host listens and serves each subsystem's
service; the plugin is a gRPC client. The connection is the same however the plugin's
process is started - by the operator, or by the host - so a plugin is built once and
runs either way.

## 1. Starting a plugin and reaching the host

A plugin needs two things: the host's address and its token.

- **Started by the operator** (its own service, container, or machine): both come from
  the plugin's own configuration.
- **Started by the host** (beside it on one machine): the host starts the process and
  passes both in its environment, with a token issued for that one process.

> **[DESIGN-CHECK] Environment for host-started plugins.** The variable names (for
> example `TSIGMA_HOST_ADDRESS` and `TSIGMA_PLUGIN_TOKEN`), the token's format, and
> whether a host-started plugin dials a loopback TCP port or a unix socket are open.

The plugin dials the address with gRPC over HTTP/2. It opens no listening port of its
own.

## 2. Authentication and identity

Every call carries the token in the call metadata as `authorization: Bearer <token>`.
The host maps the token to the plugin's identity and to what it may do: which subsystem
it may call and, for a method, which instance it is and which method id it has. The plugin's identity never comes
from a message field; a method's `Hello.method_id` is checked against the token, never
trusted on its own.

- An unknown or missing token: the call fails with `UNAUTHENTICATED`.
- A known token not allowed to call that subsystem, or (for a method) bound to a method
  id other than the one its `Hello` sends: the call fails with `PERMISSION_DENIED`.

The token never appears in logs, in errors returned to the plugin, or in anything the
plugin publishes.

### Transport security

Whether a connection is encrypted is a property of the deployment; both ends learn it
from their own configuration. A plugin on the host's own machine may dial loopback. A
plugin that reaches the host across a network SHOULD use TLS, since its token and the
device credentials the host sends it travel on the connection.

> **[DESIGN-CHECK] Remote plugins.** Whether TLS is required (MUST) for a non-loopback
> host address, and whether mutual TLS replaces or adds to the bearer token, are open.

## 3. Liveness

A plugin keeps a long-lived stream open to its subsystem's service. The open stream is
its liveness: the host notices a plugin that is gone when its stream drops, not on a
timer, and a plugin that dies takes only its own process down. The host gives a dropped
plugin a grace period before it moves that plugin's work elsewhere. A plugin whose
stream drops reconnects, with backoff.

> **[DESIGN-CHECK] Stream shape per subsystem.** Whether every subsystem uses one
> long-lived bidirectional stream (as `tsigma.method.v1` does) or a liveness stream plus
> ordinary calls is open, per subsystem.

## 4. Shutdown

> **[DESIGN-CHECK] Graceful shutdown.** How the host asks a plugin to finish its work and
> stop (a message on its stream, or ending the stream with a status), and how a
> host-started plugin is stopped if it does not, are open. A plugin that is stopped
> loses nothing it has not reported: the host keeps every high-water mark and moves the
> plugin's work after the grace period.

## 5. Versions

- **Wire protocol.** The connection carries no version of its own. A plugin dials the
  host and calls its subsystem's service.
- **Subsystem contracts.** Each subsystem's `.proto` package is independently versioned
  ([ADR-0009](adr/0009-per-subsystem-versioning.md)). The package a plugin calls is the
  contract version it speaks. The host serves the versions it supports; a call to one it
  does not serve fails with `UNIMPLEMENTED`.

Within a subsystem major, message evolution is additive: add fields, never renumber or
repurpose a tag.

## Message size invariant

**No message approaches the gRPC maximum, and the limit is never raised.** Anything that
carries file bytes or rows is streamed in bounded chunks or Arrow record batches, sized
well under the cap. Ingested events do not cross the plugin connection at all: a method
publishes them to its sink
([ADR-0022](adr/0022-method-publishes-to-the-sink-it-is-given.md)).

## 6. Trust posture (uniform boundary, non-uniform posture)

The boundary (this protocol) is identical for every subsystem. The **trust
posture** is not (each `.proto` preamble in `proto/` states its own):

- **Untrusted-vendor-OK:** method (poller/listener, with its decoder) and
  notification. Contained by host-mediated data access (crash-isolated process +
  no DB credentials): a method reaches only what the host assigns it - its
  endpoints, its sink, its high-water marks. An arbitrary vendor binary is
  therefore safe to load.
- **Contained by what it owns:** metric. A metric plugin, and the reports it
  serves, reaches only the events it declared and its own namespace (ADR-0011).
- **Privileged - first-party or DOT-sanctioned only:** auth and storage. These are
  trust *roots* mediation cannot contain (auth **asserts identity**; storage
  **holds the data**).
- **Validation - host core, never a wire plugin (settled).** Both validation
  systems are in-process first-party code, never loaded from the plugin dir, with
  **no gRPC contract in this artifact**: (1) the post-ingest layer pipeline (the
  `Validator` interface - schema/range plus future ML layers) and (2) the
  ingest-time integrity program (temporal integrity, MAC-identity, config-phase
  drift, clock-health). They are the host's poison-aware integrity guarantee:
  exposing them across the plugin boundary would let a third party omit or
  override the checks the host is accountable for. `validator` shares the
  registry *shape* of the wire subsystems but is **not** one of them - it gets no
  `.proto`.

**The privileged tier must be enforced by a host-side gate, not by "should."** The
gate is the token: a token authorizes the subsystems its holder may call, and no
plugin can call `auth` or `storage` without a token the operator issued for it. A
trust root protected only by operator discipline is not protected.

> **[DESIGN-CHECK] Privileged-tier enforcement mechanism - open (under
> deliberation).** The *requirement* (a host-side gate) is fixed; the *mechanism*
> is not, and it is complicated by **who operates the deployment** - a
> controller-unit vendor, a third-party integrator, or a DOT/Agency itself - since
> each implies a different trust anchor for "who may authorize an `auth`/`storage`
> token." Options in play: signed plugins (whose publisher key - OpenPhase
> first-party, a DOT-sanctioned signer, the integrator?), an operator allowlist
> (hash/identity keyed to permitted subsystem), or an explicit per-binary approval
> at registration - possibly differing by operator type. More urgent than the
> deferred vendor-licensing/sandboxing questions because it guards the identity and
> data trust roots.

## Host data services

What a plugin needs from the host - an auth provider's session, provisioning and
audit callbacks, for example - it calls on the same connection, as ordinary
host-served calls ([ADR-0010](adr/0010-no-host-data-to-plugins.md)). They take typed
keys and typed facts, never a query
([ADR-0016](adr/0016-no-query-crosses-to-a-plugin.md)).
