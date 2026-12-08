# 0002. One record format, numbered sequentially with the number as identity

- Status: Proposed
- Date: 2026-12-08

## Context

Records are written over years by more than one hand and read by people outside the
project. Readers need to know where to look in any record, and writers need to know
what is expected, without installing anything.

## Decision

Every record is a Markdown file `adr/NNNN-short-kebab-title.md` in this shape:

```
# NNNN. Title

- Status: Proposed | Accepted | Open | Rejected | Superseded by NNNN
- Date: YYYY-MM-DD

## Context
## Decision
## Rationale
## Consequences
```

Each section holds short statements of fact, not essay prose. A status may carry a
short parenthetical qualifier, such as `Proposed (leaning shape a)`, that narrows it
and never replaces it. An `Open` record states its options rather than a conclusion.

Records are numbered sequentially from `0001`, four digits. The number is the
record's identity and how records cite each other. Once a record is accepted, its
number is never reused or reassigned.

## Rationale

- One shape means every record answers the same questions in the same places.
- Plain Markdown reads the same on a git host, in a terminal or in an editor.
- A number that never changes is a citation target that never breaks.

## Consequences

- Nothing validates a record's shape; conformance is following this one.
- The index in `adr/README.md` lists every record with its status.
- Related: [0001](0001-decisions-are-recorded.md),
  [0004](0004-a-record-changes-in-place-until-accepted.md).
