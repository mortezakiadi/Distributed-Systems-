# Messaging and delivery

At-least-once delivery, idempotency, partitioned logs, and why exactly-once is about effects, not messages.

![Cover](images/cover.png)

*Distributed systems · Part 11 of 14 · [All parts](../README.md)*

---

## The big idea

Over a network that loses messages, a sender must retry, so receivers will see duplicates. Exactly-once delivery is impossible, but exactly-once effect is easy to get: make processing idempotent with keys, versions or dedupe. Partitioned logs keep order per key, and where a consumer saves its offset decides whether it can lose or repeat a message.

---

## Delivery promises

![At-most-once, at-least-once and exactly-once effect.](images/promises.png)

A sender that wants no message lost must retry when it does not hear back. [Part 1](../01-why-distributed-is-hard/README.md) showed that it cannot know whether the first try worked, so retries mean some messages arrive twice.

Systems that advertise "exactly once" deliver at least once and remove the duplicates on the receiving side, often inside a transaction. The effect happens once even though the message may travel twice.

![A lost acknowledgment causing a duplicate delivery.](images/dup.png)

The queue cannot tell "message lost" from "ack lost", so it must send the message again. If the consumer does not recognize it, the customer pays twice.

The fix is on the consumer side: make processing idempotent, meaning doing it twice has the same effect as doing it once.

---

## Idempotency

![An idempotency key turning a retry into a lookup.](images/idem-key.png)

The client attaches a unique key to the operation. The server stores the key with the result. A retry with the same key gets the stored result instead of running the work again.

Saving the key and doing the work should happen in one local transaction where possible. Otherwise a crash between the two leaves a key marked in progress, which needs a rule for when to retry it. Payment APIs such as Stripe's expose exactly this kind of key.

![Four ways to make processing idempotent.](images/idem-ways.png)

Idempotency is cheapest when the operation is designed for it: absolute values instead of increments, or a conditional write that only applies to the expected version.

When the operation is naturally not repeatable, like sending an email or charging a card, store a key and its result.

---

## Logs and offsets

![A three-partition log with per-key ordering.](images/log.png)

A log, as in Apache Kafka or Amazon Kinesis, is an append-only list of messages split into partitions. Order is kept inside a partition, not across partitions. Hashing the key, like a user id, to pick the partition keeps all of one user's events in order.

This is sharding from [Part 7](../07-sharding/README.md) applied to messages. More partitions give more parallel consumers. A hot key still lands on one partition.

![Three orders of committing the consumer offset.](images/offset.png)

Where the consumer records its offset decides its delivery promise. Most systems choose process-then-save and idempotent handlers, because it never loses a message.

Storing the offset in the same database, in the same transaction as the result, gives exactly-once effect. It is the outbox idea from [Part 9](../09-distributed-transactions/README.md) run in reverse.

![Comparison of message queues and partitioned logs.](images/queue-log.png)

A queue hands each job to one worker and forgets it once done. A log keeps every message for a set time, so several independent readers, like search indexing and analytics, can each read at their own pace and rewind.

Many designs use both: a log as the source of truth for events, and queues for work that just needs doing once.

---

## Summary

- No lost messages means retries, and retries mean duplicates.
- Exactly-once effect = at-least-once delivery + idempotent processing.
- An idempotency key turns a retry into a lookup of the stored result.
- A partitioned log keeps order per key, not globally.
- Process, then save the offset, and make the handler idempotent.

---

**Previous:** [Part 10: Conflicts and CRDTs](../10-conflicts-and-crdts/README.md) · **Next:** [Part 12: Resilience patterns](../12-resilience-patterns/README.md) · [All parts](../README.md)
