# 0005. Records cite nothing outside the contract

- Status: Proposed
- Date: 2026-12-08

## Context

A record outlives hosts, repositories, their hosting and their layout. A record whose
reasoning rests on an outside codebase or document goes stale the moment that thing
moves or is gone, or reads as an argument from something the reader cannot see.

## Decision

A record's Context, Decision and Rationale hold for a reader who has only this
contract ([0006](0006-one-shared-contract-owned-and-published.md)). A record may
cite:

- another record, by number;
- an external standard or specification, by identifier: MPL-2.0, Apache Arrow IPC,
  gRPC, NATS JetStream, `openphase.v1`;
- a name this contract itself establishes: a package, service, message, field or
  file of the contract.

Naming the **subject** of a decision is different from citing **evidence** for it. A
record about an adopted dependency names that dependency; a record never justifies
itself by pointing at an implementation. An external artifact is named, never
located: no repository URLs, hosts, accounts or filesystem paths.

## Rationale

- Nothing a record points at can move out from under it.
- Following citations from record to record never leads out of the contract.

## Consequences

- The reader resolves an external identifier themselves.
- Documents and `.proto` files cite records; records do not cite them back except by
  the names the contract establishes.
- Related: [0001](0001-decisions-are-recorded.md).
