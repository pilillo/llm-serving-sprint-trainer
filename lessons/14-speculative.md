# Speculative decoding

**Why it matters:** it is the main way to make a **single** answer stream faster.

## Draft, then verify
Decode is memory-bound: one pass over the large model gives one token. But the same pass can **check** several tokens at once.

1. Something cheap **drafts** a few tokens.
2. The large **target** model scores them all in one pass.
3. Accepted tokens are kept; at the first rejection the rest are discarded.

With the right acceptance rule, the output follows **the same distribution** as the target model alone.

<div class="dia"><svg viewBox="0 0 640 100" role="img" aria-label="A drafter proposes four tokens; the target model verifies them in one pass, accepting three and rejecting the fourth">
<text x="5" y="35">draft</text><rect class="y" x="80" y="18" width="80" height="28"/><rect class="y" x="170" y="18" width="80" height="28"/><rect class="y" x="260" y="18" width="80" height="28"/><rect class="y" x="350" y="18" width="80" height="28"/>
<text x="5" y="80">verdict</text><rect class="g" x="80" y="62" width="80" height="28"/><rect class="g" x="170" y="62" width="80" height="28"/><rect class="g" x="260" y="62" width="80" height="28"/><rect class="r" x="350" y="62" width="80" height="28"/></svg></div>

## Drafting methods
| Method | Drafter |
|---|---|
| Draft model | a separate small model |
| Medusa | extra heads on the model that predict later tokens |
| EAGLE | a light module predicting from the model's internal features |
| N-gram | copies continuations found in the existing text; no model |

## When it pays
vLLM presents it as a way to lower inter-token latency under **medium-to-low load** on memory-bound workloads. At high load the GPU is already busy with other requests, and wasted drafts cost capacity. N-gram suits text that repeats its input, such as code editing or summaries.

## Exam traps
- It reduces time per token, not time to first token.
- A low **acceptance rate** can make it slower than no speculation.
- Correct verification changes speed, not quality.

## Recap
- Cheap guesses, one verifying pass.
- Same output distribution.
- Best at low load with predictable text.
