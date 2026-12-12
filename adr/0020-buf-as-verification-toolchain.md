# 0020. `buf` is the contract's verification toolchain, and the contract publishes its Go code

- Status: Proposed
- Date: 2026-09-07

## Context

[0006](0006-one-shared-contract-owned-and-published.md) makes two promises that need
a check behind them: drift is impossible **by construction** because every host
generates from one source, and message evolution follows proto rules - add fields,
never renumber or repurpose a tag. A `.proto` set that has never been compiled is
unverified text, and an evolution rule is worth no more than the check that enforces
it.

Go needs more than one source of `.proto` files. Generated Go code registers every
message by its full name when a program starts, so two Go packages generated from the
same files cannot both be linked into one program. A host, a plugin and a helper
library that each generate their own copy cannot be built together.

## Decision

**`buf` is the contract's verification toolchain**, configured at the repository root,
and the artifact is held to three checks: the set parses and resolves, it conforms to
the standard protobuf naming and layout rules, and it introduces no wire- or
JSON-breaking change against `main`.

**The contract publishes its generated Go code.** The repository root is the Go
module `github.com/OpenPhase-Labs-Org/tsigma-contract`, and `buf generate` writes the
Go messages and gRPC services to `gen/go/`, where they are committed. Every Go host,
plugin and helper library imports those packages and generates none of its own. A
fourth check holds the committed code to the `.proto` files: regenerating changes
nothing.

Every other language generates its own code from the `.proto` files with its own
toolchain.

## Rationale

The breaking check is the reason for the toolchain. `protoc` establishes only that a
file compiles; it cannot tell that a field number was reused or a type renamed, which
is precisely the failure [0006](0006-one-shared-contract-owned-and-published.md)
forbids and precisely the failure that is invisible in review - a renumbered tag looks
like a small diff and silently reinterprets every message already on the wire.

Lint earns its place for the same reason at a smaller scale. Naming is wire-visible: a
service name sits in the gRPC path and an enum value is scoped to its package, not its
enum, so both are frozen the moment anyone generates. Conforming to the standard is
free before that point and a breaking change after it.

Go is published because Go cannot do without one shared copy: a host and the plugins
and libraries it is built with must import the same generated packages. Publishing
them also means a Go author who uses no helper library imports the same types as one
who does. Languages without that constraint keep generating their own, so the
contract still carries no opinion about their build systems.

## Consequences

- The repository root carries a `buf` configuration: the module is the `.proto` tree,
  lint is the standard rule set, and the breaking check is wire and JSON
  compatibility. It also carries `buf.gen.yaml`, `go.mod` and the generated `gen/go/`.
- Every `go_package` names a package under
  `github.com/OpenPhase-Labs-Org/tsigma-contract/gen/go/`.
- The four checks are documented in the README and CONTRIBUTING.md and are expected to
  pass before any `.proto` change is proposed. Regeneration uses the generator versions
  CONTRIBUTING.md names, so its output does not differ by who ran it.
- Go users take a contract version as a Go module version, from the repository's tags.
- While the contract is a draft, a deliberate breaking change is still legitimate. The
  check exists to make breakage **intentional**, not impossible.
- Running these checks in CI is open.
- Related: [0006](0006-one-shared-contract-owned-and-published.md).
