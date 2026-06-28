# Day 3: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

## Paper Information

**Title:** Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

**Authors:** Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed H. Chi, Quoc V. Le, Denny Zhou

**Organization:** Google Research

**Year:** 2022

---

## Problem Definition

Although GPT-3 and InstructGPT showed remarkable few-shot learning abilities, they still struggled on tasks requiring multiple reasoning steps.

For example, they often failed on:

* Multi-step mathematical problems
* Commonsense reasoning
* Logical reasoning
* Symbolic reasoning

The surprising observation was that larger language models possessed a lot of knowledge but often failed because they immediately predicted an answer instead of reasoning through the problem.

The main question addressed in this paper is:

> Can we improve reasoning abilities simply by changing how we prompt language models instead of retraining or fine-tuning them?

---

## Core Idea

The central idea is incredibly simple.

Instead of asking the model to directly produce the final answer, provide a few examples where the reasoning process is explicitly written before the final answer.

The model then learns to imitate this reasoning process.

This technique is called **Chain-of-Thought (CoT) Prompting**.

Instead of:

```
Question
↓

Answer
```

the prompt becomes:

```
Question
↓

Reasoning Steps

↓

Final Answer
```

The reasoning steps guide the model through intermediate computations before arriving at the final solution.

---

## Key Concepts

### Standard Prompting

Traditional few-shot prompting provides only input-output examples.

Example:

Question → Answer

The model directly predicts the final answer without explaining how it arrived there.

### Chain-of-Thought Prompting

Each demonstration now includes intermediate reasoning steps.

Instead of predicting immediately, the model first explains its reasoning before giving the final answer.

This simple modification significantly improves reasoning performance.

### Few-Shot Learning

The model is not fine-tuned.

It simply receives a few examples containing reasoning steps inside the prompt.

The same pretrained model is used.

### Emergent Ability

One of the most important ideas introduced in this paper is **emergent ability**.

The authors discovered that Chain-of-Thought prompting only works well for sufficiently large language models.

Small models generate fluent reasoning, but their reasoning is often incorrect.

Only very large models begin to reason effectively.

### Intermediate Reasoning

Rather than treating reasoning as hidden inside the neural network, the model explicitly generates intermediate logical steps.

These intermediate steps often make the final prediction more accurate.

---

## Why Does Chain-of-Thought Help?

The authors explain several reasons.

### Breaking Complex Problems into Smaller Parts

Instead of solving everything at once, the model divides difficult problems into simpler intermediate steps.

This closely resembles how humans solve mathematical or logical problems.

### Better Interpretability

The generated reasoning provides insight into why the model produced a particular answer.

If the answer is wrong, we can often identify which reasoning step failed.

### More Computation

Generating intermediate tokens effectively gives the model more opportunities to reason before producing the final answer.

### General Applicability

The same prompting technique works across multiple reasoning tasks without modifying the model.

---

## Methodology

Unlike many research papers, this work introduces **no new architecture**.

Instead, the authors modify only the prompt.

### Standard Prompt

```
Question

Answer
```

### Chain-of-Thought Prompt

```
Question

Reasoning

Final Answer
```

The few-shot examples include detailed reasoning written in natural language.

At inference time, the model imitates this reasoning style for new problems.

No additional training or parameter updates are required.

---

## Models Used

The experiments were performed on several language models, including:

* GPT-3
* LaMDA
* PaLM
* UL2
* Codex

The largest model evaluated was **PaLM 540B**.

This allowed the authors to study how reasoning ability changes with model scale.

---

## Evaluation Tasks

The paper evaluates Chain-of-Thought prompting across three major reasoning categories.

### Arithmetic Reasoning

Benchmarks included:

* GSM8K
* SVAMP
* ASDiv
* AQuA
* MAWPS

These tasks involve solving mathematical word problems.

### Commonsense Reasoning

Benchmarks included:

* CommonsenseQA
* StrategyQA
* Date Understanding
* Sports Understanding
* SayCan

These tasks require everyday reasoning and background knowledge.

### Symbolic Reasoning

The authors also tested tasks such as:

* Last Letter Concatenation
* Coin Flip Tracking

These tasks evaluate whether models can correctly perform sequential symbolic operations.

---

## Key Findings

### 1. Chain-of-Thought Dramatically Improves Reasoning

Across nearly all difficult reasoning benchmarks, models performed substantially better when reasoning steps were included.

The improvement was especially large on mathematical reasoning tasks.

### 2. Larger Models Benefit Much More

One of the biggest discoveries was that Chain-of-Thought prompting is an **emergent capability**.

Models smaller than roughly tens of billions of parameters often generated incorrect reasoning.

Very large models, however, produced coherent reasoning and much better answers.

### 3. State-of-the-Art Without Fine-Tuning

Using only eight Chain-of-Thought examples, PaLM 540B achieved state-of-the-art performance on GSM8K.

No additional training was required.

### 4. Works Beyond Mathematics

The technique was effective not only for arithmetic problems but also for commonsense reasoning and symbolic reasoning.

This demonstrated that Chain-of-Thought prompting is a general reasoning technique rather than one designed only for mathematics.

### 5. Reasoning Can Be Interpreted

The generated reasoning provides an interpretable explanation of how the model arrived at its answer.

Although the reasoning is not always correct, it offers valuable insight into the model's decision-making process.

---

## Experiments and Results

The experiments compared two prompting strategies:

* Standard Few-Shot Prompting
* Chain-of-Thought Prompting

The difference between them was only the inclusion of reasoning steps.

Despite this small change, the improvements were significant.

On GSM8K, PaLM 540B achieved state-of-the-art accuracy and outperformed several fine-tuned systems.

Across arithmetic benchmarks, the largest models consistently showed large performance gains.

Commonsense reasoning tasks also benefited from Chain-of-Thought prompting, particularly StrategyQA and Date Understanding.

Even symbolic reasoning tasks such as coin flipping and last-letter concatenation improved substantially, especially when the reasoning sequence became longer.

One particularly interesting finding was that Chain-of-Thought prompting helped models generalize to reasoning sequences longer than those shown in the examples, indicating that the models learned reasoning patterns rather than simply memorizing demonstrations.

## Ablation Study

The authors wanted to understand whether the improvement came specifically from the reasoning steps or from simply generating more text.

They tested several alternatives.

### Equation-Only Prompting

Instead of writing reasoning in natural language, the model generated only mathematical equations before the final answer.

This improved simple arithmetic tasks but performed much worse than full Chain-of-Thought prompting on complex problems.

The result suggests that natural language reasoning provides important semantic understanding beyond equations alone.

### Variable Compute Only

The authors also tested whether simply generating more intermediate tokens (without meaningful reasoning) could improve performance.

They asked the model to generate placeholder symbols before answering.

Performance remained almost identical to standard prompting.

This showed that the improvement comes from meaningful reasoning rather than simply producing more tokens.

### Reasoning After the Answer

Another experiment placed the reasoning after the final answer.

If Chain-of-Thought simply activated relevant knowledge, this setup should also work.

However, performance remained close to the standard baseline.

This demonstrated that reasoning must happen before arriving at the final answer.

---

## Robustness Analysis

The authors also checked whether Chain-of-Thought prompting depends heavily on the exact wording of the examples.

Different researchers independently wrote different reasoning demonstrations.

They also changed:

* Writing style
* Example order
* Example selection
* Level of detail

Although performance varied slightly, Chain-of-Thought prompting consistently outperformed standard prompting.

This indicates that the method is robust and does not rely on one perfect prompt.

---

## Limitations

The authors discuss several important limitations.

### Only Works Well for Large Models

Perhaps the biggest limitation is that Chain-of-Thought prompting is an emergent ability.

Small language models often produce fluent reasoning that sounds convincing but contains logical errors.

The largest improvements appear only in models with roughly 100B parameters or more.

### Reasoning Can Still Be Wrong

Generating intermediate reasoning does not guarantee correctness.

Sometimes the reasoning itself contains mistakes, leading to incorrect final answers.

### Does Not Prove True Reasoning

The paper does not claim that language models genuinely "think" like humans.

The generated reasoning only resembles human reasoning.

Whether the internal neural computation actually follows the written reasoning remains an open research question.

### Additional Token Cost

Producing reasoning steps increases the number of generated tokens.

This increases inference time and computational cost.

### Prompt Design

Although the method is robust, it still requires carefully written few-shot examples containing high-quality reasoning.

---

## Why This Paper Matters

This paper introduced one of the most influential prompting techniques in modern AI.

Instead of modifying model architectures or collecting massive new datasets, the authors showed that changing the prompt alone could unlock much stronger reasoning abilities.

The work demonstrated that many reasoning capabilities were already present inside large language models but remained hidden until the correct prompting strategy was used.

Chain-of-Thought Prompting quickly became the foundation for many later reasoning techniques, including Self-Consistency, Tree of Thoughts, ReAct, Program-of-Thoughts, and numerous agent-based systems.

Today, almost every reasoning-focused language model uses ideas that originated from this paper.

---

## Personal Insights

* This paper completely changed how I think about prompting. Before reading it, I believed prompts only affected the wording of responses. After reading it, I realized prompts can fundamentally change how a model approaches a problem.
* The most surprising result was that no new training was required. Simply adding reasoning demonstrations dramatically improved performance.
* I also found the idea of emergent abilities fascinating. It showed that some capabilities only appear after models reach a certain scale.
* The ablation studies were one of my favorite parts because they proved that natural language reasoning—not just extra computation—is responsible for the performance gains.
* This paper made me realize that prompting itself can be considered an algorithm rather than just an instruction.

---

## One-Line Summary

Chain-of-Thought Prompting enables large language models to solve complex reasoning tasks by generating intermediate reasoning steps before producing the final answer, significantly improving performance without any additional training.

---

## Bridge to the Next Paper

Although Chain-of-Thought Prompting greatly improved reasoning, it introduced a new challenge.

For many difficult problems, the model could generate multiple different reasoning paths.

Some reasoning chains reached the correct answer, while others contained mistakes.

This raised an important question:

> Instead of trusting the very first reasoning path, why not generate multiple reasoning paths and choose the answer that appears most consistently?

This idea led directly to the next breakthrough:

**Self-Consistency Improves Chain-of-Thought Reasoning (2022)** — generating multiple independent reasoning paths and selecting the most consistent final answer, resulting in even stronger reasoning performance.
