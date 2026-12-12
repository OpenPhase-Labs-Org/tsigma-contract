# Contributing to the TSIGMA Contract

This repository is a **contract**, not an application. It defines the boundary
between a TSIGMA host and the plugins it loads, and it does nothing by itself.
A change here is a change to everyone's interface at once — every host, and
every vendor plugin already built against it.

That makes the bar different from ordinary code review. The question is not
"does this work," it is **"can an implementer read this and get it right without
asking anyone."**

> Writing a plugin rather than changing the contract? You want
> [AUTHORING.md](AUTHORING.md). This document is for changing the contract
> itself.

This supplements the OpenPhase Labs
[organization contributing guide](https://github.com/OpenPhase-Labs-Org/.github/blob/main/CONTRIBUTING.md);
where the two differ, this file wins.

---

## The four gates

Every change to a `.proto` must pass all four before you open a pull request
([0020](adr/0020-buf-as-verification-toolchain.md)):

```
buf build                                    # the set parses and resolves
buf lint                                     # naming and layout conform
buf breaking --against '.git#branch=main'    # no wire- or JSON-breaking change
buf generate                                 # regenerate the published Go code
git diff --exit-code gen/ go.mod go.sum      # ...and commit it with the .proto change
```

`buf generate` uses `protoc-gen-go` v1.36.6 and `protoc-gen-go-grpc` v1.5.1 from
your `PATH`. Use exactly those versions: each writes its version into the files it
generates, so another version shows up as a diff in every file. Commit the
regenerated `gen/go/` in the same change as the `.proto` edit; the last command
passes only when nothing is left to commit.

`buf breaking` is the one that matters. `protoc` proves a file compiles; it
cannot tell you that a field number was reused or a message renamed — which is
exactly the failure this contract forbids and exactly the failure that is
invisible in review, because a renumbered tag looks like a trivial diff and
silently reinterprets every message already on the wire.

**While the contract is pre-release, a deliberate breaking change is still
legitimate.** The gate exists to make breakage *intentional*, not impossible. If
`buf breaking` fires and you meant it, say so in the pull request and explain
what implementers have to do. If it fires and you did not mean it, you just
avoided shipping a silent incompatibility.

---

## Decisions are recorded, not just made

Design decisions live in [`adr/`](adr/). If your change alters a decision, or
makes one, it needs a record. Records 0001 to 0005 say how records work; read
them before writing one.

Three conventions that catch people out:

- **A proposed record is edited in place.** While the contract is a draft, change
  the record that holds the decision so it states the decision as it now stands.
  Do not add amendment sections, supersede notes or an account of earlier drafts.
  Once a record is accepted it is never rewritten; a new record supersedes it
  ([0004](adr/0004-a-record-changes-in-place-until-accepted.md)).
- **Records must be self-contained.** A record's reasoning has to hold for
  someone who has only this repository. Do not justify a decision by pointing at
  an implementation — implementations get replaced, and the record goes stale
  with them.
- **Name an external artifact, never locate it.** No repository URLs, hosts,
  accounts or filesystem paths; they break the moment the thing moves.

The `.proto` files and the prose docs cite ADRs. An ADR names a contract file only
when the decision is about it, and never links to one
([0005](adr/0005-records-cite-nothing-outward.md)).

---

## Rules the contract already committed to

These are settled. A change that contradicts one is not a pull request, it is an
ADR proposing to reverse a decision — which is welcome, but it is a different
conversation and it comes first.

- **No message approaches the gRPC cap, and the cap is never raised**
  ([0013](adr/0013-never-send-max.md)). Any RPC carrying file bytes or returning
  rows streams instead: bounded chunks in, bounded Arrow batches out. If you are
  adding an RPC that could carry an unbounded payload, it streams.
- **Arrow for bulk and tabular, protobuf for structured and small, and no
  language-native serialization on the wire**
  ([0012](adr/0012-wire-types-arrow-protobuf.md)). A host-native table object
  never crosses the boundary.
- **Subsystems are versioned independently**
  ([0009](adr/0009-per-subsystem-versioning.md)). A breaking `method/v2` must
  not invalidate anyone's `metric` plugins. No `.proto` here imports another
  subsystem's `.proto` — that coupling is what the per-subsystem split exists to
  prevent, so duplicate the enum rather than import it.
- **A plugin gets no database credentials and no schema** for the host's data
  ([0010](adr/0010-no-host-data-to-plugins.md)). A metric plugin holds
  credentials for its own namespace only
  ([0025](adr/0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md)).
- **No vendor-composed query crosses the boundary**
  ([0016](adr/0016-no-query-crosses-to-a-plugin.md)). Host-served calls take
  typed keys and typed facts. If you find yourself adding a field that carries a
  fragment of a query, stop.
- **Validation and the integrity spine are host-core**
  ([0014](adr/0014-integrity-spine-ownership.md),
  [0015](adr/0015-validation-is-core.md)). Do not add a surface that lets an
  untrusted plugin supply decoded events, identity, or validation metadata.

---

## Trust tier matters for what you are touching

The wire boundary is uniform; the trust posture is not
([0011](adr/0011-trust-tiers.md)).

- **Contained by what it owns** — `metric`. It can damage only its own
  namespace; ask what a plugin could do to it with the surface you are adding.
- **Untrusted-vendor-OK** — `method`, `notify`. Assume an
  arbitrary vendor binary implements this and ask what it could do with the
  surface you are adding.
- **Privileged** — `auth` and `storage`. These are trust roots that mediation
  cannot contain: auth asserts identity, storage holds the data. A change here
  needs its security argument made explicitly in the pull request, not left
  implied.

---

## Documentation is part of the change

The prose is normative here, not decoration.

- [`PROTOCOL.md`](PROTOCOL.md) — the envelope: connecting, authentication,
  liveness, shutdown, versions
- [`TYPES.md`](TYPES.md) — the payloads: Arrow schemas, presence and nullability
- [`AUTHORING.md`](AUTHORING.md) — the plugin author's sequence
- [`adr/README.md`](adr/README.md) — the decision index

If you change a `.proto`, update whichever of these describes it, **in the same
change**. A document describing the previous shape is worse than no document,
because it is believed. If you add or change an ADR, keep its row in the index current —
and an index that lists a record that does not exist, or omits one that does, is
its own defect.

---

## Pull request checklist

- [ ] `buf build`, `buf lint`, and `buf breaking` all pass — or the break is
      deliberate and the description says what implementers must do
- [ ] `gen/go/` regenerated and committed with the `.proto` change
- [ ] Field numbers unchanged; nothing renumbered, nothing reused
- [ ] No subsystem `.proto` imports another subsystem's `.proto`
- [ ] Prose docs updated in the same change
- [ ] An ADR added or edited if this alters a decision; the index row matches
- [ ] For `auth` or `storage`, the security argument is stated explicitly
- [ ] The description explains the *why*
