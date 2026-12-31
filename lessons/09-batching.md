# Continuous batching

**Why it matters:** the scheduler decides whether an expensive GPU is busy or waiting.

## Static batching
Collect a group of requests, run them until **all** finish, then start the next group. Short answers leave holes, and new arrivals wait for the longest one.

## Iteration-level scheduling
The **Orca** system proposed scheduling at the level of **one model step**. After every step, finished requests leave immediately and waiting ones join. This is **continuous batching**.

<div class="dia"><svg viewBox="0 0 640 140" role="img" aria-label="Three slots over time: when a short request ends, a new one takes its slot at once while the long ones continue">
<rect class="g" x="20" y="15" width="380" height="28"/><text x="210" y="34" text-anchor="middle">request A</text>
<rect class="y" x="20" y="55" width="160" height="28"/><text class="ty" x="100" y="74" text-anchor="middle">request B</text>
<rect class="b" x="185" y="55" width="300" height="28"/><text x="335" y="74" text-anchor="middle">request D joins at once</text>
<rect class="o" x="20" y="95" width="280" height="28"/><text x="160" y="114" text-anchor="middle">request C</text>
<rect class="b" x="305" y="95" width="320" height="28"/><text x="465" y="114" text-anchor="middle">request E</text></svg></div>

## Two queues
An engine keeps **running** requests (in the batch) and **waiting** ones. vLLM exports both as `vllm:num_requests_running` and `vllm:num_requests_waiting`.

## Limits
| Setting | Limits |
|---|---|
| `max_num_seqs` | sequences processed in one step |
| `max_num_batched_tokens` | tokens processed in one step |
| KV cache capacity | tokens held across all steps |

## Order
vLLM's `--scheduling-policy` is `fcfs` (first come, first served) or `priority`.

## Exam traps
- Continuous batching needs no request to wait for the whole batch to finish.
- A growing waiting queue means arrivals exceed capacity: expect rising time to first token.
- Batch limits and cache capacity are different ceilings; either can bind.

## Recap
- Schedule every step, not every batch.
- Finished requests leave and new ones join immediately.
- Watch running, waiting and cache usage together.
