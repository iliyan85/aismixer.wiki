# Runtime Observability

The `aismixer` service exposes pull-based runtime statistics for its current
process.
The snapshots help operators interpret queue pressure, processor activity,
local egress work, and transport traffic without changing runtime state.

These statistics are:

- fresh immutable snapshots;
- process-local and held only in memory;
- current gauges plus lifetime counters for the existing component instances;
- non-durable and restarted from zero with a new service process; and
- observational: reading them does not reset counters or mutate routing or
  processing state.

The aggregate provider reads its owners once in a fixed sequence. It does not
stop the runtime while doing so, so one aggregate result is not a
transactionally atomic observation of every independently changing component.
No persistence, time-series store, push exporter, rate calculation,
cross-process aggregation, or distributed monitoring system is implied.

## Queue Statistics

The aggregate snapshot includes every private ingress queue, the shared
processing-admission queue, and the egress queue. Each queue reports:

| Field | Interpretation |
|---|---|
| `capacity` | Maximum number of items, not bytes. |
| `depth` | Items currently queued. Active or reader-held work is not necessarily included. |
| `peak_depth` | Highest depth in the current queue instance's lifetime. |
| `enqueued` / `dequeued` | Successful queue or admission operations. |
| `put_waits` | Historical put or admission attempts that initially found no capacity. Cancelled waits remain historical. |
| `current_put_waiters` | Such waits still outstanding when the snapshot was read. |

Queue depth alone is not the total amount of in-flight work. In particular, a
fan-in reader may hold one accepted frame while waiting for processing
capacity, and the processor may be active after its work item has left the
processing queue. See [Architecture Overview](Architecture) for the bounded
queue topology and backpressure semantics.

## Processor Statistics

The one long-lived `PythonDataPlaneProcessor` reports:

- process calls that are completed, failed, or currently in flight;
- successful calls with no output, which also count UDPSEC frames refused
  without a log line because they waited more than 20 seconds before
  processing;
- non-empty output batches and their total `ProcessorOutput` count; and
- reset calls that are completed, failed, or currently in flight.

Processor output counters describe results constructed synchronously by the
processor. They are not counts of destination dispatches or remote deliveries.
Processor reset retains these cumulative metrics.

## Egress-Operation Statistics

The egress stage reports batch and output operations as started, completed,
failed, cancelled, or currently active. One output operation corresponds to
one `ProcessorOutput`, regardless of how many numeric targets that output
contains. A processor call with no output creates no egress operation.

Completion means the awaited local egress operation returned. It does not mean
that a remote UDP consumer received, accepted, or processed a datagram.

## Input Traffic Statistics

Each configured UDP or UDPSEC input has a row containing its selector name, a
human-readable display label, and its kind (`udp` or `udpsec`). The selector is
the stable, address-independent filter value: `udp-ingress:0`, or
`udpsec-ingress:0:secA` when the input has an `id`. The display label is the
configured `id` or the rendered listener endpoint and is never matched by a
filter. Two pairs of counters deliberately describe different boundaries:

```text
transport_packets / transport_bytes
    raw datagrams observed immediately after socket receive

accepted_frames / payload_bytes
    constructed frames counted only after private ingress-queue admission
```

Raw transport traffic can therefore exceed accepted frame traffic. Depending
on the input kind, it can include denied, malformed, handshake, or other
traffic that never becomes an admitted `IngressFrame`. This distinction is
useful when diagnosing noisy or unauthenticated input without mistaking every
received datagram for processor work.

## Output Traffic Statistics

Every configured egress destination has one row in numeric target order,
including unnamed legacy destinations. A row contains the process-local
numeric `target_id`, its optional external `name`, and:

- `dispatch_attempts`;
- `dispatch_completed`;
- `dispatch_failed`;
- successfully dispatched `messages`; and
- successfully dispatched payload `bytes`.

An attempt is counted for each selected target before local transport setup or
send. Only a successful local return increments completion, messages, and
bytes. Again, `dispatch_completed` is not acknowledgement of remote UDP
delivery.

## Reading Statistics

The optional local control protocol exposes three read-only methods:

| Method | View |
|---|---|
| `runtime.statistics` | Ingress queues, processing queue, processor, egress queue, and egress operations. |
| `runtime.statistics.inputs` | Detailed input traffic, optionally filtered by exact input name. |
| `runtime.statistics.outputs` | Detailed output traffic, optionally filtered by exact numeric target ID or external name. |

A detailed filter with no match returns an empty list. These reads neither
reset statistics nor affect routing. Conversely, routing status, replacement,
and disable operations neither pull nor reset statistics.

`aismixerctl` exposes the same views as `show statistics`,
`show statistics inputs [SELECTOR]`, and
`show statistics outputs [OUTPUT]`. See
[Runtime Routing Control](Runtime-Routing-Control) for protocol parameters,
one-shot use, and the interactive shell.

## Sparse Runtime Line

Independently of `debug` and of traffic volume, `aismixer` prints one summary
line about every 60 seconds to its log:

```text
<timestamp> Runtime: rx[udp]=1200 pkts/96.00KiB accepted=1200 frames, rx[udpsec]=640 pkts/80.00KiB accepted=600 frames, processed=1800 calls, output=1750 msgs, queues processing=0/1024 egress=0/1, egress_ok=1750 egress_failed=0
```

It shows cumulative raw and accepted input traffic per ingress kind, processor
calls, constructed output messages, current processing and egress queue depth,
and completed and failed local egress operations. It is a convenience view of
the same process-local counters; it is not a monitoring export.

## UDPSEC Session Details

UDPSEC session, key-epoch, and path-migration lifecycle counters belong to the
secure-state component and are not part of the runtime statistics methods or
`aismixerctl`. Operators observe UDPSEC sessions through the mixer's log lines
(confirmed sessions, path candidates, challenge retries, committed migrations
and refreshes) and through each station's `Runtime:` line. The mixer's
path-candidate, challenge-retry, `Path migration COMMITTED`, and path-expiry
lines pass through a bounded best-effort queue: some can be lost without
notice during bursts or blocked log output, and an `EXPIRED` line can appear
up to about 30 seconds late, so a missing queued line proves nothing. The
`[+] Committed UDPSEC path migration for ...` and
`[+] Committed in-session epoch refresh for ...` lines are printed directly,
not queued. See
[UDPSECv2: observing sessions](UDPSECv2#observing-sessions) and
[Troubleshooting](Troubleshooting).

Exact field invariants and edge-case accounting remain normative in the
[main repository behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).
