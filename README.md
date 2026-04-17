# 📚 Aletheia AI: Autonomous Knowledge Intelligence System

![Banner](https://socialify.git.ci/your-username/aletheia-ai/image?description=An%20Agentic%20RAG%20pipeline%20for%20verifiable%2C%20hallucination-free%20knowledge%20management.&font=Inter&name=1&owner=1&pattern=Circuit%20Board&theme=Dark)

**Aletheia AI** is an enterprise-grade Personal Knowledge Management (PKM) system utilizing an Advanced RAG (Retrieval-Augmented Generation) architecture. Unlike standard LLMs, Aletheia ensures every response is grounded strictly in your private document database, eliminating hallucinations through agentic reasoning and verifiable source attribution.

---

## 🛠️ Technical Ecosystem

| Component | Technology |
| :--- | :--- |
| **Language** | ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) |
| **Orchestration** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-222222?style=for-the-badge) |
| **Backend API** | ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) |
| **Vector Database** | ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white) |

---

## 🧠 System Architecture: The Agentic Pipeline

Aletheia AI operates through a structured four-stage intelligence pipeline:

1.  **Smart Ingestion:** High-fidelity document parsing and recursive chunking. Embeddings are generated and stored within a **MongoDB Atlas Vector Search** index.
2.  **Intent Routing:** Powered by **LangGraph**, the system analyzes user queries to determine if they require knowledge retrieval, administrative action, or clarification.
3.  **Contextual Retrieval:** Performs semantic search to fetch only the most relevant document fragments, ensuring high signal-to-noise ratios.
4.  **Grounded Generation:** The LLM (GPT-4o-mini or Llama 3.2) synthesizes an answer restricted strictly to the retrieved context.

---

## 📂 Project Structure

```bash
├── data/                 # Knowledge Base (PDFs, TXT, Markdown)
├── frontend/             # React-based User Interface
├── agent.py              # LangGraph Workflow & FastAPI Server logic
├── ingest.py             # Vectorization & MongoDB Atlas sync
├── test_eval.py          # Automated RAG evaluation suite
├── .env                  # Security & API configurations
└── requirements.txt      # Backend dependencies
```

---

## 🚀 Installation & Deployment

### 1. Environment Configuration
Create a `.env` file in the root directory:
```env
MONGO_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_key
```

### 2. Backend Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Ingest your knowledge base
python ingest.py

# Launch the API
python agent.py
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 🧪 Quality Assurance & Evaluation

The system includes a dedicated evaluation framework (`test_eval.py`) designed to maintain high reliability standards:

*   **Fact Retrieval Validation:** Ensures specific keywords and data points are successfully extracted from private notes.
*   **Intent Precision:** Validates that the LangGraph router correctly classifies user goals.
*   **Hallucination Mitigation:** Rigorous testing to ensure the agent admits ignorance when context is missing, rather than generating false information.

```bash
python test_eval.py
```

---
**Developed with precision for secure, private, and verifiable knowledge retrieval.**