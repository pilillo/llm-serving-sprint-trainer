# Prefix caching

**Why it matters:** system prompts and chat histories repeat, and recomputing them is wasted prefill.

## The idea
Keep the KV blocks of earlier requests. A new request that **starts with the same tokens** reuses them and computes only the rest. The output does not change.

## How vLLM matches
Each block is identified by a hash of its own tokens **and of everything before it**. So:

- only the **longest run of full blocks from the start** is reused;
- change one early token and that block and all after it are recomputed, even if the later text is identical;
- partial blocks are not cached.

## Prompt design
Put stable content first and variable content last.

```
good:  [system rules][long manual][user question]
bad:   [current time][system rules][long manual][question]
```

## Security
Reuse makes responses faster, which can leak that someone else sent similar text. vLLM supports a per-request **`cache_salt`**: only requests with the same salt share blocks.

## Settings and metrics
`--enable-prefix-caching` turns it on or off. `vllm:prefix_cache_hits` ÷ `vllm:prefix_cache_queries` gives the hit rate in tokens. When memory is needed, unused cached blocks are evicted, least recently used first.

## Exam traps
- It speeds up **prefill** (first token), not decode.
- Same text in the **middle** of a prompt does not hit if what precedes it differs.
- A timestamp at the top of a system prompt destroys the hit rate.

## Recap
- Exact prefix match, block by block.
- Stable text first.
- Salt to isolate tenants.
