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