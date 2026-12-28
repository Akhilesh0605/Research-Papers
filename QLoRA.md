# Day 7: QLoRA — Efficient Finetuning of Quantized LLMs

**Paper:** Tim Dettmers, Artidoro Pagnoni, Ari Holtzman and Luke Zettlemoyer, University of Washington, 2023. [arXiv:2305.14314](https://arxiv.org/abs/2305.14314) · [Full paper](https://arxiv.org/pdf/2305.14314)

## Memory is the bottleneck

Full fine-tuning needs memory for model weights, gradients, activations and optimizer states. In the introduction, the authors estimate over 780 GB for their conventional 16-bit LLaMA-65B fine-tuning setup. Their QLoRA approach makes adaptation of a 65B model possible within a 48 GB GPU budget. These are the paper's reported requirements under its training setup, not a general guarantee for every device.

## How QLoRA works

LoRA freezes the original model and introduces trainable low-rank matrix updates. QLoRA also stores the frozen model's weights in four bits. Computation dequantizes those values into a higher-precision representation (BF16 in the described setup); only the adapters are updated. Backpropagation still has to pass through operations involving the frozen base model.

Section 3 introduces three memory-saving components:

- **NF4:** a four-bit quantization format designed around the distribution of approximately normally distributed weights.
- **Double quantization:** compresses quantization constants themselves; the authors estimate an average reduction of about 0.37 bits per parameter.
- **Paged optimizers:** use unified memory to manage temporary pressure on GPU memory. Paging can reduce out-of-memory failures, but performance remains hardware- and workload-dependent.

This separates the precision used to store the base model from the precision of the computation. A four-bit checkpoint is not automatically a four-bit training workload.

## Evidence and limits

Section 4 compares quantized adaptation against higher-precision fine-tuning and LoRA. NF4 and broad adapter placement help preserve performance in the evaluated settings. The experiments cover LLaMA and T5 model families.

The paper introduces Guanaco chat models. In the particular Vicuna evaluation (Section 5 and Table 1), the authors report that their best Guanaco model achieved 99.3% of ChatGPT's benchmark performance. This does not mean the models have 99.3% equivalence on every task. The paper itself discusses weaknesses of chatbot benchmarks and compares human and GPT-4 evaluations.

## Question for limited hardware

For a 6 GB GPU, the relevant measurement is not simply whether a checkpoint loads. Peak memory during backward passes, adapter rank, context length, batch size, throughput and actual task quality all matter.

A possible experiment would compare two adapter configurations on a small compatible checkpoint, using the same dataset and optimizer and recording peak allocated memory, wall time and held-out accuracy. No 65B training run or replication is claimed here.

## Next in the reading sequence

[FlashAttention](FlashAttention.md) reduces a different memory bottleneck during attention computation. It was published in **2022**, a year before QLoRA; this transition is thematic rather than chronological.
