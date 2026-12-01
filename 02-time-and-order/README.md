# Time and order

Clocks drift, so distributed systems order events with counters, vectors, and clocks that admit their own error.

![Cover](images/cover.png)

*Distributed systems · Part 2 of 14 · [All parts](../README.md)*

---

## The big idea

No two machines agree exactly on the time, and a clock can even jump backwards. Using timestamps to decide which write came last can silently drop data. Lamport clocks order events by cause and effect, vector clocks detect writes that conflict, and clocks like TrueTime report their own error so the system can wait it out.

---

## Wall clocks lie

![Worked example of clock drift at 50 parts per million.](images/drift.png)

Every machine's clock is a quartz crystal that runs a little fast or slow. Time sync (NTP) corrects it from time to time, but between corrections the clocks wander, and a correction can even move a clock backwards.

The example uses 50 parts per million to show the scale. Without sync, that clock gains over 4 seconds a day. With sync, clocks across machines usually agree to within a few milliseconds, which is still longer than many writes take.

![Clock skew causes last-write-wins to drop the real latest write.](images/lww.png)

Many stores settle conflicts by keeping the write with the latest timestamp. If one machine's clock is behind, its newer writes get older stamps and lose.

Nothing reports an error. The data is just gone. This is why serious systems either avoid wall clocks for ordering, or use clocks with a known error bound, like TrueTime further down.

---

## Counting instead of timing

![The three Lamport clock rules.](images/lamport-rules.png)

Leslie Lamport's 1978 idea: forget real time and count events. Each machine keeps a counter, sends it with every message, and jumps ahead when it receives a bigger one.

The guarantee goes one way only. If A caused B, A has the smaller number. A smaller number does not prove A caused B: two unrelated events can have any order of numbers. Ties are broken by machine id to get one total order.

![Worked example of Lamport counters across three nodes.](images/lamport-run.png)

Follow the numbers. When node C receives B's message stamped 4, it jumps from 1 to 5, so everything after the message is numbered after everything before it.

Lamport clocks are enough to build a single agreed order of events, which is what [consensus](../06-consensus/README.md) and many replication logs need.

---

## Detecting conflicts

![Comparing vector clocks to find ordered and concurrent versions.](images/vector.png)

A vector clock keeps one counter per node. Version X came before version Y only if every one of X's counters is less than or equal to Y's. If some are bigger and some smaller, the two versions were made without knowing about each other.

That is the point of vector clocks: they can say "these two writes conflict" instead of quietly picking one. [Part 10](../10-conflicts-and-crdts/README.md) shows what to do with the conflict.

---

## Clocks that know their error

![Hybrid logical clocks, TrueTime and a sequencer.](images/hybrid.png)

Real systems often combine both ideas. A hybrid logical clock looks like a normal timestamp, so humans can read it, but it carries a counter so it never contradicts causality.

TrueTime takes the other road. It admits the clock is uncertain and reports how uncertain, so the database can wait until the uncertainty has passed.

![Commit wait in TrueTime: pick the latest bound, then wait out the uncertainty.](images/truetime.png)

Spanner gives each commit the latest possible current time as its stamp, then waits until even the earliest possible time is past it. Only then does it tell the client the write is done.

The cost is a few milliseconds of waiting per write. In return, timestamps across the whole world line up with real time, which Spanner calls external consistency. Keeping ε small is what makes the wait affordable.

---

## Summary

- Clocks on different machines disagree by milliseconds or more, and can step backwards.
- Last-write-wins on wall-clock stamps can drop the real latest write with no error.
- Lamport clocks give an order that respects cause and effect, using only counters.
- Vector clocks tell ordered versions apart from concurrent ones.
- TrueTime reports a time range and waits it out, trading a few ms per write for global order.

---

**Previous:** [Part 1: Why distributed systems are hard](../01-why-distributed-is-hard/README.md) · **Next:** [Part 3: Failure detection and membership](../03-failure-detection/README.md) · [All parts](../README.md)
