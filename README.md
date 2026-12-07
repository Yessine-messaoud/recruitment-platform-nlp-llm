# AI Recruitment Platform — CV Parsing, Candidate Scoring & Interview Chatbot

A Flask web platform that automates the first steps of hiring. Recruiters publish job offers, candidates apply with a PDF CV, an LLM parses the CV, a matching engine scores the candidate against the offer, and a chatbot runs a short technical interview to rank the shortlist.

## ✨ Features

**Recruiter (admin)**
- Create, edit and delete job offers (required skills, languages, contract type, experience, education)
- See every application per offer with its matching score, interview score and feedback
- Update application statuses through the pipeline (pending → chatbot interview → …)

**Candidate**
- Register, log in and browse offers
- Apply by uploading a PDF CV (max 2 MB)
- Take an AI technical interview generated from the skills the offer requires

## 🧠 How it works

1. **CV parsing (LLM):** text is extracted from the PDF with PyPDF2, then **Google Gemini** turns it into structured JSON: contact details, technical and soft skills, education, experience, certifications, languages, suggested category and roles.
2. **Matching score (NLP):** `score_calculator.py` compares the offer with the parsed CV.
   - Skills are matched by string similarity (`difflib.SequenceMatcher`) **and** semantic similarity (WordNet Wu-Palmer via NLTK).
   - Language names are normalized across English and French (e.g. *english / anglais*).
   - Final score out of 10 = **70% skills + 30% languages**.
3. **Interview chatbot (LLM):** `interview_logic.py` generates one open technical question per required skill, then scores each answer from 0 to 10 with written feedback (an OpenAI-compatible model through OpenRouter). The average score is stored with the application.

## 🛠️ Tech stack

Python · Flask · SQLite · Google Gemini API · OpenAI-compatible API (OpenRouter) · NLTK / WordNet · PyPDF2 · Jinja2 · HTML/CSS

## 📁 Project structure

```
RECRUITEMENT-PLATFORM-NLP-LLM-main/
├── app2.py               # Main web platform (auth, offers, applications, CV parsing, interview)
├── main.py               # Standalone interview API (/generate, /evaluate)
├── interview_logic.py    # Question generation and answer evaluation
├── openai_api.py         # LLM client (OpenRouter)
├── score_calculator.py   # CV ↔ offer matching score
├── setup.py              # Database schema initialization
├── templates/            # Jinja2 pages
└── static/               # CSS, images, uploaded CVs
```

## ▶️ Run locally

```bash
cd RECRUITEMENT-PLATFORM-NLP-LLM-main
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install flask python-dotenv openai==0.28 google-generativeai PyPDF2 nltk werkzeug markupsafe
python setup.py        # creates database.db
python app2.py         # http://127.0.0.1:5000
```

Create a `.env` file (never commit it):

```env
GOOGLE_API_KEY=your-gemini-key
OPENAI_API_KEY=your-openrouter-key
FLASK_SECRET_KEY=a-long-random-string
HTTP_REFERER=http://localhost:5000
APP_TITLE=InterviewBot
```

## 🗺️ Possible improvements

- Use embeddings for skill matching instead of WordNet
- Add unit tests and Docker packaging
- Make the score weights configurable per offer

A more advanced version of this project (FastAPI, agents, Docker) lives in [ATS](https://github.com/Yessine-messaoud/ATS).
