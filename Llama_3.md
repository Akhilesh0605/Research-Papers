# Day 9: The Llama 3 Herd of Models

**Paper:** Aaron Grattafiori et al., Meta, 2024. [arXiv:2407.21783](https://arxiv.org/abs/2407.21783) · [Full paper (v3)](https://arxiv.org/pdf/2407.21783v3)

## Overview

The report covers the released Llama 3.1 family (8B, 70B and 405B parameters) and experiments with additional modalities. Table 1 distinguishes the original April 2024 Llama 3 releases from the July 2024 Llama 3.1 releases. Results in the report refer to Llama 3.1.

The models are publicly available under their release license; "open-weight" is more precise than claiming that all training materials and code are open source.

## Pretraining

Section 3 describes data filtering, deduplication, multilingual data, model architecture and scaling. The largest model is a dense 405B-parameter Transformer trained on 15.6 trillion tokens. Standard pretraining uses an 8K context window; the later long-context training stage extends this to 128K (Section 3.4.2).

The tokenizer uses a vocabulary of about 128K tokens (Table 3 and Section 3.2). A larger vocabulary is distinct from a longer context window: one defines the set of token IDs, while the other determines how many tokens can be processed in a sequence.

Grouped-query attention reduces the number of key/value heads relative to query heads, helping limit key/value-cache memory. It does not remove all attention computation costs.

## Post-training

Section 4 and Figure 7 describe multiple alignment rounds involving preference data, rejection sampling, supervised fine-tuning and direct preference optimization (DPO). The authors separately curate data for reasoning, factuality, coding, tool use, multilingual tasks and long-context behavior.

DPO is a preference-based training objective, not the same algorithm as PPO or GRPO. The earlier InstructGPT note is useful for comparing these routes to model alignment.

## What the evaluation supports

Section 5 presents an extensive benchmark evaluation. The authors find that the 405B model is competitive with leading proprietary models on many tasks, rather than uniformly superior to them. Different sizes trade off quality, inference cost and practical hardware requirements.

The report also includes image, video and speech integration experiments, which are separate from the text model releases described in the main report. A model supporting a 128K context does not imply perfect retrieval or reasoning throughout that context.

## Questions to explore

- What is the cost of extending context for a small model when the relevant evidence is sparse?
- Which data and post-training changes matter most when parameter count and inference budget are fixed?

A controlled long-context study could place the same fact at different positions, vary distracting text and measure accuracy, latency and token cost. No independent test results are asserted in this note.

## Next in the reading sequence

[DeepSeek-R1](DeepSeek-R1.md) examines reinforcement-learning-based post-training for reasoning. The comparison is useful because the two reports emphasize different training recipes and objectives.
