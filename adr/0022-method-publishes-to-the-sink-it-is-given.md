# 0022. A method publishes decoded events, in UTC, to the sink the host names

- Status: Proposed
- Date: 2026-11-13

## Context

A method holds the decoded events ([0021](0021-a-method-collects-and-decodes.md)).
They have to reach storage, every subscriber has to read them the same way whatever
produced them, and their times have to be correct whatever time convention the
controller's format uses.

## Decision

The host names a **sink** in the method's assignment
([0023](0023-a-method-is-assigned-its-devices-over-one-stream.md)), and the method
publishes its decoded events there. The sink is one of:

- **NATS JetStream** - events as `openphase.v1` batches, device identity in the
  subject. Bytes that will not decode are published as received to a decode-failure
  subject, never dropped.
- **The host** itself.

Further destinations are added as new members of `Sink`.

The method publishes **UTC**. The host gives each endpoint's `source_timezone` in the
assignment, and the method converts with it.

**Provenance** travels in NATS headers: the collection method (`Tsigma-Method`), the
decoder (`Tsigma-Decoder`), and the OpenPhase protocol version the batch is encoded in
(`OpenPhase-Version`, e.g. `1.1.1`). A message on the decode-failure subject also
carries the reason (`Tsigma-Failure`). No header carries a software, firmware or build
version - of the method, its decoder, or the controller.

**Device facts** a format's own header states travel in NATS headers on each event
message, only when known: the device's IP address (`Tsigma-Device-Ip`), its 48-bit MAC
address, upper-case and colon-separated (`Tsigma-Device-Mac`), and the phases it has in
use, ascending and comma-separated (`Tsigma-Phases-In-Use`, e.g. `2,4,6,8`). When one
collection reads several files, the newest file's header is sent. A value that does not
parse is left out. The host compares them with its records (controller replacement,
configured phases); a subscriber may ignore them.

## Rationale

- The method already holds the decoded events; sending them through the host to reach
  the stream adds a hop and a second process that must stay up.
- One output form, `openphase.v1`, is what a native controller or a sidecar publishes
  too. A subscriber cannot tell, and need not.
- The host resolves the zone; passing it in means the events are correct when they
  leave the method, so no subscriber has to know a format's time convention.
- Provenance names who produced a batch and how it is encoded. A build version would
  tie stored data to release numbers that mean nothing to a reader of the data.
- Device facts travel with the events because a producer with no host connection - a
  sidecar, a native controller, another agency's shared stream - has nowhere else to put
  them, and integrity checks run where events are consumed
  ([0014](0014-integrity-spine-ownership.md)). Headers keep the event payload unchanged.

## Consequences

- No event payload crosses the plugin connection; the method surface is structured
  protobuf only ([0012](0012-wire-types-arrow-protobuf.md)).
- A method's build version (`Hello.version`) is for operators and logs only.
- Validation runs where events are consumed, not between decode and publish. A
  subscriber other than the host receives events unvalidated
  ([0014](0014-integrity-spine-ownership.md)).
- Open: whether the host assigns subjects, and the shape of the host sink. Both are
  marked `[DESIGN-CHECK]` in `method.proto`.
- Related: [0014](0014-integrity-spine-ownership.md),
  [0021](0021-a-method-collects-and-decodes.md),
  [0023](0023-a-method-is-assigned-its-devices-over-one-stream.md),
  [0024](0024-the-host-holds-every-mark.md).
