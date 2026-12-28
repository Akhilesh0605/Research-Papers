# Day 2: InstructGPT — Training Language Models to Follow Instructions with Human Feedback

**Paper:** Long Ouyang et al., OpenAI, 2022. [arXiv:2203.02155](https://arxiv.org/abs/2203.02155) · [Full paper](https://arxiv.org/pdf/2203.02155)

## Research question

Next-token prediction is not explicitly optimized to produce the response a user wants. Can supervised demonstrations and preference feedback improve instruction following without substantially degrading other language capabilities?

## Training method

The paper builds on GPT-3 using three stages (Figure 2 and Section 3):

1. **Supervised fine-tuning (SFT).** Human labelers produce example answers to prompts. The pretrained model is fine-tuned on those demonstrations.
2. **Reward modeling.** Labelers compare candidate outputs for the same prompt. A separate learned reward model assigns scores intended to reflect the observed preferences.
3. **Reinforcement learning.** PPO optimizes the language model against that reward. A penalty for moving too far from the supervised policy constrains the optimization.

PPO-ptx also mixes in the original pretraining objective. This helps address the performance regression on some public NLP tasks caused by optimizing preference reward alone.

## What the authors measured

The authors trained models at 1.3B, 6B and 175B parameter scales. The strongest evidence for the alignment result is Figure 1 and the human evaluation in Section 4: on the study's prompt distribution, evaluators preferred the 1.3B InstructGPT model over the 175B GPT-3 model. This is a comparison of user preference in those evaluations, not proof that a smaller aligned model beats a larger model on every task.

The authors also report better truthfulness and reduced toxic output in their evaluations. These improvements do not eliminate factual errors, bias or unsafe behavior. The reward model is a learned proxy for the preferences collected from a particular group of labelers.

## Why it matters

Training data, reward design and evaluation can change a model's usefulness without changing its architecture. For reasoning systems, this raises a useful distinction between rewarding a preferred answer and rewarding an objectively verified correct answer.

## Questions to explore

- How would the rankings change if another group of labelers evaluated the same outputs?
- What behavioral regressions become visible if a reward model is optimized for longer than intended?
- Can a verifier replace or complement preference labels when the task has a checkable answer?

A small comparison could keep a set of prompts constant and evaluate a base and instruction-tuned checkpoint on both instruction adherence and factual accuracy. No reproduction is claimed here.

## Next in the reading sequence

[Chain-of-Thought](ChainOfThought.md) studies a different intervention: changing the input examples and generated reasoning at inference time, rather than applying another training stage.
