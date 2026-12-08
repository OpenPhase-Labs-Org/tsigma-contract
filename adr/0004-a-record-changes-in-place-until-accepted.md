# 0004. A record changes in place until it is accepted, and is superseded after

- Status: Proposed
- Date: 2026-12-08

## Context

The contract is a draft that nothing builds against yet, and its decisions are still
being worked out. Spending a new record, and leaving a superseded one behind, every
time a draft decision moves would fill the set with records nobody ever built
against. Once a decision is accepted, vendors and hosts build against it, and editing
it would change what they built against without telling them.

## Decision

- A **Proposed** or **Open** record is edited in place until it is accepted. It
  states the decision as it currently stands, with no account of earlier drafts, no
  amendment sections and no supersede notes. A draft decision that is dropped is
  deleted, and its number may be reused.
- An **Accepted** record is never edited to change what it decided. A later record
  supersedes it; the superseded record's status becomes `Superseded by NNNN` and its
  text is left as written.
- Editorial correction of an accepted record is allowed: a typographical fix, a
  repaired cross-reference, clearer wording of the same decision. The test: if a
  reader following the old text would build something different from a reader
  following the new one, it is a supersession, not a correction.

## Rationale

- While nothing builds against a decision, the record's job is to say what the draft
  decides; history of the draft helps nobody build.
- Once something builds against a decision, the reasoning it was built on has to
  stay readable, and a change has to be visible as a change.
- The build-differently test makes the line between correction and supersession
  mechanical.

## Consequences

- Until the contract's first release, every record may change and may be renumbered.
- After acceptance the set grows and never shrinks, and a reader checks a record's
  status before acting on it.
- Related: [0002](0002-the-record-format.md).
