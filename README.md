# RoleReady-AI

**AI-powered resume analyzer and skill-gap finder.** Upload your resume (PDF), paste a job description, and RoleReady tells you how well you match, what's missing, and how to close the gap — with interview questions and mini-projects targeted at the skills you lack.

---

## Features

- **Resume ↔ JD matching** — extracts text from a PDF resume and compares it to a job description using Google Gemini. Returns:
  - Match percentage (0–100)
  - Missing keywords
  - Critical gaps
  - Quick, actionable fixes
- **Interview Simulator** — 5 interview questions (with ideal answers) generated for the specific skills you're missing.
- **Micro Projects** — 3 small project ideas to build the missing skills fast.
- **Explore (Knowledge Graph)** — search any topic and get an interactive graph of related concepts, rendered on an HTML canvas.
- **Model fallback** — tries `gemini-2.5-flash` first and falls back to `gemini-2.0-flash` if a call fails.
- **Structured output** — Gemini is asked for strict JSON (`response_mime_type="application/json"`), so the UI always gets predictable fields.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 6.0 |
| AI | Google Gen AI SDK (`google-genai`) — Gemini 2.5 / 2.0 Flash |
| PDF parsing | `pypdf` |
| Frontend | Django templates, Tailwind CSS, Phosphor Icons, HTML canvas |
| Database | SQLite (Django default) |
| Deployment | Vercel (`@vercel/python`) |

---

## How It Works

```
PDF resume ──► pypdf (text extraction) ──┐
                                         ├──► Gemini: match %, missing keywords, gaps, fixes
Job description ─────────────────────────┘                     │
                                                               ▼
                                   Gemini: 5 interview Q&As + 3 micro-projects
                                   (generated only for the missing skills)
```

---

## Getting Started

### Prerequisites
- Python 3.12+ (required by Django 6.0)
- A Google Gemini API key — get one from [Google AI Studio](https://aistudio.google.com/)

### Setup

```bash
git clone https://github.com/ananya411-robinson/RoleReady-AI.git
cd RoleReady-AI

python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

Run the server:

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000

---

## API Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/` | Main analyzer page |
| POST | `/analyze` | Form fields: `resume` (PDF file), `job_desc` (text). Returns analysis + action plan as JSON |
| GET | `/explore/` | Knowledge-graph explorer |
| POST | `/api/explore_graph/` | Body: `{"query": "<topic>"}`. Returns graph nodes and links as JSON |
| GET | `/about/` | About page |

---

## Project Structure

```
RoleReady-AI/
├── app/
│   ├── engine/services/
│   │   ├── ai_engine.py     # Gemini prompt + resume/JD analysis
│   │   └── parser.py        # PDF text extraction (pypdf)
│   ├── home/views.py        # Page views + /analyze and graph API
│   └── authentication/      # (scaffolded, not yet implemented)
├── core/                    # Django settings, URLs, WSGI/ASGI
├── templates/               # base.html + pages (index, explore, about_me)
├── static/
├── build_files.sh           # Vercel build script
├── vercel.json
└── requirements.txt
```

---

## Roadmap

- [ ] User accounts (the `authentication` app is scaffolded)
- [ ] Save analysis history per user
- [ ] Load `SECRET_KEY` from environment variables and default `DEBUG` to off in production
- [ ] Re-enable CSRF protection on the graph API
- [ ] Unit tests for the parser and AI response handling
- [ ] Support DOCX resumes

---

## Author

[ananya411-robinson](https://github.com/ananya411-robinson)
