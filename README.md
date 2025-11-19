# Resume Ranker AI

An easy-to-run demo that ranks resume PDFs against a job description using TF-IDF and cosine similarity.

Live demo: run locally (backend on port 8000, frontend on port 5174)

## Highlights

- FastAPI backend (PDF extraction with pdfminer.six)
- TF-IDF + cosine similarity (scikit-learn)
- React + Vite frontend with Tailwind CSS for a polished UI
- Drag & drop resume uploads, animated match bars, and ranked candidate cards

## Quick Start (Windows PowerShell)

Prerequisites:
- Python 3.11+
- Node.js 18+

1) Backend

```powershell
cd d:\\kishore_kd
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

Backend: http://localhost:8000

2) Frontend

```powershell
cd d:\\kishore_kd\\frontend
npm install
npm run dev
```

Frontend: Vite will pick an available port (5173 or 5174). If Vite chooses 5174, open http://localhost:5174

3) Test with sample data

Open the app in your browser — paste `sample_data/job_description.txt` into the Job Description box and upload the PDFs in `sample_data/`.

## Project Structure

```
Resume-Ranker/
├── backend/                # FastAPI app and Python deps
├── frontend/               # React + Vite + Tailwind
├── sample_data/            # job_description and sample resume PDFs
├── .gitignore
└── README.md
```

## How it works (brief)

1. PDF text extracted via `pdfminer.six`
2. Text cleaned and vectorized with TF-IDF
3. Cosine similarity between JD and each resume
4. Results returned (filename + score) sorted highest->lowest

## Notes & Next Steps

- This is a demo: for production you should add authentication, file validation, OCR for scanned PDFs, and rate limiting.
- If you want, I can add a GitHub Action to run a simple test or format/linters before push.

---

If you'd like a shorter README variant or to include screenshots, tell me where to place them and I'll add them.
