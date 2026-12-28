# Day 6: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

**Paper:** Patrick Lewis et al., FAIR, University College London and New York University, NeurIPS 2020. [arXiv:2005.11401](https://arxiv.org/abs/2005.11401) · [Full paper (v4)](https://arxiv.org/pdf/2005.11401v4)

## What problem does RAG address?

A pretrained model stores information in its weights. Accessing a specific fact, explaining where it came from, and updating it when the world changes can be difficult. The paper combines learned generation with a searchable external document collection.

This is different from merely pasting retrieved snippets into a modern chat prompt. The original model learns a probabilistic combination of retrieval and generation.

## Architecture

Sections 2.1–2.4 describe two components:

- **Retriever:** a dense passage retriever (DPR) encodes the input, scores indexed document embeddings, and selects the most relevant candidate passages.
- **Generator:** BART-large predicts the output conditioned on the input and candidate passage.

The Wikipedia collection was divided into roughly 21 million disjoint 100-word passages and indexed with FAISS (Section 3). During training, the authors fine-tune the query encoder and generator jointly while keeping the document encoder and index fixed.

Two formulations assign probabilities to generated outputs:
- **RAG-Sequence:** marginalizes over a document associated with the whole output sequence.
- **RAG-Token:** marginalizes over retrieved documents at each output-token prediction.

RAG-Token does not mean the system necessarily performs a new external search for every generated token.

## Reported evaluation

[Section 4, Table 1](https://arxiv.org/pdf/2005.11401v4#page=6) reports exact-match scores on open-domain question answering:

| Model | Natural Questions |
| --- | ---: |
| DPR | 41.5 |
| RAG-Token | 44.1 |
| RAG-Sequence | 44.5 |

Table 2 reports gains over the BART baseline on generation and fact-verification tasks. The authors also examine the ability to replace the document index to update answers without retraining the full generator. This supports the idea of separating some knowledge from parameters; it does not guarantee that retrieved evidence is sufficient, correct or used faithfully.

## Research questions

For a meeting assistant or document-search system, factual reliability depends on retrieval as well as response generation. Useful checks include whether the needed passage appears in top-k, whether the answer is supported by that passage, and whether unrelated or contradictory documents cause an error.

A proposed test: build a small set of questions with known evidence, swap one fact in the index, and evaluate whether the answer changes appropriately or abstains when no supporting passage exists. Record retrieval and answer correctness separately. No benchmark or reproduction result is claimed here.

## Next in the reading sequence

[QLoRA](QLoRA.md) addresses a different resource constraint: adapting model weights when GPU memory is limited. RAG can update retrieved knowledge without necessarily fine-tuning a model, while QLoRA makes some kinds of fine-tuning cheaper.
