# 0003. A decision earns a record when reversing it is expensive or constrains work not yet done

- Status: Proposed
- Date: 2026-12-08

## Context

A set that records everything stops being read; a set that records too little loses
the decisions that felt obvious, which are the ones nobody later recognises as
decisions. The threshold has to be stated, or it drifts with whoever is writing.

## Decision

A decision earns a record when any of these holds:

- Reversing it is expensive: in plugins already built, hosts already conforming, or
  work that would have to be redone.
- It constrains work not yet done, and a vendor or host author could not otherwise
  know.
- A later reader would plausibly propose the rejected option again.

These do not earn a record:

- Message, field and service names, and the ordinary layout of the `.proto` files.
- Reversible choices inside a design a record already settles.
- Detail that emerges while writing a `.proto` for a decision already recorded.

A decision nobody argued with still earns a record when a criterion holds.

## Rationale

- The set holds decisions, not a log of work.
- Uncontroversial decisions whose cost is in the future are recorded, not only
  disputed ones.

## Consequences

- The criteria need judgment and will be applied inconsistently at the margins.
- The absence of a record is not evidence a question was overlooked.
- Review question: would a vendor or host author who did not know this decision do
  the wrong thing? If yes, it has a record.
- Related: [0001](0001-decisions-are-recorded.md).
