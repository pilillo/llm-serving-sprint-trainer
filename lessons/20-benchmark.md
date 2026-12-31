# Benchmarking honestly

**Why it matters:** most surprising benchmark results come from the setup, not the system.

## Describe the workload
Input length (ISL) and output length (OSL) drive the result. Chat, summarisation and code generation differ widely. Use lengths from your own traffic.

## Control the load
| Mode | Meaning |
|---|---|
| Concurrency N | N clients, each with one request at a time |
| Request rate r | new requests arrive r per second |

With a rate above capacity, the backlog can grow without limit. NVIDIA suggests sweeping concurrency from 1 to a little past the maximum batch size: throughput levels off while latency keeps rising.

## Get comparable output
For benchmarking, set **`ignore_eos`** so every request generates the full `max_tokens`. Keep sampling settings the same across runs.

## Avoid fooling yourself
- Discard a **warm-up** period.
- Repeated identical prompts hit the **prefix cache** and look unrealistically fast.
- Change **one thing** at a time.
- Record model, precision, version, hardware and flags.

## Tools
`vllm bench serve` drives a running server; vLLM's docs recommend GuideLLM for production servers, and NVIDIA's guide uses AIPerf.

## Exam traps
- A single concurrency level does not describe a system; draw the curve.
- Without `ignore_eos`, two models may generate different lengths.
- Client-side and server-side TTFT differ by network and queueing.

## Recap
- Realistic lengths, controlled load.
- Fix output length; keep settings equal.
- Sweep and report percentiles.
