# 0009. Each subsystem is versioned by its package; the connection carries no version

- Status: Proposed
- Date: 2026-06-27

## Context

With a per-subsystem contract set ([0008](0008-per-subsystem-contract-set.md)),
compatibility could be gated on one global number or decided per subsystem.

## Decision

Each subsystem's `.proto` package is independently versioned (`tsigma.method.v1`,
`tsigma.metric.v1`, ...). The package a plugin calls is the contract version it
speaks. The host serves the versions it supports; a call to one it does not serve
fails with `UNIMPLEMENTED`.

The plugin connection ([0007](0007-every-plugin-dials-the-host.md)) carries no version
of its own.

A breaking `method/v2` therefore does **not** invalidate anyone's `metric` plugins.

## Rationale

- A multi-vendor ecosystem must not gate every vendor's plugins on one global number.
- The package is already in every gRPC call's path, so it needs no separate
  negotiation.

## Consequences

- Within a subsystem major, message evolution is additive (add fields, never
  renumber or repurpose a tag), so a newer host works with an older plugin and the
  reverse, within that major.
- A host that serves two majors of one subsystem serves both packages side by side.
- Related: [0007](0007-every-plugin-dials-the-host.md),
  [0008](0008-per-subsystem-contract-set.md).
