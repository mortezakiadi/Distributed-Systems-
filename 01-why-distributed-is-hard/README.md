# Why distributed systems are hard

Machines fail in pieces, networks lose and delay messages, and nobody can tell slow from dead.

![Cover](images/cover.png)

*Distributed systems · Part 1 of 14 · [All parts](../README.md)*

---

## The big idea

A distributed system is a group of machines that work together over a network. The hard part is that some of them fail while others keep going, and the network can lose, delay or duplicate any message. A machine that gets no reply cannot know whether its request was done. Every idea in this series is a way to stay correct anyway.

---

## What changes with more than one machine

![One machine fails as a whole; a group of machines fails in pieces.](images/partial.png)

On one computer a crash is total and obvious. Across machines, failure is partial: one server is down, one is slow, one link drops packets, and the rest carry on.

Partial failure is what makes distributed systems hard. The code has to keep giving correct answers while some of its pieces are missing, and it usually cannot tell which pieces those are.

![Five network faults: loss, delay, duplication, reordering and partition.](images/network.png)

The network is not a wire. It is a chain of queues and switches, and it can lose, delay, duplicate or reorder any message, or split the machines into groups that cannot reach each other.

A partition is the hardest of the five. Both sides are alive and both keep serving users, so both can make changes the other side does not know about.

---

## Slow or dead?

![Three causes of a missing reply that the sender cannot tell apart.](images/no-reply.png)

When a request gets no answer, the sender cannot know if the work was done. The request may have been lost, the server may have crashed halfway, or the work may have finished and only the reply was lost.

This single fact shapes a lot of design. It is why retries must be safe to repeat, which [Part 11](../11-messaging-and-delivery/README.md) covers as idempotency, and why [Part 12](../12-resilience-patterns/README.md) spends so long on timeouts.

![Trade-offs when choosing a timeout.](images/timeout.png)

A distributed system cannot tell slow from dead, so it guesses with a timeout. A short timeout causes false alarms. A long one leaves users waiting on a machine that is gone.

Good timeouts come from measured response times, not round numbers. [Part 3](../03-failure-detection/README.md) shows a detector that adapts its own timeout to what it observes.

---

## What a broken machine may do

![Four failure models from crash-stop to Byzantine.](images/models.png)

Before trusting an algorithm, ask what kind of failure it was built for. Most systems inside one company assume crash-recovery: machines stop and restart, and anything not on disk is lost.

Byzantine faults, where a machine can lie, need far more replicas and messages. Inside a trusted data center they are rare enough that most designs leave them out on purpose.

---

## Distance and false beliefs

![Minimum round-trip times from the speed of light in fiber.](images/distance.png)

Light in glass fiber travels at roughly 200,000 km per second, about two thirds of its speed in a vacuum. That sets a floor on every round trip that no software can beat.

New York to London is about 5,570 km in a straight line. There and back is 11,140 km, and 11,140 ÷ 200 km per ms is about 56 ms. Any design that waits for a reply from another continent on every write pays that much, at least, every time. This is why [Part 13](../13-multi-region-failover/README.md) treats cross-region copies so carefully.

![The eight fallacies of distributed computing.](images/fallacies.png)

Peter Deutsch and colleagues at Sun wrote down the assumptions people new to distributed systems tend to make. Each one is false, and each has caused real outages.

Read the list as a checklist when reviewing a design. If a step only works when one of these beliefs is true, that step will fail one day.

---

## Summary

- Distributed systems fail in pieces. Correct code must work while some pieces are missing.
- The network can lose, delay, duplicate and reorder messages, or split machines into groups.
- A missing reply could mean three different things, so retries must be safe to repeat.
- Timeouts are guesses. Base them on measured response times.
- Light in fiber sets a floor of about 1 ms of round trip per 100 km. No software can beat it.

---

**Next:** [Part 2: Time and order](../02-time-and-order/README.md) · [All parts](../README.md)
