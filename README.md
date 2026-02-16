# Enterprise RAG: What Breaks at Scale

A practical series on why enterprise RAG systems fail in production — and how to fix them.

Most RAG tutorials stop at "chunk, embed, retrieve." That works on 50 PDFs. In production, with thousands of documents across multiple source systems, retrieval quality silently degrades. The LLM generates confident, wrong answers — and nobody notices until a customer does.

This series documents the failure modes I've encountered building production RAG systems at enterprise scale, with runnable code and real data for each one.

## The Series

| Part | Topic | Status |
|------|-------|--------|
| 1 | [The Right Chunk, Wrong Context Problem](part1_retrieval_quality.ipynb) | ✅ Published |
| 2 | ACL & Permissions at Query Time | 🔜 Coming soon |
| 3 | Chunking Strategies Across Document Types | 🔜 Coming soon |
| 4 | Stale Content & Freshness | 🔜 Coming soon |
| 5 | Evaluation & Observability | 🔜 Coming soon |

## Part 1: The Right Chunk, Wrong Context Problem

Your vector search returns chunks that are semantically relevant but contextually useless. The cosine similarity scores look fine. The answer is wrong.

This notebook demonstrates the problem using real enterprise documents from [RAGBench](https://huggingface.co/datasets/rungalileo/ragbench) and compares four retrieval strategies head-to-head:

1. **Naive fixed-size chunking + vector search** — the baseline that breaks
2. **Semantic chunking + vector search** — split at meaning boundaries, not character counts
3. **Hybrid search (vector + BM25)** — combine semantic similarity with keyword matching
4. **Hybrid + cross-encoder reranking** — re-score results with full query-document attention

## Stack

Everything runs locally. No API keys needed.

| Component | Tool |
|-----------|------|
| Embeddings | `all-MiniLM-L6-v2` (sentence-transformers) |
| Vector Store | ChromaDB |
| BM25 | rank-bm25 |
| Reranker | `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| LLM (optional) | Ollama |
| Dataset | RAGBench (techqa + emanual) |

## Quick Start

```bash
git clone https://github.com/arnabksarkar/enterprise-rag-series.git
cd enterprise-rag-series
pip install sentence-transformers chromadb rank-bm25 datasets nltk requests tabulate
jupyter notebook part1_retrieval_quality.ipynb
```

For the optional LLM generation step, install [Ollama](https://ollama.com) and pull a model:

```bash
ollama pull llama3.2
```

Then set `USE_OLLAMA = True` in the notebook.

## About

Built by [Arnab KarSarkar](https://arnabksarkar.github.io) — AI Architect at Okta.

Read the companion blog posts at [arnabksarkar.github.io](https://arnabksarkar.github.io) or connect on [LinkedIn](https://www.linkedin.com/in/arnab-karsarkar-sw16yr/).

## License

MIT
