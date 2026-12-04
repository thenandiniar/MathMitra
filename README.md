
<div align="center">

# ✨ MathMitra

### Your Personal AI Maths Learning Companion

**Understand the mistake. Learn the method. Solve with confidence.**

<br/>

<a href="https://math-mitra.vercel.app">
  <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Visit_MathMitra-7C3AED?style=for-the-badge" />
</a>
<a href="https://drive.google.com/file/d/1LtaNK44Ip99K76KGeqIcgCEN8A2wvDUT/view?usp=sharing">
  <img src="https://img.shields.io/badge/▶_DEMO_VIDEO-Watch_Now-EA4335?style=for-the-badge&logo=google-drive&logoColor=white" />
</a>
<a href="https://mathmitra-1.onrender.com/docs">
  <img src="https://img.shields.io/badge/API-Documentation-0891B2?style=for-the-badge" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/SymPy-3B5526?style=flat-square" />

</div>

---

## 🎬 Demo Video

Watch the MathMitra demonstration:

**[▶ Watch MathMitra Demo on Google Drive](https://drive.google.com/file/d/1LtaNK44Ip99K76KGeqIcgCEN8A2wvDUT/view?usp=sharing)**

## 💡 About MathMitra

MathMitra is an AI-powered mathematics tutor designed for Class 10 students.

Instead of simply displaying the correct answer, MathMitra analyzes a student's handwritten mathematical solution, identifies mistakes, verifies individual steps, and provides personalized hints to help the student understand their errors.

**The goal is simple: teach students how to think, not just what to write.**

---

## 🌟 Key Features

| Feature | Description |
|---|---|
| 📸 Handwriting Recognition | Upload a photo of handwritten maths work. |
| 🧠 AI Analysis | Extract mathematical questions and solution steps using Gemini. |
| 🔍 Step Verification | Check mathematical steps using SymPy-based verification. |
| 💬 Adaptive Hints | Receive guidance based on the learner's needs. |
| ⚡ Image Optimization | Validate and optimize images before processing. |
| 📊 Performance Tracking | View processing time across pipeline stages. |

### 🎯 Personalized Learning Modes

<table>
<tr>
<td width="50%" align="center">

### ⚡ Quick Learner

Concise hints and quick guidance for students who need a small nudge.

</td>
<td width="50%" align="center">

### 🌱 Need More Help

More supportive, step-by-step guidance for students who need additional explanation.

</td>
</tr>
</table>

---

## ⚙️ How It Works

<div align="center">

**01 — Upload**

📷 Student uploads handwritten maths work.

⬇️

**02 — Image Processing**

🖼️ Validate and optimize the uploaded image.

⬇️

**03 — AI Understanding**

🤖 Gemini extracts the question and solution steps.

⬇️

**04 — Mathematical Verification**

🔍 SymPy-based logic checks the mathematical steps.

⬇️

**05 — Personalized Guidance**

💡 Generate hints according to the learner mode.

⬇️

**06 — Learn and Improve**

🎓 Student understands the mistake and continues learning.

</div>

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI, Uvicorn |
| AI | Google Gemini API |
| Mathematics | SymPy |
| Image Processing | Pillow |
| Deployment | Vercel, Render |

---

## 🏗️ Project Architecture

```text
MathMitra/
│
├── backend/
│   ├── app/
│   │   ├── services/
│   │   │   ├── gemini_service.py
│   │   │   ├── math_service.py
│   │   │   ├── hint_service.py
│   │   │   └── image_service.py
│   │   │
│   │   ├── schemas/
│   │   └── main.py
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── index.html
│
└── README.md
```

---

## 🚀 Run Locally

### Prerequisites

- Python 3.10+
- Node.js and npm
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/thenandiniar/MathMitra.git
cd MathMitra
```

### 2. Backend setup

```bash
cd backend
python -m venv .venv
```

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create `backend/.env`:

```env
GEMINI_API_KEY=your_gemini_api_key_here
FRONTEND_URL=http://localhost:5173
```

Start the backend:

```bash
python -m uvicorn app.main:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Frontend setup

Open a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:5173`.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend status |
| GET | `/health` | Health check |
| POST | `/upload` | Image validation |
| POST | `/analyze` | Handwriting analysis |
| POST | `/verify` | Mathematical verification |
| POST | `/tutor` | Complete tutoring workflow |

📚 **Explore the API:** [MathMitra Swagger Documentation](https://mathmitra-1.onrender.com/docs)

---

## 🔐 Environment Variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Backend Gemini API authentication |
| `FRONTEND_URL` | Allowed frontend origin for CORS |
| `VITE_API_BASE_URL` | Frontend backend API URL |

> ⚠️ Never commit real API keys or `.env` files. Keep Gemini credentials on the backend only. Vite variables prefixed with `VITE_` are exposed to the browser.

---

## ⚠️ Current Scope

MathMitra is a prototype focused on handwritten Class 10 mathematics workflows. Recognition accuracy depends on image quality and handwriting clarity. AI-generated feedback should be reviewed when mathematical notation is ambiguous.

---

## 👩‍💻 Author

<div align="center">

### Nandini A R

**Building technology that makes learning smarter.**

<a href="https://github.com/thenandiniar">
  <img src="https://img.shields.io/badge/GitHub-thenandiniar-181717?style=for-the-badge&logo=github" />
</a>

</div>

---

<div align="center">

### 💜 Learn the logic. Not just the answer.

**MathMitra — Making mathematics more understandable, one step at a time.**

</div>
