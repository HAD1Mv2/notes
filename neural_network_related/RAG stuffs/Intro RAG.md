- [RAG (Retrieval-Augmented Generation) Master Notes](#rag-retrieval-augmented-generation-master-notes)
  - [RAG Overview](#rag-overview)
  - [Indexing](#indexing)
  - [Retrieval](#retrieval)
  - [Generation](#generation)


# RAG (Retrieval-Augmented Generation) Master Notes

## RAG Overview

* **What is RAG?** RAG is a technique that combines the broad general knowledge and generative power of Large Language Models (LLMs) with external, private, or domain-specific data sources that the model has never seen during pre-training.
* **The Motivation:**
  * Most valuable world data is private (personal documents, corporate databases) rather than publicly available internet text.
  * While pre-training scales to trillions of tokens, LLMs cannot natively know private or frequently changing information.
  * Although context windows have expanded dramatically (from a few thousand tokens to over a million tokens), RAG remains critical for cost-effectively and accurately grounding responses in specific, external sources.


* **Core Pipeline Structure:** Standard RAG breaks down into three foundational steps:
  1. **Indexing:** Structuring external documents into a searchable database.
  2. **Retrieval:** Fetching relevant context based on a user's query.
  3. **Generation:** Stuffing retrieved context into an LLM prompt to synthesize an accurate, grounded answer.



---

## Indexing

* **Objective:** Prepare external documents so they can be efficiently searched and matched against user inputs.
* **The Indexing Workflow:**
  1. **Document Loading:** Ingesting files (PDFs, web pages, enterprise databases).
  2. **Splitting / Chunking:** Breaking long documents into smaller segments because embedding models and LLMs have finite context windows (e.g., 512 to 8,000+ tokens).
  3. **Embedding:** Compressing text chunks into a numerical representation (vectors) that capture semantic meaning.


* **Types of Vector Representations:**
  * **Sparse Vectors:** Traditional statistical approaches (like TF-IDF or BM25) mapping term frequencies across a large vocabulary.
  * **Dense / Machine-Learned Embeddings:** Compact, fixed-length numerical vectors (e.g., OpenAI text-embedding-ada-002 outputting 1536-dimensional vectors) that allow semantic similarity comparisons via metrics like **cosine similarity**.

  * **Storage:** Storing these vector embeddings inside a **Vector Store** alongside links back to the original source text chunks.

---

## Retrieval

* **Objective:** Given an input user question, fish out the document splits or chunks most relevant to answering it.
* **Under the Hood (Vector Space Search):**
  * Both the documents and the incoming user question are converted into vectors residing in the same high-dimensional embedding space.
  * Because semantic meaning determines location in this space, documents with similar concepts cluster together near the question vector.


* **Key Mechanics & Parameters:**
  * **$K$ (Nearest Neighbors):** A vital configuration parameter specifying how many nearby chunks to retrieve (e.g., $K=1$ or $K=3$).
  * **Similarity Search:** Performing a $K$-nearest neighbor ($KNN$) local neighborhood search around the question vector to pull the top matching content chunks.
  * **Tooling:** Vector databases and frameworks (such as [LangChain](https://www.langchain.com/)) abstract these lookups via retriever interfaces (e.g., `.get_relevant_documents()`).



---

## Generation

* **Objective:** Take the retrieved document chunks, combine them with the user's question inside a prompt template, and feed them to an LLM to generate a factual answer.
* **The Generation Workflow:**
  1. **Context Stuffing:** Injected text chunks are slotted into placeholders (e.g., a `context` key) inside a prompt template alongside the user's `question`.
  2. **Prompt Templates & LCEL:** Using framework tools like **LangChain Expression Language (LCEL)** to seamlessly compose prompts, retrievers, LLM chat models, and string parsers into unified execution chains (`invoke`, `stream`).
  3. **Traceability & Debugging:** Tools like **LangSmith** allow developers to inspect intermediate states—tracking exactly which documents were retrieved, how the prompt looked, and whether the final output is properly grounded in the context (helping mitigate hallucinations).
