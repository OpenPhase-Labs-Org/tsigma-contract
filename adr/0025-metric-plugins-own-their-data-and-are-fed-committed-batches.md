# 0025. Metric plugins own their data and are fed committed batches

- Status: Proposed
- Date: 2026-12-03

## Context

The host collects and stores raw events; it is not the analytics. Aggregations,
rollups, and the derived tables of metrics platforms have to be built from those
events as they are stored, late events included, by code the host does not own:
the host's own aggregations, an agency's metrics platform, or a vendor's. Some of
that code is not open source and cannot become part of a host.

A metric of this kind needs every event as it is stored, and tables of its own whose
schema it controls. Neither fits a subsystem whose plugin receives no data but
what one request hands it and writes nothing but a reply.

## Decision

A wire subsystem, `metric`, in `proto/tsigma/metric/v1/`.

- **Declares what it gets.** A plugin declares in its `Hello` the events it needs:
  each as an event code, optionally narrowed to specific parameters of that code,
  such as particular detector channels. The host sends it those events and no
  others. Controller events and sensor speed readings are stored apart, so a
  plugin also declares which it consumes (`DeviceScope`); it is fed speed readings
  only when it declares `SENSOR`, and each batch holds one kind, named by its
  `scope`.
- **Fed committed batches.** After each commit, the host streams the committed
  events each plugin declared, as Arrow record batches (TYPES.md, "Committed
  events" and "Committed speed readings"). The
  plugin acknowledges a position once it has written what it derived from all of that
  position's parts; the host keeps each plugin's position and resumes from it, resending
  an unacknowledged position from its first part. A plugin makes its writes idempotent
  either by keying them on all five event fields or by recording the (position, part)
  it applied in the same transaction as its writes, since a position is the same events
  every time it is sent.
- **Never holds up ingest.** The host stores events whether or not a metric plugin
  is keeping up. A slow or stopped plugin falls behind and catches up from its
  position.
- **Owns its data.** A metric plugin writes its own tables, in its own namespace,
  with database credentials the operator configures for it. The host never gives a
  plugin access to the host's data in the database, and a plugin's credentials
  reach only its own namespace.
- **Learns what changed from what it is fed.** A batch names every signal and time
  it touched, so a plugin recomputes only what changed, late events included, with
  no watermark or reconcile.
- **Pulls the signal configuration it needs.** Some numbers depend on how a signal is
  configured (which phase an approach is, where its detectors sit). A plugin asks the
  host for it with a unary `GetSignalConfig` call on its connection, authenticated by
  the same token, and gets each signal's whole version history so it can pick the
  version in force at any event, late ones included. Every committed batch and report
  call carries each signal's configuration revision; a plugin fetches again when the
  revision is not the one it holds, because a version added back in time or deleted
  changes which version applies to events it already has.
- **Serves its reports.** A plugin declares the reports read from its data and
  answers `Generate` for them ([0027](0027-reports-are-served-by-metric-plugins.md)).
- **Always running and dialing the host** ([0007](0007-every-plugin-dials-the-host.md)):
  one long-lived `Connect` stream carries the plugin's description, the feed, the
  acknowledgements, report calls and replies, and health. Where the plugin runs, beside
  the host or as its own service, is a deployment choice. One stream per plugin id; a
  newer one replaces the older.

## Rationale

- Feeding committed batches means a plugin sees exactly what was stored, when it is
  stored, without a pull, a watermark, or access to the host's tables.
- A plugin that owns its tables controls its own schema and migrations; a host
  writing on its behalf would have to create, migrate, and write tables whose shape
  belongs to someone else.
- Keeping the plugin's position in the host, not the plugin, lets a plugin crash or
  be replaced without losing its place.

## Consequences

- `metric` is a wire subsystem with its own version
  ([0009](0009-per-subsystem-versioning.md)).
- A metric plugin holds database credentials for its own namespace only; it is the one
  subsystem whose plugin writes a database, and it writes only its own
  ([0010](0010-no-host-data-to-plugins.md)).
- Committed events cross the plugin connection as Arrow batches, specified in
  TYPES.md ([0012](0012-wire-types-arrow-protobuf.md),
  [0013](0013-never-send-max.md)).
- A metric plugin is contained by what it owns: credentials for its own namespace
  only, the events it declared, no access to the host's data in the database, and no
  way to assert identity ([0011](0011-trust-tiers.md)).
- Related: [0008](0008-per-subsystem-contract-set.md),
  [0026](0026-metric-modules-are-webassembly-for-the-browser.md),
  [0027](0027-reports-are-served-by-metric-plugins.md).
