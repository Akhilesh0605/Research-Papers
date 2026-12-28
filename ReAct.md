# Day 5: ReAct — Synergizing Reasoning and Acting in Language Models

**Paper:** Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan and Yuan Cao, first posted in 2022; ICLR 2023. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) · [Paper and project](https://react-lm.github.io/)

## Core idea

Language-only reasoning can drift from the facts. Acting without explicit reasoning can make it hard for an agent to recover when an intermediate action fails. ReAct interleaves text-based reasoning, an external action and the resulting observation.

For knowledge-intensive tasks, the paper provides a small Wikipedia action interface: search for an entity, look up a term in a page, or finish with an answer. For interactive decision-making tasks, actions instead relate to the environment.

Illustrative loop (not a transcript from the paper):

```text
Question → decide what information is missing
Action   → query an external source
Observation → inspect the returned information
Repeat until an answer or a stopping condition
```

The environment supplies the observation; the model must not invent it. Prompting and action definitions determine what the loop can do. The paper also investigates fine-tuning ReAct trajectories, so the work is not limited to prompt-only experiments.

## Results and trade-offs

[Section 3, Table 1 and Table 2](https://arxiv.org/pdf/2210.03629) compare standard prompting, CoT, action-only prompting and ReAct. On PaLM-540B, ReAct obtained 27.4 exact match on HotpotQA versus 29.4 for CoT, but reached 60.9 on FEVER versus 56.3 for CoT. The best combinations used ReAct and CoT with self-consistency. Therefore external grounding helps in some settings but does not uniformly beat internal reasoning.

On ALFWorld and WebShop, the authors report absolute success-rate gains of 34 and 10 percentage points over the comparison methods described in the abstract. These are results from particular simulated tasks and action spaces, not results for every production agent.

The authors' HotpotQA error analysis identifies trade-offs: incorrect or uninformative search results can derail an otherwise useful strategy. Repetitive action loops are another failure mode.

## Connection to agent engineering

The loop makes useful debugging boundaries visible: was the chosen action appropriate, did the tool return relevant evidence, and did the model use the evidence correctly? A trace is helpful for inspection, but generated thoughts are not guaranteed to describe the model's true internal process.

A practical test could inject empty results, stale information and duplicate observations into an agent, then measure completion rate and tool calls. This is an open experiment, not a measured result.

## Next in the reading sequence

[Retrieval-Augmented Generation](RAG.md) offers a complementary retrieval architecture. The original RAG paper appeared in **2020**, before ReAct. The ordering here is a learning sequence, not the historical order of the inventions.
