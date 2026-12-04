# 0007. Trust tiers: untrusted-vendor-OK vs privileged (auth/storage)

- Status: Accepted
- Date: 2026-06-27
- Amended: 2026-08-31 - a report is contained by the host API under a
  per-invocation credential, not by broker data
  ([0006](0006-broker-consume-side-data-plane.md))
- Amended: 2026-11-13 - a method is contained by what the host hands it, not by
  broker services ([0020](0020-poller-and-decoder-are-one-component.md))
- Amended: 2026-12-03 - a metric plugin is contained by owning only its own
  namespace; a metric module is contained by the browser ([0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0024](0024-metric-modules-are-webassembly-for-the-browser.md))

## Context

The wire boundary is uniform across subsystems, but the blast radius of a
malicious or buggy implementation is not. A bad decoder/method/report/notification
is contained by host mediation; a bad auth provider (it **asserts identity**) or
storage backend (it **holds the data**) is a trust **root** that mediation cannot
contain.

## Decision

Two trust tiers across the same boundary:

- **Untrusted-vendor-OK:** decoder, method, report, notification. Contained by
  crash isolation + no DB credentials + host-mediated data access
  ([0006](0006-broker-consume-side-data-plane.md)): a method reaches only
  tenant-scoped broker services, and a report reads only through the host API,
  under a short-lived credential minted for that one invocation as the user the
  report runs for. An arbitrary vendor binary is safe to load.
- **Privileged - first-party or DOT-sanctioned only:** auth and storage. Same wire
  protocol, but the operator should install only vetted implementations, enforced
  by a host-side gate (see [0016](0016-privileged-tier-enforcement.md)).

The boundary is uniform; the trust posture is not.

## Rationale

- An untrusted decoder/method/report/notification can at worst produce bad data or
  carry a bug - recoverable, and for decoders **market-policed**: a vendor that
  fakes its own data sabotages the diagnostic its own customer uses against it and
  loses customers, so faithfulness is the vendor's own incentive. The
  controller-untrusted axiom is about the **controller in the field**, not the
  decoder; it does not extend to "decoder-untrusted."
- A third-party plugin in the untrusted tier is the **operator's** trust call -
  the same kind of decision as trusting OpenPhase to write TSIGMA correctly.
- Auth forges identity and storage exfiltrates or corrupts the record. Neither is
  recoverable, and neither can be contained by mediation, so both must be vetted.

## Amendment (2026-11-13): how a method is contained

The posture stands. A method now decodes and publishes to the sink the host
names ([0020](0020-poller-and-decoder-are-one-component.md),
[0021](0021-method-publishes-to-the-sink-it-is-given.md)), and calls back into no
broker service. It is contained by crash isolation, no DB credentials, and
reaching only what the request hands it: its endpoints, its sink, its
high-water marks. Publishing to a stream rather than to a host gRPC call changes
nothing in trust terms - the host still validates before anything reaches the
database.

## Amendment (2026-12-03): metric plugins and metric modules

A **metric plugin** ([0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md))
receives the committed events it declared and writes its own namespace with
operator-configured credentials. It cannot reach the host's data in the database or
assert identity, so it is not a trust root as auth and storage are. It is contained
by what it owns: a defect or a malicious plugin can damage only its own namespace,
and needs no gate beyond the operator installing it. Reports are served by metric
plugins ([0025](0025-reports-are-served-by-metric-plugins.md)), so the report entry
in the untrusted tier above has no subsystem behind it.

A **metric module** ([0024](0024-metric-modules-are-webassembly-for-the-browser.md))
runs in the browser's sandbox with only the events and parameters it is given, and
is untrusted-vendor-OK.

## Consequences

- No certification apparatus is needed for the untrusted tier; provenance plus
  optional raw re-derivability cover the bug case (these are good engineering on
  their own merits, not trust controls).
- The privileged tier needs a host-side registration gate **by mechanism, not by
  "should"** - the mechanism is open ([0016](0016-privileged-tier-enforcement.md)).
- A metric module is untrusted-vendor-OK; a metric plugin, and the reports it
  serves, is contained by owning only its own namespace.
- Related: [0006](0006-broker-consume-side-data-plane.md),
  [0016](0016-privileged-tier-enforcement.md),
  [0020](0020-poller-and-decoder-are-one-component.md),
  [0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0024](0024-metric-modules-are-webassembly-for-the-browser.md),
  [0025](0025-reports-are-served-by-metric-plugins.md).
