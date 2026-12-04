# Writing a plugin

What a plugin author builds, in order. `PROTOCOL.md` specifies the envelope and
`TYPES.md` the payloads; this assembles both into the sequence you implement.

A plugin is **one executable** that serves gRPC. Any language with a gRPC and an
Arrow library will do. You are not required to use a helper library from anyone -
generate stubs from the `.proto` files in this repository and implement the
services below.

## 1. Startup sequence

Your executable does these five things, in this order, before it is useful:

1. **Check the magic cookie.** Read env `TSIGMA_PLUGIN_MAGIC`. If it is not
   `tsigma-plugin-v1`, write a line to stderr and exit non-zero. This stops a
   plugin being run as an ordinary program and an ordinary program being loaded
   as a plugin. It is a guard, not a secret.
2. **Bind a listener** on `127.0.0.1:0` (or a unix socket) and note the address
   the OS gave you.
3. **Start the gRPC server** with every service in section 2 registered.
4. **Print the handshake line to stdout, then flush**:
   `1|1|tcp|127.0.0.1:PORT|grpc`
   Fields are `CORE|APP|NETWORK|ADDRESS|PROTOCOL`. `CORE` is `1`. `APP` is the
   plugin wire-protocol version, currently `1`. `NETWORK` is `tcp` or `unix`.
   `PROTOCOL` is `grpc`. One line, no leading whitespace, flushed - a host that
   does not see it before its timeout kills you.
5. **Serve until shut down.** Do not exit after the handshake unless you are a
   cron-model plugin, which runs once and exits.

Anything else you write to stdout or stderr is drained by the host and logged;
it will not wedge you, but the FIRST line of stdout must be the handshake.

## 2. Services you must serve

Three, whatever your subsystem:

| Service | Where it is defined | Why |
|---|---|---|
| your subsystem service | `proto/tsigma/<subsystem>/v1/` | the work |
| `grpc.health.v1.Health` | standard gRPC health proto | the host polls it; unhealthy or unreachable means unavailable |
| `plugin.GRPCController` | `proto/vendor/go-plugin/grpc_controller.proto` | graceful shutdown; without it the host kills your process |

`grpc.health.v1` is not vendored here - take it from your gRPC distribution.

## 3. Your subsystem

Implement the RPCs in your subsystem's `.proto`. Every subsystem has a
`Describe` that the host calls once at registration; what it returns is how the
host knows what you can do.

**Method** (poller / listener, and its decoder) - `proto/tsigma/method/v1/method.proto`
- `Describe`, `HealthCheck`, then `Poll` for a scheduled fetch or `Listen` for a
  long-lived receiver, per your `execution_mode`.
- You collect **and** decode one controller format. Each request hands you
  your endpoints (with decrypted config, `source_timezone` and last high-water
  mark) and a `Sink`. You publish decoded events to the sink and return each
  endpoint's new high-water mark.

**Metric** (derived data and its reports) - `proto/tsigma/metric/v1/metric.proto`
- `Describe`, `HealthCheck`, `Consume` and `Generate`. You run continuously.
- `Describe` declares the events you need and the reports you serve.
- On `Consume` the host streams the committed events you declared. Write what you
  derive to your own namespace, then `Ack` the position. Make writes idempotent:
  you may see a batch twice.
- `Generate` runs one of your reports from your own data: exactly one
  `ViewModel` first, then zero or more Arrow batches of rows.

**Notify** - `proto/tsigma/notify/v1/notify.proto`
- `Describe` and `Send`. `Send` is advisory: a non-OK result is logged by the
  host and never blocks ingestion.

## 4. Payload rules that are easy to get wrong

- **Publish UTC.** Convert every event time with the endpoint's
  `source_timezone` before publishing. The host resolved that zone; do not
  guess one, and do not publish controller-local time.
- **Publish where you are told.** Decoded events go to the request's `Sink`,
  never back up the `Poll` or `Listen` stream. If the sink is a kind your build
  does not know, fail the request rather than sending the events elsewhere.
- **Never drop what you cannot decode.** Bytes that will not decode are
  published as received to the sink's decode-failure path (on JetStream, the
  decode-failure subject). The host flags them for
  review; discarding them loses data nobody can recover.
- **Advance a mark only past what was acknowledged.** The high-water mark you
  return covers only events the sink accepted. On an error, return the furthest
  acknowledged point - possibly the mark you were given.
- **Keep nothing.** Your marks live with the host. Do not write them to a file
  or a database; the next request tells you where to start.

## 4a. If a host dials you over a network

A plugin launched as a child process listens on loopback and needs no transport
security - nothing leaves the machine. A plugin an orchestrator runs (systemd,
k8s) is dialled across a network, and then two things are true: the ingestion
data crosses a wire, and the broker hands you a callback INTO the host. Serve
TLS on that listener.

- **A self-signed certificate is fine**, and is the normal case. An operator
  points their host at your certificate, or at the CA that issued it. That
  trusts exactly one issuer, which is stricter than a public bundle.
- **Issue it for the name the host will dial** - the service name, usually. If
  the host dials a pod IP instead, the operator overrides the name their end
  checks against; the certificate is still verified.
- **Mutual TLS is worth supporting.** Ask for a client certificate and you can
  tell whether the thing calling you is the host. On a connection that is about
  to hand you a data-plane callback, that matters in both directions.

A host may refuse to dial a non-loopback address in the clear. Do not rely on
plaintext working off the local machine.

## 5. What you do not get

- **No database credentials, no DSN, no schema** for the host's data. Ever. A
  metric plugin gets operator-configured credentials for its own namespace only.
- **No filesystem contract.** Paths the host gives you are the host's business;
  do not assume a shared filesystem.
- **No guarantee you are the only instance.** Write nothing to a fixed path.

## 6. Getting data back from the host

Only if your subsystem needs it. A method needs nothing here: everything it
needs arrives in the request.

The single connection carries a `GRPCBroker` that brokers connections in both
directions, so you can dial back to host-served services. Which services exist is
per subsystem and defined in that subsystem's `.proto`; the auth provider's
session, provisioning and audit callbacks are the ones that exist today.

A metric plugin uses no broker services: its events arrive on `Consume`, and its
reports read its own data.

## 7. Shutting down

Implement `GRPCController.Shutdown`: stop accepting work, finish what is in
flight, close your listener, exit zero. If you do not exit promptly the host
kills the process, and anything you had buffered is lost.

## 8. Declaring yourself to a host

A host needs to know your name, how to run you, and which subsystems you serve.
That declaration is host-specific - it is not part of this contract - but every
host needs the same four facts:

- a name, unique among that host's plugins
- how you are run: launched as a child process, started on a schedule, or
  already running under an orchestrator
- the command to launch you, or the address to dial if you are orchestrated
- which subsystems you serve

Check your host's documentation for the format it expects.

## Minimal poller, in pseudocode

```
if env["TSIGMA_PLUGIN_MAGIC"] != "tsigma-plugin-v1":
    stderr("magic cookie missing or wrong"); exit(1)

port   = bind("127.0.0.1:0")
server = grpc_server()
server.add(MethodService(impl))
server.add(HealthService())          # grpc.health.v1
server.add(GRPCControllerService())  # graceful shutdown
server.start()

stdout("1|1|tcp|127.0.0.1:" + port + "|grpc"); flush()
server.wait()
```

`Poll`, in the same shape:

```
sink = open_sink(request.sink)               # reject a kind you do not know

for ep in request.endpoints:
    mark = ep.high_water_mark                # unset on first collection
    try:
        for raw in fetch_since(ep.config, mark):        # your transport
            events, bad = my_parser(raw)                # your format
            to_utc(events, ep.source_timezone)
            sink.publish(ep.device_id, events)          # waits for the ack
            if bad: sink.publish_failure(ep.device_id, bad)
            mark = advance(mark, raw)                   # only after the ack
        send(PollResponse(device_id = ep.device_id, ok = true,
                        high_water_mark = mark))
    except err:
        send(PollResponse(device_id = ep.device_id, ok = false,
                        error = str(err), high_water_mark = mark))
```
