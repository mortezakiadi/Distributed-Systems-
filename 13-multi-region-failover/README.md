# Multi-region failover

RPO and RTO, the four recovery strategies, replication lag, split brain across regions, and making failover routine.

![Cover](images/cover.png)

*Distributed systems · Part 13 of 14 · [All parts](../README.md)*

---

## The big idea

Multi-region design starts with two numbers: how much data you may lose (RPO) and how long you may be down (RTO). Cheaper strategies keep backups or a quiet standby; costlier ones run every region live. Async replication lag is your real RPO. Two regions cannot safely decide who leads alone, so add a witness. A failover nobody practices will not work.

---

## Recovery objectives

![Timeline showing recovery point objective and recovery time objective.](images/rpo-rto.png)

The recovery point objective (RPO) is the most data you can lose, measured as time before the failure. The recovery time objective (RTO) is the longest the service can be down.

Both come from the business, not the engineers. An RPO of zero and an RTO of seconds is possible, but it is the most expensive row in the next table.

![Backup and restore, pilot light, warm standby and active-active with their RPO and RTO.](images/strategies.png)

AWS's reliability guidance lists four multi-region strategies, in rising order of cost and complexity and falling RPO and RTO. Pilot light keeps data replicated but must start servers before it can take traffic. Warm standby can take traffic at once and only needs to scale up.

Active-active has the best numbers and the hardest data problem: writes to the same record in two regions must be avoided or merged, as in [Part 10](../10-conflicts-and-crdts/README.md). Replication also copies mistakes, so backups with point-in-time recovery are still needed.

---

## Copies across regions

![Worked example: replication lag times write rate equals lost writes.](images/lag.png)

With asynchronous cross-region replication, the writes still in flight when the region fails are lost. Lag times write rate is the size of that loss.

Lag grows exactly when you are most likely to fail: during spikes and incidents. Alert on lag, not just on errors. The numbers here are an illustration.

![Active-passive, active-active with home regions, and write-anywhere.](images/modes.png)

Active-passive is the easiest to reason about. Its weakness is that a standby nobody uses is the part most likely to be broken on the day you need it.

Giving each user a home region, sometimes called cells, is a popular middle ground: all regions are live, each record still has a single writer, and a region failure moves only the users homed there.

---

## Doing the failover

![A failover time budget broken into detect, decide, promote, shift and cache expiry.](images/budget.png)

RTO is the sum of several steps. Health checks need a few failures in a row to avoid false alarms. Someone or something must decide. The standby database must be promoted. Then DNS changes, and clients keep the old answer until their cached record expires.

The numbers are an illustration: 30 s to detect, 15 s to decide, 10 s to promote, 10 s to update DNS and 60 s for cached DNS answers to expire, about 125 s in all. Lower TTLs, automatic decisions and pre-scaled standbys shrink it.

![A third region acting as a tie-breaker between two regions.](images/witness.png)

Automatic cross-region failover between exactly two regions risks split brain: each side sees the other vanish and promotes itself. A small third member, the witness, turns the decision into a majority vote, the same idea as [Part 6](../06-consensus/README.md).

The losing side must also stop writing, which is the fencing rule from [Part 3](../03-failure-detection/README.md) at region scale.

![Five habits for reliable regional failover.](images/habits.png)

The most common failover failure is a plan that worked once, a year ago. Regular, real exercises find the expired certificate, the missing permission and the hard-coded region name.

AWS calls the second habit static stability: the recovery path should not need to launch new resources or change configuration through APIs that may be struggling during a large event.

---

## Summary

- RPO is data you may lose. RTO is time you may be down. The business sets both.
- Backup and restore, pilot light, warm standby and active-active trade cost for faster recovery.
- With async replication, lag × write rate is the data you lose on failover.
- Home regions give active-active without write conflicts.
- Use a third-region witness to avoid split brain, and practice failover for real.

---

**Previous:** [Part 12: Resilience patterns](../12-resilience-patterns/README.md) · **Next:** [Part 14: Putting it together](../14-putting-it-together/README.md) · [All parts](../README.md)
