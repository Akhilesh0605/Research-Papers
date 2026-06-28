# Day 4: Self-Consistency Improves Chain-of-Thought Reasoning in Language Models

## Paper Information

**Title:** Self-Consistency Improves Chain-of-Thought Reasoning in Language Models

**Authors:** Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed H. Chi, Sharan Narang, Aakanksha Chowdhery, Denny Zhou

**Organization:** Google Research

**Conference:** ICLR 2023

---

## Problem Definition

The previous paper, *Chain-of-Thought Prompting*, showed that asking a language model to generate intermediate reasoning steps significantly improves its reasoning ability.

However, Chain-of-Thought prompting still relies on **greedy decoding**, meaning the model generates only one reasoning path and immediately accepts it as the final solution.

The problem is that the first reasoning path is not always correct.

A language model may solve the same problem correctly if it reasons differently, but greedy decoding never explores those alternative reasoning paths.

The main question addressed in this paper is:

> Instead of trusting a single reasoning path, can we generate multiple reasoning paths and select the answer that appears most consistently?

---

## Core Idea

The central idea is surprisingly simple.

Instead of producing only one Chain-of-Thought reasoning sequence, the model generates **many different reasoning paths** for the same question.

Each reasoning path may arrive at a different answer.

Finally, instead of selecting the first answer, the model chooses the answer that appears most frequently among all generated solutions.

This decoding strategy is called **Self-Consistency**.

The intuition is similar to human reasoning.

If several independent ways of solving a problem reach the same answer, that answer is more likely to be correct.

---

## Key Concepts

### Greedy Decoding

Traditional Chain-of-Thought uses greedy decoding.

The model always chooses the most probable next token and produces only one reasoning path.

If this reasoning contains an early mistake, the final answer is usually incorrect.

### Diverse Reasoning Paths

Instead of generating one solution, Self-Consistency samples many different reasoning paths using stochastic decoding.

Each reasoning path explores a different way of solving the same problem.

Some paths may be incorrect, while others may be correct.

### Majority Voting

After generating multiple reasoning paths, only the **final answers** are compared.

The answer that appears most frequently is selected as the final prediction.

The intermediate reasoning is not compared directly.

### Sample-and-Marginalize

The paper refers to this process as **sample-and-marginalize**.

First:

* Sample many reasoning paths.

Then:

* Marginalize over the reasoning paths by aggregating their final answers.

This replaces greedy decoding with a much more reliable inference strategy.

### Self-Ensembling

Unlike traditional ensembles that require multiple models, Self-Consistency works with a **single language model**.

Different reasoning paths act like different "opinions" from the same model.

Because of this, the authors describe Self-Consistency as a type of **self-ensemble**.

---

## Why Does Self-Consistency Work?

The paper is based on a simple observation.

Correct reasoning paths may look different, but they often converge to the same final answer.

Incorrect reasoning paths are usually more random and tend to disagree with each other.

Therefore, if multiple independent reasoning paths arrive at the same answer, that answer has a much higher probability of being correct.

Instead of trusting one reasoning process, Self-Consistency relies on agreement among many reasoning processes.

---

## Methodology

The Self-Consistency pipeline consists of three simple steps.

### Step 1: Chain-of-Thought Prompting

The language model first receives Chain-of-Thought examples exactly like the previous paper.

These examples encourage the model to reason before answering.

### Step 2: Sample Multiple Reasoning Paths

Instead of greedy decoding, the decoder samples multiple reasoning paths using temperature sampling.

Each sampled output contains:

* Reasoning steps
* Final answer

The reasoning paths are intentionally diverse.

### Step 3: Aggregate Final Answers

After generating many reasoning paths, the reasoning itself is ignored.

Only the final answers are collected.

The answer occurring most frequently becomes the model's prediction.

This simple majority vote consistently outperformed greedy decoding.

---

## Models Used

The authors evaluated Self-Consistency using several large language models:

* UL2-20B
* GPT-3 (Code-Davinci-001 and Code-Davinci-002)
* LaMDA-137B
* PaLM-540B

No additional training or fine-tuning was performed.

Only the decoding strategy changed.

---

## Evaluation Tasks

The experiments covered multiple reasoning categories.

### Arithmetic Reasoning

Benchmarks included:

* GSM8K
* SVAMP
* AQuA
* AddSub
* MultiArith
* ASDiv

### Commonsense Reasoning

Benchmarks included:

* CommonsenseQA
* StrategyQA
* ARC Challenge

### Symbolic Reasoning

The authors also evaluated:

* Last Letter Concatenation
* Coin Flip Tracking

This demonstrated that Self-Consistency is useful across different reasoning domains rather than only mathematical problems.

---

## Key Findings

### 1. Large Improvement Over Chain-of-Thought

Replacing greedy decoding with Self-Consistency significantly improved reasoning accuracy across almost every benchmark.

### 2. Massive Improvement on GSM8K

One of the biggest improvements came on GSM8K.

Using PaLM-540B, accuracy increased by **17.9 percentage points**, one of the strongest gains reported in the paper.

### 3. Works Across Different Models

The method consistently improved performance on UL2, GPT-3, LaMDA, and PaLM.

The improvement became larger as model size increased.

### 4. No Additional Training Required

Unlike many previous approaches, Self-Consistency requires:

* No fine-tuning
* No reinforcement learning
* No reward models
* No human annotations

The only change is replacing greedy decoding with sampling and majority voting.

### 5. Better Than Beam Search

The paper compared Self-Consistency with Beam Search.

Although Beam Search explores multiple outputs, it often produces very similar reasoning paths.

Self-Consistency generates much more diverse reasoning paths, leading to better performance.

---

## Experiments and Results

The authors sampled up to **40 reasoning paths** for each question.

Across arithmetic reasoning tasks, Self-Consistency achieved significant improvements over standard Chain-of-Thought.

Some of the most notable improvements included:

* GSM8K: **+17.9%**
* SVAMP: **+11.0%**
* AQuA: **+12.2%**

The method also improved commonsense reasoning benchmarks such as StrategyQA and ARC Challenge.

An interesting observation was that increasing the number of sampled reasoning paths generally improved accuracy, although the improvement gradually saturated after enough samples.

The paper also showed that majority voting performed almost as well as more complicated weighted aggregation methods, making the approach both simple and effective.

## Additional Studies

The authors performed several additional experiments to better understand why Self-Consistency works and how robust it is.

### Comparison with Sample-and-Rank

A common decoding strategy is to generate multiple outputs and simply choose the one with the highest probability.

The paper compares this approach with Self-Consistency.

Although Sample-and-Rank improved over greedy decoding, it consistently performed worse than Self-Consistency.

This shows that **agreement among multiple reasoning paths is more reliable than trusting the highest-probability response**.

### Comparison with Beam Search

Beam Search explores multiple candidate outputs but often generates very similar reasoning paths.

Because these paths lack diversity, Beam Search provides only limited improvements.

Self-Consistency intentionally encourages diverse reasoning paths, making majority voting much more effective.

### Robustness to Sampling Strategies

The authors experimented with different sampling methods, including:

* Temperature Sampling
* Top-k Sampling
* Nucleus Sampling

Self-Consistency performed well under all these settings, showing that the method is not highly sensitive to the sampling strategy.

### Robustness to Imperfect Prompts

Another interesting experiment intentionally introduced mistakes into the Chain-of-Thought examples.

Even when the prompts contained errors, Self-Consistency still recovered much of the lost performance.

This suggests that generating multiple reasoning paths makes the model more robust to imperfect demonstrations.

### Confidence Estimation

The paper observed that when most reasoning paths agreed on the same answer, the answer was usually correct.

When the reasoning paths disagreed significantly, the model was more likely to be wrong.

This means Self-Consistency can also provide a simple estimate of the model's confidence.

---

## Limitations

Although Self-Consistency significantly improves reasoning performance, the paper discusses several important limitations.

### Increased Computational Cost

Generating multiple reasoning paths requires many more forward passes than greedy decoding.

Sampling 20 or 40 reasoning paths is much more expensive than generating a single answer.

### Depends on Chain-of-Thought

Self-Consistency is not a standalone reasoning method.

It relies on Chain-of-Thought prompting to generate meaningful reasoning paths.

Without good reasoning traces, majority voting becomes much less effective.

### More Useful for Reasoning Tasks

The method works best when there is a single correct final answer, such as mathematics or logical reasoning.

It is less suitable for open-ended text generation where multiple answers may all be valid.

### Incorrect Majority is Still Possible

If most sampled reasoning paths contain the same mistake, majority voting will still produce an incorrect answer.

Self-Consistency reduces errors but does not eliminate them completely.

---

## Why This Paper Matters

Chain-of-Thought Prompting showed that reasoning before answering improves performance.

Self-Consistency demonstrated that **how we decode reasoning is just as important as how we prompt it**.

Instead of relying on one reasoning process, the model benefits from exploring multiple independent reasoning paths before making a decision.

The paper introduced a remarkably simple decoding strategy that achieved state-of-the-art reasoning performance without changing the model architecture, collecting additional data, or performing any fine-tuning.

Today, Self-Consistency is widely used in reasoning systems and has inspired many later techniques for improving LLM reasoning through multiple candidate solutions.

---

## Personal Insights

* What impressed me most was how such a simple idea produced such large improvements. The authors did not modify the model or retrain it—they only changed the decoding strategy.
* I liked the intuition behind the paper because it closely resembles how humans solve difficult problems. If I solve a math question using two different methods and get the same answer, I naturally become more confident that it is correct.
* The comparison with Beam Search helped me understand that diversity is more valuable than simply exploring similar high-probability outputs.
* Another interesting takeaway was that agreement among reasoning paths can act as a measure of confidence. This means the model can give us an indication of when its answer is likely to be reliable.
* This paper showed me that improving AI systems is not always about building larger models. Sometimes a better inference strategy can unlock significant performance gains.

---

## One-Line Summary

Self-Consistency improves Chain-of-Thought reasoning by generating multiple diverse reasoning paths and selecting the answer that appears most consistently, leading to significantly better reasoning accuracy without any additional training.

---

## Bridge to the Next Paper

Chain-of-Thought Prompting taught language models to reason step by step, and Self-Consistency made those reasoning processes more reliable by exploring multiple reasoning paths.

However, both approaches still assumed that the model should **reason first and then act**.

Many real-world tasks require more than internal reasoning. A model may need to search the web, use external tools, retrieve information, or interact with an environment before it can solve a problem.

This limitation motivated the next breakthrough:

**ReAct: Synergizing Reasoning and Acting in Language Models (2022)** — a framework that combines reasoning with actions, allowing language models to think, interact with external environments, observe the results, and continue reasoning until they reach the correct solution.
