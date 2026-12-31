# Choosing the next token

**Why it matters:** the same model gives dull, creative or broken output depending on how you pick tokens.

## Methods
- **Greedy**: always take the highest-scoring token.
- **Sampling**: draw at random according to the probabilities.
- **Temperature**: divides the scores before they become probabilities. Low sharpens toward the top choice; high flattens and adds variety.
- **Top-k**: keep only the k most likely tokens.
- **Top-p (nucleus)**: keep the smallest set of top tokens whose probabilities add up to p, so the set size adapts to the situation.

The nucleus sampling paper observed that always chasing likelihood gives bland, repetitive text.

## Constrained output
Structured outputs force the result to match a choice list, a regular expression, a JSON schema or a grammar, by masking tokens that would break the rule. vLLM supports this with the `xgrammar` or `guidance` backends.

```
{"structured_outputs": {"choice": ["positive", "negative"]}}
```

## Repetition controls
Frequency and presence penalties lower the score of tokens that have already appeared.

## Exam traps
- Low temperature reduces variety; it does not make answers more true.
- A JSON schema guarantees the **shape**, not correct content.
- Exact reproducibility also depends on batching and kernels, not on temperature alone.

## Recap
- Greedy is deterministic choice; sampling is random draw.
- Temperature reshapes, top-k and top-p truncate.
- Constraints guarantee format.
