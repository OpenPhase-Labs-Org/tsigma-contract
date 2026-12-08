# 0021. A method publishes decoded events, in UTC, to the sink the host names

- Status: Accepted
- Date: 2026-11-13
- Amended: 2026-12-07 - provenance headers carry no software, firmware or build version; only the OpenPhase protocol version

## Context

A decoder streamed Arrow batches back to the host, timestamps in whatever zone
the format used, and the host converted and persisted them
([0012](0012-time-semantics-declared-at-describe.md),
[0013](0013-decoder-output-arrow-streamed.md)). With decoding inside the method
([0020](0020-poller-and-decoder-are-one-component.md)), events no longer need to
pass through the host on their way to storage.

## Decision

The host names a **sink** in every `Poll` and `Listen` request, and the method
publishes its decoded events there. The sink is one of:

- **NATS JetStream** - events as `openphase.v1` batches, device identity in the
  subject, provenance in NATS headers (method name and version, source file).
  Bytes that will not decode are published as received to a decode-failure
  subject, never dropped.
- **The host** itself.

Further destinations are added as new members of `Sink`.

The method publishes **UTC**. The host passes each endpoint's
`source_timezone`, and the method converts with it.

Supersedes [0012](0012-time-semantics-declared-at-describe.md) and
[0013](0013-decoder-output-arrow-streamed.md).

## Rationale

- The method already holds the decoded events; sending them through the host to
  reach the stream adds a hop and a second process that must stay up.
- One output form, `openphase.v1`, is what a native controller or a sidecar
  publishes too. A subscriber cannot tell, and need not.
- The host still resolves the zone, as before. Passing it in means the events
  are correct when they leave the method, so no subscriber has to know a
  format's time convention.

## Amendment (2026-12-07): provenance carries no build version

Provenance in NATS headers names the collection method (`Tsigma-Method`) and the
decoder (`Tsigma-Decoder`), and carries the OpenPhase protocol version the
batch is encoded in (`OpenPhase-Version`, e.g. `1.1.1`). A message on the
decode-failure subject also carries the reason (`Tsigma-Failure`). No header
carries a software, firmware or build version - of the method, its decoder, or
the controller. A method's own build version (`DescribeResponse.version`) is for
operators and logs, and is never published with a batch.

## Consequences

- No event payload crosses the plugin connection; the method surface is
  structured protobuf only.
- `TimeSemantics`, `OutputKind`, `FileMetadata` and the Arrow event schemas are
  gone from the contract.
- Provenance identifies who produced a batch (method and decoder) and the
  protocol version it is encoded in, never which build produced it.
- Validation runs where events are consumed, not between decode and publish.
  A subscriber other than the host receives events unvalidated.
- Open: whether the host assigns subjects, the shape of the host sink, and how
  file-header facts the host's integrity checks compare against (device IP and
  MAC, phases in use) reach it. All three are marked `[DESIGN-CHECK]` in
  `method.proto`.
- Related: [0010](0010-integrity-spine-ownership.md),
  [0020](0020-poller-and-decoder-are-one-component.md),
  [0022](0022-host-holds-the-high-water-mark.md).
