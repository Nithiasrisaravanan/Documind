# 🧠 DocuMind — RAG-Powered Document Q&A System

A full stack Retrieval-Augmented Generation (RAG) system. Upload a PDF or paste text, and ask natural language questions — DocuMind retrieves the most relevant chunks and generates precise answers.

---

## 🏗️ Architecture

```
User Question
     │
     ▼
[FastAPI Backend]
     │
     ├─ 1. Ingest → Extract text (PDF/TXT)
     ├─ 2. Chunk  → Sentence-aware chunking with overlap
     ├─ 3. Embed  → OpenAI text-embedding-3-small (real) or mock vectors
     ├─ 4. Index  → FAISS (IndexFlatIP) or NumPy cosine fallback
     ├─ 5. Retrieve → Top-K semantic search
     └─ 6. Generate → GPT-3.5-turbo (real) or keyword-matched mock answer
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 📄 PDF & TXT Upload | Drag-and-drop or click to upload |
| 📝 Paste Text | Directly paste document content |
| 🔵 Mock Mode | No API key needed — deterministic embeddings + keyword answers |
| 🟢 Real Mode | OpenAI embeddings + GPT-3.5-turbo answers |
| ✂️ Smart Chunking | Sentence-aware chunking with configurable overlap |
| 🗂️ FAISS Indexing | Inner-product FAISS index with NumPy fallback |
| 🔍 Semantic Retrieval | Top-K chunk retrieval with similarity scores |
| ⚡ Query Cache | MD5-keyed in-memory cache — instant repeated queries |
| 📊 Pipeline Visualizer | Live step-by-step pipeline progress in the UI |
| 📚 Document Manager | List, query, and delete ingested documents |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Axios |
| Backend | Python, FastAPI, async/await |
| Embeddings | OpenAI text-embedding-3-small / Mock |
| Vector Store | FAISS (IndexFlatIP) / NumPy fallback |
| Generation | OpenAI GPT-3.5-turbo / Mock templates |
| PDF Parsing | pdfplumber |
| Caching | In-memory dict (MD5-keyed) |
| Database | In-memory document store |

---

## 🚀 Getting Started

### 1. Clone
```bash
git clone https://github.com/Nithiasrisaravanan/DocuMind.git
cd DocuMind
```

### 2. Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

API docs: `http://localhost:8000/docs`

### 3. Frontend
```bash
cd frontend
npm install
npm start
```

App: `http://localhost:3000`

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/ingest/file` | Upload PDF or TXT |
| POST | `/ingest/text` | Ingest pasted text |
| POST | `/query` | RAG query |
| GET | `/documents` | List all documents |
| GET | `/documents/{id}/chunks` | View chunks |
| DELETE | `/documents/{id}` | Delete document |
| DELETE | `/cache/clear` | Clear query cache |
| GET | `/health` | System status |

---

## 🔵 Mock vs 🟢 Real Mode

**Mock Mode** (no API key):
- Embeddings: Deterministic character-frequency vectors
- Retrieval: NumPy cosine similarity
- Generation: Keyword-matched template answers

**Real Mode** (OpenAI API key):
- Embeddings: `text-embedding-3-small`
- Retrieval: FAISS `IndexFlatIP`
- Generation: `gpt-3.5-turbo`

---

## 👩‍💻 Author

**Nithiasri S** — [LinkedIn](https://www.linkedin.com/in/nithiasrisaravanan) · [GitHub](https://github.com/Nithiasrisaravanan)

---

## 📄 License

MIT
