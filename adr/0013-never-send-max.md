# 0013. never-send-max: batch and stream, never raise the gRPC cap

- Status: Proposed
- Date: 2026-06-27

## Context

gRPC has a default maximum message size (about 4 MB). Committed event batches and
report row sets can be far larger. Raising the cap is a deployment-breaking ceiling
that simply moves with the data size.

## Decision

**No message approaches the gRPC cap, and the cap is never raised.** Anything that
carries bytes or rows is **streamed** in bounded chunks or bounded Apache Arrow record
batches, sized well under the cap.

## Rationale

Streaming bounds memory on both sides and removes the cap as a failure mode. Raising
the limit just defers the break to the next larger payload.

## Consequences

- A method's stream carries only small structured messages; its assignments change by
  delta, so no message grows with the whole fleet. Its events go to its sink, not
  the plugin connection ([0022](0022-method-publishes-to-the-sink-it-is-given.md)).
- Committed batches to a metric plugin and a report's rows in a `GenerateReply` are
  streamed as bounded Arrow batches.
- An RPC added later that could carry an unbounded payload streams.
- Related: [0012](0012-wire-types-arrow-protobuf.md),
  [0022](0022-method-publishes-to-the-sink-it-is-given.md).
