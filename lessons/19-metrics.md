# Latency and throughput metrics

**Why it matters:** "it's slow" can mean three different problems with different fixes.

<div class="dia"><svg viewBox="0 0 640 120" role="img" aria-label="A timeline from request sent to last token: time to first token, then gaps between tokens, with end-to-end latency spanning the whole">
<path class="ln" d="M20 60H620M20 45V75M220 45V75M300 50V70M380 50V70M460 50V70M540 50V70M620 45V75"/>
<text x="120" y="40" text-anchor="middle">TTFT</text><text x="340" y="40" text-anchor="middle">ITL</text><text x="320" y="105" text-anchor="middle">end-to-end latency</text></svg></div>

## Per request
- **TTFT**, time to first token: from sending the query to the first token. It generally includes queueing, prefill and network time.
- **ITL**, inter-token latency (also called TPOT): the average gap between output tokens. NVIDIA's definition excludes the first token: `(end-to-end − TTFT) / (output tokens − 1)`.
- **End-to-end latency**: from sending to receiving the last token, about TTFT + generation time.

Tools differ, so compare numbers only when the definitions match.

## For the whole system
- **Output tokens per second**: total across all requests. It rises with load until the GPU saturates, and can then fall.
- **Tokens per second per user**: tends to fall as concurrency rises.
- **Requests per second**: completed requests.

## Tails
Report **percentiles** (p50, p95, p99), not only the mean. Users feel the slow requests.

**Goodput** counts only what meets your latency targets.

## vLLM exports
`/metrics` offers histograms such as `vllm:time_to_first_token_seconds`, `vllm:inter_token_latency_seconds`, `vllm:e2e_request_latency_seconds` and `vllm:request_queue_time_seconds`.

## Exam traps
- High TTFT with normal ITL points at queueing or prefill, not decode.
- Total throughput can improve while every user gets slower.
- A fine mean can hide a terrible p99.

## Recap
- TTFT for the start, ITL for the flow, end-to-end for the whole.
- System throughput is not per-user speed.
- Use percentiles and goodput.
