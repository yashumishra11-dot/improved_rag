# ShopKart RAG Policy Assistant

This repository contains a Retrieval-Augmented Generation (RAG) pipeline for a ShopKart customer support policy assistant.

The main script is `code1.py`, which:
- loads policy documents from `policy_documents/`
- chunks and indexes them into a local Chroma vector store
- embeds queries using a SentenceTransformers BGE model
- retrieves relevant policy excerpts
- generates grounded answers via the Groq hosted LLM API
- compares a baseline prompt against an improved strict grounding and metadata-filtered prompt

## Files

- `code1.py` - main RAG pipeline script
- `policy_documents/` - sample policy documents used as the knowledge base
- `chroma_store/` - local Chroma persistence store created when the script runs
- `.env.example` - example environment file for the Groq API key

## Requirements

- Python 3.10+ (recommended)
- `chromadb`
- `sentence_transformers`
- `groq`
- `python-dotenv`
- `pypdf`

Install dependencies with pip:

```bash
pip install chromadb sentence-transformers groq python-dotenv pypdf
```

## Setup

1. Copy `.env.example` to `.env` in the `improved_rag/` folder.
2. Add your Groq API key:

```env
GROQ_API_KEY=your_key_here
```

3. Confirm the policy documents are present in `policy_documents/`.

## Run

From the `improved_rag/` folder, execute:

```bash
python code1.py
```

The script will:
- build or update the Chroma knowledge base from the policy files
- run baseline and improved query experiments
- print retrieved chunks and generated answers for each test query

## How it works

1. `load_all_policy_documents()` loads `.txt` and `.pdf` files and cleans the text.
2. `chunk_text()` splits content into overlapping word chunks.
3. `index_policy_chunks()` embeds chunks with the BGE model and stores them in Chroma.
4. `retrieve_policy_chunks()` / `retrieve_filtered()` fetch relevant chunks for a query.
5. `generate_grounded_answer()` and `generate_strict_answer()` prompt the Groq LLM using retrieved evidence.
6. `run_queries()` evaluates test questions in both baseline and improved configurations.

## Notes

- The script expects `GROQ_API_KEY` in the environment.
- The Chroma store is persisted under `chroma_store/`.
- `code1.py` includes explicit refusal handling to avoid hallucination when the policy excerpts are insufficient.

## License

Add a license file if you want to share this project publicly.
