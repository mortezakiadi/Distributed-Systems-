# Distributed transactions

Making a change that spans several machines all-or-nothing: two-phase commit, sagas and the outbox.

![Cover](images/cover.png)

*Distributed systems · Part 9 of 14 · [All parts](../README.md)*

---

## The big idea

When one change touches several machines, each can only promise its own part. Two-phase commit collects promises then announces the outcome, and it blocks if the coordinator dies, so real systems put coordinator and shards on consensus. Across services, sagas run local steps with undo actions, and the outbox pattern ties a database write to an event.

---

## Two-phase commit

![A transfer across two shards and its three possible outcomes.](images/problem.png)

On one database, a transaction makes several changes all-or-nothing. When the changes live on different machines, each machine can only promise its own part.

A distributed transaction is any protocol that makes the third outcome impossible, or at least invisible and fixed quickly.

![Sequence of a successful two-phase commit.](images/2pc.png)

In phase 1, each participant does the work, locks the rows, saves everything to disk and votes yes. A yes is a promise: "I can commit, whatever happens to me." In phase 2, if every vote was yes, the coordinator records the decision and tells everyone to commit.

Any no vote, or a timeout in phase 1, makes the coordinator abort everywhere. The decision point is the moment the coordinator writes COMMIT to its own disk.

![Two-phase commit blocking after a coordinator crash.](images/stuck.png)

After voting yes, a participant may not change its mind, because the coordinator might already have decided to commit. If the coordinator disappears, participants hold their locks and wait.

That blocking is the classic weakness of 2PC. Three-phase commit tries to avoid it but assumes network delays are bounded, which [Part 1](../01-why-distributed-is-hard/README.md) showed is not true, so it is rarely used. The practical fix is to make the coordinator itself fault tolerant.

---

## 2PC in real databases

![Consensus-backed coordinators, participants and timestamped snapshots.](images/safe-2pc.png)

Databases like Spanner, CockroachDB and YugabyteDB run 2PC across shards, where each shard is a consensus group. A crashed machine is replaced within its group, so nobody stays in doubt for long.

Commit timestamps, from [Part 2](../02-time-and-order/README.md), let read-only queries see a consistent snapshot across shards without blocking writers.

![Worked latency for a cross-shard transaction.](images/cost.png)

Each phase is at least one round of consensus writes, so a distributed transaction costs about twice a single-shard write, plus lock time that blocks other writers to the same rows.

The 2 ms figure is an illustrative in-region number. The cheapest distributed transaction is the one you avoid by putting data that changes together on the same shard.

---

## Across services

![A saga with compensating steps after the third step fails.](images/saga.png)

When the steps live in different services, often run by different teams, 2PC's locks are not practical. A saga runs each step as its own local transaction and defines a compensating action that undoes it.

If a later step fails, the saga runs the undo actions in reverse order. The result is all-or-nothing in the end, but not isolated: another user may see the flight booked before it is cancelled.

![Orchestrated and choreographed sagas.](images/drive.png)

With orchestration, the saga's state lives in one place, which makes retries and timeouts easier to reason about. Workflow engines such as AWS Step Functions or Temporal are built for this.

Choreography avoids a central service but makes it hard to answer "where is this order now?". Most teams start with orchestration for anything with more than two or three steps.

![The transactional outbox pattern.](images/outbox.png)

A service often needs to change its database and tell others about it. Doing those as two steps fails when the service crashes in between. The outbox pattern writes the event into the same database, in the same transaction, then publishes it afterwards.

The relay retries until the queue confirms, so events are delivered at least once. [Part 11](../11-messaging-and-delivery/README.md) explains why consumers must then handle duplicates.

---

## Summary

- A yes vote in 2PC is a promise a participant cannot take back.
- If the coordinator dies after the votes, participants block with locks held.
- Modern databases make coordinator and shards consensus groups so 2PC finishes.
- Sagas trade isolation for loose coupling: local steps plus undo actions.
- The outbox writes data and event in one local transaction, then publishes at least once.

---

**Previous:** [Part 8: Consistent hashing](../08-consistent-hashing/README.md) · **Next:** [Part 10: Conflicts and CRDTs](../10-conflicts-and-crdts/README.md) · [All parts](../README.md)
