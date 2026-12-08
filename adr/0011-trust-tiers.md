# 0011. Trust tiers: untrusted-vendor-OK, contained by what it owns, and privileged

- Status: Proposed
- Date: 2026-06-27

## Context

The plugin connection is uniform across subsystems, but the blast radius of a
malicious or buggy implementation is not. A bad method or notification provider is
contained by host mediation; a bad auth provider (it **asserts identity**) or storage
backend (it **holds the data**) is a trust **root** that mediation cannot contain.

## Decision

The same connection, three trust postures:

- **Untrusted-vendor-OK:** method and notification. Contained by crash isolation, no
  database credentials, and reaching only what the host hands it
  ([0010](0010-no-host-data-to-plugins.md)): a method gets its endpoints, its sink and
  its marks. An arbitrary vendor binary is safe to run. A **metric module** runs in
  the browser's sandbox with only the events and parameters it is given, and is
  untrusted-vendor-OK too
  ([0026](0026-metric-modules-are-webassembly-for-the-browser.md)).
- **Contained by what it owns:** metric. A metric plugin receives the committed events
  it declared and writes only its own namespace
  ([0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md)). It
  cannot reach the host's data or assert identity, so a defect or a malicious plugin
  damages only its own namespace and the reports it serves. It needs no gate beyond
  the operator installing it.
- **Privileged - first-party or DOT-sanctioned only:** auth and storage. Same
  connection, but only vetted implementations may connect as them, enforced by a
  host-side gate ([0017](0017-privileged-tier-enforcement.md)).

## Rationale

- An untrusted method can at worst produce bad data or carry a bug - recoverable, and
  market-policed: a vendor that fakes its own data sabotages the diagnostic its own
  customer uses against it, so faithfulness is the vendor's own incentive. The
  controller-untrusted axiom is about the **controller in the field**, not the
  method's decoder.
- A third-party plugin in the untrusted tier is the **operator's** trust call - the
  same kind of decision as trusting OpenPhase to write TSIGMA correctly.
- Auth forges identity and storage exfiltrates or corrupts the record. Neither is
  recoverable, and neither can be contained by mediation, so both must be vetted.

## Consequences

- No certification apparatus is needed for the untrusted tier; provenance and
  host-side validation cover the bug case.
- The privileged tier needs a host-side gate **by mechanism, not by "should"**; the
  mechanism is open ([0017](0017-privileged-tier-enforcement.md)).
- Each `.proto` preamble states its subsystem's posture.
- Related: [0010](0010-no-host-data-to-plugins.md),
  [0015](0015-validation-is-core.md),
  [0017](0017-privileged-tier-enforcement.md).
