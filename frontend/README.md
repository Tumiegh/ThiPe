# ThiPe frontend

The frontend uses React and Vite.

## Run locally

```bash
cp .env.example .env.local
npm install
npm run dev
```

Vite serves the application locally. Requests under `/api` are forwarded to the
FastAPI server at `BACKEND_URL`, which defaults to `http://127.0.0.1:8000`.
Frontend API calls should use the shared client in `src/services/api.js`.
