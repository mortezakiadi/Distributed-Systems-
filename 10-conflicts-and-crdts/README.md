# Conflicts and CRDTs

What to do when two copies accept different writes: last write wins, siblings, or data types that merge themselves.

![Cover](images/cover.png)

*Distributed systems · Part 10 of 14 · [All parts](../README.md)*

---

## The big idea

When several copies accept writes, two of them can change the same data at once. Last write wins is simple and loses data. Giving each record a home avoids conflicts. Keeping both versions pushes the merge to the app. CRDTs are data types whose merge is commutative, associative and idempotent, so every copy agrees without coordination.

---

## Where conflicts come from

![Two leaders accept conflicting writes and discover it during sync.](images/conflict.png)

Multi-leader and leaderless replication let two places accept writes to the same data at the same time. Each write was valid where it happened. The conflict only shows up when the copies sync.

Vector clocks from [Part 2](../02-time-and-order/README.md) can detect that the two writes were concurrent. Deciding what the merged value should be is a separate problem.

![Last write wins, conflict avoidance, siblings and CRDTs.](images/options.png)

Last write wins is the default in many stores because it is easy, but it loses data whenever two writes really overlap. Avoiding conflicts by giving each record a home region is the most common choice in practice.

When writes must be accepted everywhere, either the application merges siblings or the data type is designed to merge itself.

---

## Merging data

![Merging two sibling shopping carts by union brings back a removed item.](images/cart.png)

Union is a simple merge: never lose an added item. But a plain set cannot tell "never added" from "added then removed", so a removal on one copy is undone by the other.

For a shopping cart, a returned item is an annoyance, not a disaster. The general fix is to remember removals as well as additions, which is what the observed-remove set further down does.

![Worked example of merging two G-Counter copies.](images/gcounter.png)

A grow-only counter, or G-Counter, keeps one slot per node. A node only ever increases its own slot. Merging two copies takes the larger number in each slot, and the counter's value is the sum.

No increment is lost or counted twice, no matter how many times or in what order copies are merged. A PN-Counter, which also supports decrements, is just two G-Counters: one for plus and one for minus.

---

## CRDTs

![Commutative, associative and idempotent merge rules.](images/laws.png)

A CRDT, short for conflict-free replicated data type, is a data type whose merge has these three properties. Together they mean copies that have seen the same updates hold the same value, however the updates arrived.

That fits gossip and anti-entropy from [Part 5](../05-quorums-and-consistency/README.md) perfectly, since those deliver updates late, out of order and sometimes twice.

![An observed-remove set resolving a concurrent add and remove.](images/orset.png)

The observed-remove set fixes the shopping cart problem. Every add carries a unique tag, and a remove deletes only the tags that copy had seen. An add that the remover never saw survives.

CRDTs exist for counters, sets, maps, registers and even text, which is how many collaborative editors let people type in the same document offline and merge later.

---

## Summary

- Conflicts come from accepting writes in more than one place at once.
- Last write wins is easy and silently drops data.
- A union merge can bring back deleted items. Track removals too.
- G-Counters merge by taking the max per node, so no increment is lost or doubled.
- CRDT merges are commutative, associative and idempotent, so gossip in any order converges.

---

**Previous:** [Part 9: Distributed transactions](../09-distributed-transactions/README.md) · **Next:** [Part 11: Messaging and delivery](../11-messaging-and-delivery/README.md) · [All parts](../README.md)
