# 0015. Validation is core, never a wire plugin

- Status: Proposed
- Date: 2026-06-27

## Context

Validation shares the registry shape of the wire subsystems, so it is easy to list
"validators" among the plugins. But the validate-and-flag spine is the host's
poison-aware integrity guarantee, and the host is accountable for it.

## Decision

Validation is **core**: in-process first-party code in the host, with **no gRPC
contract in this artifact**. Two systems, both core:

1. the **post-ingest layer pipeline** (the `Validator` interface - schema and range,
   plus future ML layers), and
2. the **ingest-time integrity program** (temporal integrity, MAC identity,
   config-phase drift, clock-health trending).

Both run where the host consumes published events
([0014](0014-integrity-spine-ownership.md)). `validator` is not a wire subsystem: it
gets no `.proto` and loads no binary.

## Rationale

Exposing validation across the plugin boundary would let a third party omit or
override the checks the host is accountable for; a pass-everything validator defeats
the poison-aware thesis. The integrity guarantee is "the host validates against
references the plugin does not hold" ([0014](0014-integrity-spine-ownership.md)), not
"a plugin validates."

## Consequences

- The five wire subsystems carry `.proto` contracts; validation does not.
- Any custom validators are first-party and host-supervised, never untrusted vendor
  binaries.
- Related: [0008](0008-per-subsystem-contract-set.md), [0011](0011-trust-tiers.md),
  [0014](0014-integrity-spine-ownership.md).
