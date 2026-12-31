# Tensor and pipeline parallelism

**Why it matters:** large models do not fit on one GPU.

<div class="dia"><svg viewBox="0 0 640 150" role="img" aria-label="Tensor parallelism splits each layer across GPUs; pipeline parallelism gives each GPU a consecutive group of layers">
<text x="140" y="20" text-anchor="middle">tensor: split inside layers</text>
<rect class="y" x="40" y="35" width="95" height="100"/><rect class="g" x="145" y="35" width="95" height="100"/><text class="ty" x="87" y="90" text-anchor="middle">GPU 0</text><text x="192" y="90" text-anchor="middle">GPU 1</text>
<text x="480" y="20" text-anchor="middle">pipeline: split between layers</text>
<rect class="y" x="380" y="35" width="200" height="45"/><rect class="g" x="380" y="90" width="200" height="45"/><text class="ty" x="480" y="63" text-anchor="middle">GPU 0: layers 1–16</text><text x="480" y="118" text-anchor="middle">GPU 1: layers 17–32</text></svg></div>

## Tensor parallelism (TP)
Each layer's weights are **sharded** across GPUs, which work on the same step together and exchange results **at every layer**. vLLM uses Megatron-LM's algorithm. It needs a fast interconnect, and the attention heads must divide evenly by the TP size.

## Pipeline parallelism (PP)
Each GPU holds a **consecutive group of layers** and passes activations to the next. Communication is much less frequent, but each token travels through every stage.

## vLLM's guidance
1. Fits on one GPU: do not distribute.
2. Too big for one GPU but fits in one machine: **TP** (size = GPUs).
3. Too big for one machine: TP within a node, **PP** across nodes.

```
vllm serve <model> --tensor-parallel-size 8 --pipeline-parallel-size 2
```
That uses 16 GPUs.

## Exam traps
- GPUs used = TP × PP.
- TP across a slow network is painful; it synchronises constantly.
- A model with 32 heads cannot use TP of 3.

## Recap
- TP splits within layers, PP between layers.
- TP first inside a node, PP across nodes.
