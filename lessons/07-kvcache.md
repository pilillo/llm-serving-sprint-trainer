# The KV cache

**Why it matters:** this memory decides how many users one GPU can serve.

## What it holds
For every token of every active request, each layer stores a **key** and a **value** vector. Without the cache, each decode step would recompute them for the whole history.

<div class="dia"><svg viewBox="0 0 640 120" role="img" aria-label="At each decode step the new token adds one key and value to a growing cache, and its query reads the whole cache">
<rect class="b" x="20" y="45" width="55" height="35"/><rect class="b" x="80" y="45" width="55" height="35"/><rect class="b" x="140" y="45" width="55" height="35"/><rect class="b" x="200" y="45" width="55" height="35"/>
<rect class="y" x="260" y="45" width="55" height="35"/><text class="ty" x="287" y="68" text-anchor="middle">new</text>
<text x="140" y="30" text-anchor="middle">cached K, V of past tokens</text><text x="460" y="68" text-anchor="middle">new query reads all of them</text>
<path class="ln" d="M330 62H350"/></svg></div>

It grows linearly with **tokens × requests**, and with layers and KV heads.

## Shrinking it
| Technique | Idea |
|---|---|
| Grouped- or multi-query attention | fewer KV heads |
| Lower-precision KV (vLLM `--kv-cache-dtype`, e.g. FP8) | fewer bytes per value |
| Shorter maximum context | fewer tokens per request |
| Sharing a common prefix | store it once |

## When it runs out
A server cannot know in advance how long each answer will be. If the cache fills, vLLM can **preempt** some requests to free space. In current vLLM the default is to **recompute** them later, not to swap their cache out.

Frequent preemptions hurt latency. vLLM suggests giving the cache more memory, lowering `max_num_seqs` or `max_num_batched_tokens`, or spreading the model over more GPUs. Watch `vllm:num_preemptions` and `vllm:kv_cache_usage_perc`.

## Offloading
Cache entries can also be moved to CPU memory or storage and loaded back, trading transfer time for recomputation.

## Exam traps
- Quantizing the **KV cache** and quantizing the **weights** are separate choices.
- A preempted request is not an error: it finishes, later than it would have.
- Raising the concurrency limit when the cache is full makes preemption worse.

## Recap
- Size grows with tokens in flight.
- Preemption (default: recompute) keeps the server alive when the cache is full.
- Fewer KV heads, fewer bytes, shorter contexts and sharing all shrink it.
