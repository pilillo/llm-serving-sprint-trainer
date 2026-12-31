# Back-of-envelope estimates

**Why it matters:** a two-minute calculation tells you whether a deployment plan is possible before you rent anything.

## Four formulas

| Quantity | Estimate |
|---|---|
| Weight memory | parameters × bytes per parameter |
| KV bytes per token | 2 × layers × KV heads × head size × bytes per value |
| Decode step time (lower bound) | bytes read ÷ memory bandwidth |
| Requests in flight | arrival rate × average time in system |

The **2** is for keys and values. The last row is **Little's law**: at 5 requests per second, each taking 8 seconds, about 40 requests are in the system at once.

## A worked KV example
32 layers, 8 KV heads, head size 128, FP16 (2 bytes):

`2 × 32 × 8 × 128 × 2 = 131,072 bytes = 128 KiB per token`

One request holding 4,096 tokens needs **512 MiB**. Forty of them need 20 GiB.

## Throughput and latency are not the same
- **Throughput**: tokens or requests per second for the whole server.
- **Latency**: how long one user waits.

Larger batches usually raise the first and worsen the second.

## Exam traps
- Real speed is below the bandwidth bound; treat it as a ceiling, not a forecast.
- Use **KV heads**, not query heads, when a model uses grouped-query attention.
- Average request rate hides bursts; leave headroom.

## Recap
- Memory: parameters for weights, the KV formula per token.
- Speed ceiling: bytes ÷ bandwidth.
- Concurrency: rate × duration.
