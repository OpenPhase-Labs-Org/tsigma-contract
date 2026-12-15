# TSIGMA Contract

The single, shared, language-neutral standard that **every** TSIGMA host and
**every** vendor plugin builds against.

A conforming host may be written in any language. Each is an **implementation of
this one contract**, not a contract of its own. The contract is owned by
**OpenPhase-Labs** and published under **MPL-2.0** as a versioned artifact,
governed here rather than inside any host's codebase: a change is made once, in
this repository, and consumed from it.

## Why it exists

A vendor builds one plugin against the `.proto` set in this repository. The
interface is governed here, versioned here, and published under MPL-2.0 - not
defined inside the software that happens to load it. A vendor targets a standard
that cannot be changed under them at an implementer's convenience.

That holds across builds. TSIGMA is MPL-2.0: anyone may run their own, extend it
privately, and offer it as a service. A plugin written against this contract
works on any of them, because conformance is to the contract and not to one
organisation's build. The ecosystem does not fragment when someone forks.

## What is in it

| Piece | File(s) | Purpose |
|-------|---------|---------|
| Plugin wire protocol (draft) | [`PROTOCOL.md`](PROTOCOL.md) | every plugin dials the host; host-started or operator-started is a deployment choice (ADR-0007) - address and token, authentication, liveness, shutdown, versions |
| Wire-type conventions | [`TYPES.md`](TYPES.md) | Apache Arrow IPC for bulk/tabular; protobuf for structured/small; no language-native serialization on the wire |
| Per-subsystem service contracts | [`proto/`](proto/) | one `.proto` package per **wire** plugin subsystem: method, auth, notify, storage, metric (five). A metric plugin also serves the reports read from its data. Validation is core to the host - see below. |
| Metric modules | [`adr/0026`](adr/0026-metric-modules-are-webassembly-for-the-browser.md) | browser-side metrics are WebAssembly modules, not a wire subsystem: events in and points out as Arrow IPC |
| Sensor payloads | [`proto/tsigma/sensor/v1/`](proto/tsigma/sensor/v1/) | bus payloads for roadside sensors, not a service: `SpeedEventBatch` carries per-vehicle speeds as observed |
| Version | [`VERSION`](VERSION) | the contract's SemVer |

**Validation is core, not a wire subsystem.** The poison-aware validation/integrity
spine (the post-ingest layer pipeline and the ingest-time integrity program) is
in-process first-party code in a conforming host and has **no contract here**: data
integrity is the host's own responsibility and is deliberately not delegated to a
plugin. It shares the registry shape of the wire subsystems, which is why prose
elsewhere may list "validator" among the subsystems, but it carries no `.proto` and
loads no binary. See PROTOCOL.md section 6.

## Single source of truth

Hosts and plugins **codegen from this artifact**; none keeps a private copy.

**Go:** import the generated code this repository publishes, never a copy of your
own:

```
go get github.com/OpenPhase-Labs-Org/tsigma-contract
import methodv1 "github.com/OpenPhase-Labs-Org/tsigma-contract/gen/go/tsigma/method/v1"
```

Go registers every message by name when a program starts, so a host, a plugin and any
library they share must all use the same generated packages
([0020](adr/0020-buf-as-verification-toolchain.md)).

**Every other language:** generate service stubs with whatever protobuf/gRPC codegen
your language provides (`grpcio-tools` and its equivalents elsewhere).

A host serves the generated services; a plugin dials the host as a gRPC client of
them ([`PROTOCOL.md`](PROTOCOL.md)). No helper library is needed on either side.

Interoperability is enforced **by construction** (one source, many codegens), not
by vigilance.

## Verifying a change

[`buf.yaml`](buf.yaml) configures the checks this contract is held to. From the
repository root:

```
buf build      # the .proto set parses and resolves
buf lint       # naming and layout conform to the protobuf standard
buf breaking --against '.git#branch=main'   # no wire- or JSON-breaking change
buf generate && git diff --exit-code gen/   # the published Go code matches the .proto files
```

`buf breaking` is the one that matters most. Message evolution here is additive
by rule - add fields, never renumber or repurpose a tag - and that rule is worth
no more than the check that enforces it. Run all four before proposing a change
to any `.proto`.

## A vendor plugin

A vendor implements one subsystem contract (or several - a binary may implement
more than one), builds against the published stubs in any gRPC-capable language,
and ships it. The plugin dials the host with the token the operator issued it;
whether the operator or the host starts its process is a deployment choice.

**Start with [`AUTHORING.md`](AUTHORING.md)** - what you build, in the order you
build it. [`PROTOCOL.md`](PROTOCOL.md) is the envelope spec, [`TYPES.md`](TYPES.md)
the payload spec, and the per-subsystem `.proto` files are the authority for the
RPCs themselves.

## Governance and versioning

- The **contract** carries its own SemVer (see `VERSION`). Message evolution
  follows proto rules: add fields, never renumber or repurpose a tag.
- Each **subsystem** is versioned by its `.proto` package (ADR-0009). The plugin
  wire protocol ([`PROTOCOL.md`](PROTOCOL.md)) carries no version of its own.
- This artifact lives as its **own standalone repository**, separate from any
  host's codebase, and is **published** under MPL-2.0 by OpenPhase-Labs.

## Status

**DRAFT.** The governance, the plugin wire protocol, the wire-type conventions,
all **five wire subsystem contracts** (`method`, `notify`, `auth`, `storage`,
`metric`), and the **27 contract ADRs** ([`adr/`](adr/)) are authored,
and the `.proto` set builds and lints clean (ADR-0020). `method` and `metric` are written to the
plugin wire protocol; `notify`, `auth` and `storage` are still to be
written to it (ADR-0007).

It stays draft until a TSIGMA host implements it. A contract is proven by a host
built against it, not by the completeness of its own documents - so the version
is not pinned to a release yet, and while it is draft a deliberate breaking
change is still legitimate. The checks above exist to make breakage
**intentional**, not impossible.

Open items are flagged in-file: the privileged-tier enforcement mechanism
(ADR-0017), the auth login-flow transport's final shape (ADR-0018, leaning shape
a), release mechanics - publishing, tagging, CI (ADR-0020), the open
`[DESIGN-CHECK]`s in `method.proto` (ADR-0022, ADR-0023) and `PROTOCOL.md`
(ADR-0007), and the metric module's export
names and memory conventions (ADR-0026).

## License

Copyright (c) 2026 OpenPhase Labs, LLC.

Licensed under the Mozilla Public License, Version 2.0. See [`LICENSE`](LICENSE).
