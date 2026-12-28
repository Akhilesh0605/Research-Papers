# Day 8: FlashAttention — Fast and Memory-Efficient Exact Attention with IO-Awareness

**Paper:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra and Christopher Ré, NeurIPS 2022. [arXiv:2205.14135](https://arxiv.org/abs/2205.14135) · [Full paper (v2)](https://arxiv.org/pdf/2205.14135v2)

## The bottleneck

For sequence length N, standard dense self-attention computes an N-by-N score matrix. Materializing that matrix and repeatedly reading and writing it to GPU high-bandwidth memory (HBM) is expensive. Reducing floating point operations is not the only way to improve real execution time.

FlashAttention reorganizes the exact attention computation around how data moves between HBM and faster, smaller on-chip memory (SRAM).

## How it avoids the full score matrix

Section 3 and Algorithm 1 describe a tiled forward computation. Blocks of queries, keys and values are loaded into SRAM. When new scores arrive, running softmax normalization statistics allow the output accumulated so far to be updated correctly. This is essential: applying a separate independent softmax to each tile would produce the wrong result.

Instead of saving the entire attention matrix for backpropagation, the method retains compact statistics and recomputes needed values in the backward pass. The extra arithmetic can pay off because it avoids expensive global-memory transfers.

The exact dense version computes mathematically equivalent attention, subject to normal finite-precision differences. Time complexity is still quadratic in sequence length; intermediate attention memory no longer needs to scale as the full score matrix. The block-sparse extension is an approximation, not exact dense attention.

## Reported improvements

The abstract and Section 4 report:
- 15% end-to-end speedup for BERT-large with sequence length 512, relative to the stated MLPerf training record.
- 3× speedup for GPT-2 at sequence length 1K.
- 2.4× speedup for Long Range Arena tasks at sequence lengths 1K–4K.

The paper also reports improved long-context results, including Path-X and, with block-sparse attention, Path-256. These values depend on the hardware, workloads and comparison implementations. They should not be presented as universal throughput claims.

## Systems question

On modest hardware, the critical question is whether reduced memory traffic offsets overhead at realistic batch and sequence lengths. The proposed check is to benchmark equivalent exact attention kernels across several sequence lengths, validate numerical agreement within a tolerance and record wall time and peak allocated memory separately.

The numbers above are from the paper. No local benchmark has been run for this note.

## Next in the reading sequence

[The Llama 3 Herd of Models](Llama_3.md) provides a systems-scale example of training and deploying language models, where memory efficiency is only one part of the overall design.
