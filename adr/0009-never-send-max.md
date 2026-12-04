# 0009. never-send-max: batch/stream, never raise the gRPC cap

- Status: Accepted
- Date: 2026-06-27
- Amended: 2026-11-13 - decode and persist leave the plugin connection ([0020](0020-poller-and-decoder-are-one-component.md), [0021](0021-method-publishes-to-the-sink-it-is-given.md))

## Context

gRPC has a default maximum message size (~4 MB). Decoders and ingestion methods
must handle uploaded files - a multi-day controller log easily exceeds that - and
reports can return large row sets. Raising the cap is a deployment-breaking
ceiling that simply moves with the data size.

## Decision

**No message approaches the gRPC cap, and the cap is never raised.** Any RPC that
carries a file/byte payload or returns rows **streams** instead:

- File-bearing inputs are **client-streamed** as bounded byte chunks.
- Row / event-returning outputs are **server-streamed** as bounded Apache Arrow
  record batches.
- Stateful payloads (a decoder needs the header before the body) are handled by
  the plugin stream-parsing its input; the host does not pre-chunk semantically.

## Rationale

Streaming bounds memory on both sides and removes the cap as a failure mode. A
decoder running on an uploaded file cannot fit it in one message, and raising the
limit just defers the break to the next larger file.

## Amendment (2026-11-13): event payloads leave the plugin connection

The rule stands. A method now decodes and publishes to its sink
([0020](0020-poller-and-decoder-are-one-component.md), [0021](0021-method-publishes-to-the-sink-it-is-given.md)), so no file bytes and no events cross the plugin
connection for ingestion. What remains on it is structured protobuf.

## Consequences

- `MethodService.Poll` server-streams one result per endpoint, so its response
  never grows with the endpoint list.
- Metric `Generate` server-streams a report's rows as Arrow batches.
- Related: [0008](0008-wire-types-arrow-protobuf.md), [0021](0021-method-publishes-to-the-sink-it-is-given.md).
