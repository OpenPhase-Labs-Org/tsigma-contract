# 0003. Per-subsystem contract set, not one monolithic contract

- Status: Accepted
- Date: 2026-06-27
- Amended: 2026-11-13 - the decoder subsystem is removed; five wire subsystems ([0020](0020-poller-and-decoder-are-one-component.md))
- Amended: 2026-12-03 - the metric subsystem is added and the report subsystem merged into it; five wire subsystems ([0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md), [0025](0025-reports-are-served-by-metric-plugins.md))

## Context

TSIGMA loads several kinds of plugin: decoder, ingestion method, report,
notification, auth provider, storage backend. The contract could be one large
service surface or one contract per subsystem.

## Decision

One `.proto` package per **wire** subsystem: `decoder`, `method`, `report`,
`notify`, `auth`, `storage` (six). Validation is **core**, not a wire subsystem,
and has no `.proto` (see [0011](0011-validation-is-core.md)). Each subsystem
contract is self-contained and independent.

## Rationale

- A vendor implements only the contract(s) it builds; it does not pull an
  unrelated surface.
- Subsystems evolve independently (see [0004](0004-per-subsystem-versioning.md));
  a change to one does not churn the others.
- Trust posture differs per subsystem (see [0007](0007-trust-tiers.md)) - a
  monolith would blur that boundary.

## Amendment (2026-11-13): five subsystems

A method now decodes what it collects ([0020](0020-poller-and-decoder-are-one-component.md)), so `decoder` is no longer a
subsystem. The wire subsystems are `method`, `report`, `notify`, `auth` and
`storage` (five).

## Amendment (2026-12-03): metric added, report merged into it

Metric plugins build aggregations and rollups from committed events
([0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md)), so
`metric` is a wire subsystem. Reports are served by the metric plugin whose data
they read ([0025](0025-reports-are-served-by-metric-plugins.md)), so `report` is no
longer a subsystem. The wire subsystems are `method`, `notify`, `auth`, `storage`
and `metric` (five). Browser-side metric modules are WebAssembly,
not a wire subsystem, and have no `.proto`
([0024](0024-metric-modules-are-webassembly-for-the-browser.md)).

## Consequences

- Five wire subsystems: `method`, `notify`, `auth`, `storage`, `metric`.
- Layout is `proto/tsigma/<subsystem>/v1/`.
- A single binary may still serve several contracts as a plugin set.
- Related: [0004](0004-per-subsystem-versioning.md),
  [0007](0007-trust-tiers.md), [0011](0011-validation-is-core.md),
  [0020](0020-poller-and-decoder-are-one-component.md),
  [0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0025](0025-reports-are-served-by-metric-plugins.md).
