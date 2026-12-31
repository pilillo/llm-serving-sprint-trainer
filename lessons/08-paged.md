# PagedAttention and fragmentation

**Why it matters:** how the cache is allocated matters as much as how big it is.

## The waste problem
The simple approach reserves one contiguous slab per request, sized for the longest possible answer. Most requests stop early, so most of the slab is never used. Gaps between slabs add **fragmentation**. Wasted memory means smaller batches.

## The fix: paging
**PagedAttention**, introduced with vLLM, borrows virtual memory from operating systems:

- the cache is cut into fixed-size **blocks** holding the keys and values of a few tokens;
- blocks can sit **anywhere** in memory;
- a per-request **block table** maps token positions to physical blocks;
- blocks are allocated **as the sequence grows**.

<div class="dia"><svg viewBox="0 0 640 150" role="img" aria-label="A block table for one request points to scattered physical blocks in memory">
<text x="90" y="25" text-anchor="middle">block table</text>
<rect class="y" x="40" y="35" width="100" height="28"/><rect class="y" x="40" y="68" width="100" height="28"/><rect class="y" x="40" y="101" width="100" height="28"/>
<rect class="b" x="300" y="35" width="50" height="94"/><rect class="g" x="360" y="35" width="50" height="94"/><rect class="b" x="420" y="35" width="50" height="94"/><rect class="g" x="480" y="35" width="50" height="94"/><rect class="g" x="540" y="35" width="50" height="94"/>
<text x="445" y="25" text-anchor="middle">physical blocks</text>
<path class="ln" d="M140 49L385 60M140 82L505 80M140 115L565 110"/></svg></div>

Waste is limited to the unfilled part of each sequence's last block. The paper reports near-zero waste and 2–4 times higher throughput than earlier systems at the same latency.

## Sharing
Because positions map through a table, two sequences can point to the **same** block: several samples from one prompt, or a common prefix.

## Exam traps
- Paging does not make each token's entry smaller; it stops memory being reserved and unused.
- Blocks need not be contiguous.
- `--block-size` is the number of tokens per block, not a byte size.

## Recap
- Contiguous reservation wastes memory.
- Fixed-size blocks plus a block table remove almost all of it.
- The same indirection enables sharing.
