---
title: 'Google MillWheel: strong productions, low watermarks and zombie fencing'
description: 'How Google MillWheel achieves exactly-once stream processing: atomic per-key state, strong productions, Bloom-filter dedup, low watermarks, and zombie fencing.'
pubDate: 2026-12-20
tags: [distributed systems, stream processing, google, millwheel, exactly-once]
draft: false
---

Stream processing looks simple until two things happen at once: events arrive out of order from across the globe, and worker machines crash mid-computation. In 2013, Google published [MillWheel: Fault-Tolerant Stream Processing at Internet Scale](https://www.vldb.org/pvldb/vol6/p1033-akidau.pdf) (Akidau et al., VLDB ’13), describing the engine behind Google’s Zeitgeist trend detector, Ads dashboards, billing pipelines, and Street View image processing.

If you have read how [Kafka achieves exactly-once semantics](https://mimi146.github.io/blog/posts/kafka-exactly-once-semantics/) with partitioned logs and broker-side transactions, MillWheel is the fascinating architectural mirror image. Instead of tying state to append-only logs and per-partition sequence numbers, MillWheel builds exactly-once execution over point-to-point RPC streams, per-key atomic rows in Bigtable or [Spanner](https://mimi146.github.io/blog/posts/spanner-truetime-external-consistency/), a global event-time watermark authority, and sequencer tokens that fence zombies to protect in-memory caches.

## The problem: spikes, dips, and out-of-order streams

The paper motivates MillWheel with **Zeitgeist**, Google’s continuous anomaly detector for web search queries. Zeitgeist buckets queries into 1-second windows and compares observed counts against historical models trained over months of traffic—so predictable evening peaks like “television listings” do not trigger false alarms.

Detecting a *spike* is straightforward: once observed traffic crosses the threshold, late data can only make the spike larger. Detecting a *dip* is fundamentally harder. If expected Arabic queries at timestamp `t = 1296167641` are missing (for example, if a country shuts off the Internet), how does the system know whether those queries are genuinely absent or merely delayed on the wire?

That question drives MillWheel’s core design requirements:

- **No batch barriers:** records should be processed and emitted as soon as they arrive.
- **Per-key persistent state:** supporting both 1-second windows and months-long models inside the same consistency boundary.
- **Out-of-order tolerance & low watermarks:** a monotonic bound on event timestamps so computations can tell when a window is complete.
- **Framework-level exactly-once:** duplicate deliveries create phantom spikes and corrupt billing pipelines, yet application authors should not have to write idempotent or rollback-safe code.

As in Kafka EOS, MillWheel states its boundary explicitly: all internal state updates, timers, and stream deliveries are exactly-once, while side effects on external systems must be made idempotent by user code.

## Core abstractions: computations, keys, state, and timers

A MillWheel pipeline is a dynamic directed graph of **computations** connected by named **streams**. Records are `(key, value, timestamp)` triples. Crucially, the *consumer* of a stream defines the key extractor—so two computations can subscribe to the same `Queries` stream and partition it differently (one by search term, another by cookie ID).

User code implements two hooks on a `Computation` subclass: `ProcessRecord(Record)` and `ProcessTimer(Timer)`. Processing is strictly serialized per key (no user-level locks required) and parallelized across keys. Within those hooks, user code accesses three framework primitives:

1. **Persistent state:** an opaque per-key byte string (commonly a Protocol Buffer) stored in a single-row-atomic backing store such as Bigtable or Spanner.
2. **Timers:** per-key callbacks firing at either a wall-clock time or a **low watermark** value. Timers are journaled in persistent state, fire in increasing timestamp order per key, survive crashes, and share the exact same exactly-once guarantee as records.
3. **Productions:** outgoing records emitted to named downstream streams.

## Exactly-once via strong productions and Bloom filters

Because inputs can arrive out of order and user code can be nondeterministic, MillWheel cannot simply re-run user code on failure and hope it produces the exact same output bytes. Instead, every incoming record goes through a five-step protocol:

1. **Deduplicate:** check the record’s unique ID against seen IDs. If it is a duplicate, discard it *and ACK the sender* so retries stop.
2. **Run user code:** buffer mutations to state, timers, and outgoing records.
3. **Single atomic row write:** commit user state, timer changes, **strong production** checkpoints, and the input record’s dedup ID in *one atomic single-row write* to Bigtable or Spanner (multiple records can be coalesced).
4. **ACK the upstream sender.**
5. **Emit downstream RPCs:** send the checkpointed outputs; delete each checkpoint once the downstream consumer ACKs it.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 5, "padding": 2, "rankSpacing": 30}}}%%
flowchart TB
    accTitle: MillWheel per-key exactly-once execution and strong production flow
    accDescr: An upstream sender retries RPCs with a unique record ID until ACKed. The worker checks an in-memory Bloom filter to drop duplicates or verify possible hits against the backing store. For new records, it runs ProcessRecord, then commits user state, timers, strong production checkpoints, and the dedup ID in one atomic row write to Bigtable or Spanner. Only after commit does the worker ACK the sender and emit downstream RPCs, deleting checkpoints when downstream ACKs arrive.

    Up[Upstream Sender<br/>RPC retry + record_id] --> BF{Bloom Filter<br/>Fast Path}
    BF -- "Possible hit →<br/>check row" --> DB[(Bigtable /<br/>Spanner<br/>Single Row<br/>per Key)]
    BF -- "Duplicate" --> Drop[Drop &<br/>ACK Sender]
    BF -- "Provably<br/>new" --> Code[Run<br/>ProcessRecord /<br/>ProcessTimer]
    Code --> Commit[Single Atomic<br/>Row Write:<br/>State + Timers +<br/>Strong Prod. +<br/>Dedup ID]
    Commit --> DB
    DB -- "Commit OK" --> Ack[ACK Sender &<br/>Emit<br/>Downstream RPC]
    Ack --> Down[Downstream Worker]
    Down -- "Downstream<br/>ACK → delete<br/>checkpoint" --> DB
```

**Why strong productions are required.** Imagine a computation that aggregates by wall time, emits a window count downstream, and crashes *before* saving state. On restart, another record arrives before it re-emits the window—producing a bit-wise different record for the same logical window. Checkpointing the produced record atomically with state guarantees that crash recovery replays the exact persisted bytes with the exact same record ID.

**Why a Bloom filter sits in front of storage.** Because records arrive out of order, MillWheel cannot use compact contiguous sequence numbers like Kafka’s idempotent producer. Instead, an in-memory Bloom filter gives a zero-read fast path for records provably never seen before; only a filter hit falls through to a backing-store lookup. Record IDs are garbage collected once senders have finished retrying—within a few minutes for internal streams, or after a slack of a few hours for external injectors that deliver late data.

**Weak productions and straggler checkpointing.** For already-idempotent stages (like stateless filters), users can disable strong productions and broadcast downstream optimistically before persisting state. The catch is that consecutive stages become latency-coupled while waiting for downstream ACKs: with a 1% per-minute machine failure rate, a 5-stage pipeline has nearly a 5% chance per minute of stalling on a failure. MillWheel solves this with *selective straggler checkpointing*: if a downstream stage is slow to ACK (e.g., after 1 second), the intermediate stage checkpoints just that straggler and ACKs upstream immediately.

## Low watermarks: reasoning about event-time completeness

For a computation `A`, let `oldest_work(A)` be the timestamp of the oldest unfinished (in-flight, stored, or pending-delivery) record in `A`. MillWheel defines the low watermark recursively:

`low_watermark(A) = min(oldest_work(A), min_{C -> A} low_watermark(C))`

External **injectors** seed the graph (for example, a file injector reports the minimum creation time of all unfinished files across an expected set of injector processes). Rather than interleaving heartbeat tuples inside data streams, MillWheel aggregates key-interval watermarks in a **central, journaled, sharded authority** that empirically scales to **500,000 key intervals** with no loss in performance. Workers subscribe to their senders’ watermarks and compute the input minimum locally so the authority never leads the workers.

External pending-work estimates are never perfect, so a small fraction of records still arrive behind the watermark—empirically around **0.001%** in Zeitgeist, which drops and counts them (other pipelines retroactively update aggregates). Watermarks are guaranteed never to move backward. For latency-sensitive approximate consumers that do not want to wait for the slowest straggler, the central authority can also expose a **percentile (heuristic) low watermark** such as the 99th percentile.

## Zombie fencing: why transactions alone cannot protect soft state

A replicated master partitions each computation’s key space into lexicographic key intervals and moves, splits, or merges them as load shifts. Every interval assignment receives a monotonic **sequencer token** (modeled on Centrifuge). Before starting work on an interval, a new worker invalidates any previous sequencer; every backing-store write and every low-watermark update carries the sequencer, and the mediator rejects stale tokens.

The paper highlights a subtle failure mode (Figure 12) that explains why serializable database transactions alone are insufficient: **in-memory soft state**. Workers keep a heap of pending timers and a queue of checkpointed productions in RAM, populated once by scanning the backing store when they take over an interval.

```mermaid
%%{init: {"sequence": {"width": 75, "actorMargin": 14, "wrap": true, "diagramMarginX": 20}}}%%
sequenceDiagram
    accTitle: Zombie writer soft-state corruption vs sequencer token fencing
    accDescr: Without sequencer fencing, zombie worker B has a delayed timer transaction that commits after new worker B-prime completes its startup scan of pending timers, leaving B-prime's in-memory timer heap permanently missing that timer. With MillWheel sequencer tokens, B-prime invalidates sequence 41 before scanning, so the storage mediator rejects B's delayed write and upstream retries safely to B-prime.

    participant B as Zombie B<br/>(seq=41)
    participant Bp as New Worker<br/>B' (seq=42)
    participant S as Backing Store<br/>Mediator

    Note over B,S: With MillWheel<br/>Sequencer Fencing
    Bp->>S: 1.<br/>Invalidate<br/>seq <= 41
    Bp->>S: 2. Scan<br/>pending<br/>timers &<br/>checkpoints
    S-->>Bp: Complete<br/>snapshot<br/>for RAM<br/>soft state
    B-xS: 3. Delayed timer<br/>write (seq=41)
    S-->>B: 4. REJECTED<br/>(stale sequencer)
    Note over Bp,S: Upstream retries<br/>to B'#59; soft state<br/>& low watermark<br/>stay consistent
```

Without sequencer fencing, zombie `B`’s delayed timer transaction could commit *after* `B'` finishes its startup scan. `B` ACKs upstream, `B'` never loads the timer into RAM, and the timer is orphaned indefinitely. Worse, if the delayed write was a checkpointed production, `B'` omits it from its pending work, allowing the monotonic low watermark to advance past it—an irreversible error that causes premature timer firings and incomplete windows.

## Production numbers and operational lessons

The VLDB ’13 evaluation quantifies the real cost of MillWheel’s guarantees:

- **Latency cost of exactness:** on a 200-CPU many-to-many shuffle (worst-case record delivery), disabling strong productions and EOS gave **3.6 ms** median and **30 ms** p95 latency. Enabling both raised median latency to **33.7 ms** (~9.4×) and p95 to **93.8 ms** (~3.1×).
- **Scaling:** scaling the same stage from **20 CPUs to 2,000 CPUs** with proportional load kept median latency roughly flat, while p99 degraded with cluster size but remained on the order of **100 ms**.
- **Watermark lag:** in a 3-stage pipeline on 200 CPUs, mean lag was **1,795 ms** at stage 1, **1,954 ms** at stage 2, and **2,081 ms** at stage 3—adding **under 200 ms per stage**.
- **Framework-level caching:** buffering records until a watermark closes a window is actively hostile to Bigtable’s LRU cache (the most recently written row is the *least* likely to be read soon). Adding a workload-aware framework cache linearly reduced combined worker-plus-storage CPU up to **550 MB**, cutting total CPU usage by **2×**.

The authors are equally candid about what breaks in production:

- **Hot keys:** if 90% of traffic maps to one key (like user-agent or language), one machine takes 90% of the load. Fix: redesign keys or use a two-phase aggregator.
- **Un-checkpointable monolithic work:** blocks dynamic load balancing by forcing a choice between wasting interrupted work or overloading a hot host.
- **Stalled watermarks:** multi-hour upstream delays hold watermarks back, growing buffered window memory proportionally to timestamp skew. The operational fix is *skew limiting*: pause injection of newer records until watermarks advance.

## Patterns worth stealing

- **Co-locate control metadata with user state in one atomic row.** Storing state, timers, dedup IDs, and outbox checkpoints in one Bigtable/Spanner row gives transactional-outbox guarantees without cross-service 2PC.
- **Fence zombies to protect RAM, not just disk.** Any worker that caches durable state in memory (timer heaps, lease tables, pending queues) needs single-writer fencing tokens checked at the storage layer.
- **Put a Bloom filter in front of out-of-order dedup tables.** When inputs aren’t contiguous sequences, a RAM Bloom filter keeps the common “new record” path zero-read.
- **Checkpoint only stragglers in optimistic pipelines.** Selective straggler checkpointing breaks cross-stage latency coupling without paying checkpoint overhead on the fast path.

## A design question for you

Suppose you are designing a globally distributed ad-impression and click-fraud pipeline across 15 edge regions (2M events/sec, normal 45-second cross-region skew, occasional 20-minute regional outages). You must emit *click-spike alerts* within 2 seconds and *exact 1-minute advertiser billing aggregates* with zero double-counting, even when a single viral campaign briefly draws 35% of global traffic.

Where would you use strong vs. weak productions, how would you compute watermarks across the 15 edge injectors without blowing up memory during a 20-minute regional outage, how would you fence a paused worker from corrupting billing timers, and how would you keep the viral campaign from melting one shard?

## Sources

- Tyler Akidau et al., [MillWheel: Fault-Tolerant Stream Processing at Internet Scale](https://www.vldb.org/pvldb/vol6/p1033-akidau.pdf), *PVLDB* Vol. 6, No. 11, pp. 1033–1044, 2013 ([Google Research page](https://research.google/pubs/millwheel-fault-tolerant-stream-processing-at-internet-scale/)).
- Follow-up model: Tyler Akidau et al., [The Dataflow Model](https://www.vldb.org/pvldb/vol8/p1792-akidau.pdf), *PVLDB* Vol. 8, No. 12, 2015.
- Contrasting checkpointing model: Paris Carbone et al., [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603) (Apache Flink, 2015).
- Backing stores: [Bigtable (OSDI ’06)](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf) and [Spanner (OSDI ’12)](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf).
