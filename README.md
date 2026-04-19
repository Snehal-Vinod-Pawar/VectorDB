# VectorDB with RAG (C++ + Ollama)

## 🚀 Features
- Vector Database from scratch
- HNSW, KD-Tree, Brute Force search
- Cosine, Euclidean, Manhattan distance
- Document search (RAG pipeline)
- Ollama integration (LLM + embeddings)

## 🧠 Tech Stack
- C++
- HNSW Algorithm
- KD Tree
- Ollama (LLM + embeddings)
- HTTP Server

## ⚙️ Setup

### 1. Install dependencies
- Git
- MSYS2 (g++)
- Ollama

### 2. Run Ollama
- ollama serve
- ollama pull nomic-embed-text
- ollama pull llama3.2


### 3. Compile
- g++ -std=c++17 -O2 main.cpp -o db -lws2_32


### 4. Run
- ./db


### 5. Open
- http://localhost:8080


## 📌 Features Implemented
- Insert vectors
- Search vectors
- Delete vectors
- Document-based QA (RAG)

## 🎯 Future Improvements
- Convert to Java/Spring Boot
- Add authentication
- Improve UI