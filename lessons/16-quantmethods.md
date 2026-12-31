# Quantization methods

**Why it matters:** the names on model cards tell you what was compressed and how.

## The main methods
| Method | What it does |
|---|---|
| **LLM.int8()** | 8-bit matrix multiplication; outlier features are kept in 16-bit. Halves memory. |
| **SmoothQuant** | moves the difficulty from activations to weights with an equivalent transform, so both can be INT8 (W8A8) |
| **GPTQ** | one-shot **weight** quantization to 3–4 bits using approximate second-order information |
| **AWQ** | activation-aware **weight** quantization: protects the small share of most salient weight channels |

The AWQ authors report that protecting only about 1% of salient weights greatly reduces the error.

## Formats in vLLM
vLLM loads checkpoints from several tools, among them LLM Compressor, GPTQModel, AutoAWQ, BitsAndBytes and NVIDIA Model Optimizer, with formats such as FP8, INT8 and INT4.

## Choosing
1. Start from the constraint: does it not fit, or is it too slow?
2. Pick a format your GPU has fast kernels for.
3. Evaluate on your own prompts against the full-precision model.
4. Benchmark speed at your real concurrency.

## Exam traps
- GPTQ and AWQ are **weight-only**; SmoothQuant targets weights **and** activations.
- AWQ looks at **activations** to decide which **weights** to protect.
- A 4-bit model can be slower than FP16 if kernels are poor.

## Recap
- Weight-only: GPTQ, AWQ.
- 8-bit with activations: SmoothQuant; LLM.int8() handles outliers in 16-bit.
- Always evaluate.
