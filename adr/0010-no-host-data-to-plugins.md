# 0010. No plugin gets the host's database credentials or schema; the host answers on the plugin's connection

- Status: Proposed
- Date: 2026-06-27

## Context

Some plugins need data or services from the host: an auth provider records sessions
and provisions users, a metric plugin needs the events the host stored. Handing a
plugin database credentials would make every vendor binary a direct database client
with whatever reach those credentials carry.

## Decision

**No plugin is given credentials to, or the schema of, the host's data.** What a
plugin needs from the host, it gets as calls the host serves on the plugin's own
connection ([0007](0007-every-plugin-dials-the-host.md)), answered from the host's
own session under the operator's access policy.

- A **method** needs no host data services. Its endpoints, sink and marks reach it on
  its assignment stream
  ([0023](0023-a-method-is-assigned-its-devices-over-one-stream.md)).
- A **metric plugin** is fed the committed events it declared, and writes its own
  tables in its own namespace with database credentials the operator configures for
  it, not the host
  ([0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md)).
  Those credentials reach only its own namespace.
- An **auth provider** has session, provisioning and audit callbacks.

A host serves one agency. Nothing in the contract carries a tenant.

## Rationale

- Host mediation - **not a sandbox** - is what contains an untrusted plugin: it can
  compute, but it reaches only what the host hands it. That removes the need for a
  WebAssembly or OS sandbox for a plugin process.
- A host answering from its own session applies the operator's access policy; a
  plugin with its own database access would route around it.
- What a host serves takes typed keys and typed facts, never a query
  ([0016](0016-no-query-crosses-to-a-plugin.md)).

## Consequences

- No `.proto` carries a DSN, a database credential for the host's data, or a schema.
- This is the containment that makes the untrusted tier safe
  ([0011](0011-trust-tiers.md)).
- Related: [0011](0011-trust-tiers.md), [0016](0016-no-query-crosses-to-a-plugin.md),
  [0025](0025-metric-plugins-own-their-data-and-are-fed-committed-batches.md).
