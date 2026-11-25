# Langchain Functions

## The **`RecursiveCharacterTextSplitter`**

The **`RecursiveCharacterTextSplitter`** is the recommended text splitter in LangChain for handling general text. Its primary job is to break down large documents into smaller, manageable chunks (splits) that fit within the context windows of embedding models and LLMs, while **keeping semantically related text (paragraphs, sentences, and words) together for as long as possible**.

---

### How It Works

Instead of blindly cutting text at arbitrary character counts (which might slice a sentence or word in half), it uses a hierarchical list of separators: `["\n\n", "\n", " ", ""]`.

1. It first tries to split the text using the largest separator (double newlines, `\n\n`, which usually represents **paragraphs**).
2. If the resulting chunks are still too large, it moves to the next separator (`\n`, representing **lines** or sentences).
3. If those are still too big, it tries **spaces** (` `), and finally **individual characters** (`""`) as a last resort.

---

### Illustrated Example

Imagine you have a long, continuous block of text that you want to split into chunks with a maximum size (`chunk_size`) of **35 characters** and an overlap (`chunk_overlap`) of **10 characters**.

#### Input Text:

```text
Hello world! RAG makes LLMs smarter. It connects them to private data sources.

```

#### Step-by-Step Splitting Process:

1. **Attempt 1: Split by Paragraphs (`\n\n`)**
   * The text doesn't contain `\n\n`, so it moves to the next separator.


2. **Attempt 2: Split by Sentences / Newlines (`\n`)**
   * No single newlines are present, so it moves down the hierarchy.


3. **Attempt 3: Split by Spaces (` `)**
   * It starts measuring word by word until it approaches the 35-character limit.



   * **Chunk 1 Creation:**
     * Words accumulated: `"Hello world! RAG makes"` (23 characters)
     * Adding the next word (`"LLMs"`) would push it over 35 characters, so the splitter makes a cut right before it.
     * **Resulting Chunk 1:** `Hello world! RAG makes`


   * **Chunk 2 Creation (with overlap):**
     * The splitter steps backward to incorporate some context overlap (e.g., aiming for about 10 characters of overlap).
     * It starts the next chunk using the tail end of Chunk 1 plus the subsequent words: `"RAG makes LLMs smarter."` (24 characters)
     * Adding the next section (`" It connects..."`) exceeds the limit, so it cuts there.
     * **Resulting Chunk 2:** `RAG makes LLMs smarter.`


   * **Chunk 3 Creation:**
     * It continues the process for the remainder of the text: `" It connects them to private data sources."`



---

### Python Code Example

Here is how you implement it in code using [LangChain](https://www.langchain.com/):

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

# Sample long text
text = "Hello world! RAG makes LLMs smarter. It connects them to private data sources."

# Initialize the text splitter
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=35,
    chunk_overlap=10,
    length_function=len,
)

# Split the text into documents/chunks
chunks = text_splitter.create_documents([text])

for i, chunk in enumerate(chunks):
    print(f"Chunk {i+1}: {chunk.page_content}")

```

### Why use it over basic splitting?

By stepping down separators progressively (`\n\n` $\rightarrow$ `\n` $\rightarrow$ ` ` $\rightarrow$ `""`), `RecursiveCharacterTextSplitter` ensures that you rarely break apart a cohesive sentence or word unless absolutely necessary, preserving the semantic integrity required for accurate embeddings.