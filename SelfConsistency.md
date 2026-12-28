# Day 4: Self-Consistency Improves Chain of Thought Reasoning

**Paper:** Xuezhi Wang et al., Google Research, first posted in 2022; ICLR 2023. [arXiv:2203.11171](https://arxiv.org/abs/2203.11171) · [Conference paper](https://openreview.net/pdf/9d06013867701125040af03996c3aefddc8d58d1.pdf)

## From one output to several candidates

Greedy decoding returns one output. With chain-of-thought examples, that output can contain a perfectly plausible but incorrect solution. Self-consistency changes the decoding strategy rather than retraining the model.

1. Use a prompt containing reasoning demonstrations.
2. Independently sample several completions from the same model using stochastic decoding.
3. Extract and normalize the final answer from each completion.
4. Return the answer that occurs most often.

The intuition is that several distinct approaches to a solvable question may arrive at the same answer. Independent sampling does not mean the errors are statistically independent: the outputs still come from the same model and prompt.

## Reported results

The paper evaluates UL2, GPT-3, LaMDA and PaLM on arithmetic and commonsense reasoning tasks. The abstract reports gains over the chain-of-thought baseline of 17.9 percentage points on GSM8K, 11.0 points on SVAMP, and 12.2 points on AQuA. These are benchmark-specific reported gains, not a guarantee for another model.

The analysis also compares sample-and-rank and beam search with voting. Selecting the most probable individual completion can favor a different answer from selecting the most frequent final answer. Multiple samples increase inference cost, and gains can diminish as the sample count rises.

## What agreement does not tell us

The voting procedure does not validate intermediate calculations. If many outputs share the same misconception, the majority answer can still be wrong. Agreement is therefore not the same as calibrated confidence or a reward from an external verifier. Open-ended tasks also make answer normalization much harder.

A useful practical distinction is between:
- whether any sampled response is correct;
- whether the voting rule selects a correct response;
- how many of the samples represent substantively different valid solutions.

## Possible small-model experiment

Use a fixed question set with verifiable final answers. Generate a fixed number of responses per question, preserve all raw samples, and compare single-sample accuracy, majority-vote accuracy and the proportion of questions with at least one correct candidate. Record tokens and group size, and do not remove incorrect samples before aggregation.

No results from such an experiment are claimed in this note.

## Next in the reading sequence

[ReAct](ReAct.md) considers a complementary setting in which a model can use feedback from an external environment while solving the task.
