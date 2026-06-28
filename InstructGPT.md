# Day 2: Training Language Models to Follow Instructions with Human Feedback (InstructGPT)

## Paper Information

**Title:** Training Language Models to Follow Instructions with Human Feedback

**Authors:** Long Ouyang et al.

**Organization:** OpenAI

**Year:** 2022

---

## Problem Definition

GPT-3 demonstrated impressive few-shot learning abilities, but it was not specifically trained to follow user instructions.

Although it could generate fluent text, it often:

* Ignored user instructions
* Produced incorrect information
* Generated harmful or biased responses
* Preferred continuing text instead of solving the user's actual task

The core problem addressed in this paper is:

> How can we make large language models follow human instructions more accurately while producing responses that are helpful, honest, and harmless?

Instead of making language models only better at predicting the next word, the authors wanted to align the model with what users actually expect.

---

## Core Idea

The key idea behind InstructGPT is to fine-tune GPT-3 using human feedback rather than relying only on next-token prediction.

The authors introduced a training pipeline called **Reinforcement Learning from Human Feedback (RLHF)**.

Instead of asking,

> "What word comes next?"

the model learns,

> "Which response would a human actually prefer?"

Human preferences become the optimization objective rather than language modeling alone.

---

## Key Concepts

### Alignment

Alignment means making the model behave according to human intentions instead of simply predicting statistically likely text.

The paper focuses on three important goals:

* Helpful
* Honest
* Harmless

These became the foundation for later instruction-tuned language models.

### Supervised Fine-Tuning (SFT)

Human annotators first write ideal answers for different prompts.

GPT-3 is then fine-tuned on these demonstrations so that it learns how humans usually respond.

### Reward Model (RM)

Humans compare multiple model responses for the same prompt and rank them from best to worst.

A separate neural network called the Reward Model learns these human preferences.

Instead of generating text, it predicts which answer humans would prefer.

### Reinforcement Learning from Human Feedback (RLHF)

The language model is further optimized using reinforcement learning.

The Reward Model acts as the reward function, encouraging responses that receive higher human preference scores.

The authors use the PPO (Proximal Policy Optimization) algorithm for this stage.

### PPO-ptx

The paper also introduces PPO-ptx, where reinforcement learning updates are mixed with the original pretraining objective.

This helps preserve the general language abilities of GPT-3 while improving instruction following.

---

## Methodology

The training pipeline consists of three major stages.

### Step 1: Supervised Fine-Tuning

Human labelers write high-quality responses for thousands of prompts.

These demonstrations are used to fine-tune GPT-3 into an instruction-following model.

### Step 2: Reward Model Training

The fine-tuned model generates multiple answers for each prompt.

Human annotators rank these responses according to quality.

The Reward Model is trained to predict these rankings.

### Step 3: Reinforcement Learning

The instruction-following model is further optimized using PPO.

Instead of maximizing language modeling probability, the model maximizes the reward predicted by the Reward Model.

This process gradually teaches the model to generate responses that humans consistently prefer.

---

## Human Data Collection

One aspect I found interesting is how much effort went into collecting human feedback.

Around 40 trained human labelers were selected after screening tests.

They evaluated responses based on criteria such as:

* Helpfulness
* Truthfulness
* Harmlessness
* Following instructions
* Avoiding harmful content

Instead of randomly collecting feedback, the authors carefully trained the labelers to maintain consistency.

---

## Key Findings

### 1. Smaller Models Outperformed Larger GPT-3 Models

One surprising result was that the **1.3B InstructGPT model was preferred over the original 175B GPT-3** in human evaluations.

This shows that alignment can sometimes matter more than model size.

### 2. Better Instruction Following

InstructGPT followed user instructions much more reliably than GPT-3.

It better respected constraints such as output format, length, and requested tasks.

### 3. Improved Truthfulness

The model hallucinated less frequently and produced more truthful responses on benchmarks like TruthfulQA.

Although hallucinations were not eliminated, they became noticeably less common.

### 4. Reduced Toxicity

Compared with GPT-3, InstructGPT generated fewer toxic or harmful outputs in many situations.

The improvements were noticeable but not perfect.

### 5. Better Generalization

Even on tasks rarely seen during fine-tuning, such as code summarization or some multilingual instructions, InstructGPT often generalized better than GPT-3.

---

## Experiments and Results

The authors trained three model sizes:

* 1.3 Billion parameters
* 6 Billion parameters
* 175 Billion parameters

Human evaluators compared outputs from:

* GPT-3
* Prompted GPT-3
* Supervised Fine-Tuned models
* PPO models
* PPO-ptx models

Across most evaluations:

* InstructGPT responses were preferred significantly more often than GPT-3.
* Instruction following improved considerably.
* Hallucinations decreased.
* Toxicity decreased in many scenarios.
* Truthfulness improved on several benchmarks.

The paper also found that adding PPO alone could slightly reduce performance on some standard NLP benchmarks.

Mixing reinforcement learning with the original pretraining objective (PPO-ptx) largely solved this issue.

---

## Limitations

The authors openly discuss several limitations.

### Human Feedback is Subjective

The model only learns the preferences of the selected human annotators.

Different groups of people may rank responses differently.

### Hallucinations Still Exist

Although reduced, the model can still confidently generate false information.

### Alignment is Not Perfect

The model sometimes misunderstands instructions or produces unnecessarily long and cautious answers.

### High Cost

Collecting demonstrations, rankings, and reinforcement learning data requires significant human effort and computational resources.

### Bias

Some biases inherited from the original GPT-3 training data still remain.

---

## Why This Paper Matters

This paper completely changed the direction of large language model development.

GPT-3 showed that scaling language models creates powerful capabilities.

InstructGPT showed that alignment is equally important.

Instead of making models only larger, researchers started making them more useful for real users.

Nearly every modern conversational AI system—including ChatGPT—builds upon the RLHF pipeline introduced in this work.

The ideas from this paper became the standard approach for instruction tuning across the industry.

---

## Personal Insights

* The biggest takeaway for me was that model quality is not determined only by parameter count. A much smaller aligned model can outperform a much larger unaligned model in real user interactions.
* Before reading this paper, I thought reinforcement learning was mainly used in robotics or games. Seeing it applied to language models was one of the most interesting parts.
* The three-stage pipeline—Supervised Fine-Tuning, Reward Modeling, and RLHF—was much simpler than I initially expected, yet it had a huge impact on model behavior.
* This paper made me realize that building useful AI is not only about increasing scale but also about teaching models what humans actually want.

---

## One-Line Summary

InstructGPT introduced Reinforcement Learning from Human Feedback (RLHF), allowing language models to better follow user instructions and produce responses that are more helpful, honest, and harmless than GPT-3.

---

## Bridge to the Next Paper

Although InstructGPT became much better at following instructions, it still struggled with complex reasoning tasks.

When solving difficult problems such as mathematical reasoning or logical puzzles, the model often jumped directly to the final answer without explaining its intermediate reasoning process.

This motivated the next breakthrough:

**Chain-of-Thought Prompting (2022)** — showing that encouraging language models to generate intermediate reasoning steps can dramatically improve their problem-solving abilities.
