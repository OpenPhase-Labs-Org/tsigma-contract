# 0001. The contract's decisions are recorded, one per record

- Status: Proposed
- Date: 2026-12-08

## Context

This contract is built against by vendors and hosts who will never speak to its
authors. The `.proto` files and PROTOCOL.md say what the contract is, not what was
rejected or why. Without that reasoning, a deliberate decision gets reversed by
accident, because nothing marked it as one.

## Decision

The contract's significant decisions are recorded in `adr/`, one decision per record.
A record states its decision and the reasoning behind it, and the options it declined
where a reader would otherwise propose them again.

Decisions about a host's own design are not recorded here; a host keeps its own
records.

## Rationale

- Reasoning outlives the people who made the decision.
- A reader can tell a deliberate decision from an incidental choice.
- One decision per record gives each decision one stable place to be cited.

## Consequences

- The `.proto` files and the prose documents cite records; a reader follows the
  citation to learn why.
- How a record is written, when a decision earns one, how it changes, and what it
  may cite are [0002](0002-the-record-format.md) to
  [0005](0005-records-cite-nothing-outward.md).
