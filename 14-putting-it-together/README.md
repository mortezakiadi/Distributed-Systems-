# Putting it together

One global service designed from the ideas in this series, a walk through its failures, and a review checklist.

![Cover](images/cover.png)

*Distributed systems · Part 14 of 14 · [All parts](../README.md)*

---

## The big idea

Real designs combine every idea in this series. A global profile store gives each user a home region, hashes users into many partitions, makes each partition a Raft group across zones, streams changes to a standby region and to other systems, and uses idempotency, deadlines and a witness region to stay correct when things break.

---

## The design

![Requirements for a global user profile store.](images/reqs.png)

This last part walks through one design and names the idea from each earlier part that it uses. The service stores user profiles and settings for an app used worldwide.

The requirements are invented but typical. Writing them as numbers first is what makes the later choices clear.

![The layered design: regions, shards, copies and change events.](images/design.png)

Each user has a home region where their writes go. Inside a region, user ids are hashed into many fixed partitions, and each partition is a Raft group spread across three zones. A synchronous majority across zones means a zone can fail with no lost writes.

Each partition also streams changes asynchronously to a second region, which is the standby for that user's data. Search, caches and analytics follow along through an outbox and a partitioned log.

---

## Exercising it

![Sequence of a single write through router, Raft group and standby region.](images/write.png)

The app sends the change with an idempotency key, so a retry after a lost reply is safe. The router hashes Alice's id to find her partition. The Raft leader commits once a majority across zones has stored the entry, writes an outbox row in the same transaction, and replies with a version number.

The version number gives read-your-writes cheaply: a follower can serve Alice's read once it has applied version 42. The change also streams to the standby region in the background.

![Six failures and which mechanism handles each.](images/failures.png)

Walking through failures one by one is the best test of a design. Each row should have an answer that does not involve a human waking up at 3 a.m.

The last row is why requirement 3 allows a few seconds of loss in a region failure: with asynchronous cross-region copies, the writes still in flight are lost. Losing nothing even then means synchronous cross-region writes, which adds a cross-region round trip to every write. That is a business decision, not a technical one.

---

## A checklist

![Ten review questions mapped to the parts of the series.](images/checklist.png)

Each question is a part of this series. A design that has a clear answer to all ten has thought about the failures that matter most.

Most incidents in distributed systems come back to one of these questions that nobody asked.

---

## Summary

- Start from numbers: read/write ratio, consistency needs, RPO and RTO.
- Home regions plus Raft groups across zones give strong consistency without cross-region waits.
- Idempotency keys and version numbers make retries and read-your-writes cheap.
- Walk every failure through the design; each should have an automatic answer.
- Cross-region zero data loss costs a round trip per write. That is a business choice.

---

**Previous:** [Part 13: Multi-region failover](../13-multi-region-failover/README.md) · [All parts](../README.md)
