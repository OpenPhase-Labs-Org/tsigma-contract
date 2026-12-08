# 0026. Metric modules are WebAssembly modules for the browser

- Status: Proposed
- Date: 2026-12-03

## Context

Per-signal charts -- the Purdue Coordination Diagram, split monitor, split failures,
arrivals on red, and the like -- are drawn from a signal's raw events. A PCD is about
as large as the events behind it, so computing it on a server and sending the result
saves no transfer, and a finished snapshot cannot follow events as they arrive. Computing in the browser needs code the browser can run, supplied by
whoever wrote the metric, which is not a gRPC plugin.

## Decision

A **metric module** is a WebAssembly module, run in the browser, behind an interface
this contract defines. It is not a wire subsystem: it has no `.proto` service and
loads no plugin process.

- **Plain module.** A core WebAssembly module with a fixed set of exports, not a
  Component Model component, so every browser runs it today without translation.
  It imports nothing a browser cannot provide.
- **Two modes.** Over a whole window: events and parameters in, points out. And
  incrementally: begin with parameters, append events as they arrive, take the new
  points, so a chart follows the live stream without recomputing.
- **Describe.** The module describes itself as protobuf: identity, version,
  parameter schema, and the event codes it needs, so a host fetches only those.
- **Wire types.** Events in and points out are Arrow IPC buffers in the module's
  memory ([0012](0012-wire-types-arrow-protobuf.md)); describe is protobuf.
- **Contained by the browser.** A module receives only the events and parameters it
  is given, and runs in the browser's sandbox.

## Rationale

- A plain module with fixed exports runs in every browser now; the Component Model
  needs translation in a browser.
- Arrow keeps a module's input the same shape as committed events on the wire
  (TYPES.md), so a calculation used by both a metric plugin
  ([0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md)) and a
  module reads one schema.
- An incremental mode is what lets a chart follow a live stream at the cost of the
  new events only.

## Consequences

- The export names, memory conventions, and the describe message are specified
  before the first module is built; a reference SDK is provided in Go.
- A calculation needed by both a metric plugin and a module is one package, built
  twice.
- A metric module is untrusted-vendor-OK ([0011](0011-trust-tiers.md)).
- Related: [0012](0012-wire-types-arrow-protobuf.md),
  [0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md).
