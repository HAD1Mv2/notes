# Plan

## Steps

### 1. Create VectorDB

#### ChromaDB

Create ChromaDB server using docker. First create folder `/chromadb` in repo, then run

``` bash
docker run -v ./chroma-data:/data -p 8000:8000 chromadb/chroma
```

### 2. Indexing Document

1. Create Document (docs sample: wiki page about Bandung city).
2. Create chunking, get embedding and ingesting scrips to Chromadb.
3. embedding model `multilingual-e5-small`.

### 3. Retrieval

### 4. Generation

1. LLM deployment using Ollama
2. LLM model options: Qwen 2.5 3b instruct, Qwen3 1.7b 
 
## Depedency

``` bash
uv pip install chromadbß
```

## Suggested Initial Configuration

For first experiment, I'd start with:

| Component | Configuration |
| --- | --- |
| Embedding model | multilingual-e5-small |
| Embedding dimensions | 384 |
| Article chunk size | 1,000 characters |
| Article overlap | 200 characters |
| Table chunk size | 1,200 characters |
| Table overlap | 0, repeat headers |
| Embedding batch size | 32 |
| Retrieval top-k | 5 |
| Vector database | ChromaDB |
| Similarity metric | Cosine |

These are initial experimental settings, not necessarily optimal settings.