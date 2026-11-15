# 0010. Integrity-spine ownership: host attaches identity/integrity; transport/transform plugins are pure

- Status: Accepted
- Date: 2026-06-27
- Amended: 2026-11-13 - the spine runs where the host consumes events ([0021](0021-method-publishes-to-the-sink-it-is-given.md))

## Context

The poison-aware integrity spine - validate-and-flag between decode and persist,
with the host attaching identity and integrity metadata - is what makes stored
data trustworthy. If a plugin could supply identity (`signal_id`, `device_id`) or
integrity (`validation_metadata`), a vendor binary could route around the spine.

## Decision

The host owns the integrity spine. A **decoder is a pure transform** (bytes ->
events, plus optional file provenance) and **never** supplies `signal_id`,
`device_id`, or `validation_metadata`. A **method is pure transport** and **never**
decodes or validates. The host resolves identity (signal lookup, decoder
resolution), runs validate-and-flag, and attaches `validation_metadata` before
persist.

## Rationale

- The controller-untrusted axiom requires validate-and-flag to sit where no plugin
  can bypass it.
- Decoding inherently judges **format** validity (skip a malformed row, fail
  closed on a bad header) - that is intrinsic and unavoidable, and belongs to the
  decoder. The host judges the **data against independent references the decoder
  structurally lacks**: server-receive-time, the signal's geo-derived zone, the
  clock-offset trend, the NTCIP code table, neighboring signals. Keeping
  identity/integrity host-side keeps those judgments in the layer a plugin cannot
  reach.

## Amendment (2026-11-13): the spine runs on consume

The host still owns the spine and still attaches `signal_id`, `device_id` and
`validation_metadata`; a method still never supplies them. What moves is where it
runs. A method now decodes and publishes ([0020](0020-poller-and-decoder-are-one-component.md), [0021](0021-method-publishes-to-the-sink-it-is-given.md)), so the spine
runs where the host consumes those events: consume, validate, flag, persist. The
device identity in a published subject is the method's claim; the host resolves
identity itself.

## Consequences

- A method publishes `event_time` / `event_code` / `event_param` (plus
  provenance); the host attaches the rest on consume.
- Validation itself is core ([0011](0011-validation-is-core.md)).
- A subscriber other than the host receives events before the spine has run.
- Related: [0011](0011-validation-is-core.md),
  [0015](0015-broker-queries-parameterized.md), [0020](0020-poller-and-decoder-are-one-component.md), [0021](0021-method-publishes-to-the-sink-it-is-given.md).
