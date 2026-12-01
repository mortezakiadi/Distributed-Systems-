# Quorums and consistency

How many copies must agree, what a reader is allowed to see, and the trade-off CAP and PACELC describe.

![Cover](images/cover.png)

*Distributed systems · Part 5 of 14 · [All parts](../README.md)*

---

## The big idea

In a leaderless store, writes go to W copies and reads ask R copies. If W + R is more than N, every read overlaps the latest write. A consistency model is the promise about what reads return, from linearizable down to eventual. CAP says a partition forces a choice between answering and being correct. PACELC adds that, even without a partition, correctness costs latency.

---

## Quorum math

![Read and write quorums that must overlap in at least one copy.](images/overlap.png)

In a leaderless store, a client writes to all N copies and waits for W of them, then reads from R copies and keeps the newest version. If W + R is bigger than N, the read set and the write set must share at least one copy.

The Dynamo paper describes (N, R, W) = (3, 2, 2) as the common setting. It survives one copy being down for both reads and writes and still overlaps.

![Five quorum settings and what each tolerates.](images/nwr.png)

W and R are dials. Raising W makes writes safer and slower. Raising R makes reads fresher and slower. As long as W + R > N, reads overlap the latest write.

Overlap is not the same as full consistency. Two writes racing each other, or a write that only partly succeeded, can still produce odd reads. Linearizable reads need extra steps, such as having the reader write back the newest value before answering.

---

## Repairing copies

![Read repair, hinted handoff and anti-entropy.](images/repair.png)

Copies drift apart whenever one is down or a write only partly succeeds. Leaderless stores use three repair paths to pull them back together.

Hinted handoff keeps writes available when the usual copies are unreachable, but those writes land on other machines. A read quorum of the usual copies may not see them, which is why it is called a sloppy quorum.

![A Merkle tree comparison that skips matching branches.](images/merkle.png)

Comparing two copies key by key would mean sending all the data. A Merkle tree hashes ranges of keys, then hashes those hashes, up to one root hash.

Two copies compare roots first. If they match, done. If not, they compare children and descend only into branches that differ. The work grows with the number of differences, not with the size of the data.

---

## What can a reader see?

![Five consistency models from linearizable to eventual.](images/models.png)

A consistency model is the contract between storage and the code reading it: which values a read is allowed to return. Stronger models are easier to program against and cost more waiting.

Linearizable is what most people imagine a database does. Causal consistency is a useful middle: it keeps cause before effect and can still serve requests on both sides of a network split.

![The consistency or availability choice during a network partition.](images/cap.png)

The CAP theorem says that during a network partition, a system must either refuse some requests or risk returning stale data. It cannot promise both.

CAP is often misread as "pick two of three". Partitions are not optional, so the real choice is what to do when one happens.

![PACELC design choices during partitions and normal operation.](images/pacelc.png)

Daniel Abadi's PACELC adds the part CAP leaves out. Even with no partition, waiting for copies to agree costs latency, so every system also picks between speed and consistency on a normal day.

This is the trade-off people feel most. Partitions are rare. The extra milliseconds of waiting for a quorum happen on every request.

---

## Summary

- If W + R > N, every read set overlaps every write set.
- (3, 2, 2) is the common balanced setting and tolerates one copy down.
- Read repair, hinted handoff and Merkle-tree anti-entropy pull copies back together.
- Consistency models range from linearizable to eventual. Causal is the strongest that stays available in a split.
- CAP is about partitions. PACELC adds the everyday trade between latency and consistency.

---

**Previous:** [Part 4: Replication](../04-replication/README.md) · **Next:** [Part 6: Consensus](../06-consensus/README.md) · [All parts](../README.md)
