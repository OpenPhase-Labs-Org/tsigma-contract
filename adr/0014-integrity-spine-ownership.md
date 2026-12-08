# 0014. The host owns the integrity spine; a method never supplies identity or integrity

- Status: Proposed
- Date: 2026-06-27

## Context

The poison-aware integrity spine - validate and flag before persist, with the host
attaching identity and integrity metadata - is what makes stored data trustworthy. If
a plugin could supply identity (`signal_id`, `device_id`) or integrity
(`validation_metadata`), a vendor binary could route around the spine.

## Decision

The host owns the integrity spine. It runs where the host consumes published events:
consume, resolve identity, validate and flag, persist.

A method publishes `event_time`, `event_code`, `event_param` and `sequence`, plus
provenance ([0022](0022-method-publishes-to-the-sink-it-is-given.md)), and **never**
supplies `signal_id`, `device_id` or `validation_metadata`. The device identity in a
published subject is the method's claim; the host resolves identity itself.

## Rationale

- The controller-untrusted axiom requires validate-and-flag to sit where no plugin can
  bypass it.
- Decoding inherently judges **format** validity (skip a malformed record, fail on a
  bad header); that belongs to the method. The host judges the **data against
  independent references the method structurally lacks**: server receive time, the
  signal's zone, the clock-offset trend, the event code table, neighbouring signals.

## Consequences

- Validation itself is core ([0015](0015-validation-is-core.md)).
- A subscriber other than the host receives events before the spine has run.
- Related: [0015](0015-validation-is-core.md),
  [0021](0021-a-method-collects-and-decodes.md),
  [0022](0022-method-publishes-to-the-sink-it-is-given.md).
