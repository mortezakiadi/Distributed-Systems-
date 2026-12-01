# Consensus

How a group of machines agrees on one answer that never changes, using majorities, terms and a shared log.

![Cover](images/cover.png)

*Distributed systems · Part 6 of 14 · [All parts](../README.md)*

---

## The big idea

Consensus lets a group of 2f + 1 machines agree on values and survive f failures. Raft does it with a leader per term, randomized election timeouts, and a log that commits an entry once a majority stores it. Any two majorities overlap, so two leaders can never both commit. The price is a majority round trip on every write.

---

## Agreement and majorities

![Uses of consensus: leader election, replicated log, config and locks.](images/what.png)

Consensus is how a group of machines agrees on a value so that, once decided, it never changes, even when some machines crash or messages are lost.

It sits under most of the strong guarantees in this series: linearizable reads in [Part 5](../05-quorums-and-consistency/README.md), safe leader failover in [Part 4](../04-replication/README.md), and the fencing tokens in [Part 3](../03-failure-detection/README.md).

![Group sizes, majorities and how many failures each survives.](images/majority.png)

A group of 2f + 1 machines survives f failures. Any two majorities share at least one machine, so two conflicting decisions can never both get a majority.

Even sizes do not help. Four machines need three for a majority and still only survive one failure. That is why consensus groups are almost always 3, 5 or 7.

---

## Raft: electing a leader

![Raft follower, candidate and leader roles.](images/roles.png)

Raft was designed in 2014 to be easier to understand than Paxos. Every server is a follower, a candidate or the leader, and a term number goes up with every election.

The term number is the key safety device. Any server that sees a higher term steps down at once, so a leader that was cut off and comes back cannot keep acting as leader.

![Sequence of a Raft election after the leader crashes.](images/election.png)

When followers stop hearing from the leader, the first one whose timer runs out becomes a candidate. Each server votes once per term, so at most one candidate can collect a majority.

If two candidates split the vote, nobody wins, the term ends, and new random timeouts break the tie next time. A voter also refuses a candidate whose log is behind its own, so a new leader always has every committed entry.

---

## Raft: the log

![Raft logs on five servers with the commit index at entry 4.](images/log.png)

The leader appends each command to its log and sends it to followers. Once a majority has stored an entry, the leader marks it committed, applies it, and answers the client.

Followers that are behind, like S5 here, are sent the missing entries until they catch up. A committed entry is on a majority, and any future leader must come from a majority that includes at least one of those servers.

![A five-node Raft group split into minority and majority sides.](images/partition.png)

During a partition, the old leader may still think it leads, but it cannot get a majority, so it can never commit anything. The bigger side elects a new leader with a higher term and carries on.

This is the CAP choice from [Part 5](../05-quorums-and-consistency/README.md) made concrete: the minority side gives up availability so the data stays consistent.

---

## The family and the cost

![Paxos, Viewstamped Replication, Zab and Raft.](images/family.png)

Paxos came first and proved the idea, but turning it into a full replicated log takes many extra pieces. Raft packages those pieces into one design and is now the common choice for new systems.

Every Kubernetes cluster depends on Raft, because etcd, its database, uses it to store all cluster state.

![Latency of a consensus write at three placements.](images/cost.png)

Each committed write needs the leader's disk and a majority's disks to sync, plus one round trip to the closest majority. Within a region that is a few milliseconds.

Across regions it is tens of milliseconds per write, set by the speed of light. Systems keep consensus groups small and put them where most writes happen. The in-region numbers are typical, not guarantees.

---

## Summary

- 2f + 1 machines survive f failures. Even group sizes do not add tolerance.
- Raft uses terms, so any server seeing a higher term steps down.
- Random election timeouts make split votes rare.
- An entry commits once a majority stores it; any new leader already has it.
- A partition's minority side cannot commit, so there is never split brain.

---

**Previous:** [Part 5: Quorums and consistency](../05-quorums-and-consistency/README.md) · **Next:** [Part 7: Sharding](../07-sharding/README.md) · [All parts](../README.md)
