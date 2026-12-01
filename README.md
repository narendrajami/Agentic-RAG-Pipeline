<<<<<<< HEAD
# Agentic RAG Pipeline

An Agentic Retrieval-Augmented Generation (RAG) pipeline built using Python, LangGraph, LangChain, Google Gemini, and FAISS. The system uses conditional routing to determine whether a query requires knowledge-base retrieval or can be answered directly by an LLM.

## Tech Stack

- **Python**
- **LangGraph** – Workflow orchestration and conditional routing
- **LangChain** – LLM and embedding integration
- **Google Gemini 3.5 Flash-Lite** – Answer generation
- **Gemini Embeddings** – Document vectorization
- **FAISS** – Vector storage and similarity search

## Architecture

![Agentic RAG Pipeline Workflow](images/agentic-rag-workflow.png)

## How It Works

1. **Query Processing:** The user submits a question to the pipeline.
2. **Decision Node:** LangGraph determines whether the query requires knowledge-base retrieval.
3. **Retrieval:** If retrieval is required, Gemini embeddings and FAISS are used to perform semantic search and retrieve relevant documents.
4. **Answer Generation:** Retrieved documents are provided as context to Gemini to generate a response. Queries that do not require retrieval are sent directly to the LLM.
5. **State Management:** LangGraph maintains the query, retrieved documents, generated response, and routing decision throughout the workflow.

## Project Goals

- Explore Agentic AI workflows using LangGraph.
- Implement semantic document retrieval using embeddings and FAISS.
- Build conditional routing between retrieval and direct LLM generation.
- Understand state management in multi-step LLM applications.

## Author

**Jami Narendra**

=======
