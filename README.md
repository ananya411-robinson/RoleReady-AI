# RoleReady-AI

RoleReady compares your resume with a job description and shows what is missing. Upload your resume as a PDF, paste the job description, and it gives you a match score, the skills you lack, and a short plan to close the gap.

## Features

* Match percentage between your resume and the job description
* Missing keywords and critical gaps
* Quick fixes you can apply to your resume
* Five interview questions with ideal answers, based on the skills you are missing
* Three small project ideas to build those skills
* Explore page: type any topic and get an interactive graph of related concepts, drawn on an HTML canvas

The app calls Gemini 2.5 Flash and falls back to Gemini 2.0 Flash if the first call fails. Responses are requested as JSON so the frontend always gets the same fields.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 6.0 |
| AI | Google Gen AI SDK (`google-genai`), Gemini 2.5 / 2.0 Flash |
| PDF parsing | pypdf |
| Frontend | Django templates, Tailwind CSS, Phosphor Icons |
| Database | SQLite |
| Deployment | Vercel |

## How it works

1. The uploaded PDF is converted to text with pypdf.
2. The resume text and job description are sent to Gemini, which returns the match score, missing keywords, gaps and fixes.
3. If skills are missing, a second request generates interview questions and project ideas for those skills only.

## Running locally

You need Python 3.12 or newer and a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

```bash
git clone https://github.com/ananya411-robinson/roleready-ai.git
cd roleready-ai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

Start the server:

```bash
python manage.py runserver
```

Then open http://127.0.0.1:8000

## API

| Method | Route | Description |
|---|---|---|
| GET | `/` | Analyzer page |
| POST | `/analyze` | Form fields `resume` (PDF) and `job_desc` (text). Returns the analysis as JSON |
| GET | `/explore/` | Knowledge graph page |
| POST | `/api/explore_graph/` | Body `{"query": "<topic>"}`. Returns graph nodes and links |
| GET | `/about/` | About page |

## Project structure

```
roleready-ai/
├── app/
│   ├── engine/services/
│   │   ├── ai_engine.py      Gemini prompt and resume analysis
│   │   └── parser.py         PDF text extraction
│   ├── home/views.py         page views, /analyze and graph API
│   └── authentication/       not implemented yet
├── core/                     Django settings and URLs
├── templates/                base.html and pages
├── static/
├── build_files.sh            Vercel build script
├── vercel.json
└── requirements.txt
```

## Planned

* User accounts and saved analysis history
* Read `SECRET_KEY` from environment variables and turn off `DEBUG` in production
* CSRF protection on the graph API
* Unit tests for the parser and AI response handling
* DOCX resume support
