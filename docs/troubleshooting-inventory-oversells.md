# Troubleshooting: Inventory Oversells Under Concurrent Checkout Load

**Sample Knowledge Base write-up by Hongyuan Chen**
Based on the Shophub e-commerce platform project (May–Aug 2026). This documents a real failure mode I reproduced, diagnosed, and verified a fix for in my own system — written the way I would document it for customers and fellow support engineers.

---

## Summary

When many customers check out at the same time for a low-stock item, the system can sell more units than exist. In testing, this showed up as **overselling**: more successful orders than the available inventory. The root cause was a race condition — multiple checkout requests read the same stock count before any of them had finished updating it, so each one believed stock was still available.

## Symptoms

- Successful orders exceed the available stock for a SKU (for example, more than 10 orders accepted against a 10-unit inventory).
- The problem appears only under concurrent load. Single, sequential checkouts behave correctly, which makes it easy to miss in manual testing.
- Stock counts and order counts disagree after a traffic spike.

## Impact

Overselling means promising customers items that cannot be fulfilled: cancelled orders, refunds, and support contacts. It is a data-consistency problem, not a performance problem — the system can be fast and still be wrong.

## How to reproduce

1. Set a test SKU to a small, known stock level (I used **10 units**).
2. Send a burst of concurrent checkout requests for that SKU rather than sequential ones. I used **JMeter** to drive load, up to **5,000 concurrent checkout requests** across the checkout flow.
3. Compare the number of successful orders against the starting stock. If successful orders exceed stock, the race condition is present.

A key diagnostic point: if the issue cannot be reproduced with sequential requests but appears reliably under concurrency, suspect a race condition before suspecting a counting or display bug.

## Diagnosis

Working through the layers:

1. **Confirm it is not a reporting issue.** Compare successful orders directly against starting inventory. If orders genuinely exceed stock, the problem is in the checkout path, not the dashboard.
2. **Check whether stock is read and written as separate steps.** If a request reads the stock count, decides "in stock," and only later decrements it, two requests can both pass the check against the same last unit.
3. **Check for duplicate processing.** In an asynchronous pipeline, the same checkout event can be delivered more than once. Without idempotent processing, a duplicate delivery can decrement stock or create an order twice — a separate path to the same symptom.
4. **Observe under load.** Prometheus/Grafana monitoring during the load test helps separate "the system is slow" from "the system is inconsistent": latency can look healthy while correctness fails.

## Root cause

Checkout requests were not serialized around the stock decision. Concurrent requests could each observe available stock and proceed, so the total sold could exceed inventory. Duplicate event delivery in the asynchronous pipeline was a second way to double-count.

## Resolution

Two complementary safeguards, so correctness does not depend on a single mechanism:

- **Distributed locking (Redisson)** around the stock-check-and-decrement step, so only one checkout at a time can act on a given SKU's stock.
- **Conditional database updates (MySQL)** — the decrement only succeeds if stock is still sufficient at write time. Even if locking fails or is bypassed, the database refuses to drive stock below zero.

For duplicate delivery, checkout processing was made **idempotent**, with exponential-backoff retries and dead-letter handling for transient failures, so a redelivered event does not create a second order or a second decrement.

## Verification

Re-ran the same reproduction after the fix:

- **0 oversells** against the 10-unit SKU under concurrent JMeter load.
- Checkout held **4 ms median / 61 ms p99** response time under **5,000 concurrent requests**, so the fix did not trade correctness for unacceptable latency.
- Monitoring stayed in place to watch for regressions under future load.

Verifying with the original reproduction — same SKU size, same concurrency — is what turns "we changed something" into "the problem is fixed."

## Prevention and monitoring

- Treat any read-then-write stock decision as unsafe under concurrency; enforce the constraint at write time (conditional update) in addition to locking.
- Make event consumers idempotent wherever duplicate delivery is possible.
- Alert on the invariant, not just on errors: successful orders exceeding stock should page someone even if every request returns HTTP 200.
- Include a low-stock, high-concurrency case in load tests. High stock levels hide this bug.

## Information to collect before escalating

If a customer reports overselling, gather before handing to Engineering:

- SKU and starting stock level, number of successful orders, and the time window.
- Whether traffic was concurrent (flash sale, campaign launch) or steady.
- Order IDs of the excess orders, and whether any look like duplicates of each other.
- Whether the issue reproduces with sequential test orders (if yes, it is probably not this race condition).

## How I would explain it to a customer

> "When a lot of checkouts happen at the exact same moment for the last few units, the system could tell more than one customer the item was still available. We've fixed that by making the stock check and the stock deduction happen as one protected step, and we verified it under heavy simulated traffic: no oversells, and checkout stayed fast. If you see order counts and stock counts disagree again, send us the SKU and the time it happened and we'll trace it from there."
