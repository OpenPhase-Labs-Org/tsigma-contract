# 0025. A report is a run over many signals that produces a document

- Status: Proposed
- Date: 2026-12-03

## Context

The `report` subsystem was defined as an analytics view over one signal and a time
range: the per-signal charts of ATSPM. Those are now metrics -- drawn in the browser
by metric modules (0024) from events, and built on the server by metric plugins
(0023). What remains for `report` is what ATSPM runs as a job: alerts, the left-turn
gap report, aggregate summaries, scheduled exports -- runs over many signals and long
ranges that read derived data and produce a finished document.

## Decision

A **report** is a scheduled or requested run over many signals and a time range that
reads derived data and produces a document. It is no longer an interactive
per-signal view.

- The `ReportService` surface is unchanged: `Describe`, and `Generate` returning a
  view-model and Arrow rows, reading through the host API under a per-invocation
  credential (0006).
- A report reads the results of metric plugins, not raw events, wherever a metric
  plugin provides them.

## Rationale

- Per-signal views are metrics, and the place they are computed has moved; keeping
  them under `report` would leave two definitions of one thing.
- What ATSPM actually runs as reports already reads aggregated data and produces a
  document.

## Consequences

- `report.proto`'s description is updated; its messages are unchanged.
- `ReportCategory` and `EstimatedTime` stay; nearly every report is now
  `STANDARD` or `DETAILED`.
- Related: [0006](0006-broker-consume-side-data-plane.md),
  [0018](0018-report-view-model-richness.md),
  [0023](0023-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0024](0024-metric-modules-are-webassembly-for-the-browser.md).
