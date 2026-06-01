Conversational RAG Assistant
Overview

This project implements a Conversational Retrieval-Augmented Generation (RAG) Assistant capable of:

Maintaining conversation history
Understanding follow-up questions
Performing history-aware retrieval
Calling external tools when required
Routing queries between retrieval and tool execution

The assistant uses a PDF knowledge base on Deep Learning, converts the content into vector embeddings, stores them in a FAISS vector database, and retrieves relevant information based on user queries.

Features
1. Conversation Memory

The assistant stores previous interactions in chat history and uses them to understand contextual follow-up questions.

Example

User: What is Deep Learning?

User: Explain it more

The assistant understands that "it" refers to Deep Learning.

2. History-Aware Retrieval

Follow-up questions are rewritten into standalone questions before retrieval.

Example

Original Question:
Explain it more

Rewritten Question:
Previous Question: What is Deep Learning?

Current Question: Explain it more

3. Retrieval-Augmented Generation (RAG)

The assistant:

Loads PDF documents
Splits documents into chunks
Creates embeddings using HuggingFace Embeddings
Stores vectors using FAISS
Retrieves the most relevant chunks for a user query
4. Tool Calling

An external tool has been implemented:

get_current_time()

Returns the current system date and time.

Example:

User: What is the current time?

Assistant: 2026-06-01 15:30:45

5. Routing Logic

The assistant determines how to answer a query.

Knowledge-based questions → RAG Retrieval
Time-related questions → Tool Calling
Technologies Used
Python
LangChain
FAISS
HuggingFace Embeddings
PyPDFLoader
RecursiveCharacterTextSplitter
Project Structure
conversational-rag-assistant/
│
├── Conversational_RAG_Assistant.ipynb
├── tools.py
├── README.md
├── requirements.txt
├── vectorstore/
└── screenshots/
Implementation Workflow
Load PDF document
Split text into chunks
Generate embeddings
Create FAISS vector database
Retrieve relevant chunks
Maintain conversation history
Rewrite follow-up questions
Route query to:
Retrieval System
External Tool
Sample Queries
Retrieval Query

What is Deep Learning?

Follow-up Query

Explain it more

Tool Query

What is the current time?

Screenshots

The screenshots folder contains:

Retrieval-based response
Follow-up conversational response
Tool-calling response