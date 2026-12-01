# Distributed systems

Short guides, full of pictures, on the core ideas behind every large system: replication, consistency, consensus, sharding, consistent hashing, distributed transactions, multi-region failover and more. Each part explains one idea in simple words, with the numbers worked out.

**Read it as a website:** https://mortezakiadi.github.io/Distributed-Systems-/

**More of my work:** [About me](https://mortezakiadi.github.io/aboutme/)

## Foundations

What goes wrong when work is spread over machines, and how machines agree on time and on who is alive.

| Part | Topic | What it covers |
|---|---|---|
| [1](01-why-distributed-is-hard/README.md) | **Why distributed systems are hard** | Partial failure, network faults, timeouts, failure models, latency floors, fallacies |
| [2](02-time-and-order/README.md) | **Time and order** | Clock drift, Lamport clocks, vector clocks, hybrid logical clocks, TrueTime |
| [3](03-failure-detection/README.md) | **Failure detection and membership** | Heartbeats, phi accrual, gossip, SWIM, leases, fencing tokens |

## Replicating data

Keeping copies on several machines, what readers can see, and how a group agrees on one answer.

| Part | Topic | What it covers |
|---|---|---|
| [4](04-replication/README.md) | **Replication** | Leader-follower, multi-leader, leaderless, sync and async, lag, failover |
| [5](05-quorums-and-consistency/README.md) | **Quorums and consistency** | Quorums, sloppy quorums, anti-entropy, consistency models, CAP, PACELC |
| [6](06-consensus/README.md) | **Consensus** | Majorities, Raft elections, log replication, partitions, Paxos, Zab |

## Splitting data

Spreading data that no single machine can hold, and moving as little of it as possible when machines come and go.

| Part | Topic | What it covers |
|---|---|---|
| [7](07-sharding/README.md) | **Sharding** | Range and hash sharding, hot spots, secondary indexes, routing, rebalancing |
| [8](08-consistent-hashing/README.md) | **Consistent hashing** | Hash ring, virtual nodes, preference lists, rendezvous hashing, jump hash, bounded loads |

## Coordinating work

Changes that touch several machines, writes that collide, and messages that arrive twice.

| Part | Topic | What it covers |
|---|---|---|
| [9](09-distributed-transactions/README.md) | **Distributed transactions** | 2PC, 3PC, consensus-backed commits, sagas, compensations, outbox |
| [10](10-conflicts-and-crdts/README.md) | **Conflicts and CRDTs** | Write conflicts, last write wins, siblings, G-Counter, PN-Counter, OR-Set |
| [11](11-messaging-and-delivery/README.md) | **Messaging and delivery** | At-least-once, idempotency keys, partitioned logs, offsets, queues vs logs |

## Surviving failure

Keeping a service up when parts of it are slow, broken or a whole region away.

| Part | Topic | What it covers |
|---|---|---|
| [12](12-resilience-patterns/README.md) | **Resilience patterns** | Timeouts, deadlines, retries, jitter, circuit breakers, hedging, load shedding |
| [13](13-multi-region-failover/README.md) | **Multi-region failover** | RPO, RTO, pilot light, warm standby, active-active, witness, game days |
| [14](14-putting-it-together/README.md) | **Putting it together** | Worked design, end-to-end write, failure walk-through, review checklist |

All diagrams are original and live in each part's `images/` folder, with editable SVG versions in `images/src/`.
