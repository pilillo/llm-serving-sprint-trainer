# The life of a request

**Why it matters:** every latency number and every optimisation in this course attaches to one of the steps below.

<div class="dia"><svg viewBox="0 0 640 110" role="img" aria-label="A request moves through five steps: tokenize, wait in a queue, prefill the whole prompt, decode one token at a time in a loop, and detokenize back to text">
<rect class="b" x="5" y="35" width="105" height="40" rx="6"/><text x="57" y="60" text-anchor="middle">Tokenize</text>
<rect class="o" x="135" y="35" width="105" height="40" rx="6"/><text x="187" y="60" text-anchor="middle">Queue</text>
<rect class="y" x="265" y="35" width="105" height="40" rx="6"/><text class="ty" x="317" y="60" text-anchor="middle">Prefill</text>
<rect class="g" x="395" y="35" width="105" height="40" rx="6"/><text x="447" y="60" text-anchor="middle">Decode ↻</text>
<rect class="b" x="525" y="35" width="110" height="40" rx="6"/><text x="580" y="60" text-anchor="middle">Detokenize</text>
<path class="ln" d="M110 55H135M240 55H265M370 55H395M500 55H525"/>
<text class="m" x="447" y="98" text-anchor="middle">one token per step</text></svg></div>

## Tokens, not words
A model reads and writes **tokens**: integer ids for pieces of text. A **tokenizer** turns your text into ids before the model runs, and turns ids back into text afterwards. Costs, limits and speeds are all counted in tokens.

## Two phases
- **Prefill** processes the whole prompt in parallel and produces the first output token.
- **Decode** then produces the remaining tokens **one at a time**. Each new token is appended to the input of the next step. This is called **autoregressive** generation.

Generating 500 tokens therefore takes about 500 model steps, however powerful the GPU is.

## When does it stop?
Generation ends when the model emits an end-of-sequence (EOS) token, produces a stop string you configured, or reaches the maximum output length.

## Streaming
Servers can send each token as soon as it exists. Streaming does not make generation faster, but the user starts reading after the first token instead of after the last.

## Exam traps
- Prompt length mostly affects the time to the **first** token; output length mostly affects the total time.
- A token is not a word: one word can be several tokens.
- Streaming changes when you see output, not how long the model computes.

## Recap
- Text → tokens → prefill → decode loop → text.
- Prefill is one parallel pass over the prompt; decode is one step per output token.
- Generation stops at EOS, a stop string or the length limit.
