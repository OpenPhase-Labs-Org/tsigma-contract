# Wire-Type Conventions

**No language-native serialization ever crosses the wire** - no dataframe
pickle, no language's own object-graph encoding. Each host maps to its native
types **after** the boundary. This is what makes one plugin binary work against
any conforming host, and it settles the "native table object vs view-model"
question: the wire carries neither - it carries Arrow or protobuf, and each host
builds its own shape from that.

## The split

| Payload kind | Wire form | Examples |
|--------------|-----------|----------|
| **Bulk / tabular** | **Apache Arrow record batches**, server-streamed (each with a declared Arrow schema) | dataset rows, report row sets |
| **Structured / small** | **protobuf** message | config, control, describe/health, endpoints and high-water marks, report **view-models** |

Bulk payloads are **streamed as a sequence of Arrow record batches**, never a
single blob - so no message approaches the gRPC cap and neither side buffers a
whole file/result in memory (see PROTOCOL.md "Message size invariant").

Arrow has independent, interoperating implementations that read the **same**
buffer without conversion, and protobuf is already language-neutral. After the
boundary a host may materialize a batch into a dataframe, a slice of structs, or
anything else - that mapping is the host's private business and never appears on
the wire.

## Ingested events

Ingested events do not cross a method's plugin connection. A method publishes them to
the sink its request names (ADR-0021), as `openphase.v1` batches with event
times already converted to UTC using the endpoint's `source_timezone`. There is
therefore no Arrow event schema and no time-semantics key in this contract.

A method publishes only `event_time / event_code / event_param` per event, plus
provenance. The **host** attaches identity and integrity metadata when it
consumes them; this row is **not** a plugin output, shown here so the event shape
is unambiguous:

`controller_event_log( signal_id, event_time TIMESTAMPTZ, event_code, event_param,
device_id, validation_metadata JSONB )`. `signal_id` / `device_id` /
`validation_metadata` are host-resolved on consume (signal lookup,
validate-and-flag), never supplied by the method (ADR-0010).

## Committed events

Committed events are what a metric plugin receives (ADR-0023): the events as the
host stored them, streamed after each commit as an Arrow IPC stream inside
`CommittedBatch.events_arrow_ipc`. One row per event:

| Column | Arrow type | Notes |
|--------|------------|-------|
| `signal_id` | utf8 | The intersection the event belongs to, from the subject it arrived on. |
| `event_time` | timestamp[us], UTC | As observed; never adjusted. |
| `event_code` | uint32 | As observed. |
| `event_param` | uint32 | As observed. |
| `sequence` | nullable uint64 | The intersection's event sequence; null when the producer gave none. |
| `time_flag` | nullable utf8 | Set when the host flagged the event's time; null otherwise. |

A plugin keys idempotent writes on all of `(signal_id, sequence, event_time,
event_code, event_param)`, since it may see a batch more than once. `sequence`
alone is not the key. A null `sequence` matches a null `sequence`.

The same schema is the input of a browser-side metric module (ADR-0024), so a
calculation shared by a plugin and a module reads one shape.

## Report view-models

Report results, returned by `MetricService.Generate` (ADR-0025), cross the wire
as **protobuf view-model messages** (structured),
optionally accompanied by an **Arrow** payload for bulk row data. Never a
host-native table object on the wire. Each host renders the view-model with its
own UI layer.

## Presence and nullability

How a host represents these in its own types is its business; what the contract
pins is the **distinction each one carries**, which an implementation must not
flatten away.

| Contract form | What it means |
|---------------|---------------|
| `google.protobuf.Timestamp`, message presence | Unset = **absent**, distinct from the zero instant. |
| Arrow `timestamp[us]` | Absolute UTC. |
| Arrow nullable `int32` / `float64` | Null = **not reported**, distinct from `0`. |
| protobuf scalar | No presence. A zero value and an unset field are indistinguishable - do not use a bare scalar where "absent" must be expressible. |
| Arrow record batch | An ordered row set with a declared schema; the batch boundary is a transport artifact and carries no meaning. |

## Resolved

- **Decoder output form, and naive-vs-UTC encoding -> no longer on this wire.**
  Both were settled for a decoder that returned Arrow batches to the host
  (ADR-0012, ADR-0013). A method now publishes UTC `openphase.v1` batches to its
  sink (ADR-0021), and both records are superseded.
