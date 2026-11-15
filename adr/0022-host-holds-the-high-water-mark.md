# 0022. The host holds each endpoint's high-water mark; the method returns it

- Status: Accepted
- Date: 2026-11-13

## Context

A method has no database access. It loaded and saved its checkpoint by calling
back into host broker services
([0006](0006-broker-consume-side-data-plane.md)).

## Decision

The host passes each endpoint's last **high-water mark** in the request, and the
method returns the new one: per endpoint as a `PollResponse`, or as a
`HighWaterMarkUpdate` on the `Listen` stream. The method keeps no copy.

A returned mark covers only events the sink has acknowledged.

## Rationale

- The method needs its mark only at the start of a collection and produces a new
  one only at the end. Carrying it in and out of the call needs no callback.
- The host applies its own policy before storing a mark (it caps a future
  event timestamp), so a method cannot advance past a failure it would rather
  not report.
- A mark that ran ahead of acknowledgement would skip events that never
  arrived.

## Consequences

- `CheckpointService` is removed.
- A sidecar keeps its own marks; that is outside the contract
  ([0020](0020-poller-and-decoder-are-one-component.md)).
- Related: [0006](0006-broker-consume-side-data-plane.md),
  [0020](0020-poller-and-decoder-are-one-component.md),
  [0021](0021-method-publishes-to-the-sink-it-is-given.md).
