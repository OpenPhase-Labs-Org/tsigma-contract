# Architecture Decision Records - TSIGMA Contract

These records hold the **contract's** decisions and **why** they were made: the
reasoning that is otherwise lost once it is implicit in the `.proto` files and
PROTOCOL.md. Decisions about a host's own design live with that host.

How records are written, when a decision earns one, how a record changes, and what it
may cite are records themselves: [0001](0001-decisions-are-recorded.md) to
[0005](0005-records-cite-nothing-outward.md). The contract is a draft, so every record
is edited in place until it is accepted
([0004](0004-a-record-changes-in-place-until-accepted.md)).

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-decisions-are-recorded.md) | The contract's decisions are recorded, one per record | Proposed |
| [0002](0002-the-record-format.md) | One record format, numbered sequentially with the number as identity | Proposed |
| [0003](0003-when-a-decision-earns-a-record.md) | A decision earns a record when reversing it is expensive or constrains work not yet done | Proposed |
| [0004](0004-a-record-changes-in-place-until-accepted.md) | A record changes in place until it is accepted, and is superseded after | Proposed |
| [0005](0005-records-cite-nothing-outward.md) | Records cite nothing outside the contract | Proposed |
| [0006](0006-one-shared-contract-owned-and-published.md) | One shared contract, owned by OpenPhase Labs, LLC and published under MPL-2.0 | Proposed |
| [0007](0007-every-plugin-dials-the-host.md) | Every plugin dials the host; who starts it is a deployment choice | Proposed |
| [0008](0008-per-subsystem-contract-set.md) | Per-subsystem contract set, not one monolithic contract | Proposed |
| [0009](0009-per-subsystem-versioning.md) | Each subsystem is versioned by its package; the connection carries no version | Proposed |
| [0010](0010-no-host-data-to-plugins.md) | No plugin gets the host's database credentials or schema; the host answers on the plugin's connection | Proposed |
| [0011](0011-trust-tiers.md) | Trust tiers: untrusted-vendor-OK, contained by what it owns, and privileged | Proposed |
| [0012](0012-wire-types-arrow-protobuf.md) | Wire types: Arrow IPC for bulk and tabular, protobuf for structured and small; no language-native serialization | Proposed |
| [0013](0013-never-send-max.md) | never-send-max: batch and stream, never raise the gRPC cap | Proposed |
| [0014](0014-integrity-spine-ownership.md) | The host owns the integrity spine; a method never supplies identity or integrity | Proposed |
| [0015](0015-validation-is-core.md) | Validation is core, never a wire plugin | Proposed |
| [0016](0016-no-query-crosses-to-a-plugin.md) | No query crosses between a plugin and the host; host services take typed keys and facts | Proposed |
| [0017](0017-privileged-tier-enforcement.md) | Privileged-tier enforcement mechanism | Open |
| [0018](0018-auth-login-flow-transport.md) | Auth login-flow transport over the gRPC wire (HTTP-over-gRPC) | Proposed (leaning shape a) |
| [0019](0019-report-view-model-richness.md) | Report view-model richness: minimal for now | Proposed (minimal for now) |
| [0020](0020-buf-as-verification-toolchain.md) | `buf` is the contract's verification toolchain, and the contract publishes its Go code | Proposed |
| [0021](0021-a-method-collects-and-decodes.md) | A method collects and decodes as one component; there is no decoder subsystem | Proposed |
| [0022](0022-method-publishes-to-the-sink-it-is-given.md) | A method publishes decoded events, in UTC, to the sink the host names | Proposed |
| [0023](0023-a-method-is-assigned-its-devices-over-one-stream.md) | A method dials the host and is assigned its devices over one stream | Proposed |
| [0024](0024-the-host-holds-every-mark.md) | The host holds every high-water mark; the method keeps only its last one in memory | Proposed |
| [0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md) | Metric plugins own their data and are fed committed batches | Proposed |
| [0026](0026-metric-modules-are-webassembly-for-the-browser.md) | Metric modules are WebAssembly modules for the browser | Proposed |
| [0027](0027-reports-are-served-by-metric-plugins.md) | Reports are served by metric plugins; there is no report subsystem | Proposed |
| [0028](0028-plugins-declare-their-settings-and-validate-them.md) | Plugins declare their settings and validate them; the host stores them | Proposed |
| [0029](0029-the-host-can-ask-a-method-to-collect-a-device-now.md) | The host can ask a polling method to collect one device now | Proposed |
| [0030](0030-reports-declare-how-their-results-are-charted.md) | Reports declare how their results are charted | Proposed |

## Adding a record

Copy the shape in [0002](0002-the-record-format.md) to the next number, fill it in,
and add a row to the index.
