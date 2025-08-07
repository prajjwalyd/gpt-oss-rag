# Weaviate + GPT OSS RAG using Ollama

## Setup

### Step 1: Run Ollama Models

> If you don't have ollama installed, install it from [here](https://ollama.com/)

Generative:
```bash

ollama run gpt-oss:20b
```

Embedding:
```bash

ollama pull snowflake-arctic-embed2
```

### Step 2: Run Weaviate

```bash
docker compose up -d
```

### Step 3: Run the Example Notebook

Install Weaviate Client:
```bash
pip install weaviate-client
```

Run the notebook: `gpt-oss-rag.ipynb`
