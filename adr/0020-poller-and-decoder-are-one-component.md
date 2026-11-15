# 0020. A method collects and decodes as one component; there is no decoder subsystem

- Status: Accepted
- Date: 2026-11-13

## Context

The contract split ingestion in two: a `method` fetched bytes and a `decoder`
turned them into events, with the host in between
([0005](0005-multi-contract-binaries-stay-separate.md),
[0014](0014-method-raw-bytes-only.md)). The split assumed a method was a
transport - one FTP poller feeding whichever decoder matched a file's extension.

Each controller format has exactly one way it is decoded. A method collecting
that format therefore has exactly one decoder, and a sidecar beside a controller
is already a method and its decoder in one process.

## Decision

A method collects **and** decodes. It is one component per controller format,
and the `decoder` subsystem is removed.

The same component runs host-run or as a sidecar. The two differ only in how it
is started, where its endpoint list comes from, and where its high-water marks
are kept. The contract covers the host-run case.

Listeners are the same component: they wait for their endpoints to send rather
than querying them. An uploaded or backfilled file is decoded by a method that
reads files.

Supersedes [0005](0005-multi-contract-binaries-stay-separate.md) and
[0014](0014-method-raw-bytes-only.md).

## Rationale

- With one decoder per format, the split bought no reuse and cost a hop: raw
  bytes went to the host only to be handed straight to the one decoder that
  could read them.
- A host-run method and a sidecar become one build, not two.

## Consequences

- `proto/tsigma/decoder/` is removed. Five wire subsystems remain.
- `MethodService` has no consume-side broker services: no raw-bytes persist path,
  no decoder resolution, no checkpoint or device-list service.
- Where decoded events go is [0021](0021-method-publishes-to-the-sink-it-is-given.md);
  how far a method has collected is [0022](0022-host-holds-the-high-water-mark.md).
- Validation stays host core ([0011](0011-validation-is-core.md)); it runs where
  the host consumes the events ([0010](0010-integrity-spine-ownership.md), amended).
- Related: [0003](0003-per-subsystem-contract-set.md),
  [0010](0010-integrity-spine-ownership.md),
  [0021](0021-method-publishes-to-the-sink-it-is-given.md),
  [0022](0022-host-holds-the-high-water-mark.md).
