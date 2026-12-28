# SYNTRA

SYNTRA is an AI-powered personal organisation and knowledge management MVP. It turns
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

The implementation will follow this planned structure:

```text
backend/
frontend/
samples/
docs/
.github/
```

## Development

Detailed setup instructions will be added as the project foundation is implemented.
Development is tracked through GitHub milestones and issues in this repository.