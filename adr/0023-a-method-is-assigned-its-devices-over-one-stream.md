# 0023. A method dials the host and is assigned its devices over one stream

- Status: Proposed
- Date: 2026-12-07

## Context

A method dials the host ([0007](0007-every-plugin-dials-the-host.md)). It needs to
learn which devices it collects, with each one's full settings, where to publish, and
how far each was last collected; and the host needs to learn how far it got. A method
serves one kind of device, runs as many instances as collection needs, and vendors
write methods for their own devices from this contract alone.

## Decision

The method subsystem's service is `MethodService` in `tsigma.method.v1`, served by the
host. A method dials it and keeps one `Connect` stream open.

- **Settings.** A method takes three settings from the operator, by environment
  variable, config file or command-line flag: the host address, its token and its
  method id. The method id is a plain string the operator chooses, such as
  `maxtime_v1`, not one fixed by the method's author.
- **Identity.** Each running instance has its own token, which names that instance and
  binds it to one method id. The instances of one method share its method id and differ
  by token. The method sends its method id in `Hello`, and the host ends the stream
  with `PERMISSION_DENIED` when it is not the token's.
- **Which devices.** Each method id serves one kind of device. A device takes its
  kind's method id unless the operator gives that device another, for example a few
  controllers on a newer API version. The host spreads the devices of a method id
  across that method's connected instances, and assigns an instance only devices whose
  method id is its own, so a device never reaches a method that cannot decode it,
  whoever wrote the method.
- **Down the stream:** one `FullAssignment` - the method's endpoints and the sink it
  publishes to - then an `AssignmentChange` whenever that changes, and a
  `MarkRejected` for any report the host did not apply. An endpoint carries its
  complete config: the defaults for its kind of device with its own settings on top.
- **Up the stream:** `Hello` first, carrying the method id, describing the method and
  carrying any marks it held back; a `MarkReport` once the sink has acknowledged a collection's events; a
  `CollectFailure` for a collection that failed.
- **Scheduling** is the method's: a polling method collects each endpoint every
  `poll_interval` on its own clock. A listener keeps its receiver open for its
  assigned endpoints.
- **Liveness** is the open stream. While the stream is down, the method keeps
  collecting its last assignment.

The service has no `Describe`, `HealthCheck`, `Poll` or `Listen`: `Hello` describes
the method, and the open stream is its liveness.

## Rationale

- An open stream pushes changes as they happen and shows liveness; a method that stops
  is noticed when its stream drops.
- A method that schedules its own collections needs no call per cycle, so the host's
  load does not grow with how often devices are polled.
- Binding the method id to the token keeps a misconfigured or hostile method from being
  handed devices it should not see. Checking the id the method sends against it catches
  a token issued for the wrong method when the stream opens, not as a run of failed
  collections.
- An operator-set method id needs no naming rule across vendors: the operator resolves
  any clash.
- A token per instance lets the operator revoke one instance without the others, and
  lets the host tell instances of one method apart to balance and fail over between
  them.
- Most devices of a kind share one method; a per-device method id covers a few devices
  that need a different one without a new kind of device.
- Assignments change by delta, so no message grows with the whole fleet
  ([0013](0013-never-send-max.md)).

## Consequences

- A vendor builds a method from this contract alone: `method.proto`, the sink
  conventions in its comments, PROTOCOL.md and AUTHORING.md.
- A host generates its method coordination from `tsigma.method.v1`.
- Marks are [0024](0024-the-host-holds-every-mark.md).
- Open: listener readiness is a `[DESIGN-CHECK]` in `method.proto`.
- Related: [0007](0007-every-plugin-dials-the-host.md), [0011](0011-trust-tiers.md),
  [0021](0021-a-method-collects-and-decodes.md),
  [0022](0022-method-publishes-to-the-sink-it-is-given.md).
