---
title: 'Flink asynchronous barrier snapshots: consistent checkpoints without stopping the stream'
description: 'How Apache Flink takes consistent snapshots with stream barriers and alignment, logs only loop back-edges, and recovers by replaying rewindable sources.'
pubDate: 2026-12-27
tags: [distributed systems, stream processing, flink, checkpointing, exactly-once]
draft: false
---

A stateful stream job keeps running for days, and machines fail. To recover, the system needs a consistent picture of every operator's state at one logical point in time. The obvious ways to get one are expensive: stop the whole computation while you snapshot it, or record every message that happens to be in flight between operators.

In 2015, Paris Carbone, Gyula Fóra, Stephan Ewen, Seif Haridi and Kostas Tzoumas described a third option in [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603): Asynchronous Barrier Snapshotting (ABS), implemented on Apache Flink. It keeps ingestion running and, on acyclic graphs, stores only operator state.

If you have read how [Kafka achieves exactly-once semantics](/posts/kafka-exactly-once-semantics/) with transactions, or how [MillWheel](/posts/millwheel-fault-tolerant-stream-processing/) checkpoints state and outputs per record, ABS is the periodic-checkpoint alternative: no per-record persistence, just occasional global snapshots plus replay from rewindable sources.

## The problem: snapshots that stall or store too much

The paper names two drawbacks of existing approaches. "Synchronous snapshotting techniques stop the overall execution of a distributed computation in order to obtain a consistent view of the overall state." And existing distributed snapshot algorithms "include records that are in transit in channels or unprocessed messages throughout the execution graph as part of the snapshotted state."

It describes Naiad's synchronous snapshot as three steps: halt the execution graph, snapshot, then let each task continue. The asynchronous Chandy-Lamport approach distributes markers that trigger persistence of operator and channel state, using upstream backup, which adds space and "higher recovery times caused by the reprocessing of backup records."

ABS extends Chandy-Lamport but "considers no backup logging of records for acyclic graphs while also keeping very selective backup records on cyclic execution graphs."

The model is a directed graph of tasks connected by channels, with sources that have no inputs and sinks that have no outputs. Each task has an operator state and a user-defined function that, for each record, produces a new state and output records. A correct snapshot must satisfy *termination* (it eventually finishes if all processes are alive) and *feasibility* (no information about the computation is lost).

## The core idea: emulate stages with barriers

The key observation is about stages: "It is feasible to do snapshots without persisting channel states when the execution is divided into stages." At the end of a stage, all prior inputs and generated outputs have been fully processed, so the operator states "reflect the whole execution history" and can be used alone as a snapshot.

ABS emulates stages inside a continuous dataflow with "special barrier markers injected in the input data streams periodically that are pushed throughout the whole execution graph down to the sinks." The algorithm assumes channels are quasi-reliable and FIFO, and that they can be blocked and unblocked; a blocked channel buffers messages without delivering them.

## Acyclic graphs: barrier alignment

1. A central coordinator periodically injects stage barriers into all sources.
2. A source that receives a barrier snapshots its state and broadcasts the barrier to its outputs.
3. A non-source task that receives a barrier on one input **blocks that input** until barriers have arrived on all its inputs.
4. Once all barriers have arrived, the task snapshots its state and broadcasts the barrier downstream.
5. The task unblocks its inputs and continues.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "padding": 4, "rankSpacing": 30}}}%%
flowchart TB
    accTitle: Barrier alignment at an operator with two inputs
    accDescr: The coordinator injects a stage barrier at the sources. When the barrier arrives on input 1 of an operator, that input is blocked and later records on it are buffered. Input 2 keeps delivering records until its barrier arrives. Once both barriers have arrived, the operator snapshots its state, broadcasts the barrier downstream, and unblocks both inputs.

    C[Coordinator injects<br/>stage barrier at sources] --> S[Sources snapshot state<br/>and broadcast barrier]
    S --> B1[Barrier arrives on input 1:<br/>block input 1,<br/>buffer its later records]
    B1 --> B2[Input 2 keeps delivering<br/>until its barrier arrives]
    B2 --> Snap[All barriers arrived:<br/>snapshot operator state]
    Snap --> Fwd[Broadcast barrier<br/>to outputs]
    Fwd --> Unb[Unblock inputs<br/>and continue]
```

The resulting snapshot consists solely of operator states; the channel state is empty. Blocking is what makes this safe. The paper's feasibility sketch relies on FIFO channels and "the blocking of input channels upon barriers ensuring that no post-shot records of a stage (records succeeding a barrier) are processed before a snapshot is taken." The [Flink documentation](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/) puts it from the operator's side: without waiting, the operator "would mix records that belong to snapshot n and with records that belong to snapshot n+1."

Alignment is local. The [VLDB 2017 paper on Flink state management](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf) notes that alignment "is decentralized and eliminates the need to fully consume an epoch or log records in transit before snapshotting," and that it "does not halt global progress or hold up output."

## Cyclic graphs: back-edges and downstream logs

On a graph with cycles, the acyclic algorithm "would not terminate resulting into a deadlock, as tasks in a cycle would wait indefinitely to receive barriers from all their inputs." Records circulating in a loop would also be missing from the snapshot.

ABS handles this without extra channel blocking:

- **Find back-edges by static analysis.** A back-edge points to a vertex already visited during a depth-first search. Removing the back-edges leaves a DAG containing all tasks.
- **Align only regular inputs.** A task with back-edge inputs copies its state once all its regular channels have delivered barriers, and broadcasts the barrier.
- **Log the back-edges.** From then on it logs records delivered from its back-edges until the barriers come back on them. "Barriers push all records in transit within loops into the downstream logs, so they are included once in the consistent snapshot."

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 10, "padding": 4, "rankSpacing": 30}}}%%
flowchart TB
    accTitle: Cyclic ABS with back-edge logging
    accDescr: Two sources feed a loop head, which feeds a loop body, which feeds a sink. A back-edge returns from the loop body to the loop head. The loop head aligns only its regular inputs from the sources, copies its state and forwards the barrier, then logs records arriving on the back-edge until the barrier returns through the loop. The snapshot contains all task states and the back-edge log.

    S1[Source 1] --> H[Loop head]
    S2[Source 2] --> H
    H --> LB[Loop body]
    LB --> K[Sink]
    LB -. "back-edge:<br/>records +<br/>returning<br/>barrier" .-> H
    H --> LOG[(Downstream<br/>log of<br/>back-edge<br/>records)]
    H --> ST[(State copy)]
```

The snapshot is then all task states plus only the back-edge records in transit. Broadcasting the barrier as soon as all regular inputs have delivered it avoids the deadlock.

One note for careful readers: the paper's cyclic proof sketch says the log contains "all pending post-shot records prior to barriers received on back-edges," while Section 4.3 says it holds "all pre-shot records that are in transit within loops." The algorithm logs records that arrive on the back-edge before its barrier, so the pre-shot wording matches the mechanism.

The 2017 VLDB paper describes cycle logging differently: cycles came from asynchronous iterations implemented with collocated `IterationHead` and `IterationTail` tasks, and the head logs the in-transit events in the cycle until the marker returns through the tail.

## Recovery and rescaling

The 2015 paper sketches recovery briefly. In the simplest form, every task retrieves its snapshotted state, recovers its backup log and processes its records, then starts ingesting from its input channels. A partial scheme, similar to TimeStream, reschedules only upstream dependencies of failed tasks up to the sources; for exactly-once semantics, duplicates must be ignored downstream, for example by sequence numbers as in SDGs.

The 2017 paper adds the production details. Input streams must be durably logged and indexed externally so sources can re-consume from a specific offset; on recovery, sources roll back to the snapshot's epoch. After a failure, only tasks in the affected connected component are reconfigured, while a full restart or rescaling redeploys all tasks. Keyed state is redistributed through *key-groups*, contiguous ranges of a hashed key space that form the atomic unit of re-allocation.

## Trade-offs and what changed

- **Alignment vs. latency.** Alignment can delay an input that is ahead. Flink can disable alignment for at-least-once processing, where a snapshot may contain side effects of later epochs that are re-ingested on rollback. The docs say the extra latency is usually on the order of a few milliseconds, with cases where outliers increased noticeably.
- **Buffering.** The 2015 implementation stored blocked-channel records on disk to increase scalability, which increased runtime impact.
- **Asynchronous snapshots.** The 2015 paper listed decoupling snapshot state from operational state as future work. By 2017, the RocksDB backend marked the current LSM version and materialized it in a background thread, and supported incremental snapshots.
- **Unaligned checkpoints.** Since Flink 1.11, checkpoints can be unaligned: barriers overtake in-flight data, which becomes part of the checkpoint state. This helps under backpressure but adds I/O to state storage, and savepoints are always aligned.

## Evaluation

The 2015 evaluation used a topology of 6 operators with parallelism equal to the number of cluster nodes and 3 full network shuffles, 1 billion records, and up to 40 EC2 `m3.medium` instances. The authors implemented Naiad's synchronous snapshotting on Flink for comparison on a 10-node cluster. Synchronous snapshotting had a large impact at small snapshot intervals; ABS had "a much lower impact" while running continuously. At larger intervals the synchronous algorithm's impact was less significant because it operated in bursts of 1–2 seconds, though bursts can violate latency SLAs. With 3-second intervals, from 5 up to 40 nodes, both the baseline and ABS "achieved linear scalability." The paper shows these results as graphs without numeric overheads in the text.

In 2017, production metrics from King's RBEA service (Flink 1.2.0, RocksDB backend, 18-machine YARN cluster) reported an average alignment delay of 1.3 seconds per full snapshot across deployments with 100 to 500 GB of state, with no indication that alignment time depended on state size, and alignment time growing with parallelism and the number of chained shuffles.

## Patterns worth stealing

- **Put the cut marker in the data stream.** A barrier that travels in FIFO order with records defines a consistent cut without clocks or global pauses.
- **Align locally instead of stopping globally.** Blocking only the inputs that are ahead lets each operator find its cut point while the rest of the pipeline runs.
- **Store only what replay cannot rebuild.** With rewindable sources, in-transit records on acyclic paths are redundant; log them only inside cycles.
- **Separate "when" from "how" to snapshot.** The protocol picks the moment; the backend decides how to copy, enabling asynchronous and incremental snapshots.

## A design question for you

Design fault tolerance for a stateful, iterative stream pipeline on a Flink-style engine. The job reads from a rewindable log, computes keyed aggregates, and contains a feedback loop that sends partial results back to an upstream operator for iterative refinement. It must give exactly-once results for internal state, checkpoint often enough that recovery replays little data, and keep running under backpressure when one downstream path slows down. It must also be rescaled to a different parallelism without losing state.

Where are barriers injected, what does an operator with several inputs do when the first barrier arrives, and why does that let the snapshot skip channel state on acyclic paths? What goes wrong if the acyclic algorithm is applied unchanged to the loop, how do you pick the back-edge, and what gets logged and restored? When would you switch to unaligned checkpoints, and what do you give up? How does keyed state move when parallelism changes, and what would per-record checkpointing or transactions cost on the normal path instead?

## Sources

- Paris Carbone, Gyula Fóra, Stephan Ewen, Seif Haridi, Kostas Tzoumas, [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603), arXiv:1506.08603, 2015.
- Paris Carbone, Stephan Ewen, Gyula Fóra, Seif Haridi, Stefan Richter, Kostas Tzoumas, [State Management in Apache Flink: Consistent Stateful Distributed Stream Processing](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf), *PVLDB* Vol. 10, No. 12, 2017.
- Apache Flink documentation, [Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/) and [Checkpointing under backpressure](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpointing_under_backpressure/).
- Previous posts: [Kafka exactly-once semantics](/posts/kafka-exactly-once-semantics/) and [Google MillWheel](/posts/millwheel-fault-tolerant-stream-processing/).
