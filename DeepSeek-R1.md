# Day 10: DeepSeek-R1 — Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

**Paper:** DeepSeek-AI, January 2025 preprint. [arXiv:2501.12948v1](https://arxiv.org/abs/2501.12948v1) · [Full paper (v1)](https://arxiv.org/pdf/2501.12948v1)

This note uses the January 2025 version of the report.

## R1-Zero versus R1

DeepSeek-R1-Zero begins with a pretrained DeepSeek-V3-Base checkpoint and applies reinforcement learning directly without a supervised fine-tuning stage. In this context, "pure RL" means no preliminary SFT before that RL stage, not training a language model from scratch without data.

Section 2.2 describes two rule-based rewards:
- **Accuracy:** evaluate whether a final answer is correct, for example with a mathematical verifier or code tests.
- **Format:** encourage the specified response structure.

The final DeepSeek-R1 is different. Section 2.3 describes cold-start supervised training, reasoning-oriented RL, rejection sampling and further supervised fine-tuning, and a second RL stage for wider tasks and preferences. The paper reports about 600K reasoning examples and 200K non-reasoning examples for that later SFT stage.

## GRPO

Group Relative Policy Optimization compares several sampled responses to the same question. Rewards are centered and scaled within the sampled group to estimate relative advantages. The method avoids training a separate critic/value model as in conventional PPO setups. That can reduce memory requirements, but it does not by itself prove a better or more stable training algorithm for all tasks.

A relevant limitation for small models: if all answers in a group receive the same reward, there is no within-group reward variation to distinguish the better outputs. The implications of this depend on the exact objective and reward normalization.

## Reported evidence

[Section 2.2.4, Figure 2 and Table 2](https://arxiv.org/pdf/2501.12948v1#page=7) report R1-Zero's average AIME 2024 pass@1 improving from 15.6% to 71.0% during training. Aggregating 64 candidate solutions raised the reported consistency result to 86.7%. These are different evaluation procedures, so they should not be compared as though they were single-sample scores.

The authors observe longer completions and examples of apparent self-correction (the "aha moment"). This is not proof that reinforcement learning created those behaviors from nothing. [Liu et al., *Understanding R1-Zero-Like Training: A Critical Perspective* (2025)](https://arxiv.org/abs/2503.20783) later found similar behaviors in the base model and identified an optimization bias that can encourage longer outputs.

The report also studies distillation into smaller Qwen and Llama models. Those results concern particular supervised distillation recipes, not evidence that every small model can match the larger model through RL alone.

## Open questions for small-model RL

- How frequently do all sampled solutions receive zero reward, and how many of those groups nonetheless contain different valid intermediate steps?
- Can a verifier distinguish meaningful progress from superficial formatting?
- When accuracy improves, does token consumption increase, and is the improvement robust to alternative valid answer formats?

A proposed first diagnostic is to keep a fixed set of rollouts, evaluate each with a deterministic verifier, and report the distribution of group rewards, invalid or unscored outcomes, and token counts. This would diagnose reward sparsity, not demonstrate training improvement.

## Reading-series conclusion

The ten papers span in-context learning, alignment, decoding, retrieval, agent interaction, memory-efficient fine-tuning and training systems. The day numbers indicate the reading order, not the chronology of publication. The questions listed in these notes are starting points for experiments, not independent research findings.
