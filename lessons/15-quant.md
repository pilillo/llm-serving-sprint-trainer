# Quantization basics

**Why it matters:** fewer bytes means less memory and, for memory-bound work, more tokens per second.

## What it is
Store numbers in fewer bits, with **scale factors** that map them back to the original range. The result is approximate, so **check quality** on your own task.

## What can be quantized
| Target | Effect |
|---|---|
| Weights | smaller model, less to read at each decode step |
| Activations | enables low-precision arithmetic |
| KV cache | more tokens fit |

Schemes are written **W** for weights and **A** for activations: **W4A16** means 4-bit weights with 16-bit activations; **W8A8** means both in 8 bits.

## Why activations are harder
Transformer activations contain **outliers**: a few very large values. A single scale then crushes the resolution of everything else.

## Dynamic or static
Some methods quantize as the model loads (**online**); others need an offline step, often with a small **calibration** dataset, and produce a new checkpoint.

## Exam traps
- Weight-only quantization does not shrink the KV cache.
- Quantized is not automatically faster: it needs kernels that support the format on your hardware.
- "Negligible loss" on a benchmark is not a promise for your workload.

## Recap
- Fewer bits plus scales.
- Weights, activations and KV cache are separate choices.
- Measure quality and speed.
