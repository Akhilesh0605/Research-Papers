# Day 6: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

## Paper Information

**Title:** Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

**Authors:** Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela

**Organization:** Facebook AI Research (FAIR), University College London, New York University

**Conference:** NeurIPS 2020

---

## Problem Definition

Large language models such as BART, T5, and GPT store factual knowledge inside their parameters.

Although this allows them to answer many questions, they have several important limitations:

* Their knowledge becomes outdated over time.
* Updating new facts requires expensive retraining.
* They often hallucinate incorrect information.
* They cannot easily explain where an answer came from.

Previous retrieval-based systems mainly focused on extractive question answering, where the answer is copied directly from retrieved documents.

The main question addressed in this paper is:

> Can we combine the knowledge stored inside a language model with information retrieved from an external knowledge base, allowing the model to generate accurate and up-to-date answers?

---

## Core Idea

The central idea behind Retrieval-Augmented Generation (RAG) is to combine **parametric memory** and **non-parametric memory**.

Instead of relying only on what the language model has memorized, RAG first retrieves relevant documents from an external knowledge source such as Wikipedia.

The retrieved documents are then provided as additional context while generating the final answer.

This allows the model to use both its internal knowledge and external evidence.

---

## Key Concepts

### Parametric Memory

This is the knowledge stored inside the parameters of a pre-trained language model.

Examples include:

* BART
* T5
* GPT

Although powerful, this knowledge is difficult to update without retraining.

### Non-Parametric Memory

Instead of storing knowledge inside model weights, RAG stores information in an external document collection.

In this paper, the authors use a dense vector index built from Wikipedia.

Because the documents exist outside the model, they can easily be updated or replaced.

### Dense Passage Retriever (DPR)

To retrieve relevant documents, the paper uses **Dense Passage Retriever (DPR)**.

Rather than relying on keyword matching like BM25, DPR converts both queries and documents into dense vector embeddings.

The most relevant documents are retrieved using **Maximum Inner Product Search (MIPS).**

### Generator

After retrieval, the retrieved passages and the original input are passed to a **BART** sequence-to-sequence model.

BART then generates the final response using both the retrieved information and its own learned knowledge.

### End-to-End Learning

One of the biggest contributions of the paper is that the retriever and generator are trained together.

Instead of training retrieval and generation separately, both components learn collaboratively to improve overall performance.

---

## RAG Architecture

The overall pipeline consists of four major steps.

### Step 1: User Query

The user provides a question.

Example:

```text
Who invented the telephone?
```

### Step 2: Retrieve Documents

The DPR retriever searches the Wikipedia index and retrieves the top-K most relevant passages.

These retrieved passages act as external memory.

### Step 3: Generate Response

The retrieved passages are combined with the original query.

BART reads both the query and retrieved passages before generating an answer.

### Step 4: Final Output

Instead of copying text directly, the model generates a natural-language response using both retrieved evidence and its internal knowledge.

---

## Two RAG Variants

### RAG-Sequence

The model retrieves documents once at the beginning.

The same retrieved documents are used throughout the entire generation process.

This approach is simpler and computationally efficient.

### RAG-Token

The model is allowed to retrieve different documents while generating different output tokens.

Each generated token may depend on a different retrieved document.

Although more computationally expensive, this approach provides greater flexibility and often produces more informative responses.

---

## Models Used

The paper combines two pre-trained models.

**Retriever**

* Dense Passage Retriever (DPR)

**Generator**

* BART-Large (400M parameters)

The external knowledge source is a dense vector index built from approximately 21 million Wikipedia passages.

---

## Evaluation Tasks

The authors evaluate RAG on several knowledge-intensive NLP tasks.

### Open-Domain Question Answering

Benchmarks include:

* Natural Questions
* TriviaQA
* WebQuestions
* CuratedTREC

### Abstractive Question Answering

* MS MARCO

### Question Generation

* Jeopardy Question Generation

### Fact Verification

* FEVER

These tasks require factual knowledge beyond what a language model can reliably memorize.

---

## Key Findings

### 1. State-of-the-Art Performance

RAG achieved state-of-the-art results on multiple open-domain question answering benchmarks.

It outperformed both traditional retrieval systems and purely parametric language models.

### 2. More Factual Responses

Because retrieved documents provide supporting evidence, RAG generated fewer hallucinations than BART.

The generated responses were also judged to be more factual and specific by human evaluators.

### 3. Knowledge Can Be Updated

One of the most important advantages is that the external document index can simply be replaced.

Unlike GPT or BART, the model does not need expensive retraining whenever new information becomes available.

### 4. Better Diversity

The paper also found that RAG generated more diverse responses than BART while maintaining factual accuracy.

### 5. Works Across Multiple Tasks

The same retrieval-generation architecture performed well on:

* Question Answering
* Fact Verification
* Question Generation

This demonstrated that RAG is a general framework rather than a task-specific solution.

## Experiments and Results

The authors compared RAG against several strong baselines, including REALM, DPR, BART, and T5.

On open-domain question answering datasets, RAG achieved state-of-the-art performance.

For Natural Questions, WebQuestions, and CuratedTREC, RAG outperformed previous retrieval-based systems while also generating natural-language answers instead of simply extracting text.

On the MS MARCO abstractive question answering task, RAG produced more accurate and informative answers than BART.

For Jeopardy Question Generation, human evaluators consistently preferred RAG because its generated questions were more factual and more specific.

On the FEVER fact verification benchmark, RAG achieved competitive accuracy even without explicit retrieval supervision.

One particularly interesting experiment showed that RAG could answer questions correctly even when the exact answer did not appear in the retrieved passages because it combined retrieved evidence with knowledge already stored inside the language model.

---

## Additional Experiments

The authors performed several additional studies to better understand the strengths of RAG.

### Retrieval Ablation

The retriever was frozen during training to evaluate its importance.

Performance decreased across nearly every benchmark.

This demonstrated that jointly learning retrieval and generation is one of the key reasons behind RAG's strong performance.

---

### Dense Retrieval vs BM25

The paper compared Dense Passage Retrieval (DPR) with the traditional BM25 retrieval system.

Dense retrieval consistently performed better on most knowledge-intensive tasks because semantic similarity is often more useful than simple keyword matching.

However, BM25 remained competitive on some fact verification tasks where entity matching is especially important.

---

### Updating Knowledge by Replacing the Index

One of the most impressive experiments replaced the Wikipedia index built from the 2016 dump with a newer 2018 dump.

Without changing or retraining the language model, RAG immediately answered questions using the updated information.

This demonstrated that the model's knowledge can be refreshed simply by replacing the external document index.

---

### Effect of Retrieving More Documents

The authors also studied how the number of retrieved documents affected performance.

Retrieving more passages generally improved question answering accuracy because the generator had access to more relevant evidence.

However, retrieving too many documents also increased computational cost.

The best balance depended on the specific task.

---

## Limitations

Although RAG represented a major breakthrough, the paper also discusses several limitations.

### Retrieval Quality Determines Performance

The generator depends heavily on the quality of the retrieved documents.

If the retriever fails to retrieve useful evidence, the generated answer is likely to be incorrect.

---

### Higher Computational Cost

Unlike standard language models, RAG performs retrieval before generation.

This introduces additional latency and requires efficient search over millions of documents.

---

### Large External Memory

Maintaining a dense vector index containing millions of passages requires significant storage and indexing infrastructure.

Although updating the index is easy, storing and searching it efficiently remains a practical challenge.

---

### Knowledge Source Bias

The retrieved information comes from Wikipedia.

If the knowledge source contains incorrect or biased information, those issues can also appear in the generated responses.

---

### More Complex Architecture

Compared to a standalone language model, RAG combines multiple components including a retriever, document index, and generator.

This makes the overall system more complex to build and deploy.

---

## Why This Paper Matters

This paper introduced one of the most influential ideas in modern Generative AI.

Instead of forcing language models to memorize all world knowledge, it separated **knowledge storage** from **language generation**.

The model can retrieve relevant information whenever it needs it, making responses more factual and easier to update.

This simple idea solved several long-standing problems:

* Reduced hallucinations
* Improved factual accuracy
* Allowed knowledge updates without retraining
* Increased interpretability by showing retrieved evidence

Today, Retrieval-Augmented Generation is the foundation of most production AI systems, including enterprise chatbots, document assistants, customer support systems, search copilots, and many AI research agents.

---

## Personal Insights

* This paper helped me understand why modern AI systems rarely rely only on the language model. Instead, they combine LLMs with external knowledge sources.
* The concept of separating parametric memory from non-parametric memory was one of the biggest ideas I learned from this paper.
* The hot-swapping experiment was my favorite because it showed that updating knowledge no longer requires expensive retraining.
* I also realized why vector databases have become such an important part of today's AI stack. They allow language models to retrieve relevant information before generating responses.
* After reading this paper, I understood that Retrieval-Augmented Generation is not just another research technique—it has become a standard design pattern for building reliable AI applications.

---

## One-Line Summary

Retrieval-Augmented Generation (RAG) combines external document retrieval with language generation, allowing language models to produce more factual, up-to-date, and reliable responses without storing all knowledge inside their parameters.

---

## Bridge to the Next Paper

RAG showed that external retrieval can dramatically improve factual accuracy and reduce hallucinations.

However, another major challenge still remained.

Fine-tuning large language models required updating billions of parameters, making training extremely expensive in terms of GPU memory and computation.

This motivated the next breakthrough:

**QLoRA: Efficient Finetuning of Quantized LLMs (2023)** — a method that enables high-quality fine-tuning of massive language models using 4-bit quantization and Low-Rank Adapters (LoRA), making LLM fine-tuning possible on much smaller GPUs.
