- [Overview](#overview)
- [Core Retrieval Paradigms](#core-retrieval-paradigms)
- [Fusion \& Ranking Mechanisms](#fusion--ranking-mechanisms)
  - [1. Reciprocal Rank Fusion (RRF)](#1-reciprocal-rank-fusion-rrf)
  - [2. Linear / Score-Based Combination](#2-linear--score-based-combination)
  - [3. Two-Stage Retrieve-and-Rerank](#3-two-stage-retrieve-and-rerank)
- [Fusion \& Ranking Mechanisms (With Examples)](#fusion--ranking-mechanisms-with-examples)
  - [1. Reciprocal Rank Fusion (RRF)](#1-reciprocal-rank-fusion-rrf-1)
  - [2. Linear / Score-Based Combination](#2-linear--score-based-combination-1)
  - [3. Two-Stage Retrieve-and-Rerank](#3-two-stage-retrieve-and-rerank-1)
- [End-to-End Hybrid RAG Pipeline](#end-to-end-hybrid-rag-pipeline)
- [Practical Design \& Tuning](#practical-design--tuning)
- [Evaluation \& Failure Modes](#evaluation--failure-modes)


## Overview

**Hybrid search** in Retrieval-Augmented Generation (RAG) combines **lexical (sparse) retrieval** and **semantic (dense) retrieval**—and often a **re-ranking stage**—to retrieve documents that satisfy both exact term matching and conceptual meaning.

Pure dense vector search struggles with exact identifiers (SKUs, error codes, legal citations, rare acronyms) and out-of-distribution phrasing, while pure lexical search (like BM25) misses synonyms, paraphrases, and multilingual semantics. Hybrid search hedges both failure modes before passing context to the generator.

---

## Core Retrieval Paradigms

| Dimension | Lexical / Sparse | Dense / Semantic |
| --- | --- | --- |
| **Representation** | Bag-of-words / n-grams / learned sparse tokens (e.g., BM25, SPLADE) | Continuous embeddings (bi-encoders) |
| **Strengths** | Exact matches, IDs, rare terms, low latency, interpretable | Synonyms, paraphrases, conceptual similarity, cross-lingual queries |
| **Failure Modes** | Vocabulary mismatch, no semantic generalization | Entity/code blindness, embedding drift on niche jargon |
| **Index Cost** | Inverted index (compact, fast updates) | HNSW / IVF vector index (higher RAM, rebuild/tuning overhead) |

---

## Fusion & Ranking Mechanisms

### 1. Reciprocal Rank Fusion (RRF)

RRF merges ranked lists without requiring score calibration across retrievers (which is critical because BM25 scores and cosine similarities live on incompatible scales):

$$\text{RRF}(d) = \sum_{r \in \mathcal{R}} \frac{w_r}{c + \text{rank}_r(d)}$$

* $w_r$: optional retriever weight (defaults to equal weights).
* $c$: rank smoothing constant (commonly **60**), controlling how sharply top ranks dominate over lower ranks.
* Deduplication typically keys on a canonical document/chunk ID or metadata key (falling back to content hash/text).


### 2. Linear / Score-Based Combination

Computes a weighted sum of normalized scores (e.g., min-max or z-score normalization). More sensitive to score distributions and outlier chunks than RRF, though sometimes useful when retrievers expose calibrated probabilities.

### 3. Two-Stage Retrieve-and-Rerank

A common production pattern treats hybrid search as the **recall** stage (`top_k` = 30–100), then applies a **cross-encoder reranker** or LLM-as-reranker to optimize **precision** for the final `top_n` (e.g., 4–8) chunks sent to the LLM.

---

## Fusion & Ranking Mechanisms (With Examples)

Assume a query `Q = "ERR-4092 timeout when rotating session token"` over a corpus where each retriever returns ranked candidates (rank `1` = best).

### 1. Reciprocal Rank Fusion (RRF)

RRF combines ordinal ranks rather than raw scores, so it is immune to scale mismatches between BM25 and cosine similarity:

$$\text{RRF}(d) = \sum_{r \in \mathcal{R}} \frac{w_r}{c + \text{rank}_r(d)}$$

* **Setup:** `c = 60`, equal weights `w_r = 1.0`.
* **Lexical (BM25):** `[doc_A (rank 1), doc_B (rank 2), doc_C (rank 3)]`
* **Dense (Vector):** `[doc_D (rank 1), doc_A (rank 2), doc_E (rank 3)]`


* **Calculation:**
* `doc_A`: `1/(60+1) + 1/(60+2) = 0.01639 + 0.01613 = 0.03252`
* `doc_D`: `1/(60+1) = 0.01639`
* `doc_B`: `1/(60+2) = 0.01613`


* **Result:** `doc_A` wins because both retrievers agree on it, even though neither placed it #1.

### 2. Linear / Score-Based Combination

Computes a weighted sum of *normalized* scores (for example, min-max scaling to `[0, 1]` within each retriever's candidate set) before merging:

$$\text{Score}(d) = \sum_{r \in \mathcal{R}} w_r \cdot \hat{s}_r(d)$$

* **Setup:** Weights `0.6` lexical (exact error code matters) and `0.4` dense.
* **Lexical raw → min-max:** `doc_A` (18.4 → `1.00`), `doc_B` (9.2 → `0.00`).
* **Dense raw → min-max:** `doc_D` (0.91 → `1.00`), `doc_A` (0.76 → `0.40`).


* **Calculation:**
* `doc_A`: `0.6 * 1.00 + 0.4 * 0.40 = 0.84`
* `doc_D`: `0.6 * 0.00 + 0.4 * 1.00 = 0.40`


* **Result:** `doc_A` ranks first, though a single outlier score in a small `top_k` pool can distort min-max bounds.

### 3. Two-Stage Retrieve-and-Rerank

Uses hybrid fusion (RRF or weighted) as a high-recall funnel (`top_k = 50`), then scores `(query, chunk)` pairs jointly with a **cross-encoder** (or LLM reranker) to pick the final `top_n` (e.g., 4–8).

* **Stage 1 (Fusion):** `doc_X` (runbook snippet mentioning `409` and `refresh`) lands at rank #7, while `doc_Y` (generic auth overview) lands at rank #2 because of high embedding overlap.
* **Stage 2 (Cross-Encoder):** Jointly reads `Q` and each candidate:
* `doc_X` → `0.94` (explicitly documents `ERR-4092` token rotation race condition)
* `doc_Y` → `0.31` (background only)


* **Result:** Final context orders `doc_X` first, trading extra reranker latency for sharper precision.
  
## End-to-End Hybrid RAG Pipeline

1. **Normalize and chunk documents:**
Preserve structural boundaries (headings, tables, code blocks) and attach deterministic IDs plus filterable metadata (tenant, ACLs, source, version).


2. **Build dual indexes:**
Populate an inverted/sparse index (BM25 or SPLADE) and a dense vector index from the same chunk IDs so deduplication and metadata filtering stay aligned.


3. **Query in parallel with pre-filtering:**
Execute sparse and dense lookups concurrently using shared metadata/security filters so unauthorized documents never enter fusion.


4. **Fuse and deduplicate candidates:**
Combine rankings via RRF (or weighted fusion), resolve duplicates by `doc_id` / `chunk_id`, and retain a wider candidate pool than the final context window.


5. **Rerank and assemble context:**
Score fused candidates with a cross-encoder, apply diversity/redundancy controls (e.g., MMR or parent-document expansion), and format citations for generation.


---

## Practical Design & Tuning

* **Chunking & IDs:** Always assign stable chunk IDs and metadata keys (`id_key`) so fusion does not treat identical passages with minor formatting differences as separate winners.
* **Weights & `c`:** Start with equal weights and `c = 60`. Tilt weights toward lexical for code/catalog/compliance lookups; tilt toward dense for open-ended synthesis.
* **Query transformations:** Pair hybrid search with query expansion (synonyms, HyDE, multi-query) cautiously—expansion helps dense recall but can inject noise into BM25 unless executed as separate sub-queries and fused.
* **Security & tenancy:** Enforce ACL/tenant filters inside *both* retrievers before fusion; post-filtering after `top_k` silently starves recall.
* **Latency budgets:** Run sparse and dense retrieval asynchronously (`ainvoke` / parallel futures), and cap reranker input counts to protect p95/p99 latency.

---

## Evaluation & Failure Modes

* **Metrics to track:**
* Retrieval: **Recall@K**, **MRR**, **nDCG@K** (measured separately for exact-match vs. semantic query slices).
* End-to-end RAG: groundedness/faithfulness, citation accuracy, context precision.


* **Common pitfalls:**
* *Score-scale bugs:* Mixing raw BM25 and cosine scores without normalization or RRF.
* *Stale dual indexes:* Updating vectors without re-indexing lexical fields (or vice versa).
* *Over-indexing boilerplate:* Headers, footers, and repeated disclaimers inflating TF-IDF/BM25 matches.


