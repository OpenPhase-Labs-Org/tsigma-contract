# 0028. Plugins declare their settings and validate them; the host stores them

- Status: Proposed
- Date: 2026-12-17

## Context

A plugin often needs tuning that an operator should be able to change without
redeploying it. A polling method needs a catch-up request budget or a retry count; a
notification provider needs a send timeout. Until now each plugin read such values
from its own flags or files, so changing one meant reaching the machine the plugin
runs on.

The host cannot know what a plugin's knobs mean. One vendor's poller shares nothing
with another's, and only the plugin can say what an out-of-range value would cost. A
schema fixed by the host cannot cover a plugin the host has never seen.

## Decision

**A plugin declares its settings as a JSON Schema in Hello, the host stores and
delivers the values, and the plugin alone validates them.**

- `Hello.settings_schema` (notify, method and metric) is a JSON Schema object as
  JSON text. If it is empty, the plugin has no settings and is never sent any.
- The host stores the schema and the values per plugin, without interpreting the
  values. Revision 1 holds the `default` of each top-level property. The host draws
  an admin form from the schema.
- The host sends `Settings { values, revision }` right after accepting Hello, on
  every connection, at the stored revision. It sends again, at a higher revision,
  after each operator change.
- The plugin answers each with `SettingsResult { revision, ok, error }`. On a refusal
  it keeps its previous values, and the host shows `error` to the operator. The host
  ignores a result for a revision older than the newest it sent.
- A method applies new settings between collections, never during one.

## Rationale

- Bounds belong with the code that knows what exceeding them does. The host checks
  nothing it cannot understand.
- One shape across subsystems gives operators one place to manage every plugin.
- Resending on every connection means a restarted plugin needs no operator action
  to recover its settings.
- Per-run parameters (a report's `ParamField`) stay separate: they belong to one
  call, while settings belong to the plugin.

## Consequences

- A bad value is caught when the plugin answers, not when the operator saves. The
  operator sees the plugin's error on the admin page, and the plugin keeps running
  on its old values.
- A plugin that has not connected since an edit has not checked it yet.
- The host's form covers the common schema shapes; an unusual schema falls back to
  editing JSON.
