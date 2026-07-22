# 📚 Academic Philosophy RAG Assistant

A production-style **Retrieval-Augmented Generation (RAG)** system that answers philosophy
questions using the [Stanford Encyclopedia of Philosophy (SEP)](https://plato.stanford.edu)
as its knowledge base. Every answer is grounded in retrieved passages and **always cites its
sources**; when the knowledge base lacks supporting evidence, the assistant refuses rather than
guessing.

The entire system — crawling, indexing, retrieval, generation, evaluation, and a web UI — lives
in a **single Colab notebook** that installs its own dependencies and runs top to bottom.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/Academic_Philosophy_RAG_Assistant.ipynb)

> Replace `YOUR_USERNAME/YOUR_REPO` in the badge URL above with your actual GitHub path after pushing.

---

## Quick start

1. Open the notebook in Google Colab (badge above).
2. Set **Runtime → Change runtime type → GPU (T4)**.
3. **Runtime → Run all.**

No manual downloads or setup — the first cell installs everything, and the pipeline crawls,
indexes, evaluates, and launches a Gradio app automatically. On a CPU-only runtime it still runs
retrieval and evaluation and falls back to extractive answers (the 7B LLM is auto-disabled).

Expect a full cold run to take roughly 20–30 minutes, dominated by the one-time model downloads
(embedding model, cross-encoder, and the quantized 7B LLM).

---

## What's inside

A complete pipeline, each stage implemented for real (no placeholders):

- **Polite crawler** — obeys `robots.txt` and its crawl-delay, rate-limits, retries with
  exponential backoff, caches raw HTML, persists crawl state (resume), and detects changed
  articles for incremental updates.
- **Parsing & cleaning** — prefers SEP's Scholar citation meta tags for robust metadata
  (title, authors, dates), extracts the section hierarchy and references, and normalizes text.
- **Semantic chunking** — sentence-boundary chunks (not fixed-size) with configurable token
  budget/overlap and full per-chunk metadata.
- **Embeddings** — `BAAI/bge-large-en-v1.5` by default (`intfloat/e5-large-v2` supported), with
  correct query/passage prompting, batching, normalization, and checkpoint/resume.
- **Indexes** — FAISS (Flat / IVF / HNSW) for dense search plus BM25 for lexical search, both
  persisted to disk.
- **Hybrid retrieval** — dense + BM25 fusion (weighted or RRF), MMR diversification, metadata
  filtering, cross-encoder reranking (`ms-marco-MiniLM-L-6-v2`), multi-query expansion, context
  compression, parent-document lookup, and deduplication.
- **Grounded generation** — `Qwen2.5-7B-Instruct` in 4-bit (bitsandbytes), with a 3B fallback, a
  strict system prompt, inline `[n]` citations, and an explicit "not enough evidence" refusal.
- **Evaluation** — auto-built eval set with Recall@k, Precision@k, MRR, nDCG, Hit-Rate,
  Context Precision/Recall, latency, plus faithfulness and answer-relevance **proxies**
  (embedding-similarity based; see Limitations).
- **Visualizations** — chunk-length, embedding PCA, latency, and metric plots.
- **Gradio app** — dark-themed UI with example questions, answer, retrieved context, sources,
  latency, chunk count, and a confidence score.
- **Artifact export** — saves config, indexes, embeddings, metadata, logs, and plots, then zips
  them for download.

---

## Configuration

All knobs live in the `Config` dataclass cell. Common ones:

| Setting | Default | Notes |
|---|---|---|
| `max_articles` | `25` | Kept small for a fast, polite crawl. Raise to grow the knowledge base. |
| `embedding_model` | `BAAI/bge-large-en-v1.5` | Switch to `intfloat/e5-large-v2` if preferred. |
| `faiss_index_type` | `flat` | `flat`, `ivf`, or `hnsw`. |
| `llm_model` | `Qwen/Qwen2.5-7B-Instruct` | Falls back to a 3B model if the 7B can't load. |
| `fusion` | weighted | `weighted` or `rrf` for hybrid retrieval. |

---

## Example evaluation results

From a representative T4 run over 25 articles / ~2,400 chunks (numbers vary run to run):

| Metric | Value |
|---|---|
| recall@10 | 0.975 |
| precision@1 | 1.000 |
| nDCG@10 | 0.974 |
| MRR | 1.000 |
| hit_rate@10 | 1.000 |
| context_precision | 0.846 |
| context_recall | 0.950 |
| mean retrieval latency | ~0.20 s |
| mean generation latency | ~19 s |

Recall/context-recall are measured against the specific passage each eval question was generated
from; precision/hit-rate/nDCG/MRR are article-level ("is the retrieved chunk from the correct
SEP entry?").

---

## Limitations & honest notes

- **Requires a GPU** for the 7B LLM (4-bit still needs CUDA via bitsandbytes). CPU-only runs
  fall back to extractive answers.
- **Faithfulness and answer-relevance are proxies**, computed via embedding similarity (with an
  optional LLM judge). True reference-free faithfulness needs an NLI model or human labels — this
  is clearly labeled in the notebook, not overstated.
- **Small default corpus.** 25 articles is a demo-sized knowledge base; scale `max_articles` for
  broader coverage (and expect longer crawl/embed times).
- SEP occasionally changes page layouts; the parser is defensive (meta-tags first, multiple
  container fallbacks) but may need minor adjustment if SEP restructures.

---

## Respecting SEP's terms

This project **crawls SEP at run time**; it does **not** ship or redistribute SEP article text.
Please use it responsibly:

- The crawler already honors `robots.txt` and rate-limits requests — keep it that way.
- **Do not commit crawled content** (`articles.jsonl`, `chunks.jsonl`, the artifacts zip, etc.)
  to your repository. The provided `.gitignore` excludes these.
- SEP entries are copyrighted by their authors and the SEP. Review SEP's
  [copyright and usage terms](https://plato.stanford.edu/info.html) before scaling up crawling or
  redistributing any derived data.

The MIT license in this repo covers **the code only**, not any SEP content you retrieve with it.

---

## License

Code released under the [MIT License](LICENSE). SEP content is not covered by this license.
