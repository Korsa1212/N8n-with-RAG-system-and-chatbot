# N8n-with-RAG-system-and-chatbot
A production-ready RAG pipeline built with n8n, Pinecone, Ollama, and Groq. Automatically ingests documents from Google Drive, stores vector embeddings in Pinecone, and answers questions via an AI chatbot.
echo "# RAG Pipeline with n8n + Pinecone + Groq

A fully automated Retrieval Augmented Generation (RAG) system that turns your Google Drive documents into a queryable AI knowledge base.

## What it does
- Watches a Google Drive folder for new documents
- Splits documents into chunks and generates embeddings via Ollama
- Stores vectors in Pinecone for semantic search
- Answers questions using Groq (llama-3.3-70b-versatile)
- Chat interface that responds ONLY based on your documents

## Stack
- Automation: n8n
- Embeddings: Ollama (nomic-embed-text)
- Vector DB: Pinecone
- LLM: Groq (llama-3.3-70b-versatile)
- Document Source: Google Drive

## Setup
1. Import workflow from workflows/rag-complete-workflow.json into n8n
2. Configure credentials: Google Drive, Pinecone, Ollama, Groq
3. Create Pinecone index with 768 dimensions
4. Pull Ollama model: ollama pull nomic-embed-text
5. Upload a document to your Google Drive folder
6. Start chatting!" > README.md