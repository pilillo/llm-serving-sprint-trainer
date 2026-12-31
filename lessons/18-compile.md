# Graphs, compilation and start-up

**Why it matters:** during decode, the CPU that launches the work can be as slow as the GPU doing it.

## Launch overhead
Each small GPU operation is launched by the CPU. Decode steps are many and short, so launching can take as long as computing.

## CUDA graphs
A **CUDA graph** records a sequence of GPU operations once and **replays** the whole sequence with a single launch.

- **Full** graphs cover the whole model step, and are widely supported for single-token decode.
- **Piecewise** graphs cover the stretches between attention calls, while attention itself runs normally.

## Compilation
Kernel compilers fuse and specialise operations. vLLM finishes compiling **before serving** so no request is stalled by it, and caches the results for the next start.

## The trade-off
| vLLM option | Effect |
|---|---|
| `-O0` | fastest start, slowest running |
| `-O2` (default) | more fusions and graphs |
| `--enforce-eager` | no compilation or graph capture: quick start, slower decode |

Graphs also use GPU memory; vLLM can capture fewer batch sizes to save it.

## Exam traps
- Eager mode is for development and debugging, not for peak performance.
- Graphs reduce **CPU overhead**; they do not reduce the arithmetic.
- A changed model, config or GPU invalidates the compile cache.

## Recap
- Record once, replay many times.
- Start-up time trades against steady-state speed.
- Graph memory competes with KV cache.
