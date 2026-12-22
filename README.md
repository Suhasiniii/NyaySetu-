# ⚖️ NyaySetu – AI Legal Assistance Platform

*NyaySetu is an AI-powered legal assistance system designed to simplify legal understanding, assist in case analysis, and provide structured legal reasoning using modern AI techniques. The platform helps users explore legal concepts, simulate arguments, and analyze cases in an intelligent and structured way.*

---

## 🧠 Project Overview

*NyaySetu acts as a bridge between complex legal systems and common users by leveraging AI to interpret legal queries, summarize case details, and assist in legal reasoning. It is designed as a smart assistant for students, researchers, and individuals seeking legal clarity.*

---

## 🔹 Core Modules

### ⚖️ AI Legal Assistant
*Provides intelligent responses to legal questions in simple and structured language.*

### 📊 Bail Analyzer
*Analyzes case details and estimates bail outcomes based on legal reasoning patterns.*

### 📁 Case Workspace
*Allows users to create, store, and manage legal case files for analysis.*

### 🧑‍⚖️ Debate Arena
*Simulates prosecution vs defense arguments for better understanding of legal perspectives.*

### 📚 Precedent Explorer
*Helps users find and analyze similar legal cases for reference and study.*

---

## 🏗️ System Design

*The system is divided into a frontend and backend architecture:*

- *Frontend handles user interaction and UI rendering*
- *Backend processes legal logic and AI responses*
- *AI layer interprets queries and generates structured legal output*

---

## 💡 Purpose of the Project

*The main goal of NyaySetu is to make legal knowledge more accessible, understandable, and interactive using artificial intelligence. It aims to support legal learning and reasoning in a simplified manner.*

---

## 🧪 Key Highlights

- *AI-powered legal reasoning*
- *Case-based analysis system*
- *Interactive legal debate simulation*
- *Structured legal information processing*
- *User-friendly interface for legal exploration*

---

## 🚀 Local Setup

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+
- [Ollama](https://ollama.com/) (optional for local AI inference with `llama3.2:1b` and `gemma2:2b`)

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend
```bash
npm install
npm run dev
```

---

## ☁️ Deployment

### Environment Variables
| Variable | Service | Description |
| --- | --- | --- |
| `VITE_API_URL` | Frontend | Deployed backend base URL (no trailing slash). Leave empty locally to use Vite's `/api` proxy. |
| `ALLOWED_ORIGINS` | Backend | Comma-separated CORS origins (e.g. `https://your-app.vercel.app`). |
| `OLLAMA_URL` | Backend | Optional remote Ollama `/api/generate` endpoint. |
| `OLLAMA_MODEL_SMALL` | Backend | Small Ollama model name (default: `llama3.2:1b`). |
| `OLLAMA_MODEL_LARGE` | Backend | Large Ollama model name (default: `gemma2:2b`). |

### Option 1: Render (Full Stack via Blueprint)
1. Push this repository to GitHub (`Suhasiniii/NyaySetu-`).
2. In Render, choose **New → Blueprint** and connect the repository.
3. Render automatically reads `render.yaml` to deploy both `nyaysetu-backend` (FastAPI) and `nyaysetu-frontend` (Vite static site).

### Option 2: Vercel (Frontend) + Render (Backend)
1. Deploy the backend on Render with root directory `backend`, build command `pip install -r requirements.txt`, and start command `uvicorn main:app --host 0.0.0.0 --port $PORT`.
2. Deploy the frontend on Vercel (SPA rewrites are configured in `vercel.json`) and set `VITE_API_URL` to your Render backend URL.
3. Set `ALLOWED_ORIGINS` on the backend to your Vercel production URL.

> **Note on AI Features:** Local Ollama cannot run on Render or Vercel free tiers. Without a hosted `OLLAMA_URL`, the app still serves all UI and case-management routes and falls back cleanly on AI endpoints.

---

## 👨‍💻 Maintainer & Credits

- **Maintained & Deployed by:** [Suhasini (@Suhasiniii)](https://github.com/Suhasiniii)
- **Original Project:** Forked from [nikitakaranje/6th-Sem-Project-NyaySetu-](https://github.com/nikitakaranje/6th-Sem-Project-NyaySetu-) (*Csd Dept – 6th Semester Computer Engineering Project*)

---

## 📌 Note

*This project is developed for educational purposes to demonstrate the application of AI in legal tech systems.*
