# 0012. Wire types: Arrow IPC for bulk and tabular, protobuf for structured and small; no language-native serialization

- Status: Proposed
- Date: 2026-06-27

## Context

A host and its plugins exchange committed event batches, report rows, config, control
and report results, and neither end can assume the other shares its runtime. A
language-native serialization on the wire - a dataframe pickle, a language's own
object-graph encoding - would couple the boundary to one runtime and break "one
plugin binary, any conforming host."

## Decision

**No language-native serialization crosses the wire.** Split by payload kind:

- **Bulk and tabular** (committed event batches, report row sets) -> **Apache Arrow
  IPC record batches**.
- **Structured and small** (assignments, marks, config, control, describe, report
  **view-models**) -> **protobuf**.

Each host maps to its native types **after** the boundary.

Ingested events do not cross the plugin connection: a method publishes them to its
sink as `openphase.v1` batches ([0022](0022-method-publishes-to-the-sink-it-is-given.md)).

## Rationale

- Arrow has independent, interoperating implementations that read the **same**
  buffer without conversion, and protobuf is already language-neutral. One plugin
  binary works against any conforming host.
- The wire carries neither a dataframe nor a host's view of one. A report returns a
  protobuf **view-model** plus Arrow **rows**; what a host materializes from those rows
  is its own business.

## Consequences

- Reports return a view-model plus Arrow rows, never a host-native table object
  ([0019](0019-report-view-model-richness.md)).
- Bulk payloads are streamed, never one large message
  ([0013](0013-never-send-max.md)).
- TYPES.md specifies the schemas.
- Related: [0013](0013-never-send-max.md),
  [0019](0019-report-view-model-richness.md),
  [0022](0022-method-publishes-to-the-sink-it-is-given.md).
