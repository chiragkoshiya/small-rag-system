# 📚 Small RAG System

> A lightweight Retrieval-Augmented Generation (RAG) pipeline that lets you chat with your own PDF documents using AI — powered by Qdrant vector database and Google Gemini / OpenAI.

---

## 🔍 Overview

**Small RAG System** is a minimal yet powerful RAG (Retrieval-Augmented Generation) application that allows you to:

- Ingest PDF documents into a Qdrant vector store
- Ask natural-language questions about your documents
- Get AI-generated answers grounded in your actual document content
- Interact via a clean chat UI (Streamlit / Gradio)

This project demonstrates the full RAG pipeline — from document ingestion to semantic search to LLM-powered answer generation.

---

## ✨ Features

- 📄 **PDF Ingestion** — Parse and chunk PDF documents automatically
- 🔢 **Vector Embeddings** — Embed document chunks into Qdrant vector database
- 🔍 **Semantic Search** — Find the most relevant document sections for any query
- 🤖 **Dual LLM Support** — Works with both **OpenAI GPT** and **Google Gemini**
- 💬 **Chat UI** — Interactive chat interface with document loader support
- 🐳 **Docker Support** — Qdrant runs via Docker Compose (zero config)
- 🧪 **Test Scripts** — Built-in search test and Qdrant health check utilities

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.10+ |
| Vector Database | Qdrant (via Docker) |
| LLM (Option 1) | OpenAI GPT (gpt-3.5-turbo / gpt-4) |
| LLM (Option 2) | Google Gemini API |
| PDF Parsing | PyMuPDF / pdfplumber |
| Embeddings | OpenAI Embeddings / Sentence Transformers |
| Chat UI | Streamlit / Gradio |
| Containerization | Docker Compose |

---

## 📁 Project Structure

```
Small RAG System/
├── chat_rag_ui.py              # Chat UI — basic version
├── chat_rag_ui_loader_add.py   # Chat UI — with document loader
├── ingest_pdf.py               # PDF parsing and chunking
├── ingest_qdrant.py            # Vector embedding & Qdrant ingestion
├── rag_answer.py               # RAG pipeline using OpenAI
├── rag_answer_gemini.py        # RAG pipeline using Google Gemini
├── check_qdrant.py             # Qdrant health check utility
├── search_test.py              # Semantic search test script
├── docker-compose.yml          # Qdrant Docker configuration
├── .env                        # Environment variables (not committed)
├── doc/                        # Sample PDF documents
│   └── php_cookbook.pdf
└── Test/                       # Test scripts / experiments
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.10+
- Docker & Docker Compose
- OpenAI API Key **or** Google Gemini API Key

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/small-rag-system.git
cd small-rag-system

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start Qdrant vector database
docker-compose up -d

# 5. Copy and configure environment variables
cp .env.example .env
# Edit .env with your API keys
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
# OpenAI (Option 1)
OPENAI_API_KEY=your_openai_api_key_here

# Google Gemini (Option 2)
GEMINI_API_KEY=your_gemini_api_key_here

# Qdrant Configuration
QDRANT_HOST=localhost
QDRANT_PORT=6333
QDRANT_COLLECTION_NAME=my_documents

# Embedding Model
EMBEDDING_MODEL=text-embedding-ada-002
```

---

## 🐳 Qdrant Setup (Docker)

```bash
# Start Qdrant
docker-compose up -d

# Verify Qdrant is running
python check_qdrant.py

# Qdrant Dashboard: http://localhost:6333/dashboard
```

---

## 🚀 Running Locally

### Step 1: Ingest your PDF documents

```bash
# Ingest a PDF into Qdrant
python ingest_pdf.py --file doc/php_cookbook.pdf

# Or use the Qdrant-specific ingestion script
python ingest_qdrant.py
```

### Step 2: Test semantic search

```bash
python search_test.py
```

### Step 3: Launch the Chat UI

```bash
# Basic chat UI
python chat_rag_ui.py

# Chat UI with document upload support
python chat_rag_ui_loader_add.py
```

### Step 4: Get AI answers (CLI mode)

```bash
# Using OpenAI
python rag_answer.py --query "What is dependency injection?"

# Using Google Gemini
python rag_answer_gemini.py --query "Explain PHP namespaces"
```

---

## 🔄 How It Works

```
PDF Document
     │
     ▼
[ingest_pdf.py]  ──► Text Chunks
     │
     ▼
[ingest_qdrant.py] ──► Embeddings ──► Qdrant Vector DB
                                            │
User Query ─────────────────────────────────┘
     │                                      │
     ▼                                      ▼
[Embed Query]                      [Semantic Search]
     │                                      │
     └──────────────► Top-K Chunks ─────────┘
                            │
                            ▼
                   [LLM: OpenAI / Gemini]
                            │
                            ▼
                     AI-Generated Answer
```

---

## 📦 Dependencies

```txt
qdrant-client
openai
google-generativeai
streamlit
gradio
pymupdf
pdfplumber
sentence-transformers
python-dotenv
langchain
tiktoken
```

> Install via: `pip install -r requirements.txt`

---

## 📸 Screenshots

> _Add screenshots of the Chat UI here_

| Chat Interface | Document Upload |
|---|---|
| ![Chat UI](screenshots/chat.png) | ![Upload](screenshots/upload.png) |

---

## 🗺️ Future Improvements

- [ ] Support for DOCX, TXT, and web URL ingestion
- [ ] Multi-collection support (multiple document sets)
- [ ] Streaming responses in the chat UI
- [ ] Conversation memory (multi-turn RAG)
- [ ] REST API endpoint (FastAPI)
- [ ] Authentication for the Chat UI
- [ ] Evaluation metrics (RAGAS / TruLens)
- [ ] Cloud deployment (Railway, Render, AWS)

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Chirag**
- GitHub: [@your-username](https://github.com/your-username)
- Email: your.email@example.com

---

> ⭐ If this project helped you, please give it a star!
