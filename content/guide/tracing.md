+++
title = "Tracing"
description = "What Quarz's libraries report through Trace, attaching a subscriber, exporting to OpenTelemetry with the otel cog, and instrumenting a library of your own."
weight = 8
+++

<!-- Kept in step with quarz-lang/quarz's main (std/trace.qz, docs/11-http.md
     §10) and the cogs' src/trace.qz. The blocks that use the otel, bezel
     or divider cogs need a Cog.toml, so they are check=none; they are
     copied from an application that ran end to end on 2026-11-30. -->

Quarz's libraries report what they do (a request served, a query, a job
enqueued and performed) through one standard module, `Trace`. A library
says *what happened*, with a typed payload whose attributes are all that
may leave the process; a **subscriber**, attached once at start-up,
decides what to do with it. The [otel](https://github.com/quarz-lang/otel)
cog's subscriber turns the operations into OpenTelemetry spans and sends
them to a collector. With no subscriber, each report costs one check,
`Trace.on?`, and nothing else.

## What is reported

| Library | Operations | Events | Payloads |
|---|---|---|---|
| `HTTP::Server` (std) | `http.server.request` (server) | `http.server.bad_request`, `http.server.tls_failed` | [docs/11 §10](https://github.com/quarz-lang/quarz/blob/main/docs/11-http.md#10-tracing) |
| `HTTP::Router` (std) | | `http.server.route` (the pattern, never the path) | the same |
| `HTTP::Client` (std) | `http.client.request` (client), one per hop | `http.client.retry` | the same |
| [pg](https://github.com/quarz-lang/pg/blob/main/src/trace.qz) | `pg.query`, `pg.connect` (client), `pg.transaction` | `pg.pool.wait`, `pg.cancel`, `pg.query.reprepared` | `PG::QueryEvent`, … |
| [bezel](https://github.com/quarz-lang/bezel/blob/main/src/trace.qz) | none of its own: it adds to the server's | `bezel.action`, `bezel.error` | `Bezel::ActionEvent`, `Bezel::ErrorEvent` |
| [divider](https://github.com/quarz-lang/divider/blob/main/src/trace.qz) | `divider.enqueue` (producer), `divider.perform` (consumer) | | `Divider::EnqueueEvent`, `Divider::PerformEvent` |

Each library's `src/trace.qz` says exactly which attributes it gives and
what it never exports: no parameter values, no header values, no
session, no job arguments, and an exception as its class, never its
message. A job carries its enqueue's context in its row, so its attempts
are children of the request that enqueued it, even when another process
performs them. divider's own work (the fetch, maintenance, the listening
connection) is not reported.

What a reader sees in a collector, for one request to a
[bezel](https://github.com/quarz-lang/bezel) application that looks a
row up, enqueues a job and calls another service over HTTP:

```text
GET /items/{id}                        server   http.route, code.function.name
├─ pg.connect                          client   (the pool's first connection)
├─ SELECT shop_dev                     client   db.query.text: SELECT ... WHERE "id" = $1
├─ send default                        producer divider.job: Shop::Jobs::RecordVisit
│  ├─ SELECT shop_dev                  client   the enqueue's INSERT
│  └─ process default   (worker)       consumer divider.outcome: completed
│     └─ SELECT shop_dev               client   the job's own query
└─ GET                                 client   url.full: http://…/echo
   └─ GET /echo                        server   (the far side received traceparent)
```

The enqueue's statement is a `WITH … INSERT … SELECT`, so its span is
named by its outer `SELECT`. A statement's text is exported for the
extended protocol only (`$1`, the values travel apart), since the simple
protocol's text may hold the values.

## Seeing it in a test

`Trace::Testing.record` records the operations of its block (and the
tasks the block spawns), with their payloads, events and parents. The
example below is also the rule a library follows, described further down.

```quarz
require "trace"

# What a library reports with its operation: the attributes that leave
# the process, nothing else.
data Lookup(table: String)
  include Trace::Payload

  def attributes -> Hash[String, Trace::Value] = {"table" => table}
end

def find(table: String, id: Int) -> String = "#{table}/#{id}"

def traced_find(table: String, id: Int) -> String
  Trace.span("shop.lookup", Lookup.new(table)) do |span|
    span.event("shop.cache_miss")
    find(table, id)
  end
end

# The call-site rule: the block lives in its own method, entered only
# when something listens.
def lookup(table: String, id: Int) -> String = Trace.on? ? traced_find(table, id) : find(table, id)

puts Trace.on?            # nothing listens: one check, then the plain path
puts lookup("items", 1)

records = Trace::Testing.record { lookup("items", 2) }
records.each do |r|
  puts "#{r.name} #{r.kind} #{r.payload.attributes} events: #{r.events.map { |e| e[0] }}"
end
```

## A subscriber of your own

A subscriber includes `Trace::Subscriber`: `start` returns a token (any
`Shareable`, or nil), and `finish` gets it back with the operation's last
payload and what it raised. `Trace.current(self)` gives the token of the
operation the task is in, which is how a subscriber finds a parent:

```quarz
require "trace"

# A subscriber that prints each operation when it ends, indented under
# its parent. Its token is what it needs to finish the operation: here
# its name and its depth.
data Started = (name: String, depth: Int)

class Printer
  include Trace::Subscriber

  def start(name: String, kind: Symbol, payload: Trace::Payload, extract: Hash[String, String]?) -> Shareable?
    parent = Trace.current(self).as?(Started)
    Started.new(name, parent.nil? ? 0 : parent.depth + 1)
  end

  def finish(token: Shareable?, payload: Trace::Payload, error: Exception?) -> Void
    s = token.as?(Started)
    return nil if s.nil?
    outcome = error.nil? ? "ok" : "failed (#{error.class.name})"
    puts "#{"  " * s.depth}#{s.name} #{payload.attributes} #{outcome}"
  end

  def event(name: String, payload: Trace::Payload) -> Void = nil

  def inject(token: Shareable?) -> Hash[String, String] = {}
end

data Step(n: Int)
  include Trace::Payload

  def attributes -> Hash[String, Trace::Value] = {"n" => n}
end

printer = Printer.new
Trace.subscribe(printer)
Trace.span("job", Trace::Empty.new) do |_|
  Trace.span("step", Step.new(1)) { |_| nil }
  begin
    Trace.span("step", Step.new(2)) { |_| raise ArgumentError.new("not this") }
  rescue ArgumentError
    nil
  end
end
Trace.unsubscribe(printer)
```

A subscriber that raises is written once on standard error and then
counted (`Trace.errors`); it never fails the operation.

## Exporting to OpenTelemetry: the otel cog

```toml
# Cog.toml
[dependencies]
OTel = { git = "https://github.com/quarz-lang/otel", branch = "main" }
```

`OTel::Subscriber.from_env` reads the specification's `OTEL_*` variables:

- `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`;
- `OTEL_EXPORTER_OTLP_ENDPOINT` (or `…_TRACES_ENDPOINT`), headers and timeout;
- `OTEL_TRACES_SAMPLER` and its argument (`parentbased_always_on` by default);
- `OTEL_BSP_*`, the batch's sizes and delay;
- `OTEL_PROPAGATORS` (`tracecontext` by default);
- `OTEL_SDK_DISABLED=true`, which makes it nil.

OTLP over HTTP is spoken, as protobuf by default (`OTEL_EXPORTER_OTLP_PROTOCOL=http/json`
for JSON). Finished spans go on a bounded
queue without waiting; a task of the subscriber's own sends them in
batches. So the subscriber runs as a service of the program, and its
`shutdown(grace)` sends what is left.

This is the `src/main.qz` of the bezel application above (bezel 68705ac,
divider 70470a2, otel cc603bc, pg 17b4af3, rotor 33a77c6, quarz b6159d6e),
both its server and its job worker exporting. `Bezel.main` runs the
subscriber's batch task beside the server (`also:`), and stops it with the
server, within its grace:

```quarz,check=none
# Needs the otel, bezel and divider cogs (a Cog.toml), so not run here.
# Runs the jobs (`quarz run -- jobs`, which `bezel jobs` runs), serves
# the application, or runs a `bezel` task in it (`quarz run -- routes`).
# With OTEL_* set, both the server and the worker export their traces,
# the subscriber run as a service of each.
otel = OTel::Subscriber.from_env
Trace.subscribe(otel) unless otel.nil?
also: Array[Bezel::Service] = []
unless otel.nil?
  o = otel.as(OTel::Subscriber)
  also = [Bezel.service(run: -> { o.run }, shutdown: ->(g: Duration) {
    STDERR.puts "shop: otel #{o.shutdown(g).inspect}"
    nil
  })]
end
if ARGV.first? == "jobs"
  status = 0
  Task.scope do |s|
    also.each { |svc| s.spawn { svc.run.call } }
    status = Shop::Jobs.serve
    also.each { |svc| svc.shutdown.call(5.seconds) }
  end
  exit(status)
end
exit(Bezel.main(ARGV, Shop::Endpoint, Shop::Config.settings, router: Shop::Router,
                migrations: Shop::Migrations.all + Divider::Migrations.all, also: also))
```

```sh
OTEL_SERVICE_NAME=shop OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318 ./shop
```

At shutdown it prints what it did. After 3,000 requests:

```text
shop: otel OTel::Batch::Counts(exported: 18018, dropped_queue_full: 0, dropped_export_failed: 0, dropped_after_shutdown: 0, dropped_too_large: 0)
```

A full queue drops spans and counts them rather than slow the
application down; a failed export drops its batch, counts it, and says
why once on standard error, with no credential in the message.

## A collector

The OpenTelemetry Collector's core distribution is enough to see the
spans. Fetch a release from
[opentelemetry-collector-releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases),
check it against the release's checksums, and run it on the loopback
interface:

```sh
$ sha256sum -c --ignore-missing opentelemetry-collector-releases_otelcol_checksums.txt
otelcol_0.152.0_linux_amd64.tar.gz: OK
$ tar -xzf otelcol_0.152.0_linux_amd64.tar.gz otelcol
$ ./otelcol --config=config.yaml
```

```yaml
# config.yaml: OTLP/HTTP in, each span printed and written to a file.
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
exporters:
  debug:
    verbosity: detailed
  file:
    path: ./spans.jsonl
service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [debug, file]
```

## AWS

CloudWatch and X-Ray take OTLP traces directly at
`https://xray.REGION.amazonaws.com/v1/traces`, signed with SigV4 (the
[aws](https://github.com/quarz-lang/aws) cog's signer, wired into otel's
`prepare:`) or with an X-Ray API key in the headers. The
[otel README](https://github.com/quarz-lang/otel#exporting-to-aws-cloudwatch-and-x-ray)
has both recipes, the account's steps, the endpoint's limits and
`OTEL_PROPAGATORS=tracecontext,xray` for joining traces that come
through a load balancer. Transaction Search, which the endpoint needs, is
enabled per Region; until it is, every export is refused, and the
warning says so in AWS's words ("The OTLP API is supported with
CloudWatch Logs as a Trace Segment Destination").

**No collector is needed** between the application and AWS. One run
beside it (a sidecar) adds what the application alone does not have:

- spans that survive the application crashing, since the collector holds
  what it received;
- longer buffering and retries while AWS is unreachable;
- gzip on the way out;
- resource detection (the ECS task, the EC2 instance) without setting
  `OTEL_RESOURCE_ATTRIBUTES` yourself;
- X-Ray's central sampling rules.

## Instrumenting your own library

The example under "Seeing it in a test" is the whole pattern:

- **A payload type** per operation, a `data` type including
  `Trace::Payload`. Its `attributes` are everything that leaves the
  process: put no value from the user in it, nor an exception's message.
- **The call-site rule:** `Trace.on? ? traced_x(…) : x(…)`, with
  `Trace.span`'s block in `traced_x`, a method of its own. A method that
  holds a block pays for the block whenever it is entered, whether the
  block runs or not; kept apart, the untraced path pays `Trace.on?`
  alone.
- **Events** are written `Trace.event(…) if Trace.on?`, so their payload
  is not built for nobody.
- **Your library's own housekeeping** (polling, keep-alives) runs in
  `Trace.quiet { … }`, which reports nothing in its task and the tasks
  it spawns.
- **Write down what you report:** a table in `src/trace.qz`, as the cogs
  above do.

What it costs, measured on 2026-11-30 with quarz main 3039c5f7 (a compiled
program, clang at `-O2`, pinned to one core; each mode its own loop;
instructions per call from the difference between 1 and 2 million calls,
each run twice, identical to the instruction):

| Shape | Instructions per call |
|---|---|
| the operation alone (`find`) | 121 |
| the rule, nothing listening | 373 (`Trace.on?` is 252 of them) |
| a method holding a block, any block (`once { find(…) }`) | 913 |
| `Trace.span`'s block in the method itself, nothing listening | 5,029 (the payload ~490, the block ~540, `Trace.span`'s entry ~3,600) |
| the rule, with a subscriber that keeps nothing | 15,199 |

This is why the rule exists: on the untraced path, neither `Trace.span`
nor the payload is entered at all. The last row is the price of a span
in `Trace` itself; a real subscriber (otel's) adds its own work on top,
in the application's task for the start and the end, and in its batch
task for the export.
