---
title: 'Kafka exactly-once: idempotent producers, transactions and zombie fencing'
description: 'How Kafka makes read-process-write pipelines exactly-once: sequence numbers drop duplicate retries, epochs fence zombies, and markers commit outputs atomically.'
pubDate: 2026-12-13
tags: [distributed systems, kafka, stream processing, transactions, exactly-once]
draft: false
---

Most Kafka pipelines are at-least-once. If a producer times out waiting for an ack, it retries, and if the broker had actually written the message, it’s now in the log twice. If a consumer crashes after writing its output but before committing its offset, it processes the same input again on restart. [Slack’s job queue](https://mimi146.github.io/blog/posts/scaling-slacks-job-queue/) is a typical example: it moves the Kafka offset forward only after a job reaches Redis, so a retry can deliver a job twice.

In 2017, Kafka 0.11 added exactly-once semantics (EOS). It isn’t one feature. It’s three layers: an idempotent producer, multi-partition transactions, and exactly-once processing in Kafka Streams. This post walks through how each layer works and what changed in later releases.

The main sources are [KIP-98](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging) (**[KIP-98]**), Confluent’s [Exactly-Once Semantics Are Possible: Here’s How Kafka Does It](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) (**[EOS17]**) and [Transactions in Apache Kafka](https://www.confluent.io/blog/transactions-apache-kafka/) by Apurva Mehta and Jason Gustafson (**[Txn17]**), plus [KIP-129](https://cwiki.apache.org/confluence/display/KAFKA/KIP-129%3A+Streams+Exactly-Once+Semantics) and [KIP-447](https://cwiki.apache.org/confluence/display/KAFKA/KIP-447%3A+Producer+scalability+for+exactly+once+semantics) for Kafka Streams. KIPs are proposals, so config defaults quoted from them are the values they proposed, and several have changed since. Paragraphs marked **My take** are my own analysis.

## What “exactly-once” has to survive

[EOS17] lists three failures. A broker can crash. A producer’s request can fail in a way it can’t diagnose: “failure to receive that ack does not necessarily mean that the request itself failed.” And a client can fail, or only *look* failed because it’s paused or cut off from the network. In that last case, “the broker should discard messages sent by a zombie producer.”

[Txn17] defines the goal for a stream processor that reads message A and writes B = F(A): A counts as consumed “if and only if B is successfully produced, and vice versa.” Plain clients break that three ways. Retries duplicate B. A crash between writing B and committing A’s offset makes the app process A again. And a zombie instance running alongside its replacement writes B twice.

The guarantee covers Kafka in and Kafka out. Per [Txn17], “if the processing has side effects on other storage systems, the APIs covered here are not sufficient.” Slack’s Redis sink would still need idempotent jobs.

## Layer 1: the idempotent producer

Each producer gets a hidden **producer ID (PID)** and numbers its messages per partition, starting at zero. The broker accepts a request only if its sequence number is “exactly one greater than the last committed message” from that PID on that partition. A lower number is a duplicate, which the producer can ignore. A higher number means messages were lost, which is fatal [KIP-98].

What makes this survive a broker failure: “Unlike TCP … this sequence number is persisted to the replicated log, so even if the leader fails, any broker that takes over will also know if a resend is a duplicate” [EOS17]. The PID, epoch and first sequence number are stored once in each batch header, not on every message, so the cost is spread across the batch [KIP-98]. Idempotence had “a negligible impact on producer throughput” [EOS17].

It only protects one producer session, though, because a restarted producer gets a new PID [KIP-98].

Defaults have changed since KIP-98. The KIP required one in-flight request per connection, but [KAFKA-5494](https://issues.apache.org/jira/browse/KAFKA-5494) removed that requirement in 1.0.0. [KIP-679](https://cwiki.apache.org/confluence/display/KAFKA/KIP-679%3A+Producer+will+enable+the+strongest+delivery+guarantee+by+default) made `enable.idempotence=true` and `acks=all` the defaults in 3.0.

## Layer 2: transactions

A transactional producer sets a **`transactional.id`** that stays the same across restarts. Each ID hashes to one partition of an internal **transaction log** topic, and the broker that leads that partition is the ID’s **transaction coordinator**. The coordinator is “a module running inside every Kafka broker.” The transaction log stores only transaction state (“Ongoing,” “Prepare commit,” “Completed”), not the messages themselves, and it is replicated three ways. If a broker dies, the new leader for its transaction-log partitions rebuilds the state from the log [Txn17].

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "padding": 6, "diagramPadding": 4}}}%%
flowchart TB
    accTitle: Kafka transaction commit flow
    accDescr: The producer calls InitPid on its transaction coordinator, which bumps the epoch and finishes old transactions. The producer registers partitions, writes data with PID, epoch and sequence numbers, and adds its consumer offsets to the transaction. On commit, the coordinator writes PREPARE_COMMIT to the transaction log, which is the commit point, then writes COMMIT markers to every partition involved, including the offsets partition, and finally logs COMMITTED.
    I["InitPid: bump epoch,<br/>finish old txns"] --> A["AddPartitions<br/>(logged)"]
    A --> P["produce data<br/>PID + epoch + seq"]
    P --> O["send offsets<br/>into the txn"]
    O --> E["EndTxn(commit)"]
    E --> C["PREPARE_COMMIT<br/>= commit point"]
    C --> M["COMMIT marker in<br/>every partition"]
    M --> D["COMMITTED<br/>in txn log"]
```

The steps, from KIP-98’s data-flow section:

1. **`initTransactions()`** finds the coordinator and sends `InitPid`. The coordinator records the ID-to-PID mapping, bumps the **epoch** “so that any previous zombie instance of the producer is fenced off,” and rolls forward or back any transaction the previous instance left unfinished.
2. **Register each new partition** with `AddPartitionsToTxn`, so the coordinator knows where to write markers later. Then produce as usual, with PID, epoch and sequence number on every batch.
3. **`sendOffsetsToTransaction`** adds the consumer group’s offsets partition to the transaction and sends the offsets to the group coordinator, which also checks PID and epoch.
4. **`commitTransaction()`** sends `EndTxn`. The coordinator writes `PREPARE_COMMIT` to the transaction log, sends a COMMIT (or ABORT) **control marker** to every partition in the transaction, then logs `COMMITTED`.

Once `PREPARE_COMMIT` is logged, “the transaction is guaranteed to be committed no matter what” [Txn17]. Only brokers can write markers. Clients can’t write them through the produce API [KIP-98].

The offsets trick is what makes consume-transform-produce exactly-once: “since an offset commit is just another write to a Kafka topic … atomic writes across multiple topics and partitions also enable atomic read-process-write cycles” [Txn17].

**My take:** this is two-phase commit without the voting phase. Partitions never vote and hold no locks. The data is already appended and tagged with PID and epoch, and the marker only decides whether it counts. Since the outcome lives in one record in a replicated log, any coordinator that takes over can finish the job by resending markers. [Delos](https://mimi146.github.io/blog/posts/delos-virtual-consensus/) uses the same pattern: it makes one decision durable, then lets anyone roll it forward.

## Fencing zombies

When a new instance registers a `transactional.id`, the epoch goes up, and “any producers with same transactional.id and an older epoch are considered zombies and are fenced off” [Txn17]. Markers are fenced too: they carry a coordinator epoch, and partition leaders “will not accept non-monotonic updates” for a producer ([KIP-664](https://cwiki.apache.org/confluence/display/KAFKA/KIP-664%3A+Provide+tooling+to+detect+and+abort+hanging+transactions)).

This only works if each `transactional.id` always handles the same input partitions. If partition tp0 is processed under ID T0 and later under T1, “there would be no fencing between T0 and T1” [Txn17]. Kafka Streams solved this by encoding the mapping statically, and that choice comes back as a scaling problem below.

## Reading: `read_committed` and the last stable offset

Consumers default to `read_uncommitted` [KIP-98]. With `isolation.level=read_committed`, the consumer “will withhold messages from open transactions and filter out messages from aborted transactions” [Txn17]. Each fetch response includes a **last stable offset (LSO)** and a list of aborted transactions, so the consumer can skip aborted data without buffering [KIP-98]. The broker doesn’t let it “advance to offsets which include open transactions” [Txn17].

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "padding": 5, "diagramPadding": 4}}}%%
flowchart TB
    accTitle: What a read_committed consumer sees
    accDescr: Records in a partition are either non-transactional, part of a committed transaction, part of an aborted transaction, or part of a still-open transaction. A read_committed consumer delivers the first two, drops aborted records using the aborted-transactions list, and stops at the last stable offset until the open transaction ends. Markers are never returned to applications.
    R["record in partition"] --> N["non-<br/>transactional<br/>or committed"]
    R --> X["aborted"]
    R --> O["open<br/>transaction"]
    N --> Y["delivered"]
    X --> Z["dropped via<br/>aborted<br/>list"]
    O --> W["wait at LSO"]
```

Consumer-side buffering was the original plan. Public review replaced it with “smarter server-side filtering” [EOS17], and the result is that `read_committed` “shows no degradation in throughput” because zero-copy reads still work [Txn17].

There are two catches. First, reads aren’t atomic: compaction, retention, seeks and partial subscriptions can all leave a consumer with only part of a transaction [KIP-98]. Second, one open transaction holds back every `read_committed` reader of that partition, including non-transactional records written after it. KIP-98 even names an “endless transaction attack” that uses this to stop the LSO from advancing.

## Layer 3: Kafka Streams

KIP-129 treats a stream processor as four writes: read input, update local state (journaled to a compacted changelog topic), produce output, and commit offsets. KIP-98 makes all four atomic, which brings “a kind of ‘closure’ to the Kafka protocol.” Users set `processing.guarantee=exactly_once`, and `commit.interval.ms` controls how often a transaction commits. Local stores can’t be rolled back, so after an unclean shutdown they’re rebuilt from the changelog [KIP-129].

To make offset commits per task, KIP-129 used one producer per task. KIP-447 later explained why that hurt: “Every transactional id must map to a consistent set of input partitions,” but consumer-group rebalances move partitions around, so Streams created “a separate producer for every input partition,” and that “does not scale well.”

KIP-447 fixed this by moving fencing to the consumer group coordinator, which already tracks partition ownership:

- `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` sends the group generation and member ID with the offset commit. A stale member, such as one waking up from a long GC pause after its partitions were reassigned, gets fenced.
- A new owner that finds another transaction’s offsets still pending gets `PendingTransactionException` and retries until that transaction finishes or times out. KIP-447 calls this “a trade-off between availability and correctness.” To keep the wait short, Streams sets the transaction timeout to 10 seconds.
- One producer per thread replaces one per task. This needs brokers on 2.5 or later, and the upgrade takes two rolling bounces.

[KIP-732](https://cwiki.apache.org/confluence/display/KAFKA/KIP-732%3A+Deprecate+eos-alpha+and+replace+eos-beta+with+eos-v2) then renamed the setting `exactly_once_v2` in 3.0 and deprecated the older options.

The guarantee still ends at Kafka. If a Streams app “makes an RPC call to update some remote stores,” those side effects aren’t covered [EOS17].

## What it costs

From the 2017 benchmarks [EOS17]: with 1 KB messages and 100 ms transactions, producer throughput dropped 3% compared with at-least-once in-order delivery, and 20% compared with the then-default at-most-once settings. Streams with a 100 ms commit interval lost 15–30% of its throughput, while a 30-second interval had “no overhead at all” for messages of 1 KB or more.

Each transaction costs roughly one marker write per partition plus a few transaction-log records, regardless of how many messages it contains [Txn17]. Bigger transactions therefore amortise better, but downstream `read_committed` consumers wait longer. You’re trading throughput for latency.

## What broke later

- **Hanging transactions.** A bug could leave a transaction open forever. The LSO then stopped moving, `read_committed` consumers stalled, compacted topics grew without bound, and “users in some cases have just deleted and recreated topics.” KIP-664 added tools to find and abort these transactions, and explains why automatic aborts would be unsafe: a coordinator that’s merely cut off from a partition looks the same as a hung one.
- **Late messages.** A delayed produce request from an aborted transaction could land in the *next* transaction. [KIP-890](https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense) proposes bumping the epoch on every commit and abort, so that a producer ID plus an epoch identifies exactly one transaction, and having brokers verify that a transaction is ongoing before they write to it. The KIP page says “Approved” but doesn’t say which release shipped it.
- **PID hijacking.** KIP-98 admits that ACLs can’t stop a malicious client from reusing another producer’s PID to inject data or fence it. It can’t commit, though, because only brokers write markers.

## How it compares

- **[Raft](https://mimi146.github.io/blog/posts/raft-understandable-consensus/):** to avoid running a retried command twice, Raft clients “assign unique serial numbers to every command” and the state machine remembers the latest one per client. Kafka’s idempotent producer does the same thing, per partition and inside the broker.
- **[Spanner](https://mimi146.github.io/blog/posts/spanner-truetime-external-consistency/) and [FoundationDB](https://mimi146.github.io/blog/posts/foundationdb-unbundled-transactions/):** their transactions isolate reads as well as writes. Spanner uses two-phase locking and FoundationDB uses optimistic concurrency control. Kafka transactions make a set of writes atomic and nothing more, and nothing in the Kafka sources describes checking reads for conflicts.
- **[Calvin](https://mimi146.github.io/blog/posts/calvin-deterministic-distributed-transactions/):** Calvin avoids 2PC by making execution deterministic. Kafka Streams accepts non-determinism and commits outputs together with input offsets. For non-deterministic logic, [EOS17] settles for output that belongs to “the subset of legal outputs.”

## Patterns worth stealing

- **Keep dedup state in the replicated log, not in the connection.**
- **Fence with a stable identity plus an epoch**, and apply the same idea at every level: producer, coordinator, consumer group.
- **Store progress where the output goes**, so “consumed” and “produced” commit together.
- **Make one durable decision record, then roll forward idempotently.**
- **Ship a commit protocol with a stuck-state metric and an admin abort.**

## A design question for you

Payment events arrive on a 64-partition topic keyed by merchant. A service keeps running balances per merchant, emits `balance-changed` events for downstream services, and updates a Postgres table for a dashboard. It runs on 8 autoscaled instances that rebalance often and occasionally pause for 20–30 seconds in GC. No payment may be counted twice or lost, downstream consumers should see committed changes within about 2 seconds, and on-call needs a way to clear a stuck transaction.

Where does Kafka’s exactly-once guarantee end in this design, and how do you make the Postgres write exactly-once too? How do you assign `transactional.id`s and fence an instance that wakes up after its partitions moved? And what commit interval do you pick for that 2-second target?

## Sources

Primary sources:

- Jason Gustafson, Flavio Junqueira, Apurva Mehta, Sriram Subramanian and Guozhang Wang, [KIP-98: Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging), Apache Kafka.
- Neha Narkhede (with Guozhang Wang), [Exactly-Once Semantics Are Possible: Here’s How Kafka Does It](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/), Confluent, 2017 (updated 2025).
- Apurva Mehta and Jason Gustafson, [Transactions in Apache Kafka](https://www.confluent.io/blog/transactions-apache-kafka/), Confluent, 2017.
- [KIP-129: Streams Exactly-Once Semantics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-129%3A+Streams+Exactly-Once+Semantics) and [KIP-447: Producer scalability for exactly once semantics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-447%3A+Producer+scalability+for+exactly+once+semantics), Apache Kafka.

Later changes:

- [KIP-679](https://cwiki.apache.org/confluence/display/KAFKA/KIP-679%3A+Producer+will+enable+the+strongest+delivery+guarantee+by+default), [KIP-732](https://cwiki.apache.org/confluence/display/KAFKA/KIP-732%3A+Deprecate+eos-alpha+and+replace+eos-beta+with+eos-v2), [KIP-664](https://cwiki.apache.org/confluence/display/KAFKA/KIP-664%3A+Provide+tooling+to+detect+and+abort+hanging+transactions), [KIP-890](https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense) and [KAFKA-5494](https://issues.apache.org/jira/browse/KAFKA-5494).

For the comparisons:

- Diego Ongaro and John Ousterhout, [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf) (§8, client interaction).
