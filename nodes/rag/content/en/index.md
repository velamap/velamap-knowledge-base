This document balances technical depth and accessibility: it preserves architectural rigor while using metaphors to help non-technical readers understand core value.

---

# RAG — Retrieval-Augmented Generation

Retrieval-Augmented Generation (RAG) augments large language models (LLMs) with external knowledge sources, addressing issues like knowledge staleness and hallucination.

> **Core metaphor:** If an LLM is a well-read but limited-memory student:
> - **Vanilla LLM:** answers from memory only (pretraining). When it encounters unknown topics, it may hallucinate.
> - **RAG:** allows open-book exams: the model can consult a private library (external knowledge) and answer based on retrieved evidence.

---

## Why RAG?

- **Hallucination:** models can invent plausible-sounding but incorrect facts.
- **Staleness:** model knowledge is fixed at training time and may be out of date.
- **Private data:** sensitive corporate documents cannot always be used to retrain public models.

RAG provides accurate, up-to-date answers without retraining the LLM.

## Architecture (indexing → retrieval → generation)

1. **Indexing**: split documents into chunks, embed them, and store in a vector database.
2. **Retrieval**: embed the query and find nearest chunks by similarity search.
3. **Generation**: construct a prompt containing retrieved context and query, then ask the LLM to generate an answer with citations.

## Key benefits

- Non-parametric knowledge (dynamic, updatable)
- Reduced hallucination and improved traceability
- Fast domain adaptation by updating the knowledge base

## Typical scenarios

- Enterprise knowledge bases, intelligent support, legal and medical assistants, content generation with source grounding.

---

This is a concise English summary; keep the Chinese original for full detail.
