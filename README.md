# GapFinder AI

GapFinder AI is a proactive student diagnostic and revision system. It turns uploaded learning material into evidence-grounded assessments, then converts quiz performance into a ranked, actionable study plan.

## Project Overview & Problem Solved

GapFinder follows this end-to-end workflow:

**Upload -> Test -> Diagnose Weak Gaps -> Personalized Revision Plan -> Re-test & Update**

A student uploads a syllabus, study notes, and/or previous exam papers. GapFinder extracts the syllabus topics, retrieves relevant material, generates grounded diagnostic quizzes, scores the answers, classifies knowledge gaps as **Weak**, **Medium**, **Strong**, or **Not Assessed**, and creates a revision schedule. It is therefore an assessment and learning-gap engine—not only a passive chatbot.

<img width="1858" height="902" alt="Screenshot 2026-11-27 142249" src="https://github.com/user-attachments/assets/f2e8b90f-e732-46e3-a511-b4777f8cb6b4" />


## System Architecture

```text
React/Vite frontend
        |
        | Axios + JWT bearer token
        v
FastAPI REST backend
        |
        +-- SQLite + SQLAlchemy: users, documents, topics, quizzes, attempts, gaps, revisions, chat
        +-- PyMuPDF: PDF text extraction
        +-- Chunker: 1,400-character overlapping chunks
        +-- ChromaDB: student-scoped vector retrieval
        +-- NumPy: 384-dimensional hash embeddings
        +-- Google Gemini API: selected generation tasks only
```

### Tech Stack

- **Frontend:** React, Vite, React Router, Axios, Recharts, Lucide React
- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy
- **Database:** SQLite
- **Vector store:** ChromaDB (persistent local collection)
- **Document processing:** PyMuPDF (`fitz`) for PDFs and text-file ingestion
- **Embeddings:** Custom deterministic 384-dimensional hash vectors using SHA-1 token hashing
- **Authentication:** JWT bearer tokens with PBKDF2-SHA256 password hashing
- **Generation:** Google Gemini API via the Google GenAI SDK

## Retrieval vs. Generation (Mandatory RAG Design)

GapFinder explicitly separates deterministic retrieval and analysis from optional LLM generation.

### 1. Retrieval

Retrieval is local and does not require Gemini:

1. PyMuPDF extracts PDF text page-by-page; text files are treated as page 1.
2. Text is split into 1,400-character chunks with 200-character overlap.
3. Each chunk is converted into a deterministic 384-dimensional hash vector and indexed in ChromaDB with the student ID, document type, filename, and page number.
4. Top-k similarity search retrieves the chunks most relevant to syllabus extraction, quiz generation, past-paper analysis, short-answer evaluation, or chat.
5. Retrieval is scoped to the authenticated student, preventing cross-user data access.

### 2. Generation

Gemini generation is used only for language-oriented tasks:

- Syllabus topic and subtopic extraction
- Past-paper question and explicitly stated mark/weight extraction
- Mapping extracted questions to syllabus topics
- Context-grounded quiz question generation
- Short-answer evaluation
- Grounded Topic AI Chat answers

The generation functions receive only uploaded, retrieved source text. If Gemini is not configured or insufficient relevant context is retrieved, the system returns a clear configuration or insufficient-information response. Chat and generation prompts instruct the model not to invent facts and to refuse unsupported questions.

Citation payloads are deduplicated by **filename + page number** so repeated chunks from one PDF page produce only one badge.

### 3. Retrieval & Generation Remain Separate

Retrieval and generation have distinct responsibilities:

- ChromaDB, NumPy embeddings, document filtering, and top-k retrieval determine **what source evidence is available**.
- Gemini determines **how that evidence is transformed into extracted topics, questions, evaluations, or an answer**.
- MCQ answer matching, average quiz scoring, and **Weak (<50%) / Medium (50–79.9%) / Strong (≥80%)** gap classification run entirely in local Python and SQLite logic.
- Revision tasks are ranked and scheduled deterministically from gap status and available exam weight; this does not depend on LLM output.
- Re-taking quizzes updates attempt history and recalculates gap status and the revision plan.

## Quick Start & Setup

### Prerequisites

- Python 3.10 or newer
- Node.js and npm
- A Google Gemini API key for AI features

### 1. Configure and Run the Backend

From the repository root:

```powershell
cd backend
python -m pip install -r requirements.txt
copy .env.example .env
```

Edit `backend/.env` and set:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
SECRET_KEY=replace-with-a-long-random-secret
```

A suitable secret can be generated with:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Start FastAPI:

```powershell
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The backend runs at `http://127.0.0.1:8000`. API documentation is available at `http://127.0.0.1:8000/docs`.

### 2. Run the Frontend

Open a second terminal in the repository root:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://127.0.0.1:5173`.

The frontend defaults to `http://127.0.0.1:8000` and can be overridden with `VITE_API_URL`.

## Demo Credentials

- **Email:** `student@demo.com`
- **Password:** `demo123`

The demo account is created automatically on backend startup.

## End-to-End Test Flow

1. **Login and upload:** Sign in, then upload a syllabus PDF, a study-notes PDF or TXT file, and one or more past-paper PDF/TXT files.
2. **Extract and analyze:** Open **Syllabus Topics**, extract topics from the syllabus, then open **Past Papers** and analyze the uploaded papers to estimate topic/question weights.
3. **Diagnose:** Open **Diagnostic Quiz**, select a topic, generate a quiz, answer it, and submit. Weak/Medium/Strong status and quiz history are calculated from the result.
4. **Plan and re-test:** Generate a revision plan, use **Topic AI Chat** for grounded explanations, and re-take quizzes to observe the dashboard and gap status update.

Upload/document operations remain available without Gemini. AI extraction, quiz generation, short-answer evaluation, and chat require `GEMINI_API_KEY` and sufficient relevant uploaded material.

## Current Trade-offs & Future Improvements

- **Embeddings:** GapFinder currently uses custom deterministic 384-dimensional hash embeddings, so retrieval is fast and dependency-light but less semantically sophisticated than pretrained sentence embeddings.
- **Future retrieval upgrade:** Replace the hash encoder with pretrained or API-hosted semantic embeddings while preserving the same ChromaDB metadata and student-filtering contract.
- **Scalability:** The SQLite/ChromaDB local deployment is suitable for a prototype or small evaluation. Multi-subject isolation, teacher analytics, role-based access, managed PostgreSQL, and shared/hosted vector infrastructure would better support multiple classes and concurrent production users.
- **Past-paper estimates:** Topic weights are estimates derived only from uploaded papers, not predictions of future exam patterns.
