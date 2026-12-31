# Cost per token and SLOs

**Why it matters:** the business question is rarely "how fast?" but "how cheap while fast enough?".

## Cost per token

`cost per million tokens = GPU cost per hour ÷ tokens per hour × 1,000,000`

At 2 dollars an hour and 1,000 tokens per second: 3.6 million tokens an hour, about **0.56 dollars per million**. At 10% of that utilisation, it costs ten times more per token.

So the levers are **throughput per GPU** (batching, quantization, prefix caching) and **utilisation**.

## SLOs
A **service level objective** is a target such as "p95 TTFT under 500 ms and p95 ITL under 50 ms". **Goodput** is the throughput that meets it. Raw throughput achieved by breaking the SLO is worthless.

## Finding capacity
Sweep the load, then take the highest point that still meets the SLO. That, not peak throughput, sizes your fleet.

## Input and output are not equal
Output tokens are generated one step at a time; prompt tokens are processed in parallel, and cached ones are nearly free. Track them separately.

## Exam traps
- An idle GPU costs the same as a busy one.
- Peak throughput at huge batch sizes usually violates latency targets.
- Cheaper per hour is not cheaper per token.

## Recap
- Cost = price ÷ useful throughput.
- Size for goodput under the SLO.
- Count input, cached and output tokens separately.
