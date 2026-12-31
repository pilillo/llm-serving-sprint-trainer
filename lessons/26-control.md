# Operating the fleet

**Why it matters:** an engine serves requests; a **control plane** decides how many engines, where, and what they may accept.

## What the control plane does
| Job | Example signal |
|---|---|
| Autoscaling | waiting requests, queue time, cache usage |
| Admission control | reject or delay when overloaded |
| Priority | interactive chat before batch jobs |
| Rollouts | canary a new model or setting |

GPU utilisation alone is a poor scaling signal for LLMs: a GPU can read 100% busy at batch size 1. Queue and latency signals say more.

## Cold starts
Adding a replica means downloading weights, loading them and compiling. That takes minutes, so scale **before** the peak and keep some headroom. vLLM's **sleep mode** can offload or discard weights while keeping the process, which makes waking faster than a fresh start.

## Overload
Admitting everything makes every request miss the SLO. It is often better to **reject early**: Mooncake uses a prediction-based early rejection policy.

## A loop to follow
Deploy → instrument → load-test → tune one thing → route → publish the numbers with their conditions.

## Exam traps
- Autoscaling reacts late for models that take minutes to load.
- An unbounded queue hides overload instead of solving it.
- Always roll back on quality, not only on latency.

## Recap
- Scale on queue and latency signals.
- Plan for cold starts.
- Protect the SLO with admission control and priority.
