# ThiPe

ThiPe is an AI-powered personal organisation and knowledge management MVP. It turns
unstructured notes into reviewed, actionable tasks and identifies potential relationships
between existing work through Connection Radar.

## MVP workflow

1. Capture a note.
2. Analyse the note with an LLM through the FastAPI backend.
3. Review and correct extracted summary and actions.
4. Persist approved notes and tasks in SQLite.
5. Identify potentially related or duplicate tasks.

## Technology

- React + Vite frontend
- Python + FastAPI backend
- Pydantic response validation
- SQLite + SQLAlchemy persistence
- Gemini API or an equivalent LLM provider
- Pytest backend testing

## Repository structure

The initial repository structure is:

```text
backend/
└── app/
    ├── api/
    │   └── routes/
    ├── models/
    ├── schemas/
    └── services/
frontend/
samples/
docs/
```

## Development

### Frontend

The React + Vite frontend setup is documented in [frontend/README.md](frontend/README.md).

### Backend

Backend dependencies are listed in `backend/requirements.txt`. Create and activate a
virtual environment, then install them with `pip install -r backend/requirements.txt`.
Copy the root `.env.example` to `.env` for local settings; put any real API key only
in `.env`.

Development is tracked through GitHub milestones and issues in this repository.
