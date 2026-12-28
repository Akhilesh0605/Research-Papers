# Day 1: Language Models are Few-Shot Learners (GPT-3)

**Paper:** Tom B. Brown et al., OpenAI, 2020. [arXiv:2005.14165](https://arxiv.org/abs/2005.14165) · [Full paper](https://arxiv.org/pdf/2005.14165v4)

## Research question

How far can a pretrained language model generalize to a new task from instructions and examples in its input, without updating its weights for that task?

GPT-3 is an autoregressive Transformer. The paper investigates a range of model sizes up to 175 billion parameters, trained on a mixture of filtered web text, WebText2, two book datasets and Wikipedia (Sections 2.1–2.3).

## In-context learning

- **Zero-shot:** specify the task without worked examples.
- **One-shot:** include one worked example.
- **Few-shot:** include several examples in the prompt, followed by a new input.

These are evaluation conditions, not three training algorithms. In all three cases the model's parameters are unchanged at test time. It is predicting tokens conditional on the supplied context. The authors discuss the possibility that pretraining supports a kind of meta-learning, but this is an interpretation rather than proof of how the internal computation works.

## Evidence from the paper

[Section 3](https://arxiv.org/pdf/2005.14165v4#page=10) reports results for language modeling, translation, open-domain question answering, reading comprehension, arithmetic and other tasks. Larger models generally improved few-shot results; on some benchmarks they approached task-specific fine-tuned systems. This is not universal: the paper also identifies tasks on which few-shot learning still struggles.

The experiment changes model scale within a particular training recipe. It does not establish that parameter count alone explains every improvement. Data, compute, prompt design and evaluation choices matter.

## Limitations worth keeping in mind

Section 4 investigates overlapping training and benchmark data, which can complicate the interpretation of test accuracy. Sections 5–6 discuss limitations of autoregressive language modeling, computational requirements and social biases. Fluent answers are not necessarily accurate answers.

## Questions to explore

- How robust are few-shot results when the same demonstrations are reordered or replaced?
- For a small model, does adding examples outperform spending the same token budget on a clearer task instruction?

A possible experiment would use a fixed model and held-out dataset, vary the number of examples, and report accuracy together with prompt token counts. This is a proposed experiment, not a completed reproduction.

## Next in the reading sequence

[InstructGPT](InstructGPT.md) addresses instruction following through human feedback. The connection is conceptual: GPT-3 establishes the in-context learning baseline, whereas the next paper asks how to improve the model's behavior through post-training.
