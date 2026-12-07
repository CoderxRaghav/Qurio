# AXISSTUDY AI

<p align="center">
  <img src="https://raw.githubusercontent.com/CoderxRaghav/Qurio/main/assets/axisstudy-hero.svg?v=20261207b" alt="AxisStudy AI colorful animated banner" width="100%">
</p>

<p align="center">
  <strong>Transform exam materials into focused questions, answers, analysis, and study insights.</strong>
</p>

<p align="center">
  <a href="#features">Features</a>
  &nbsp;•&nbsp;
  <a href="#architecture">Architecture</a>
  &nbsp;•&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;•&nbsp;
  <a href="#api-reference">API Reference</a>
  &nbsp;•&nbsp;
  <a href="#author">Author</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18.3-050505?style=for-the-badge&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.6-111111?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.116-050505?style=for-the-badge&logo=fastapi&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-111111?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth-050505?style=for-the-badge&logo=firebase&logoColor=white">
</p>

<p align="center">
  <img src="./assets/axisstudy-divider.svg" alt="" width="100%">
</p>

## Overview

**AxisStudy AI** is an exam-preparation application that processes uploaded study documents and helps learners review, analyze, and practice subject material. The system combines deterministic document-processing scripts with an OpenAI-compatible or Ollama LLM endpoint.

It is built for students and educators who need a practical tool for:

- Uploading PDF or DOCX study material
- Extracting and structuring questions from documents
- Generating question papers by subject and configuration
- Asking mark-based study questions
- Reviewing subject analysis and generation history

---

## Features

| Capability | Implementation | Benefit |
|---|---|---|
| Document upload | PDF/DOCX upload through FastAPI with an optional replace mode | Adds source material to the local processing pipeline |
| Question extraction | Text extraction, cleaning, line splitting, detection, and structure scripts | Converts raw documents into structured question data |
| Smart paper generation | Frequency, marks, similarity, and concept-processing pipeline | Produces a generated paper with repeated concepts grouped |
| Topic paper generation | Configurable subject, difficulty, count, and question type | Creates papers without relying only on uploaded documents |
| Ask AxisStudy AI | Mark-aware question answering with syllabus context | Returns focused answers for study doubts |
| Subject analysis | Generated subject, importance, and usage summary | Provides a concise view of analyzed material |
| Generation history | JSON-backed history entries stored on the backend | Review past generated work |
| Authentication | Firebase email/password and Google sign-in | Protects frontend dashboard routes |
| Flexible LLM backend | Ollama or OpenAI-compatible providers such as OpenRouter | Supports local and hosted model workflows |

---

## Product Preview

> **Screenshot preview pending.** No verified application screenshots are currently stored in this repository. Replace this section with captured images from the running dashboard when available.

<table>
  <tr>
    <td align="center">
      <strong>Dashboard</strong><br>
      <sub>Preview not yet available</sub>
    </td>
    <td align="center">
      <strong>Question Paper</strong><br>
      <sub>Preview not yet available</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Document Analysis</strong><br>
      <sub>Preview not yet available</sub>
    </td>
    <td align="center">
      <strong>Ask AxisStudy AI</strong><br>
      <sub>Preview not yet available</sub>
    </td>
  </tr>
</table>

---

## Architecture

```mermaid
flowchart LR
    U[User] --> F[React + Vite Dashboard]
    F -->|Firebase SDK| FA[Firebase Authentication]
    F -->|HTTP / JSON / Multipart| API[FastAPI Backend]

    API --> UP[Upload Storage]
    API --> P[Python Processing Pipeline]
    P --> EX[Extract and Clean Text]
    P --> ST[Structure Questions]
    P --> MK[Detect Marks]
    P --> RG[RAG Corpus and Similarity]

    API --> LLM{LLM Backend}
    LLM -->|LLM_BACKEND=ollama| OL[Ollama]
    LLM -->|OpenAI-compatible| OR[OpenRouter or other provider]

    API --> OUT[JSON and Text Outputs]
    OUT --> F

    classDef dark fill:#111111,color:#FFFFFF,stroke:#A1A1AA,stroke-width:1px
    classDef grey fill:#1C1C1C,color:#D4D4D8,stroke:#A1A1AA,stroke-width:1px
    class U,F,FA,API,LLM dark
    class UP,P,EX,ST,MK,RG,OL,OR,OUT grey
```

### How the components interact

1. Firebase authenticates the React dashboard in the browser.
2. The frontend sends document uploads and generation requests to FastAPI.
3. Uploaded PDFs are processed using `pdfplumber`, OCR support where available, and Python text utilities.
4. Extraction scripts clean the text, detect questions and marks, remove duplicates, and build a RAG corpus.
5. A configurable LLM generates answers or question papers; the backend falls back to deterministic topic-paper generation when topic LLM generation fails.
6. Generated text and JSON are returned to the frontend and written into backend output files.

---

## Technology Stack

### Frontend

<p>
  <img alt="React" src="https://img.shields.io/badge/React-18-111111?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-111111?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-5-111111?style=flat-square&logo=vite&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-111111?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="React Router" src="https://img.shields.io/badge/React_Router-6-111111?style=flat-square&logo=reactrouter&logoColor=white">
  <img alt="TanStack Query" src="https://img.shields.io/badge/TanStack_Query-5-111111?style=flat-square&logo=reactquery&logoColor=white">
</p>

### Backend and data processing

- Python 3.11
- FastAPI
- Uvicorn
- Pydantic
- `pdfplumber`
- `pytesseract` / Pillow
- `scikit-learn`
- Ollama or OpenAI-compatible HTTP APIs

### Authentication and deployment

- Firebase Authentication
- Render for the FastAPI backend
- Vercel configuration for the frontend

---

## Project Structure

```text
.
├── assets/
│   ├── axisstudy-hero.svg
│   └── axisstudy-divider.svg
├── backend/
│   ├── api.py                    # FastAPI routes and LLM integration
│   ├── requirements.txt          # Backend dependencies
│   ├── data/raw_papers/          # Uploaded source documents
│   ├── outputs/                  # Generated text and JSON artifacts
│   └── scripts/                  # Document extraction and generation pipeline
├── frontend/
│   ├── src/
│   │   ├── components/           # Layout, navigation, and UI primitives
│   │   ├── context/              # Firebase authentication state
│   │   ├── lib/                  # API and Firebase configuration
│   │   └── pages/dashboard/      # Upload, analysis, paper, history, and settings
│   ├── public/
│   ├── package.json
│   └── vercel.json
├── DEPLOYMENT_BEGINNER.md
├── render.yaml
└── README.md
```

---

## Installation

### Prerequisites

- Python 3.11
- Node.js and npm
- Firebase project, if authentication is required
- One LLM option:
  - Ollama running locally, or
  - An OpenAI-compatible API key
- Tesseract OCR installed if OCR processing is required

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Start the backend

```bash
cd backend
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn api:app --host 127.0.0.1 --port 8000 --reload
```

macOS/Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --host 127.0.0.1 --port 8000 --reload
```

Open `http://127.0.0.1:8000/` to verify the API.

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite development server normally starts at `http://localhost:5173`.

### 4. Production build

```bash
cd frontend
npm run build
npm run preview
```

---

## Environment Variables

### Frontend

| Variable | Purpose | Required |
|---|---|---|
| `VITE_API_BASE_URL` | Public FastAPI base URL | Production: yes |
| `VITE_FIREBASE_API_KEY` | Firebase web API key | For authentication |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain | For authentication |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID | For authentication |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket | If configured by Firebase |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID | For authentication |
| `VITE_FIREBASE_APP_ID` | Firebase application ID | For authentication |

### Backend

| Variable | Purpose | Required | Example |
|---|---|---|---|
| `LLM_BACKEND` | Selects the LLM integration | No | `ollama` or `openai_compatible` |
| `LLM_BASE_URL` | Provider or Ollama server URL | No | `https://openrouter.ai/api/v1` |
| `LLM_MODEL` | Model identifier | No | `meta-llama/llama-3.1-8b-instruct:free` |
| `LLM_API_KEY` | API key for hosted providers | Hosted provider: yes | `<provider-api-key>` |
| `PYTHON_VERSION` | Render Python runtime | Render: yes | `3.11.11` |
| `PORT` | Render process port | Render-provided | `10000` |

Never commit API keys or Firebase service credentials.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Returns API status and active LLM configuration |
| `POST` | `/upload?replace=false` | Uploads a PDF or DOCX file |
| `POST` | `/generate` | Runs the uploaded-document question-generation pipeline |
| `POST` | `/generate/topic` | Generates a configured topic question paper |
| `POST` | `/ask` | Returns a mark-based answer for a question |
| `GET` | `/results` | Returns generated question and answer text |
| `GET` | `/analysis` | Returns subject analysis |
| `GET` | `/history` | Returns recent generation history |

### Ask a question

```http
POST /ask
Content-Type: application/json

{
  "question": "Explain the working of a diode.",
  "marks": 5
}
```

```json
{
  "question": "Explain the working of a diode.",
  "marks": 5,
  "answer": "Generated answer text",
  "source": "llm"
}
```

### Generate a topic paper

```http
POST /generate/topic
Content-Type: application/json

{
  "subject": "Digital Electronics",
  "difficulty": 60,
  "count": 10,
  "type": "mixed"
}
```

Supported question types are `mcq`, `short`, `long`, and `mixed`.

---

## Security and Engineering

- Frontend dashboard routes use Firebase authentication and protected/public route guards.
- Firebase configuration values are client-side configuration, not server-side secrets.
- Backend CORS is permissive for local and deployed frontend development.
- FastAPI generation endpoints do not currently verify Firebase identity tokens.
- The backend does not contain a database; history and generated artifacts are currently stored in JSON/text files on the server filesystem.
- Hosted deployments should use environment variables and should not commit `LLM_API_KEY`.
- File persistence depends on the hosting provider's writable filesystem and lifecycle.
- Authentication hardening and a persistent database should be added before exposing the API publicly as a multi-tenant service.

---

## Roadmap

### Completed

- React/Vite dashboard
- Firebase email/password and Google authentication
- PDF/DOCX upload flow
- Question extraction and paper generation pipeline
- Topic-based paper generation
- Mark-aware AI question answering
- Ollama and OpenAI-compatible LLM support
- Analysis and generation history views

### In progress

- Reliable public deployment configuration
- README and product preview assets
- Better persistence across backend restarts

### Planned

- Backend request authentication
- Persistent database and per-user history
- Cloud object storage for uploaded documents
- Citation and source-page references
- Expanded exam formats
- Automated screenshot and preview generation

---

## Deployment

The repository includes [render.yaml](./render.yaml) for a Python backend service and [frontend/vercel.json](./frontend/vercel.json) for frontend routing.

1. Deploy `backend/` to Render using the documented build and start commands.
2. Configure the LLM environment variables on Render.
3. Deploy `frontend/` to Vercel.
4. Set `VITE_API_BASE_URL` to the public backend URL.
5. Configure the Firebase environment variables in Vercel.
6. Redeploy the frontend and verify `/ask`, `/generate/topic`, `/analysis`, and `/history`.

See [DEPLOYMENT_BEGINNER.md](./DEPLOYMENT_BEGINNER.md) for the beginner setup guide.

---

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Keep API and UI changes separated when practical.
4. Run frontend tests and lint checks.
5. Run the relevant FastAPI pipeline locally.
6. Open a pull request with a clear description and verification steps.

```bash
cd frontend
npm run test
npm run lint
npm run build
```

---

## Author

**Raghav Tiwari**

<p>
  <a href="https://github.com/CoderxRaghav">
    <img alt="GitHub" src="https://img.shields.io/badge/GitHub-CoderxRaghav-050505?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="https://raghavtiwari.dpdns.org/">
    <img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-Raghav_Tiwari-111111?style=for-the-badge&logo=googlechrome&logoColor=white">
  </a>
</p>

---

<p align="center">
  <img src="./assets/axisstudy-divider.svg" alt="" width="70%">
</p>

<p align="center">
  <strong>AXISSTUDY AI</strong><br>
  <sub>Precision study preparation, built for ambitious learners.</sub>
</p>

<p align="center">
  <a href="https://github.com/CoderxRaghav">GitHub</a>
  &nbsp;•&nbsp;
  <a href="https://raghavtiwari.dpdns.org/">Portfolio</a>
</p>
