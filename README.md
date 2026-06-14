# AI-Knowledge-Assistance

## Overview

This project demonstrates an AI-powered knowledge assistant built using n8n.

Features:
- Document upload
- Chunking
- Embedding generation
- Vector database storage
- Retrieval-Augmented Generation (RAG)
- Conversational AI

## Architecture

![Upload Contract](screenshots/architecture.jpg)

## Understanding the two Workflows: Document Ingestion & Query n Retrieval

Before we dive into configuration, let's understand what this workflow does:

Step 1: Document Ingestion

Upload your contract document
The system will automatically split it into smaller chunks
Each chunk is converted into vector embeddings
These embeddings are stored in Supabase vector database for later retrieval

Step 2: Query & Retrieval (Q&A)

Submit a query about your document in Chatbox
The system searches the Supabase vector database for relevant chunks
Retrieved chunks are sent to the LLM along with your query
You receive an accurate response based on the document content

## Workflows

### Ingestion

![Upload Ingestion](screenshots/Injestion.png)

![Upload Data Chunking](screenshots/Data%20Chunking.png)

![Upload Embeddings](screenshots/Embeddings.png)


### Retrieval

![Upload Retrieval](screenshots/Retrieval.png)

![Output](screenshots/Prompt%20-%20Output.png)



## Technology Stack

- n8n
- OpenAI
- Vector Database
- React

## Setup

Import workflows from the n8n folder.
Configure API keys.
Run frontend.
________________________________________
