# PDF RAG Assistant

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about a PDF document.

## Features

- Extracts text from PDF
- Splits text into chunks
- Generates embeddings using all-MiniLM-L6-v2
- Stores embeddings in FAISS
- Retrieves relevant chunks
- Uses Gemma 3 via Ollama for answering questions

## Tech Stack

- Python
- Sentence Transformers
- FAISS
- Ollama
- Gemma 3

## Workflow

PDF → Chunks → Embeddings → FAISS → Retrieval → LLM Response

## Run

```bash
pip install -r requirements.txt
python app.py
```