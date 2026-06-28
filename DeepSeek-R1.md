# Day 10: DeepSeek-R1 – Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

## Paper Information

**Title:** DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

**Authors:** DeepSeek-AI

**Organization:** DeepSeek AI

**Year:** 2025

---

## Problem Definition

Recent Large Language Models have demonstrated impressive reasoning abilities on tasks involving mathematics, coding, and logical reasoning.

However, these capabilities usually depend on large amounts of human-annotated reasoning data collected during supervised fine-tuning.

This creates several limitations:

* Collecting high-quality reasoning traces is expensive.
* Human reasoning is not always optimal.
* Models simply imitate human reasoning instead of discovering better strategies.
* Scaling supervised data becomes increasingly difficult.

The main question addressed in this paper is:

> Can a language model develop advanced reasoning abilities almost entirely through Reinforcement Learning instead of relying on human-written reasoning demonstrations?

---

## Core Idea

The central idea behind DeepSeek-R1 is that **reasoning is an emergent capability that can be learned through reinforcement learning.**

Instead of teaching the model *how* to reason, the model receives rewards only for producing correct final answers.

During training, the model gradually discovers useful reasoning strategies such as:

* Self-reflection
* Verification
* Backtracking
* Trying alternative solutions
* Spending more time on difficult problems

The authors show that these behaviors naturally emerge without explicitly programming them.

---

## DeepSeek-R1-Zero

The first model introduced in the paper is **DeepSeek-R1-Zero**.

Unlike previous reasoning models, it is trained using **pure Reinforcement Learning** without any supervised fine-tuning.

The base model starts with general language understanding.

During RL training, it learns reasoning entirely through trial and error.

Only two constraints are imposed:

* Produce a reasoning process inside `<think>` tags.
* Produce the final answer inside `<answer>` tags.

The actual reasoning strategy is never taught by humans.

---

## Group Relative Policy Optimization (GRPO)

The reinforcement learning algorithm used throughout the paper is **Group Relative Policy Optimization (GRPO).**

GRPO is an improved alternative to PPO.

Instead of training a separate value model, GRPO compares multiple responses generated for the same question.

The rewards are normalized within each group.

Advantages of GRPO include:

* Lower GPU memory usage
* Simpler optimization
* Better stability for long reasoning chains
* No value network required

This makes GRPO especially suitable for training large language models.

---

## Reward Design

The reward system is intentionally simple.

### Accuracy Reward

The model receives a positive reward if the final answer is correct.

Examples include:

* Mathematical answers
* Programming test cases
* Logical reasoning problems

---

### Format Reward

The reasoning must follow the required format:

* `<think> ... </think>`
* `<answer> ... </answer>`

This encourages consistent reasoning outputs.

Importantly, the paper does **not** use neural reward models for reasoning because they are vulnerable to reward hacking during large-scale RL training.

---

## Emergent Reasoning

One of the most fascinating observations in the paper is that advanced reasoning behaviors appeared naturally during training.

Without being instructed, the model began to:

* Double-check calculations
* Correct earlier mistakes
* Explore multiple solution paths
* Verify intermediate results
* Spend longer reasoning on difficult problems

The average reasoning length also increased steadily throughout training.

This demonstrated that reinforcement learning alone can encourage increasingly sophisticated reasoning.

---

## The "Aha Moment"

The paper describes an interesting phenomenon called the **"Aha Moment."**

During training, the model suddenly began producing responses such as:

> "Wait... let me rethink this."

The model started recognizing its own mistakes before producing the final answer.

Instead of continuing with incorrect reasoning, it restarted parts of the solution and explored alternative approaches.

This self-correction behavior emerged naturally through reinforcement learning and became one of the most memorable findings of the paper.

---

## Limitations of DeepSeek-R1-Zero

Although DeepSeek-R1-Zero achieved excellent reasoning performance, it also exhibited several problems.

These included:

* Poor readability
* Mixing English and Chinese within the same reasoning process
* Weak instruction following
* Limited conversational ability

These limitations motivated the development of the final DeepSeek-R1 model.

---

## Multi-Stage Training Pipeline

DeepSeek-R1 is trained using several stages.

### Stage 1

Collect a small amount of high-quality cold-start reasoning data.

---

### Stage 2

Apply Reinforcement Learning to improve reasoning ability.

---

### Stage 3

Generate new reasoning data using the improved model.

---

### Stage 4

Perform another round of Supervised Fine-Tuning using both reasoning and non-reasoning datasets.

---

### Stage 5

Apply a second Reinforcement Learning stage to improve:

* Helpfulness
* Safety
* Reasoning quality

This pipeline combines the strengths of supervised learning and reinforcement learning.

---

## Distillation

Another important contribution of the paper is **reasoning distillation**.

Instead of requiring everyone to train massive models, the reasoning patterns learned by DeepSeek-R1 are transferred into much smaller models.

These distilled models achieve much stronger reasoning performance than their original instruction-tuned versions while requiring far fewer computational resources.

This makes advanced reasoning more accessible to the research community.

---

## Evaluation Tasks

The authors evaluate DeepSeek-R1 on a wide range of benchmarks.

### General Knowledge

* MMLU
* MMLU-Pro

---

### Mathematics

* AIME 2024
* MATH-500
* CNMO

---

### Coding

* LiveCodeBench
* Codeforces
* SWE-Bench Verified
* Aider

---

### Instruction Following

* IF-Eval
* AlpacaEval 2.0
* ArenaHard

---

### General Reasoning

* GPQA
* DROP
* FRAMES

These benchmarks measure reasoning, coding, mathematics, instruction following, and general language understanding.

---

## Key Findings

### 1. Reinforcement Learning Alone Can Produce Strong Reasoning

DeepSeek-R1-Zero demonstrated that advanced reasoning behaviors can emerge without supervised reasoning demonstrations.

---

### 2. Self-Reflection Emerges Naturally

The model learned to verify and correct its own reasoning during inference.

---

### 3. Better Performance on Math and Coding

The reinforcement learning approach produced major improvements on mathematical reasoning and programming tasks.

---

### 4. GRPO is More Efficient Than PPO

Removing the value model reduced computational cost while maintaining strong performance.

---

### 5. Distillation Works Extremely Well

Smaller distilled models inherited much of the reasoning capability of the larger model.

---

## Experiments and Results

The paper compares DeepSeek-R1 against DeepSeek-R1-Zero and several intermediate training stages.

Each stage improved different capabilities.

Pure reinforcement learning produced the largest improvements in reasoning benchmarks such as mathematics and coding.

Later supervised fine-tuning improved instruction following, conversational quality, and readability.

The final DeepSeek-R1 achieved strong performance across MMLU, AIME 2024, MATH-500, Codeforces, LiveCodeBench, ArenaHard, AlpacaEval 2.0, and many other benchmarks.

The experiments also demonstrated that increasing reasoning time often improved accuracy, showing that the model learned to allocate more computation to harder problems.

---

## Limitations

Although DeepSeek-R1 represents a major advancement, several limitations remain.

### Tool Usage

The model does not yet integrate external tools such as search engines or calculators during reasoning.

---

### Language Mixing

Reasoning occasionally mixes multiple languages.

---

### Prompt Sensitivity

Few-shot prompting sometimes reduces performance.

The authors recommend zero-shot prompting for the best results.

---

### Reward Hacking

Pure reinforcement learning depends heavily on reliable reward functions.

Tasks without objective verification remain difficult.

---

### Overthinking

The model sometimes generates unnecessarily long reasoning chains even for simple questions.

Improving token efficiency remains an important future research direction.

---

## Why This Paper Matters

DeepSeek-R1 challenges the long-held assumption that powerful reasoning requires massive supervised datasets.

Instead, it demonstrates that reinforcement learning can encourage language models to develop reasoning strategies through exploration and self-improvement.

The paper also shows that reasoning is not simply memorized from humans but can emerge naturally when the learning objective rewards correct problem solving.

This work represents one of the strongest demonstrations of reinforcement learning for reasoning-focused language models.

---

## Personal Insights

* This paper completely changed my understanding of how reasoning models are trained. Earlier papers focused heavily on supervised learning, but DeepSeek-R1 showed that reinforcement learning can discover reasoning strategies on its own.
* The "Aha Moment" was the most memorable part of the paper because it demonstrated a model recognizing its own mistakes without explicit instruction.
* I also found GRPO very interesting since it simplifies reinforcement learning while reducing computational requirements.
* The idea of rewarding only the final answer instead of supervising every reasoning step was surprisingly elegant.
* Reading this paper helped me understand why reinforcement learning is becoming an increasingly important component of modern reasoning models.

---

## One-Line Summary

DeepSeek-R1 demonstrates that large language models can develop advanced reasoning abilities through reinforcement learning, enabling self-reflection, verification, and complex problem solving with minimal reliance on human-annotated reasoning data.

---

# Final Reflection: 10 Papers in 10 Days

Completing these ten papers gave me a much deeper understanding of how modern Large Language Models have evolved.

I started with **GPT-3**, which showed that scaling language models leads to powerful emergent capabilities. **InstructGPT** demonstrated how aligning models with human preferences makes them more useful. **Chain-of-Thought** and **Self-Consistency** introduced new ways to improve reasoning through prompting. **ReAct** showed that combining reasoning with actions creates more capable AI agents. **RAG** separated knowledge retrieval from language generation, making models more factual and easier to update. **QLoRA** made fine-tuning large models practical by reducing memory requirements. **FlashAttention** improved the efficiency of Transformers through hardware-aware optimization. **Llama 3** highlighted how data quality, large-scale training, and engineering combine to build state-of-the-art open-weight models. Finally, **DeepSeek-R1** demonstrated that reinforcement learning can enable language models to develop sophisticated reasoning behaviors through self-improvement.

Reading these papers gave me a clearer understanding of both the theoretical ideas and the engineering decisions behind today's AI systems. More importantly, it showed me how research evolves, with each paper building on the ideas introduced by earlier work.

This challenge strengthened my ability to read research papers, understand complex concepts, and summarize technical ideas in my own words. It also reinforced my interest in AI research and motivated me to continue exploring future developments in large language models and reasoning systems.
