# 0016. No query crosses between a plugin and the host; host services take typed keys and facts

- Status: Proposed
- Date: 2026-06-27

## Context

A query interface is easy to build with a SQL escape hatch in it - a `where`
fragment, a filter string - guarded only by the convention that callers are in-house
code that will not interpolate untrusted input. Across a plugin boundary that
convention does not hold: the caller is a vendor binary.

## Decision

**Raw SQL, or any vendor-composed query, never crosses the plugin connection.** Every
host-served call takes typed keys or typed facts that the host acts on under its own
session. No field carries a query fragment. Where a filter is needed, it is a
structured, typed parameter the host compiles itself.

## Rationale

A raw-query field would hand an untrusted plugin arbitrary queries against the host's
session - the opposite of the containment in
[0010](0010-no-host-data-to-plugins.md) and the trust model in
[0011](0011-trust-tiers.md). Typed parameters - an explicit value set, a membership
test, a structured predicate - cover the cases a fragment would be reached for.

## Consequences

- The auth provider's session, provisioning and audit callbacks take typed facts.
- A host-served call added later is bound by this rule: a new need is served by
  adding a typed field, never a query escape hatch.
- Related: [0010](0010-no-host-data-to-plugins.md), [0011](0011-trust-tiers.md).
