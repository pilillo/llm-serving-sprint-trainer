# The forward pass, only what serving needs

**Why it matters:** you can predict memory use and speed once you know which parts of a transformer cost what.

## The layer stack
A token id is turned into a vector (an **embedding**), passes through many identical **layers**, and ends as a score for every token in the vocabulary (the **logits**). Sampling picks one token from those scores.

Each layer has two main blocks:

| Block | What it does | Serving cost |
|---|---|---|
| Attention | each token looks at earlier tokens | grows with sequence length |
| Feed-forward (MLP) | transforms each token on its own | fixed per token |

## Attention in one paragraph
Each token produces a **query**, a **key** and a **value**. The query is compared with the keys of itself and all earlier tokens, and the result weights their values. A **causal mask** stops a token from looking at later ones.

Because earlier tokens never change their keys and values, a server stores them and reuses them: the **KV cache**.

## Heads
Attention is split into several **heads** that run in parallel. Newer models often give several query heads a shared key/value head (**grouped-query attention**), which shrinks the KV cache.

## Position
Attention by itself has no sense of order. Many open models use **rotary position embeddings (RoPE)**, which rotate queries and keys according to each token's position.

## Exam traps
- Weights are **shared by all requests**; the KV cache is **per request** (unless prefixes are shared).
- The model outputs scores, not a token. Choosing the token is a separate decoding step.
- During decode only the newest token needs a query.

## Recap
- Embedding → N layers of attention and MLP → logits → sampling.
- Keys and values of past tokens are cached.
- Causal masking means a token only attends to itself and the past.
