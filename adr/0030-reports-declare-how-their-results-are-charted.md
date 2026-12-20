# 0030. Reports declare how their results are charted

- Status: Proposed
- Date: 2026-12-19

## Context

A report's result reaches a host as a `ViewModel` and rows of named columns (ADR-0027).
That is enough for a host to show a table and export it, but not to draw a chart:
the host cannot tell which column is the x axis, which columns are measurements, or
whether a value belongs on a line, a bar or a point. Signal performance measures are
read as charts far more than as tables. Without a declaration a host can chart only
the reports it already knows by name, so a report from any other plugin reaches the
user as a table alone.

## Decision

**A `Report` declares, in `Hello`, the charts a host draws from its result:
`Report.charts`. A report that declares none is shown as a table.**

- A `Chart` names its x column, one or more `ChartSeries` columns, an optional
  `group_column` that splits each series into one per distinct value, a default
  `ChartKind`, and optional title and axis labels.
- A series may set its own kind, so one chart mixes bars and lines, and may be put on
  a second y axis.
- `ChartKind` is one of line, bar, stacked bar, scatter and step.
- A colour is a hint only. A host may replace it to keep its own palette readable,
  and no meaning rests on it.
- A host still offers the table and every export format. It skips a chart that names
  a column the result does not have, and shows the table.

## Rationale

- The plugin knows what its columns mean, so it is the one place that can say how
  they are drawn. Each host still draws with its own UI layer, as ADR-0027 requires.
- Declaring the charts once, in `Hello`, keeps every result's header the same size
  and lets a host lay out the page before the rows arrive.
- Naming columns, not positions, survives a report adding a column.
- A small fixed set of kinds covers the measures' time series, counts and arrival
  plots, and every host can draw it. A richer description, such as a plotting
  grammar, would be harder for every host to support faithfully.
- Skipping a chart that does not fit its result means a wrong declaration costs the
  chart, never the result.

## Consequences

- A plugin gets a chart on any host without that host knowing the report.
- A host may still draw its own page for a report it knows, and use the declaration
  for every other report.
- A host that ignores `charts` shows the table, as before, because protobuf skips an
  unknown field.
- Drawings beyond the fixed kinds, such as plan bands or bespoke diagrams, are not
  expressible. A host that wants them draws that report itself.
