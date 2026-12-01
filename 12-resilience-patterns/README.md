# Resilience patterns

Deadlines, retries with backoff and jitter, circuit breakers, hedged requests and load shedding.

![Cover](images/cover.png)

*Distributed systems · Part 12 of 14 · [All parts](../README.md)*

---

## The big idea

Most outages grow from slowness, not crashes. Pass a deadline down the call chain so work stops when the user has gone. Retry at one layer, with exponential backoff and jitter, so retries do not multiply into a storm. Circuit breakers fail fast on a broken dependency. Hedged requests cut tail latency. Load shedding and bounded queues keep overload from spreading.

---

## Timeouts and retries

![Propagating a deadline through a call chain.](images/deadline.png)

Each service sets a timeout on its calls, but fixed timeouts at every layer do not add up. Passing the remaining time along, as gRPC deadlines do, lets every layer stop when the answer is no longer useful.

Work done after the caller gave up is pure waste, and under load that waste is what turns slowness into an outage.

![Worked example of retry amplification across three layers.](images/storm.png)

Retries help with brief, random failures. When the bottom layer is overloaded, retries at every layer multiply the load on exactly the part that is already failing.

Rules that stop the storm: retry at one layer only, cap the attempts, and use a retry budget, for example retries may add at most 10% to normal traffic.

---

## Retrying politely

![Backoff bounds per attempt with full jitter.](images/backoff.png)

Exponential backoff doubles the wait after each failure, so a struggling server gets more breathing room. Jitter picks a random wait up to that bound.

Marc Brooker's AWS Architecture Blog post on backoff and jitter showed why the randomness matters, and AWS SDKs now use backoff with jitter in their standard retry mode.

![Synchronized retries versus jittered retries over time.](images/jitter.png)

Without jitter, every client that failed together waits the same time and retries together, so the server sees the same spike again and again.

With jitter, the same retries arrive spread across the window, and the server can serve them.

![Closed, open and half-open circuit breaker states.](images/breaker.png)

A circuit breaker sits in front of a dependency. When failures pass a threshold, it opens and fails calls at once instead of waiting on timeouts, which saves threads and gives the dependency time to recover.

Failing fast is only useful with a fallback: a cached answer, a simpler response, or a clear error the caller can handle.

---

## Slowness and overload

![Share of fan-out requests that hit a slow server.](images/tail.png)

A request that waits for many servers is as slow as the slowest one. If each server has a 1% chance of being slow, a request touching 100 of them hits a slow one 63% of the time.

Jeff Dean and Luiz Barroso described this in "The Tail at Scale". One fix is a hedged request: if a reply has not come back by about the 95th-percentile time, send a second copy to another replica and use whichever answers first.

![Bulkheads, load shedding, backpressure and rate limits.](images/overload.png)

An overloaded service that accepts everything gets slower for everyone, then times out for everyone. Throwing away some work early is kinder than failing all of it late.

Every queue in the system should have a limit. An unbounded queue turns a short overload into minutes of stale work after the overload is over.

---

## Summary

- Pass the remaining time down the call chain, not a fixed timeout at every hop.
- Retries at three layers can turn one request into 27.
- Exponential backoff with full jitter spreads retries out so they can succeed.
- With 1% slow servers and fan-out of 100, 63% of requests are slow. Hedge them.
- Shed load early and bound every queue.

---

**Previous:** [Part 11: Messaging and delivery](../11-messaging-and-delivery/README.md) · **Next:** [Part 13: Multi-region failover](../13-multi-region-failover/README.md) · [All parts](../README.md)
