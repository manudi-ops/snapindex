# SnapIndex

**An intelligent personal knowledge retrieval and neglect-detection system for academic resources.**

SnapIndex lets a student upload their study material (PDFs, Word documents, slides and images), automatically extracts and organises the text, and lets them search it by *meaning* rather than exact keywords. It also watches how the student actually uses their collection and flags topics they have collected but never revisited.

> Final-year dissertation project, B.Sc. (Hons) Software Engineering, Cardiff Metropolitan University (ICBT Campus), 2026.

---

## Features

| Area | What it does |
|---|---|
| **Ingestion** | Upload PDF, DOCX, PPTX, PNG, JPG and JPEG files. Text is extracted with `pdfplumber`, `python-docx` and `python-pptx`; images go through Tesseract OCR with a confidence score and a "needs review" flag for low-confidence results. |
| **Semantic search** | Resource text is embedded with Sentence-BERT (`all-MiniLM-L6-v2`, 384 dimensions) and stored in a FAISS index. Queries are matched by cosine similarity, then re-ranked with a keyword-overlap signal. |
| **Topic categorisation** | Each upload is assigned to one of nine default academic categories by comparing its embedding to category description embeddings, with a "General / Uncategorized" fallback. Users can create categories and correct a resource's category. |
| **Duplicate detection** | New uploads are compared against the index; near-duplicates (similarity above 0.92) trigger a warning. |
| **Behaviour logging** | Uploads, searches and file opens are logged per user. This is the only data source for neglect detection. |
| **Knowledge-neglect detection** | Per category, the system builds a feature vector (upload count, open count, days since last access, access ratio) and scores it with an Isolation Forest. Categories with at least two resources and an access ratio below 0.5 are flagged, and a reminder is generated. |
| **Dashboard** | Total resources, most collected, most and least engaged categories, a neglect summary, active reminders (dismissible) and recent uploads. |

## Architecture

```mermaid
flowchart LR
    UI[React + Vite frontend] -->|REST/JSON| API[Flask API]
    API --> ING[Ingestion<br/>PDF / DOCX / PPTX / OCR]
    ING --> EMB[Sentence-BERT embeddings]
    EMB --> FAISS[(FAISS index)]
    EMB --> CLS[Topic classifier]
    API --> SRCH[Semantic search + re-ranking]
    SRCH --> FAISS
    API --> LOG[(SQLite: resources, users,<br/>behaviour logs, reminders)]
    LOG --> NEG[Neglect engine<br/>Isolation Forest]
    NEG --> LOG
```

```
snapindex/
├── backend/
│   ├── app.py                 # Flask app, blueprint registration, seeded categories
│   ├── auth/                  # register / login (bcrypt password hashing)
│   ├── ingestion/             # upload, text extraction, OCR, file serving
│   ├── search/                # embeddings, FAISS store, search + re-ranking
│   ├── classification/        # category CRUD and embedding-based classification
│   ├── neglect/               # Isolation Forest engine, dashboard, reminders
│   └── db/                    # SQLAlchemy models, activity logger
└── frontend/                  # React (Vite) single-page UI
```

## Tech stack

**Backend:** Python, Flask, Flask-SQLAlchemy (SQLite), Flask-Bcrypt, Flask-CORS
**NLP / ML:** Sentence-Transformers (`all-MiniLM-L6-v2`), FAISS, scikit-learn (Isolation Forest), NumPy
**Document processing:** Tesseract OCR (`pytesseract`, Pillow), `pdfplumber`, `python-docx`, `python-pptx`
**Frontend:** React, Vite

## Getting started

### Prerequisites

- Python 3.10 or newer (developed on 3.14)
- Node.js 18 or newer
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed and available on your `PATH` (on Windows, the [UB Mannheim installer](https://github.com/UB-Mannheim/tesseract/wiki) works)

### 1. Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
python app.py
```

The API runs at `http://127.0.0.1:5000`. On first start it creates the SQLite database and seeds nine default categories. The first upload downloads the embedding model (roughly 90 MB), so expect a short delay.

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (normally `http://localhost:5173`), register an account and upload a few documents.

> The frontend currently calls the API at the hard-coded address `http://127.0.0.1:5000`. Run the backend locally on port 5000, or update the URLs in `frontend/src/App.jsx`.

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Create an account / log in |
| POST | `/resources/upload` | Upload a file, extract text, embed, categorise, check for duplicates |
| GET | `/resources/<id>/file` | Open the original file |
| POST | `/resources/<id>/open` | Log that a resource was opened |
| POST | `/search` | Semantic search with keyword re-ranking |
| GET / POST | `/categories` | List / create categories |
| PUT | `/resources/<id>/category` | Correct a resource's category |
| POST | `/neglect/analyse` | Run neglect detection for a user |
| GET | `/dashboard/<user_id>` | Dashboard summary |
| PUT | `/reminders/<id>/dismiss` | Dismiss a reminder |

## Screenshots

<!-- Add 3-4 screenshots to docs/screenshots/ and uncomment:
![Upload](docs/screenshots/upload.png)
![Semantic search](docs/screenshots/search.png)
![Dashboard](docs/screenshots/dashboard.png)
-->

## Evaluation

Retrieval quality will be evaluated with **precision@k** and **mean reciprocal rank (MRR)** against a keyword-search baseline, using resources from final-year Software Engineering students at ICBT Campus.

<!-- When results are available, add them here as a table. -->

## Limitations

This is a research prototype.

- Files are added by upload; there is no automatic folder monitoring yet.
- Users are identified by the `userID` the client sends. Token-based authentication and authorisation would be required before any real deployment.
- Search uses a flat (exact) FAISS index, which is appropriate for personal-scale collections but not for very large ones.
- The neglect rule uses a fixed access-ratio threshold of 0.5; the Isolation Forest contributes an anomaly score recorded with each flagged category.

## Author

**Manudini Dinushika Jayarathne**
[LinkedIn](https://www.linkedin.com/in/manudi-dinushika-3311892a2/) · [GitHub](https://github.com/manudi-ops)
