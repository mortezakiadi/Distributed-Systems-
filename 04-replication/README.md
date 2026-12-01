# Replication

Keeping copies of data on several machines: who accepts writes, when a write counts as done, and what readers see in between.

![Cover](images/cover.png)

*Distributed systems · Part 4 of 14 · [All parts](../README.md)*

---

## The big idea

Replication keeps copies of data on several machines so it survives failures and serves reads nearby. The core choices are who accepts writes (one leader, many, or any copy) and whether the writer waits for copies to confirm. Waiting is safer and slower. Not waiting is fast but lets readers see old data and can lose recent writes on failover.

---

## Why and how

![Four reasons to replicate: durability, availability, read scale and locality.](images/why.png)

Replication means keeping the same data on several machines. Copying is easy. Keeping the copies in agreement while they change is the hard part.

Each reason pulls the design a different way. Durability wants every copy written before saying yes. Locality wants copies far apart, which makes waiting for all of them slow.

![Single-leader, multi-leader and leaderless replication.](images/shapes.png)

The big choice is who may accept writes. With one leader, there is one order of writes and no conflicts, but the leader is a bottleneck and a single point to fail over.

Multi-leader and leaderless setups accept writes in more places, which helps availability and latency. The cost is that two copies can accept different writes to the same key, and someone has to settle it. [Part 5](../05-quorums-and-consistency/README.md) covers leaderless quorums and [Part 10](../10-conflicts-and-crdts/README.md) covers conflicts.

---

## When is a write done?

![Sequence of a write with one synchronous and one asynchronous follower.](images/sync.png)

A synchronous follower must store the write before the leader replies, so the write survives losing the leader. An asynchronous follower catches up later, so it does not slow the write down.

Making every follower synchronous means one slow follower stalls all writes. A common middle ground, often called semi-synchronous, keeps one follower synchronous and the rest asynchronous.

![Latency added by a synchronous replica at three distances.](images/sync-cost.png)

Same-zone and cross-zone numbers here are typical orders of magnitude, not guarantees. The cross-continent row comes from the speed-of-light floor in [Part 1](../01-why-distributed-is-hard/README.md).

Inside one region, a synchronous copy in another zone costs a millisecond or two and protects against losing a whole data center. Across continents the same choice costs tens of milliseconds on every write.

---

## Replication lag

![A lagging follower hides the user's own write.](images/ryw.png)

With asynchronous followers, replication lag is normally milliseconds but can grow to seconds or minutes under load. A user who writes and then reads from a lagging copy sees their own change vanish.

Nothing is lost. The data is just not there yet. To users it looks exactly like a bug.

![Read-your-writes, monotonic reads and consistent prefix guarantees.](images/session.png)

These session guarantees fix the common lag surprises without making every read go to the leader.

They are promises to one user, not to everyone. Two different users can still see different states, which is fine for most product features.

---

## Failover and the log

![Four steps of leader failover and how each can fail.](images/failover.png)

Failover sounds like one action but it is four, and each can go wrong on its own. Automated failover is fast but can fire on a false alarm. Manual failover is careful but slow.

The worst case is two leaders accepting writes at once. Consensus algorithms, in [Part 6](../06-consensus/README.md), exist largely to make leader changes safe.

![Four ways to ship replication changes.](images/log.png)

Under the hood, replication is a log of changes copied from leader to followers. The format of that log decides how flexible the system is.

Logical row logs are the common modern choice because the same stream can feed other systems. That idea, a log as the source of truth, returns in [Part 11](../11-messaging-and-delivery/README.md).

---

## Summary

- Copies serve durability, availability, read scale and locality, and these goals pull in different directions.
- One leader means one write order. More leaders means faster local writes and possible conflicts.
- Synchronous copies protect writes but add a round trip. Across continents that is tens of ms.
- Lagging followers break read-your-writes. Session guarantees fix it cheaply.
- Failover is four risky steps. Two leaders at once is split brain.

---

**Previous:** [Part 3: Failure detection and membership](../03-failure-detection/README.md) · **Next:** [Part 5: Quorums and consistency](../05-quorums-and-consistency/README.md) · [All parts](../README.md)
