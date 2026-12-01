# Consistent hashing

Placing keys on machines so that adding or removing one machine moves only its fair share.

![Cover](images/cover.png)

*Distributed systems · Part 8 of 14 · [All parts](../README.md)*

---

## The big idea

With hash mod N, changing the number of machines moves most keys. Consistent hashing places machines and keys on a ring, and each key belongs to the next machine clockwise, so one new machine takes only one arc. Virtual nodes even out the load, the next few machines clockwise hold the replicas, and rendezvous and jump hashing offer the same promise in other ways.

---

## The ring

![Worked example: hash mod N moves 80% of keys when going from 4 to 5 machines.](images/modn.png)

The obvious way to pick a machine is hash(key) mod N. It spreads keys evenly, but changing N moves almost every key, which for a cache means almost every lookup misses at once.

Consistent hashing was introduced in 1997 for web caches to fix exactly this. Adding or removing one machine should move only the keys that machine gains or loses.

![A hash ring with three machines and five keys.](images/ring.png)

Map the hash space onto a circle. Place each machine at the hash of its name. Each key goes to the first machine found walking clockwise from the key's own hash.

No table of keys is needed. Anyone who knows the machine positions can compute where any key lives.

![Adding a machine to the ring moves only the keys on one arc.](images/add.png)

A new machine takes over the arc between itself and the machine before it. Every other key stays put. Removing a machine hands its arc to the next one clockwise.

The simulation in the figure places 100,000 random keys on a ring with 100 virtual nodes per machine and counts how many change owner when an 11th machine joins.

---

## Even load and replicas

![Simulated load on the busiest machine with 1, 10, 100 and 1,000 virtual nodes.](images/vnodes.png)

With one point per machine, the arcs are random lengths, so some machines get far more keys than others. The fix is to give each machine many points on the ring, called virtual nodes.

These numbers come from a simulation run while building this page, with MD5 as the hash. More virtual nodes give a more even spread, at the cost of a bigger ring to store. Virtual nodes also let a stronger machine take more points and so more load.

![Placing three replicas on the next three machines clockwise.](images/replicas.png)

Dynamo-style stores combine the ring with replication: a key's copies go to the next N different machines clockwise. That list also says who to try next when a copy is down, which is where hinted handoff from [Part 5](../05-quorums-and-consistency/README.md) sends writes.

Placement can also skip machines in the same rack or zone, so the N copies never share one failure.

---

## Other schemes

![Ring, rendezvous, jump hash and bounded-load consistent hashing.](images/others.png)

The ring is one of several schemes with the same promise. Rendezvous hashing, from 1996, has every client score every machine for each key and pick the highest. Jump consistent hash, published by Google engineers in 2014, uses almost no memory but only works when machines are numbered and are added or removed at the end.

Consistent hashing with bounded loads adds a capacity cap, so a machine that is already full passes keys on to the next one. It targets the uneven load that plain consistent hashing still allows.

---

## Summary

- Hash mod N moves about 80% of keys going from 4 to 5 machines.
- On a ring, a key belongs to the next machine clockwise; a new machine takes one arc.
- In simulation, 10 → 11 machines moved 9.0% of keys, close to the 1/11 ideal of 9.1%.
- In simulation, virtual nodes brought the busiest machine from 3.9× to 1.06× average load.
- Replicas go to the next N distinct machines clockwise, ideally in different zones.

---

**Previous:** [Part 7: Sharding](../07-sharding/README.md) · **Next:** [Part 9: Distributed transactions](../09-distributed-transactions/README.md) · [All parts](../README.md)
