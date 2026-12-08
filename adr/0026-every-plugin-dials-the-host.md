# 0026. Every plugin dials the host; who starts it is a deployment choice

- Status: Proposed
- Date: 2026-12-07

## Context

[0002](0002-freeze-wire-protocol.md) chose `go-plugin`'s wire protocol: the host
starts each plugin as a subprocess, reads a handshake line from its stdout, and calls
the gRPC service the plugin serves. That works only when the host starts the plugin.

TSIGMA's poller is started by the operator as its own application, one per controller
type. It dials the host, authenticates with a token, and keeps one stream open over
which it is given its controllers and reports how far it has collected. Vendors write
pollers for their own controller types, and they need to build them from this
contract alone.

The other plugin kinds - metric, notify, auth, storage - can be deployed either way
too: beside the host on one machine, or as their own services elsewhere.

## Decision

**A plugin always dials the host.** The connection is the same however the plugin is
started; only who starts it differs.

- **Started by the operator:** the plugin is configured with the host's address and its
  token, and dials the host.
- **Started by the host:** the host starts the process and passes the address to dial
  and a one-time token in the plugin's environment. The plugin dials back exactly as an
  operator-started one does.

The host serves each subsystem's service, and plugins are its clients. A plugin's
identity, and what it may do, come from the token it authenticated with, never from a
message field. An unknown token is refused as unauthenticated; a known token not
allowed to act as that kind of plugin is refused as permission denied.

No plugin serves a port, prints a handshake, or uses `go-plugin`'s broker. Each
subsystem keeps its own service and messages, versioned per subsystem
([0004](0004-per-subsystem-versioning.md)).

Supersedes [0002](0002-freeze-wire-protocol.md).

## Rationale

- One connection model serves both deployments. A plugin is built once and runs
  beside the host or on its own, and the host serves every plugin the same way.
- Only the host listens. A plugin opens no port, so it can run where nothing can
  reach it, behind NAT or in another network, as long as it can reach the host.
- The open connection is the liveness signal. A plugin that dies is noticed when its
  connection drops, and the host never has to find, start, or supervise a process it
  did not start.
- It is how TSIGMA's poller already works; making it the rule for every plugin keeps
  one model, not two.

## Consequences

- PROTOCOL.md is rewritten for the dial-in model: address and token, authentication,
  liveness, shutdown, version negotiation, and the message size invariant. The trust
  posture section stands.
- Each subsystem's service is defined host-served. The method subsystem
  takes the poller's coordination stream ([0027](0027-the-method-dials-the-host-and-is-assigned-its-devices.md)).
- The host's consume-side broker services ([0006](0006-broker-consume-side-data-plane.md))
  become ordinary host-served calls on the plugin's own connection.
- The vendored `go-plugin` protos are removed, and `VERSION` pins no wire-protocol
  version.
- On acceptance this record amends [0004](0004-per-subsystem-versioning.md) (there is
  no handshake version; each subsystem is versioned by its package),
  [0005](0005-multi-contract-binaries-stay-separate.md) (a binary implementing several
  subsystems dials each subsystem's service),
  [0006](0006-broker-consume-side-data-plane.md) (host data services are called on the
  plugin's own connection, not through `go-plugin`'s broker) and
  [0019](0019-buf-as-verification-toolchain.md) (there are no vendored protos to exclude
  from lint).
- Open: the environment variable names and token format for host-started plugins;
  whether each subsystem uses one long-lived stream or several calls; how graceful
  shutdown is signalled; TLS and credential requirements for plugins that run on other
  machines.
- Related: [0004](0004-per-subsystem-versioning.md),
  [0006](0006-broker-consume-side-data-plane.md),
  [0007](0007-trust-tiers.md),
  [0020](0020-poller-and-decoder-are-one-component.md).
