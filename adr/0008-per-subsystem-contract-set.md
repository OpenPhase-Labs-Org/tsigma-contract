# 0008. Per-subsystem contract set, not one monolithic contract

- Status: Proposed
- Date: 2026-06-27

## Context

A TSIGMA host works with several kinds of plugin: methods that collect and decode
controller logs, metric plugins, notification, auth providers and storage backends.
The contract could be one large service surface or one contract per subsystem.

## Decision

One `.proto` package per **wire** subsystem: `method`, `notify`, `auth`, `storage`
and `metric` (five). Each subsystem contract is self-contained and independent; no
subsystem's `.proto` imports another's.

Validation is **core**, not a wire subsystem, and has no `.proto`
([0015](0015-validation-is-core.md)). Browser-side metric modules are WebAssembly, not
a wire subsystem, and have no `.proto` service
([0026](0026-metric-modules-are-webassembly-for-the-browser.md)).

## Rationale

- A vendor implements only the contracts it builds; it does not pull in an unrelated
  surface.
- Subsystems evolve independently ([0009](0009-per-subsystem-versioning.md)); a change
  to one does not churn the others.
- Trust posture differs per subsystem ([0011](0011-trust-tiers.md)); a monolith would
  blur that boundary.

## Consequences

- Layout is `proto/tsigma/<subsystem>/v1/`.
- A single binary may implement several subsystems; it dials each one's service
  ([0007](0007-every-plugin-dials-the-host.md)).
- Related: [0009](0009-per-subsystem-versioning.md), [0011](0011-trust-tiers.md),
  [0015](0015-validation-is-core.md),
  [0021](0021-a-method-collects-and-decodes.md),
  [0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0027](0027-reports-are-served-by-metric-plugins.md).
