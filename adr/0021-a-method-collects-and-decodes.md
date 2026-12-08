# 0021. A method collects and decodes as one component; there is no decoder subsystem

- Status: Proposed
- Date: 2026-11-13

## Context

Each controller format has exactly one way it is decoded. Whatever collects that
format - by polling the controller, listening for it to send, or reading uploaded
files - therefore needs exactly one decoder, and a sidecar beside a controller is
already a collector and its decoder in one process.

## Decision

A **method** collects **and** decodes. It is one component per controller format, and
there is no `decoder` subsystem.

- A **polling** method queries its endpoints; a **listener** waits for its endpoints
  to send. Both are the same kind of component.
- An uploaded or backfilled file is decoded by a method that reads files.
- The same component runs coordinated by the host
  ([0023](0023-a-method-is-assigned-its-devices-over-one-stream.md)) or as a sidecar
  outside the host's coordination. A sidecar keeps its own endpoint list and marks;
  that is outside this contract.

## Rationale

- With one decoder per format, a separate decoder buys no reuse and costs a hop: raw
  bytes would go to the host only to be handed to the one decoder that can read them.
- A coordinated method and a sidecar are one build, not two.

## Consequences

- There is no `proto/tsigma/decoder/`. The wire subsystems are five
  ([0008](0008-per-subsystem-contract-set.md)).
- A method calls no host data service: no raw-bytes persist path, no decoder
  resolution, no checkpoint or device-list service
  ([0010](0010-no-host-data-to-plugins.md)).
- Where decoded events go is [0022](0022-method-publishes-to-the-sink-it-is-given.md);
  how a method gets its devices is
  [0023](0023-a-method-is-assigned-its-devices-over-one-stream.md); how far it has
  collected is [0024](0024-the-host-holds-every-mark.md).
- Validation stays host core and runs where the host consumes the events
  ([0014](0014-integrity-spine-ownership.md), [0015](0015-validation-is-core.md)).
- Related: [0008](0008-per-subsystem-contract-set.md),
  [0014](0014-integrity-spine-ownership.md).
