# Day 3: Chain-of-Thought Prompting

**Paper:** Jason Wei et al., Google Research, 2022. [arXiv:2201.11903](https://arxiv.org/abs/2201.11903) · [Full paper (v6)](https://arxiv.org/pdf/2201.11903v6)

## Research question

Can multi-step reasoning improve when examples in the prompt include intermediate steps, without modifying the pretrained model?

Standard prompting presents input–output pairs. Chain-of-thought prompting adds a worked reasoning sequence between the input and its final answer. At inference time the model generates its own intermediate text and answer based on those examples. No parameter updates are required.

A simple illustrative example (not taken from the paper): if a task asks for the total number of objects after adding and removing items, the demonstration can explicitly calculate the intermediate count before producing the answer.

## What is supported by the experiments?

The authors evaluate arithmetic, commonsense and symbolic reasoning. In [Appendix D, Table 2](https://arxiv.org/pdf/2201.11903v6#page=21), GSM8K results show why model scale matters:

| Model | Standard prompt | CoT prompt |
| --- | ---: | ---: |
| PaLM 8B | 4.9% | 4.1% |
| PaLM 62B | 9.6% | 29.9% |
| PaLM 540B | 17.9% | 56.9% |

These numbers are reported by the paper, not an experiment from this repository. Larger models benefited much more in the studied setting. A universal minimum parameter count cannot be inferred from these specific models.

## Ablation study

Section 3.3 compares full natural-language demonstrations against alternatives: equations only, placeholder tokens intended to vary the amount of computation, and explanations generated after the answer. These comparisons help separate the benefit of useful intermediate text from the effect of simply generating more tokens.

They are empirical evidence that the content and placement of reasoning matter. They do not prove that the written explanation faithfully reveals the model's private internal computation. A model may produce a plausible explanation and still be wrong.

The paper also tests alternate demonstrations and symbolic tasks with longer sequences than the examples, offering evidence of generalization under those conditions.

## Questions to explore

- With a small model and a fixed token budget, when does CoT help, hurt, or merely increase the cost?
- How often is the final answer correct even though an intermediate step is incorrect?
- Does a verifier distinguish a valid solution from a convincing-looking explanation?

One follow-up experiment would score the same prompts with direct-answer decoding and worked examples, separately recording final-answer accuracy, verified step correctness and completion length.

## Next in the reading sequence

[Self-Consistency](SelfConsistency.md) tests whether sampling and aggregating several candidate answers improves on a single chain of thought.
