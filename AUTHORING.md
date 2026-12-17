# Writing a plugin

What a plugin author builds, in order. `PROTOCOL.md` specifies the connection and
`TYPES.md` the payloads; this assembles both into the sequence you implement.

A plugin is a **gRPC client of the host**. It dials the host, authenticates with a
token, and calls its subsystem's service, which the host serves. Any language with
a gRPC library will do (and an Arrow library, if your subsystem moves rows). You
are not required to use a helper library from anyone: generate stubs from the
`.proto` files in this repository and call the services below.

`method` and `metric` are the subsystems written to this model so far. `notify`,
`auth` and `storage` are still to be written to it; each `.proto` says so in a
`[DESIGN-CHECK]` at its top.

## 1. Starting and connecting

1. **Get the host's address and your token.** If the operator starts you, both come
   from your own configuration. If the host starts you, both are in your
   environment (the variable names are a `[DESIGN-CHECK]` in PROTOCOL.md section 1).
2. **Dial the host** with gRPC over HTTP/2. Use TLS when the host is not on your own
   machine (section 4 below). You open no listening port.
3. **Send your token on every call**, in the call metadata:
   `authorization: Bearer <token>`.
4. **Open your subsystem's stream** and keep it open. It is your liveness: the host
   knows you are there while it is open.
5. **Reconnect with backoff** when the stream drops. Keep working from what you
   last had while you are disconnected, if your subsystem allows it (a method does).

If the host refuses you:

- `UNAUTHENTICATED`: the token is missing or unknown. Fix the configuration;
  retrying will not help.
- `PERMISSION_DENIED`: the token is known but may not act as this subsystem (or,
  for a method, is bound to a different method id than the one you sent in `Hello`).
- `UNIMPLEMENTED`: the host does not serve the subsystem version you call
  (PROTOCOL.md section 5).

## 2. Who you are

Your identity comes from your token, never from anything you send. The operator
issues the token, and it says which subsystem you may call and, for a method, which
method id you are. Each running instance gets its own token; instances of the same
method share the method id. The host assigns a method only the devices whose method id is its
own.

A method takes its method id as a setting, alongside the host address and its token,
from an environment variable, a config file or a command-line flag. The operator
chooses the id; do not hard-code one. A method sends it in `Hello`, and the host
refuses the stream when it is not the token's.

Everything else you send in a message (the rest of a method's `Hello`, for example)
describes you to operators and logs. It does not change what you are allowed to do.

## 3. Your subsystem

**Method** (poller, listener, or directory watcher, with its decoder) -
`proto/tsigma/method/v1/method.proto`

One `Connect` stream carries everything.

- **You send `Hello` first:** your method id, execution mode, description and build
  version, and any marks you collected but could not report while you were
  disconnected (`held_marks`).
- **The host sends one `FullAssignment`:** your endpoints and the `Sink` you
  publish to (no sink means collect nothing), plus `listener_config` if you are a
  listener or watcher. Each `Endpoint` carries its complete config (its device
  type's defaults with the device's own settings on top, credentials already
  decrypted), its `source_timezone`, its last `high_water_mark`, and for a polling
  method its `poll_interval` and `poll_timeout`.
- **Then `AssignmentChange`** whenever your assignment changes: endpoints
  `upserted` or `removed`. An upserted endpoint replaces what you had for it, mark
  included.
- **You schedule your own work.** A polling method collects each endpoint every
  `poll_interval` on its own clock. A listener or watcher keeps its receiver open
  for its assigned endpoints.
- **After each collection** you send a `MarkReport` once the sink has acknowledged
  the events, or a `CollectFailure` if the collection failed.
- **`MarkRejected`** means the host did not apply a report. Reset that endpoint's
  mark to the host's last one and carry on; the stream stays open.
- **`CollectNow`** asks a polling method to collect one assigned endpoint once, as
  soon as a collection slot is free, outside its schedule. Report the result as usual.
  If that endpoint is already being collected, that collection is the answer. Leave
  the schedule as it is. Ignore it for an endpoint you are not assigned.

**Metric.** One `Connect` stream: send `Hello` (id, events wanted, reports), receive
`Start`, then committed batches (Ack a position after its final part) and
`GenerateCall`s (reply with a view-model, row batches and an end).

A metric plugin that needs a signal's configuration (approaches, phases, detectors)
calls `GetSignalConfig` with up to 500 signal ids, on the same connection and with the
same bearer token. It gets each signal's whole version list, oldest first; the version
in force at a time is the last one effective at or before it. `CommittedBatch` and
`GenerateCall` carry each signal's config revision: fetch again when it differs from
the one you hold.

**Notify, auth, storage.** Still to be written to this model. Their
`.proto` files describe what each subsystem does; how it holds its connection to
the host is open.

## 4. Transport security

Whether the connection is encrypted is a property of the deployment.

- **On the host's own machine**, you may dial loopback in the clear.
- **Across a network, use TLS.** Your token, and for a method the device
  credentials in your assignment, travel on this connection. Verify the host's
  certificate against the CA or certificate your operator gives you.
- **A self-signed host certificate is normal.** Trusting exactly the one the
  operator names is stricter than a public bundle.

Whether TLS is required for any non-loopback address, and whether mutual TLS
replaces or adds to the token, are `[DESIGN-CHECK]`s in PROTOCOL.md section 2. Do
not rely on plaintext working off the local machine.

## 5. Payload rules that are easy to get wrong

These are a method's; they apply to any plugin that publishes events.

- **Publish UTC.** Convert every event time with the endpoint's `source_timezone`
  before publishing. The host resolved that zone; do not guess one, and do not
  publish controller-local time.
- **Publish where you are told.** Decoded events go to the `Sink` in your
  assignment, never up the stream. If the sink is a kind your build does not
  know, fail the collection rather than sending the events elsewhere.
- **Never drop what you cannot decode.** Bytes that will not decode are published
  as received to the sink's decode-failure path (on JetStream, the decode-failure
  subject). The host flags them for review; discarding them loses data nobody can
  recover.
- **Report a mark only past what was acknowledged.** A `MarkReport` covers only
  events the sink accepted.
- **Keep marks in memory only.** Between collections, keep the mark your last
  collection reached and collect next from it. The host's assignment always
  replaces it. Never write marks to a file or a database: a restarted method
  starts from the host's marks.
- **No build version on the wire.** Provenance headers carry the OpenPhase
  protocol version only, never a software, firmware or build version (ADR-0022).
  Your build version goes in `Hello`, for logs.

## 6. What you do not get

- **No database credentials, no DSN, no schema** for the host's data. Ever. A
  plugin that keeps data of its own gets operator-configured credentials for its
  own namespace only.
- **No filesystem contract.** Do not assume a shared filesystem with the host.
- **No guarantee you are the only instance.** Write nothing to a fixed path.

## 7. Getting data back from the host

Only if your subsystem needs it. A method needs nothing here: everything it needs
arrives in its assignment.

A subsystem that reads data through the host calls those host-served services on
the same connection (PROTOCOL.md "Host data services"). Which exist is defined per
subsystem in its `.proto`.

## 8. Shutting down

How the host asks a plugin to finish and stop is a `[DESIGN-CHECK]` in PROTOCOL.md
section 4. Whatever the signal, a method that stops loses nothing it has reported:
the host holds every mark and reassigns the method's endpoints after a grace
period. Report what has been acknowledged before you exit.

## 9. Settings an operator can change

If your plugin has knobs an operator should tune, such as a retry count, a request
budget or a page size, declare them instead of reading flags (ADR-0028).

1. **Put a JSON Schema in `Hello.settings_schema`**, as JSON text: an object whose
   `properties` name each setting, with a `type`, a `default` and, where it helps,
   `minimum`, `maximum`, `enum` and a `description`. The host draws the admin form
   from it and seeds the first values (revision 1) from the defaults.
2. **Expect a `Settings` message** right after Hello, on every connection, and again
   whenever an operator changes the values. Each carries the values and a revision.
3. **Validate the values yourself.** The host checks nothing. Reply with a
   `SettingsResult` naming the revision: `ok` when you have applied the values, or
   `ok: false` with an `error` the operator will read. On a refusal, keep the values
   you had. Never repeat a secret value in `error`.
4. **Apply at a safe point.** A method applies new settings between collections,
   never during one.

Leave `settings_schema` empty if you have no settings, and you will never be sent
one. Settings that name a secret (a key containing `password`, `secret`, `token`
or `api_key`) are kept sealed in the host's database and sent to you opened.

## 10. Declaring yourself to a host

The operator registers a plugin by issuing its token. That registration is
host-specific and not part of this contract, but every host needs the same facts:

- a name, unique among that host's plugins;
- which subsystem it calls and, for a method, its method id;
- whether the host starts its process (and the command to run) or the operator
  does.

Check your host's documentation for the format it expects.

## Minimal polling method, in pseudocode

```
conn  = grpc_dial(config.host_address, tls = config.tls)
md    = {"authorization": "Bearer " + config.token}
held  = []                                  # marks not yet reported

loop forever:
    stream = MethodService(conn).Connect(metadata = md)
    stream.send(Hello(method_id = config.method_id,
                      execution_mode = EXECUTION_MODE_POLLING,
                      version = BUILD_VERSION, held_marks = held))
    held = []
    a = stream.recv().full_assignment
    sink = open_sink(a.sink)                 # reject a kind you do not know
    endpoints = {ep.device_id: ep for ep in a.endpoints}
    marks = {id: ep.high_water_mark for id, ep in endpoints}   # memory only

    on message m from stream:
        if m.assignment_change:
            for ep in m.assignment_change.upserted:
                endpoints[ep.device_id] = ep
                marks[ep.device_id] = ep.high_water_mark
            for id in m.assignment_change.removed:
                delete endpoints[id], marks[id]
        if m.mark_rejected:
            id = m.mark_rejected.device_id
            marks[id] = endpoints[id].high_water_mark
        if m.collect_now and m.collect_now.device_id in endpoints:
            collect_soon(endpoints[m.collect_now.device_id])   # once; not twice at a time

    every ep.poll_interval, for each ep in endpoints:
        try:
            mark = marks[ep.device_id]       # unset on first collection
            for raw in fetch_since(ep.config, mark, timeout = ep.poll_timeout):
                events, bad = my_parser(raw)
                to_utc(events, ep.source_timezone)
                sink.publish(ep.device_id, events)     # waits for the ack
                if bad: sink.publish_failure(ep.device_id, bad)
                mark = advance(mark, raw)              # only after the ack
            marks[ep.device_id] = mark
            report(MarkReport(device_id = ep.device_id, mark = mark))
        except err:
            report(CollectFailure(device_id = ep.device_id, at = now(),
                                  reason = str(err)))

    on stream drop:
        keep collecting; report() adds each MarkReport to `held`
        reconnect with backoff
```
