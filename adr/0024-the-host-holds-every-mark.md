# 0024. The host holds every high-water mark; the method keeps only its last one in memory

- Status: Proposed
- Date: 2026-11-13

## Context

A method has no database and no store. To collect incrementally it needs to know how
far each endpoint was last collected, and that position has to survive the method
restarting, crashing or being replaced by another instance.

## Decision

- The host holds every endpoint's **high-water mark**, and sends it in the
  assignment ([0023](0023-a-method-is-assigned-its-devices-over-one-stream.md)).
- After a collection, once the sink has acknowledged every event it covers, the
  method sends a `MarkReport`. A mark never covers an event the sink has not
  acknowledged.
- Between collections the method keeps, **in memory only**, the mark its last
  collection reached and collects next from it.
- Any assignment from the host for that endpoint replaces the method's mark, and a
  `MarkRejected` resets it to the host's. A restarted method starts from the host's
  marks.
- Marks collected while the stream was down are reported in the method's next
  `Hello`.

## Rationale

- Holding the last mark in memory lets a method collect incrementally without a store
  of its own, while the host stays the durable copy and wins on every assignment.
- The host applies its own policy before storing a mark (it caps a future event
  timestamp), so a method cannot advance past a failure it would rather not report.
- A mark that ran ahead of acknowledgement would skip events that never arrived.

## Consequences

- A method writes no mark to a file or a database.
- A sidecar outside the host's coordination keeps its own marks; that is outside this
  contract ([0021](0021-a-method-collects-and-decodes.md)).
- Related: [0010](0010-no-host-data-to-plugins.md),
  [0022](0022-method-publishes-to-the-sink-it-is-given.md),
  [0023](0023-a-method-is-assigned-its-devices-over-one-stream.md).
