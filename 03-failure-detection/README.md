# Failure detection and membership

Heartbeats, suspicion scores, gossip and leases: how a cluster decides who is alive, and how to stop a node that is wrong about it.

![Cover](images/cover.png)

*Distributed systems · Part 3 of 14 · [All parts](../README.md)*

---

## The big idea

Since nobody can tell slow from dead, failure detection is about good guesses and safe mistakes. Adaptive detectors like phi accrual tune their own timeout, gossip spreads the verdict without a central server, and SWIM checks through other nodes before blaming one. A node can still wrongly think it is in charge, so storage should check fencing tokens.

---

## Is it alive?

![Timeline of heartbeats, a crash and a timeout verdict.](images/heartbeat.png)

The simplest failure detector: every node sends "I'm alive" on a schedule, and peers suspect it after a set time of silence.

A fixed timeout has the problem from [Part 1](../01-why-distributed-is-hard/README.md). On a quiet network 3 seconds is too slow. During a garbage-collection pause or a busy minute it is too fast, and healthy nodes get kicked out.

![Phi accrual suspicion rising with time since the last heartbeat, crossing 8 at about 18 seconds.](images/phi.png)

The phi accrual detector does not answer alive or dead. It records how heartbeats usually arrive and turns the current silence into a suspicion score called phi.

Cassandra models the gap between heartbeats as an exponential distribution. With a 1 second average gap, the chance of waiting t seconds is e^(-t), so phi = t ÷ ln 10 ≈ 0.43 t. It crosses Cassandra's default threshold of 8 after about 18.4 seconds. A noisier network raises the average gap and the detector waits longer on its own.

---

## Spreading the news

![Rounds needed for gossip to reach all nodes at different cluster sizes.](images/gossip.png)

With gossip, nodes pass membership news to a few random peers each round, and those peers pass it on. Like a rumor, the number who know roughly doubles every round.

The cost per node stays flat no matter how big the cluster gets, and there is no central server to fail. The price is that news is eventually known, not instantly known, so for a few rounds different nodes have different views of who is alive.

![SWIM indirect probing through helper nodes.](images/swim.png)

SWIM, a protocol from 2002, checks one random peer per round. If that peer does not answer, it asks a few other nodes to try, which separates a broken link from a dead node.

Suspected nodes get a grace period to prove they are alive before being removed, and the verdicts spread by gossip. HashiCorp's memberlist, used by Consul, is built on this idea.

---

## Leases and fencing

![A paused client writes after its lease expired.](images/lease-bad.png)

A lease is a lock with an expiry date, so a crashed holder cannot block others forever. The trap is a holder that is paused, not crashed. It wakes up, still believes it holds the lease, and writes.

No timeout fixes this, because the paused process cannot notice time passing. The storage has to protect itself.

![Fencing tokens let storage reject a stale lease holder.](images/fencing.png)

The lock service hands out a number that goes up with every new lease. Storage rejects any write carrying a smaller number than one it has already accepted.

Consensus-backed lock services such as ZooKeeper and etcd expose numbers that work as fencing tokens. The same trick protects a database after a [failover](../13-multi-region-failover/README.md): the old primary's term number is lower, so its late writes are refused.

---

## Summary

- A fixed timeout is either too fast or too slow at some point.
- Phi accrual turns silence into a suspicion score and adapts to the network.
- Gossip reaches every node in about log₂ N rounds with flat cost per node.
- SWIM asks other nodes to check before declaring one dead.
- Leases expire, but a paused holder can still write. Fencing tokens let storage refuse it.

---

**Previous:** [Part 2: Time and order](../02-time-and-order/README.md) · **Next:** [Part 4: Replication](../04-replication/README.md) · [All parts](../README.md)
