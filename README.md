# LangChain-RAG-Tutorial

## Project Architecture and Components

## Project Context

This project demonstrates how to build a Retrieval-Augmented Generation (RAG) system using LangChain and Google Gemini models. Instead of relying solely on a language model’s internal knowledge, the system retrieves relevant information from external documentation (LangChain’s official docs), converts it into vector embeddings, stores it in a vector database (Chroma), and then uses that retrieved context to generate grounded, accurate responses. The goal is to show how modern LLM applications can combine retrieval and generation to reduce hallucinations, improve factual accuracy, and create scalable AI-powered question-answering systems.

### Overview

This project implements a Retrieval-Augmented Generation (RAG) system using:

- LangChain for orchestration  
- Google Gemini models for LLM and embeddings  
- Chroma as the vector database  
- Web documentation as the knowledge source  

The system retrieves relevant information from external documents and uses a Large Language Model (LLM) to generate grounded answers.

---

## Architecture

```
User Query
     ↓
Retriever (Vector Search)
     ↓
Relevant Chunks
     ↓
LLM (Gemini)
     ↓
Final Answer
```

---

## Components Explained

### 1. Document Loader
- **Tool:** `WebBaseLoader`
- **Purpose:** Extracts content from a documentation webpage.
- **Why:** Provides external knowledge for the RAG system.

---

### 2. Text Splitter
- **Tool:** `RecursiveCharacterTextSplitter`
- **Purpose:** Breaks large documents into smaller chunks.
- **Why:** 
  - LLMs have token limits.
  - Improves retrieval accuracy.
  - Adds chunk overlap to preserve context.

---

### 3. Embedding Model
- **Model:** `gemini-embedding-001`
- **Purpose:** Converts text into numerical vectors.
- **Why:** Enables semantic similarity search instead of keyword search.

---

### 4. Vector Store
- **Tool:** `Chroma`
- **Purpose:** Stores embeddings and enables similarity-based retrieval.
- **Why:** 
  - Lightweight and local.
  - No external database setup required.
  - Efficient semantic search.

---

### 5. Language Model (LLM)
- **Model:** `gemini-2.5-flash-lite`
- **Purpose:** Generates natural language responses.
- **Why:** 
  - Fast and cost-efficient.
  - Suitable for RAG workflows.
  - Low temperature for factual responses.

---

### 6. RetrievalQA Chain
- **Tool:** `RetrievalQA`
- **Purpose:** Connects retriever and LLM.
- **Why:** Automates the RAG workflow:
  1. Retrieve relevant documents
  2. Inject context into the prompt
  3. Generate a grounded response

---

# Installation and Execution Guide

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <repository-folder>
```
--- 

## 2. Install Dependencies

```bash
pip install langchain \
            langchain-classic \
            langchain-text-splitters \
            langchain-community \
            langchain-openai \
            langchain-google-genai \
            bs4 \
            chromadb \
            python-dotenv
```

---


## 3. Run the Notebook or Script

Then open the notebook and run all cells.

## Technologies Used

- **LangChain** – Framework for orchestrating LLM applications and building the RAG pipeline.
- **Google Gemini (via langchain-google-genai)** – Provides the Large Language Model (`gemini-2.5-flash-lite`) and embedding model (`gemini-embedding-001`).
- **ChromaDB** – Lightweight vector database for storing embeddings and performing similarity search.
- **BeautifulSoup (bs4)** – Parses and extracts text content from web pages.
- **Python-dotenv** – Manages environment variables securely (API keys).
- **Python 3.x** – Core programming language used for the implementation.
- **Jupyter Notebook (optional)** – Interactive environment for running and testing the pipeline.

Structure:

```
C:.
│   .env
│   .gitignore
│   langchain_rag_tutorial.ipynb
│   README.md
```