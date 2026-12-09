# ATS Resume Scorer

A web app that checks how well a resume matches a job description, similar to what an Applicant Tracking System (ATS) does. It gives a score and suggestions for improvement.

> Based on [shradha-khapra/ai-resume-ats](https://github.com/shradha-khapra/ai-resume-ats).

## Features
- Upload a PDF or DOCX resume and paste a job description
- Score across five areas: formatting, keywords and skills, content quality, skill validation and ATS compatibility
- Keyword matching with semantic similarity
- Sign up and login with email or Google
- History of past analyses

## Tech Stack
- **Frontend:** Streamlit
- **Backend:** FastAPI
- **NLP:** spaCy, Sentence Transformers
- **AI parsing:** Groq
- **Auth and database:** Supabase

## Setup

1. Clone the repo and install Python 3.12.
2. Install dependencies:
   ```
   python -m pip install -r requirements.txt
   python -m spacy download en_core_web_md
   ```
3. Create a Supabase project and a table named `analyses` (see the SQL in the project notes).
4. Create a `.env` file in the project root:
   ```
   SUPABASE_URL=
   SUPABASE_KEY=
   SUPABASE_ANON_KEY=
   GROQ_API_KEY=
   AUTH_REDIRECT_URL=
   ```
   Never commit this file.
5. Run the backend:
   ```
   python -m uvicorn backend.main:app --port 8000
   ```
6. In a second terminal, run the frontend:
   ```
   python -m streamlit run frontend/streamlit_app.py
   ```
7. Open http://localhost:8501

## Privacy
Resume text is sent to Groq for parsing, and results are saved in Supabase under your account.