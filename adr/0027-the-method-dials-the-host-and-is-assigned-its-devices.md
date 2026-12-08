# 0027. A method dials the host and is assigned its devices over one stream

- Status: Proposed
- Date: 2026-12-07

## Context

[0020](0020-poller-and-decoder-are-one-component.md) and
[0022](0022-host-holds-the-high-water-mark.md) have the host call the method: `Poll`
once per cycle with an endpoint list, returning a new high-water mark per endpoint, or
`Listen` once, streaming mark updates back.

Every plugin now dials the host ([0026](0026-every-plugin-dials-the-host.md)). TSIGMA's
poller already works that way: it is a separate application, one per controller type,
that opens one stream to the host, is given its controllers and where to publish, polls
each one on its own schedule, and reports how far it got. Vendors write methods for
their own device types and need that stream in this contract, not in TSIGMA's source.

## Decision

The method subsystem's service is `MethodService` in `tsigma.method.v1`, served by the
host.
A method dials it and keeps one `Connect` stream open.

- **Identity and type.** The token the method authenticated with names it and binds it to
  one device type. The host assigns it only devices of that type, so a device never
  reaches a method that cannot decode it, whoever wrote the method.
- **Down the stream:** one `FullAssignment` - the method's endpoints and the sink it
  publishes to - then an `AssignmentChange` whenever that changes, and a `MarkRejected`
  for any report the host did not apply. An endpoint carries its complete config: its
  device type's defaults with the device's own settings on top.
- **Up the stream:** `Hello` first, describing the method and carrying any marks it held
  back; a `MarkReport` once the sink has acknowledged a collection's events; a
  `CollectFailure` for a collection that failed.
- **Scheduling** is the method's: a polling method collects each endpoint every
  `poll_interval` on its own clock. A listener or watcher keeps its receiver open for its
  assigned endpoints.
- **Marks.** The host holds every mark. Between collections the method keeps, in memory
  only, the mark its last collection reached and collects next from it; an assignment
  from the host replaces it, and a `MarkRejected` resets it to the host's. A restarted
  method starts from the host's marks.
- The service has no `Describe`, `HealthCheck`, `Poll` or `Listen`: `Hello` describes the
  method, and the open stream is its liveness.

On acceptance this record amends [0020](0020-poller-and-decoder-are-one-component.md)
(a host-coordinated method dials the host rather than being run by it),
[0021](0021-method-publishes-to-the-sink-it-is-given.md) (the sink is named in the
`FullAssignment`, not in each `Poll` or `Listen` request) and
[0022](0022-host-holds-the-high-water-mark.md) (the method keeps the mark its last
collection reached in memory and collects next from it).

## Rationale

- An open stream pushes changes as they happen and shows liveness; a method that stops is
  noticed when its stream drops, not at the next poll cycle.
- A method that schedules its own collections needs no call per cycle, so the host's load
  does not grow with how often devices are polled.
- Holding the last mark in memory lets a method collect incrementally without a store of
  its own, while the host stays the durable copy and wins on every assignment.
- Binding the device type to the token, not to anything the method says, keeps a
  misconfigured or hostile method from being handed devices it should not see.

## Consequences

- A vendor builds a method from this contract alone: the `.proto`, the sink conventions in
  its comments, and PROTOCOL.md.
- TSIGMA generates its method coordination from `tsigma.method.v1` instead of keeping its
  own copy.
- Open questions are `[DESIGN-CHECK]`s in `method.proto`: listener readiness, subject
  assignment, file-header facts, and the host sink's transport.
- Related: [0004](0004-per-subsystem-versioning.md),
  [0007](0007-trust-tiers.md),
  [0026](0026-every-plugin-dials-the-host.md).
