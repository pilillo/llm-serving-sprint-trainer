# GPU hardware in four ideas

**Why it matters:** an inference server is mostly a program for keeping a GPU's arithmetic units fed with data.

<div class="dia"><svg viewBox="0 0 640 150" role="img" aria-label="Data flows from large GPU memory through a limited-bandwidth link into small on-chip memory next to the compute units">
<rect class="b" x="10" y="30" width="200" height="90" rx="8"/><text x="110" y="70" text-anchor="middle">GPU memory (HBM)</text><text class="m" x="110" y="95" text-anchor="middle">large, tens of GB</text>
<path class="ln" d="M210 75H400"/><text x="305" y="62" text-anchor="middle">bandwidth limit</text>
<rect class="y" x="400" y="30" width="230" height="90" rx="8"/><text class="ty" x="515" y="70" text-anchor="middle">On-chip SRAM + compute</text><text class="ty" x="515" y="95" text-anchor="middle">tiny and very fast</text></svg></div>

## 1. Massively parallel compute
A GPU runs thousands of simple threads at once. Matrix multiplication suits it; long chains of dependent steps do not.

## 2. Two levels of memory
**HBM** (high-bandwidth memory) is the big GPU memory that holds the weights and the KV cache. **SRAM** on the chip is far smaller and faster. Every number must travel from HBM before it can be used.

## 3. Capacity and bandwidth are different limits
**Capacity** (GB) decides whether the model and caches fit. **Bandwidth** (TB/s) decides how fast they can be read. NVIDIA lists the H100 SXM with 80 GB of memory and 3.35 TB/s of bandwidth.

## 4. Weight memory is easy to estimate
Parameters × bytes per parameter:

| Precision | Bytes per parameter | 8-billion-parameter model |
|---|---|---|
| FP32 | 4 | 32 GB |
| FP16 / BF16 | 2 | 16 GB |
| INT8 / FP8 | 1 | 8 GB |
| 4-bit | 0.5 | 4 GB |

Weights are not the whole bill: you also need room for the KV cache and temporary activations.

## Exam traps
- A model whose weights just fit still cannot serve traffic well: there is no room left for KV cache.
- More TFLOPs do not help a workload that is waiting on memory.
- Parameter count is not memory size; multiply by the bytes per parameter.

## Recap
- HBM holds weights and cache; the chip computes on data copied from it.
- Capacity decides fit, bandwidth decides speed.
- Weight GB ≈ billions of parameters × bytes per parameter.
