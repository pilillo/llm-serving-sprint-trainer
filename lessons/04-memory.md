# Planning GPU memory

**Why it matters:** "out of memory" and "why can I only serve 8 users?" are both memory-budget questions.

## The budget

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="A bar showing GPU memory split into model weights, KV cache and a smaller part for activations and overhead">
<rect class="f" x="10" y="25" width="260" height="40"/><rect class="y" x="270" y="25" width="280" height="40"/><rect class="o" x="550" y="25" width="80" height="40"/>
<text class="m" x="140" y="82" text-anchor="middle">weights (fixed)</text><text class="m" x="410" y="82" text-anchor="middle">KV cache (per user)</text><text class="m" x="590" y="82" text-anchor="middle">other</text></svg></div>

**Usable KV memory = GPU memory − weights − activations and overhead.** Whatever is left for the KV cache limits how many tokens can be in flight at once.

## What to do when it does not fit
| Lever | What it frees | Price |
|---|---|---|
| Quantize weights | weight memory | possible quality loss |
| Shorten the maximum context | KV cache | long prompts rejected |
| Lower the batch size limit | KV cache | less concurrency |
| Add GPUs with tensor parallelism | room per GPU | communication |

vLLM's memory guide names these levers: `tensor_parallel_size`, quantization, and limiting `max_model_len` and `max_num_seqs`. It also lets you capture fewer CUDA graphs.

## Reading the startup log
vLLM prints the KV cache capacity in tokens and an estimate of the maximum concurrency at full context length. Read it before you load-test.

## Exam traps
- Halving weight precision can more than double the KV capacity when weights dominate the budget.
- The concurrency in the log assumes **every** request uses the full context; real requests are usually shorter.
- Lowering the maximum context does not shrink the weights.

## Recap
- Weights are a fixed cost, KV cache grows with users and tokens.
- Four levers: quantize, shorten context, limit batch, add GPUs.
- Check the KV capacity printed at startup.
