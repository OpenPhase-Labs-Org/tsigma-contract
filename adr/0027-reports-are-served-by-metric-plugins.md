# 0027. Reports are served by metric plugins; there is no report subsystem

- Status: Proposed
- Date: 2026-12-03

## Context

A report is the output of a metric. The aggregate charts, alerts, the left-turn gap
report, summaries, and a metrics platform's measures are all read from data a metric
plugin ([0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md))
derives and keeps. A report plugin separate from that data would have to ask for it
across a second boundary, and a plugin that exists only while a run executes cannot
describe its reports to a host or answer a request for one.

Per-signal charts drawn from raw events, such as the Purdue Coordination Diagram, are
neither: the host serves a signal's events for a time range and a metric module draws
the chart in the browser
([0026](0026-metric-modules-are-webassembly-for-the-browser.md)).

## Decision

There is no `report` subsystem. A report is served by the metric plugin whose data it
reads.

- **Describe lists the reports.** A metric plugin declares at `Describe` the reports
  it serves, each with its parameter schema, cost class and export formats. One plugin
  may serve many.
- **Generate runs one.** `MetricService.Generate` names a report and its validated
  params, and returns a protobuf view-model followed by Arrow record batches of rows
  ([0019](0019-report-view-model-richness.md)).
- **From the plugin's own data.** A report reads what its plugin derived and keeps, for
  one signal or many and any time range.
- **Always running.** A metric plugin runs continuously, so it can describe its reports
  and answer a request whenever one comes.
- **The host decides who may run a report** before calling `Generate`; scheduled runs
  that produce a document call `Generate` the same way.

## Rationale

- A report belongs with the data it reads; serving it from the plugin that owns that
  data removes a boundary and a second read path.
- One plugin serving many reports matches how a metrics platform is built: one body of
  derived data, many views of it.
- A plugin that is always running can be described, listed and called on request; one
  started per run cannot.

## Consequences

- Report messages live in `proto/tsigma/metric/v1/`, with a report name on
  `GenerateRequest`.
- There are five wire subsystems ([0008](0008-per-subsystem-contract-set.md)).
- Related: [0008](0008-per-subsystem-contract-set.md),
  [0019](0019-report-view-model-richness.md),
  [0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md),
  [0026](0026-metric-modules-are-webassembly-for-the-browser.md).
