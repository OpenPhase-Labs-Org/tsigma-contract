# 0007. Every plugin dials the host; who starts it is a deployment choice

- Status: Proposed
- Date: 2026-12-07

## Context

The contract needs one plugin connection that every host serves and every plugin
uses, written down so that any gRPC stack can implement it.

Plugins are deployed two ways. Some run beside the host on one machine, and the host
may start them. Others run as their own services elsewhere, started by the operator:
a poller is its own application, one per controller type. A plugin should be built
once and work either way.

## Decision

**A plugin always dials the host.** The connection is the same however the plugin is
started; only who starts it differs.

- **Started by the operator:** the plugin is configured with the host's address and
  its token, and dials the host.
- **Started by the host:** the host starts the process and passes the address to dial
  and a one-time token in the plugin's environment. The plugin dials back exactly as
  an operator-started one does.

The host serves each subsystem's gRPC service, and plugins are its clients. A
plugin's identity, and what it may do, come from the token it authenticated with,
never from a message field. An unknown token is refused as `UNAUTHENTICATED`; a known
token not allowed to act as that kind of plugin is refused as `PERMISSION_DENIED`.

No plugin serves a port or prints a handshake. PROTOCOL.md is the normative spec of
the connection; it is the authority, and any gRPC stack implements it.

## Rationale

- One connection model serves both deployments. A plugin is built once and runs
  beside the host or on its own, and the host serves every plugin the same way.
- Only the host listens. A plugin opens no port, so it can run where nothing can
  reach it, behind NAT or in another network, as long as it can reach the host.
- The open connection is the liveness signal. A plugin that dies is noticed when its
  connection drops, and the host never has to find, start or supervise a process it
  did not start.
- A spec owned by the contract, rather than a library's behaviour, is something every
  language can implement and nothing upstream can change underneath it.

## Consequences

- PROTOCOL.md specifies the address and token, authentication, liveness, shutdown,
  versions, the message size invariant and the trust posture.
- Each subsystem's service is defined host-served. The method subsystem's is
  [0023](0023-a-method-is-assigned-its-devices-over-one-stream.md).
- Host data services are ordinary host-served calls on the plugin's own connection
  ([0010](0010-no-host-data-to-plugins.md)).
- A binary implementing several subsystems dials each subsystem's service.
- Open: the environment variable names and token format for host-started plugins;
  whether each subsystem uses one long-lived stream or several calls; how graceful
  shutdown is signalled; TLS and credential requirements for plugins that run on
  other machines.
- Related: [0006](0006-one-shared-contract-owned-and-published.md),
  [0009](0009-per-subsystem-versioning.md), [0011](0011-trust-tiers.md).
