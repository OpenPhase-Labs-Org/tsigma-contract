# 0020. `buf` is the contract's verification toolchain; code generation stays with the consumer

- Status: Proposed
- Date: 2026-09-07

## Context

[0006](0006-one-shared-contract-owned-and-published.md) makes two promises that need
a check behind them: drift is impossible **by construction** because every host
generates from one source, and message evolution follows proto rules - add fields,
never renumber or repurpose a tag. A `.proto` set that has never been compiled is
unverified text, and an evolution rule is worth no more than the check that enforces
it.

## Decision

**`buf` is the contract's verification toolchain**, configured at the repository root,
and the artifact is held to three checks: the set parses and resolves, it conforms to
the standard protobuf naming and layout rules, and it introduces no wire- or
JSON-breaking change against `main`.

**Code generation is not centralized here.** The artifact publishes no generation
templates and pins no per-language plugins. A consumer generates stubs with its own
toolchain, which is what [0006](0006-one-shared-contract-owned-and-published.md)'s
language neutrality requires: the contract is the source, not the build system.

## Rationale

The breaking check is the reason for the decision. `protoc` establishes only that a
file compiles; it cannot tell that a field number was reused or a type renamed, which
is precisely the failure [0006](0006-one-shared-contract-owned-and-published.md)
forbids and precisely the failure that is invisible in review - a renumbered tag looks
like a small diff and silently reinterprets every message already on the wire.

Lint earns its place for the same reason at a smaller scale. Naming is wire-visible: a
service name sits in the gRPC path and an enum value is scoped to its package, not its
enum, so both are frozen the moment anyone generates. Conforming to the standard is
free before that point and a breaking change after it.

Declining to own code generation follows from language neutrality. Pinning generation
plugins would make the contract carry opinions about consumers' build systems and
would quietly privilege whichever languages were pinned.

## Consequences

- The repository root carries a `buf` configuration: the module is the `.proto` tree,
  lint is the standard rule set, and the breaking check is wire and JSON
  compatibility.
- The three commands are documented in the README and CONTRIBUTING.md and are expected
  to pass before any `.proto` change is proposed.
- While the contract is a draft, a deliberate breaking change is still legitimate. The
  check exists to make breakage **intentional**, not impossible.
- No generation template ships with the artifact.
- Release mechanics - publishing, tagging, running these checks in CI - are open.
- Related: [0006](0006-one-shared-contract-owned-and-published.md).
