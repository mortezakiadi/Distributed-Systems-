# Sharding

Splitting data that no single machine can hold: range or hash, hot keys, indexes, routing and rebalancing.

![Cover](images/cover.png)

*Distributed systems · Part 7 of 14 · [All parts](../README.md)*

---

## The big idea

Sharding gives each machine part of the data so the system can grow past one machine. Range sharding keeps neighbors together for scans, and hash sharding spreads load evenly. Neither fixes a single hot key. Secondary indexes, request routing and moving shards are the hard parts. Using many fixed partitions keeps rebalancing cheap.

---

## Splitting the data

![Three reasons to shard: size, write rate and hot machines.](images/why.png)

Sharding, also called partitioning, splits the data so each machine owns a part. Replication adds copies for safety; sharding adds capacity.

Real systems do both: the data is split into shards, and each shard is a small replicated group, often with its own Raft leader.

![Range partitioning versus hash partitioning of the same keys.](images/range-hash.png)

Range sharding keeps sorted keys together, so a scan like "all orders from March" reads one or two shards. Hash sharding runs each key through a hash function first, which spreads keys evenly but scatters neighbors.

Range is great for scans and terrible when new writes all have similar keys, such as timestamps. Hash is the reverse. Many systems hash on one part of the key and sort on the rest.

---

## Hot spots and indexes

![One shard overloaded by a single hot key.](images/hot.png)

A hash spreads different keys evenly. It does nothing when a single key gets a huge share of the traffic. All requests for that key land on the same shard. The numbers here are an illustration.

Common fixes: cache the hot key in front of the store, or split it by adding a small random suffix to writes (key#0 to key#9) and read all ten pieces. That costs a fan-out on reads, so only do it for keys known to be hot.

![Local versus global secondary indexes.](images/index.png)

Sharding by one key makes lookups by any other field hard. Either every shard keeps its own index and queries ask all of them, or the index is its own sharded table.

Scatter-gather reads get slower as shard count grows, because the slowest shard sets the pace, a problem [Part 12](../12-resilience-patterns/README.md) returns to as tail latency. Global indexes make reads fast but usually lag behind writes.

---

## Routing and moving shards

![Three ways to route a request to its shard.](images/routing.png)

The shard map says which key range or hash range lives on which machine. It changes whenever shards move, so it must be stored somewhere everyone trusts.

Small consensus stores like etcd or ZooKeeper are the usual home for the map. Routers watch it for changes.

![Worked example of rebalancing fixed partitions onto a new machine.](images/rebalance.png)

If keys were assigned with hash mod (number of machines), adding one machine would move most keys. Using a fixed, large number of partitions means a key's partition never changes. Only whole partitions move between machines.

The other common approach is to split a partition when it grows too big and move one half, which suits range sharding. [Part 8](../08-consistent-hashing/README.md) shows a third: the hash ring.

![Five steps to move a shard while it stays online.](images/move.png)

Moving a live shard is a small replication project: copy, catch up, switch, clean up. The pause in step 3 is usually short because the copy is already nearly current.

Step 5 matters. A client with an old map can still send writes to the old owner, which must refuse them, the same fencing idea from [Part 3](../03-failure-detection/README.md).

---

## Summary

- Replication adds copies; sharding adds capacity. Most systems combine them.
- Range sharding is good for scans; hash sharding is good for even load.
- Hashing spreads keys, not traffic. A hot key needs caching or splitting.
- Local indexes mean scatter-gather reads; global indexes mean slower, often async writes.
- Many small fixed partitions let you add machines while moving only about 1/N of the data.

---

**Previous:** [Part 6: Consensus](../06-consensus/README.md) · **Next:** [Part 8: Consistent hashing](../08-consistent-hashing/README.md) · [All parts](../README.md)
