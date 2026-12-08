# 0017. Privileged-tier enforcement mechanism

- Status: Open
- Date: 2026-06-27

## Context

The privileged tier (auth, storage; [0011](0011-trust-tiers.md)) must be enforced by a
**host-side gate** - a plugin cannot connect as `auth` or `storage` without
authorization - **not** by operator discipline ("should install only vetted ones"). A
trust root protected only by "should" is not protected. But **who authorizes**
depends on **who operates the deployment**: a controller-unit vendor, a third-party
integrator, or a DOT or agency itself - each implies a different trust anchor.

## Decision

**OPEN.** The **requirement** is fixed: the gate is the token
([0007](0007-every-plugin-dials-the-host.md)). A token authorizes the subsystems its
holder may call, and no plugin can call `auth` or `storage` without a token issued
for it. **Who may issue such a token, and on what evidence,** is not decided. Options:

- **Signed plugins** - the host verifies a publisher key before issuing. Open
  sub-question: whose key (OpenPhase first-party, a DOT-sanctioned signer, the
  integrator)?
- **Operator allowlist** - binary hash or identity keyed to the permitted subsystem.
- **Explicit per-binary approval** by the operator.

These may combine, and may differ by operator type.

## Rationale (for leaving it open)

The operator-identity question (CU vendor, integrator, DOT) changes the trust anchor
and must be resolved before a mechanism can be chosen. It is more urgent than the
deferred vendor-licensing and sandboxing questions, because it guards the identity
and data trust roots.

## Consequences

- PROTOCOL.md section 6 carries the requirement and flags the mechanism as open.
- The **shape** of `auth` and `storage` is unaffected - the gate is host policy, not
  service shape - so this does not block writing or implementing those subsystems.
- Related: [0007](0007-every-plugin-dials-the-host.md), [0011](0011-trust-tiers.md).
