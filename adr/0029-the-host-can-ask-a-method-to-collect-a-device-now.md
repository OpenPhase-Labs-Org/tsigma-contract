# 0029. The host can ask a polling method to collect one device now

- Status: Proposed
- Date: 2026-12-17

## Context

A polling method collects each device on its own clock, every `poll_interval`
(ADR-0023). An operator sometimes needs data sooner: right after fixing a
controller's network, while checking a new signal's configuration, or when an
integration asks for fresh data before running a report. Waiting up to a whole
interval, often 5 to 15 minutes, gets in the way of that work. The host already holds
the one stream to the instance that collects the device, so it can pass the request
on.

## Decision

**The host sends `CollectNow { device_id }` to the instance that holds the device.
The method collects that device once, as soon as it can, and reports the result as
usual.**

- `ConnectResponse.collect_now` carries the request. The host sends it only to the
  instance the device is assigned to.
- A POLLING method starts one collection of the device from the mark it holds, when a
  collection slot is free. If a collection of that device is already running, that
  collection answers the request, and no second one starts.
- The result is the ordinary `MarkReport` or `CollectFailure`. There is no separate
  reply.
- The schedule is unchanged. The next scheduled collection runs at its usual time.
- A method ignores `CollectNow` for a device it is not assigned. A LISTENER or
  EVENT_DRIVEN method ignores every `CollectNow`.

## Rationale

- One stream already reaches the right instance. A second channel into the method
  would need its own authentication and routing.
- The existing reports already say what happened to a collection. A separate reply
  would repeat them.
- Never running two collections of one device keeps the method's single in-memory
  mark per device correct (ADR-0024).
- Keeping the schedule unchanged keeps the load across devices even (ADR-0023).

## Consequences

- The caller learns the result by watching the device's mark or failures, not from
  the request itself.
- A request sent while the device's instance is disconnected is lost. The host
  reports that to its caller instead of queueing it.
- A method that does not handle `collect_now` ignores it, as protobuf ignores an
  unknown oneof case, and keeps collecting on schedule.
