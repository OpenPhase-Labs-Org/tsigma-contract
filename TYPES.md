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
the sink its request names (ADR-0022), as `openphase.v1` batches with event
times already converted to UTC using the endpoint's `source_timezone`. There is
therefore no Arrow event schema and no time-semantics key in this contract.

A method publishes only `event_time / event_code / event_param` and the
intersection's `sequence` per event, plus provenance. The **host** attaches
identity and its time finding when it consumes them; this row is **not** a plugin
output, shown here so the event shape is unambiguous. The host stores each event as
one row with the same columns as a committed event (below):

`ihr_event( signal_id, event_time, event_code, event_param, sequence, time_flag )`.
`signal_id` comes from the subject the batch arrived on and `time_flag` from the
host's time check; neither is supplied by the method (ADR-0014).

## Committed events

Committed events are what a metric plugin receives (ADR-0025): the events as the
host stored them, streamed after each commit as an Arrow IPC stream inside
`CommittedBatch.events_arrow_ipc`. One row per event:

| Column | Arrow type | Notes |
|--------|------------|-------|
| `signal_id` | utf8 | The intersection the event belongs to, from the subject it arrived on. |
| `event_time` | timestamp[us], UTC | As observed; never adjusted. |
| `event_code` | uint32 | As observed. |
| `event_param` | uint32 | As observed. |
| `sequence` | uint64 | The intersection's event sequence, as the producer set it. |
| `time_flag` | nullable utf8 | Set when the host flagged the event's time; null otherwise. |

A plugin keys idempotent writes on all of `(signal_id, sequence, event_time,
event_code, event_param)`, since it may see a batch more than once. `sequence`
alone is not the key.

The same schema is the input of a browser-side metric module (ADR-0026), so a
calculation shared by a plugin and a module reads one shape.

## Committed speed readings

A `CommittedBatch` whose `scope` is `DEVICE_SCOPE_SENSOR` carries speed readings
(`sensor.v1` `SpeedEvent`s) as the host stored them, in this schema. Only a plugin
whose `Hello.scopes` lists `SENSOR` receives such batches. One row per reading:

| Column | Arrow type | Notes |
|--------|------------|-------|
| `signal_id` | utf8 | The intersection the reading belongs to, from the subject it arrived on. |
| `event_time` | timestamp[us], UTC | Batch base plus offset; as observed, never adjusted. |
| `detector_id` | utf8 | The sensor's detection-zone identifier, as observed. |
| `mph` | uint32 | As observed; never derived from `kph`. |
| `kph` | uint32 | As observed; never derived from `mph`. |
| `time_flag` | nullable utf8 | Set when the host flagged the reading's time; null otherwise. |
| `speed_flag` | nullable utf8 | Set when the host flagged the reading's speeds; null otherwise. `out_of_range`: over 200 mph or 322 kph in either unit. `unit_mismatch`: `kph` further from `mph` x 1.609344 than whole-unit truncation of both explains (2.61 kph). Out of range wins. The speeds are never changed. |

`detector_id` names a configured detector by its `Detector.identifier` (see "Signal
configuration"), compared as exact strings: a plugin joins a reading to the detector,
and so to its approach, in the signal version in force at `event_time`. A reading
whose `detector_id` matches no detector's `identifier` in that version is unmatched;
the host stores and sends it anyway. `id` and `channel` are not the join.

A plugin keys idempotent writes on all of `(signal_id, event_time, detector_id, mph,
kph)`, since it may see a batch more than once.

## Signal configuration

`GetSignalConfig` (ADR-0025) returns `SignalConfig` for each requested signal: its
`revision` and every `SignalVersion`, oldest `effective_from` first. A version holds the
names, location, `show_on_charts`, `ped_count_one_to_one` and the signal's `Approach`es
(phases, overlap flags, posted speed, ped detector channels) with their `Detector`s
(channel, `identifier`, detection types, lane, distances and timings, `date_added`,
`date_disabled`). `identifier` is the agency's name for the detector that speed
sensors report as `detector_id`; empty when the agency set none.
Jurisdiction, region and area are not part of it. A field the host does not know is
unset (proto3 `optional`), never zero. Enumerations travel as the host's strings. The
revision is opaque; compare it for equality only.

## Report view-models

Report results, returned in `GenerateReply` messages (ADR-0027), cross the wire
as **protobuf view-model messages** (structured),
optionally accompanied by an **Arrow** payload for bulk row data. Never a
host-native table object on the wire. Each host renders the view-model with its
own UI layer.

How the rows are charted is declared once per report, in `Report.charts`
(ADR-0030), never in the result. A report with no charts is shown as a table.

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
