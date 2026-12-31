# Compute-bound or memory-bound?

**Why it matters:** this one distinction explains most serving optimisations.

## Arithmetic intensity
**Arithmetic intensity** = arithmetic operations done ÷ bytes read from memory. The **roofline model** says attainable speed is the smaller of two ceilings:

`min(peak compute, arithmetic intensity × memory bandwidth)`

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Roofline chart: performance rises with arithmetic intensity along a sloped memory-bound line, then flattens at the compute ceiling">
<path class="ln" d="M40 160H620M40 160V15"/><path class="ln" d="M40 160L300 50H610"/>
<text x="150" y="80" text-anchor="middle">memory-bound</text><text x="450" y="40" text-anchor="middle">compute-bound</text>
<text class="m" x="330" y="182" text-anchor="middle">arithmetic intensity →</text></svg></div>

Below the knee you are **memory-bound**: a faster chip will not help, more bandwidth or fewer bytes will. Above it you are **compute-bound**.

## Why decode is memory-bound
One decode step for one request reads **all the weights** to produce **one token**: very little arithmetic per byte.

A back-of-envelope ceiling: 16 GB of weights at 3.35 TB/s takes about 5 ms to read, so one request alone cannot pass roughly 200 tokens per second, whatever the compute.

## Why prefill is compute-bound
Prefill runs many prompt tokens through the same weights at once, so each byte of weights is used many times. Arithmetic intensity is high and the compute units are busy.

## Why batching helps decode
With 32 requests in a batch, the weights are read once and used for 32 tokens. Intensity goes up 32 times, so **total** throughput climbs until another ceiling is hit. Each individual request does not get faster.

## Exam traps
- Batching improves throughput, not the speed of a single request.
- The KV cache must also be read at every step, so long contexts add memory traffic.
- "Buy a GPU with more FLOPs" is the wrong fix for slow decode at small batch.

## Recap
- Roofline: the lower of compute and bandwidth × intensity.
- Decode: memory-bound. Prefill: compute-bound.
- Batching raises intensity by sharing weight reads.
