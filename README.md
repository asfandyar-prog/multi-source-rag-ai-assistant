🧠 Multi-Source Retrieval-Augmented Generation (RAG) System
🚀 Overview

This project implements a Multi-Source Retrieval-Augmented Generation (RAG) pipeline using:

Sentence Transformers for embeddings

ChromaDB for vector storage

Cosine similarity for semantic search

Custom retriever logic with threshold filtering

The system retrieves the most semantically relevant documents from a vector database and prepares them for downstream LLM generation.

🏗️ Architecture
User Query
     ↓
Embedding Model (all-MiniLM-L6-v2)
     ↓
Vector Database (ChromaDB)
     ↓
Similarity Ranking
     ↓
Filtered Top-K Documents
     ↓
LLM (Optional next step)
📦 Tech Stack

Python 3.10+

sentence-transformers

chromadb

numpy

scikit-learn

Embedding Model Used:

all-MiniLM-L6-v2
🧩 Project Structure
.
├── Embeddings class
├── VectorStore class
├── RetrieverAugmentedGeneration class
└── main pipeline
🔍 Core Components
1️⃣ Embeddings Class

Responsible for:

Loading SentenceTransformer model

Converting text into vector embeddings

emb = Embeddings()
embeddings = emb.get_embeddings(["Sample text"])
2️⃣ VectorStore

Responsible for:

Storing embeddings in ChromaDB

Querying nearest vectors

Managing document metadata

3️⃣ RetrieverAugmentedGeneration

Responsible for:

Embedding user query

Retrieving top-K relevant documents

Applying similarity threshold filtering

Ranking results

rag = RetrieverAugmentedGeneration(vectorstore, embeddings)
results = rag.retrieve("What is the drawback of transformer?")
⚙️ Retrieval Logic

For each query:

Convert query to embedding

Query Chroma collection

Retrieve:

document IDs

distances

documents

metadata

Convert distance → similarity:

similarity = 1.0 - distance

Filter using threshold

Return ranked results

📊 Output Format

Each retrieved document contains:

{
  "id": "...",
  "documents": "...",
  "metadata": {...},
  "similarity_score": 0.87,
  "distance": 0.13,
  "rank": 1
}
🧠 Why RAG?

RAG combines:

Information Retrieval

Embeddings

Large Language Models

Benefits:

Reduces hallucination

Improves factual accuracy

Enables domain-specific QA

Works with private datasets

🛠️ How to Run
1️⃣ Install dependencies
pip install sentence-transformers chromadb numpy scikit-learn
2️⃣ Initialize components
emb = Embeddings()
vs = VectorStore()
rag = RetrieverAugmentedGeneration(vs, emb)
3️⃣ Run a query
results = rag.retrieve("What is the drawback of transformers?")
print(results)
🧪 Example Use Cases

Research paper retrieval

Company internal knowledge base

Chatbot with private documents

Multi-document QA system

📈 Future Improvements

Add reranking model

Add hybrid search (BM25 + embeddings)

Add LLM generation step

Add streaming responses

Add evaluation metrics (Recall@K)

🎯 Learning Outcomes

This project demonstrates:

Understanding of embedding models

Vector similarity search

ChromaDB usage

Object-Oriented design in ML pipelines

Debugging class vs instance issues

Building a modular RAG architecture

👨‍💻 Author

Asfand Yar
BSc Computer Science 
Machine Learning & AI 
