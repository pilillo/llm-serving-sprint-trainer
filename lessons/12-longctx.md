# Long contexts

**Why it matters:** doubling the context doubles the cache per request and raises attention work.

## What gets expensive
- The KV cache grows **linearly** with length.
- Self-attention over a whole prompt grows **quadratically** in time.
- Each decode step reads more cached data.

## Ways to cope
| Approach | Keeps | Trade-off |
|---|---|---|
| Sliding-window attention | recent tokens only | older content is not attended to directly |
| Attention sinks (StreamingLLM) | recent tokens plus the first few | approximate; drops the middle |
| KV offloading | everything, partly off the GPU | transfer time |
| Disaggregated cache store | caches shared across machines | network and extra system |

The StreamingLLM paper found that plain window attention breaks down once the text outgrows the window, and that keeping the **initial tokens** largely restores it: those tokens act as an "attention sink".

**Mooncake**, the serving platform behind Kimi, is built around a shared, disaggregated KV cache using spare CPU memory and SSDs.

## Exam traps
- A model has a trained context limit; a server flag cannot safely raise it for free.
- Offloaded cache is only worth it if loading is faster than recomputing.
- Dropping old tokens changes what the model can see; prefix caching does not.

## Recap
- Cost rises with length in memory and compute.
- Truncate (window) or move (offload) the cache.
- Keeping the first tokens helps window methods.
