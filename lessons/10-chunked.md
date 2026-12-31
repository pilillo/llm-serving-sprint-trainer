# Chunked prefill

**Why it matters:** one long prompt can freeze everyone else's token stream.

## The conflict
A prefill step is long and compute-heavy; a decode step is short. If a large prefill runs on its own, every ongoing answer **stalls** until it ends.

## Chunking
Split the long prefill into pieces and put each piece in a step **together with** the ongoing decodes. The **Sarathi-Serve** paper calls the result a stall-free schedule.

<div class="dia"><svg viewBox="0 0 640 120" role="img" aria-label="Without chunking a long prefill blocks decoding; with chunking each step mixes some prefill with decodes">
<text x="5" y="35">Unchunked</text><rect class="g" x="110" y="18" width="50" height="26"/><rect class="y" x="165" y="18" width="260" height="26"/><text class="ty" x="295" y="36" text-anchor="middle">long prefill</text><rect class="g" x="430" y="18" width="50" height="26"/>
<text x="5" y="90">Chunked</text><rect class="g" x="110" y="73" width="50" height="26"/><rect class="y" x="160" y="73" width="50" height="26"/><rect class="g" x="220" y="73" width="50" height="26"/><rect class="y" x="270" y="73" width="50" height="26"/><rect class="g" x="330" y="73" width="50" height="26"/><rect class="y" x="380" y="73" width="50" height="26"/></svg></div>

## In vLLM
- Chunked prefill is **enabled by default** whenever possible.
- **Decodes are scheduled first**; prefills fill what is left of `max_num_batched_tokens`.
- A **smaller** budget (for example 2048) gives better inter-token latency.
- A **larger** budget gives better time to first token; vLLM recommends more than 8192 for throughput, especially for small models on large GPUs.

```
vllm serve <model> --max-num-batched-tokens 2048
```

## Exam traps
- Chunking does not reduce the total prompt work; it spreads it out.
- Lower budget: smoother streaming, slower first token for long prompts.
- With chunking disabled, the budget must be at least the maximum context length.

## Recap
- Long prefills stall decodes.
- Chunks share steps with decodes.
- The token budget is the TTFT-versus-ITL dial.
