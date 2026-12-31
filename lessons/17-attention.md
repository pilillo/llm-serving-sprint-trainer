# Faster attention kernels

**Why it matters:** the same maths can run several times faster depending on how it moves data.

## FlashAttention
Standard attention writes large intermediate matrices to GPU memory. **FlashAttention** computes attention in **tiles** that stay in fast on-chip SRAM, so far fewer bytes travel to and from HBM. It is **exact**, not an approximation.

The paper's lesson is that algorithms should be **IO-aware**: count memory reads and writes, not only arithmetic.

## Fused kernels
Running several small operations as one kernel avoids writing each intermediate result to memory and reading it back. It also means fewer kernel launches.

## Attention backends
vLLM picks an attention **backend** to suit the hardware and model, and lets you force one:

```
vllm serve <model> --attention-backend FLASH_ATTN
```

Backends differ in the hardware, data types and features they support, so an unsupported combination is rejected.

## Exam traps
- FlashAttention does not change the answer (beyond ordinary floating-point differences); it changes memory traffic.
- Its arithmetic is still quadratic in sequence length.
- Forcing a backend is for debugging or a known need; the default choice is usually right.

## Recap
- Data movement, not arithmetic, is often the cost.
- Tiling and fusion keep data on the chip.
- Backends package these kernels per hardware.
