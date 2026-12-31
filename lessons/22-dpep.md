# Data and expert parallelism

**Why it matters:** more traffic and mixture-of-experts models need different splits.

## Data parallelism (DP)
Run **several copies** of the model, each serving **different requests**. It multiplies throughput but does not help a model fit, because every copy has all the weights (of its TP group).

Each copy has its **own KV cache**. vLLM notes that sending prompts to the right copy preserves prefix-cache benefits.

## Mixture of experts and expert parallelism (EP)
A **MoE** layer contains many "expert" feed-forward networks, and each token uses only a few. **Expert parallelism** places different experts on different GPUs and sends each token to the GPUs holding its experts.

For large MoE models, vLLM supports data parallel attention combined with expert or tensor parallel experts.

## Choosing
| Problem | Reach for |
|---|---|
| Model too big for one GPU | TP (then PP) |
| Too many requests | DP (more replicas) |
| Huge MoE model | DP + EP |

## Exam traps
- DP does not reduce memory per GPU.
- In combined DP+EP, the ranks are not independent: they must run forward passes together.
- Popular experts can make some GPUs busier than others.

## Recap
- DP: copies, for throughput.
- EP: split experts, for MoE.
- Each replica keeps its own cache.
