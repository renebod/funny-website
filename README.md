# 🦆 funny-website

A deliberately unserious one-page website from **Chaos Goose Labs**: jokes, excuses, compliments, fortunes, harmless chaos, and a goose that absolutely has a business plan.

The frontend is built with **Svelte + Vite**. The backend is a small **FastAPI** service managed with **uv**. In development, Vite proxies `/api` requests to FastAPI; in production, FastAPI can serve the built frontend from a single process.

## ✨ What's inside

- A colorful, responsive landing page with parallax, animations, emojis, and questionable science.
- Live API-powered widgets:
  - 🎤 Joke-o-tron
  - 🫠 Excuse-o-matic 3000
  - ✨ Compliment Cannon
  - 🔮 Extremely reliable fortune
  - 🦆 A goose whose mood escalates the more you honk it
- Graceful fallback jokes and messages if the API is unavailable.
- An interactive goose. This is the most important feature.

## 📁 Project structure

```text
funny-website/
├── backend/                 # FastAPI application (uv project)
│   ├── pyproject.toml
│   ├── uv.lock
│   └── src/backend/main.py  # API routes + static-file serving
└── frontend/                # Svelte + Vite application
    ├── index.html
    ├── package.json
    ├── vite.config.js       # /api -> http://127.0.0.1:8000
    └── src/
        ├── App.svelte
        ├── app.css
        └── main.js
```

## ✅ Prerequisites

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/) for the backend
- Node.js and npm for the frontend

## 🚀 Local development

You need two terminals: one for the API and one for the frontend.

### 1. Start the backend

```bash
cd backend
uv sync
uv run backend
```

The API will be available at <http://127.0.0.1:8000>. Interactive FastAPI docs are at <http://127.0.0.1:8000/docs>.

The `backend` command is defined in `pyproject.toml` and runs Uvicorn with reload enabled. You can also run the app directly:

```bash
cd backend
uv run uvicorn backend.main:app --reload
```

### 2. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually <http://127.0.0.1:5173>). Requests to `/api/...` are proxied to the backend automatically, so no CORS configuration is needed during development.

## 🔌 API endpoints

All endpoints return JSON and live under `/api`.

| Endpoint | Response | Description |
| --- | --- | --- |
| `GET /api/health` | `{"status": "ok", "mood": "..."}` | Health check with a random mood |
| `GET /api/joke` | `{"setup": "...", "punchline": "..."}` | A programming joke |
| `GET /api/excuse` | `{"excuse": "..."}` | An excuse for anything |
| `GET /api/compliment` | `{"compliment": "..."}` | A suspiciously specific compliment |
| `GET /api/fortune` | `{"fortune": "..."}` | A snack-adjacent prediction |
| `GET /api/chaos` | `{"chaos": "..."}` | A tiny dose of harmless chaos |

For example:

```bash
curl http://127.0.0.1:8000/api/excuse
```

## 🏗️ Building and serving as one app

FastAPI serves `frontend/dist` when that directory exists at startup. To run the whole site from one process:

```bash
cd frontend
npm install
npm run build

cd ../backend
uv sync
uv run uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Then visit <http://127.0.0.1:8000>.

> The static mount is configured when the app starts, so build the frontend **before** starting the backend.

Useful frontend scripts:

```bash
npm run dev      # Start the Vite dev server
npm run build    # Create frontend/dist
npm run preview  # Preview the production build
```

## 🛠️ Troubleshooting

- **Widgets show fallback messages:** Make sure the backend is running on port 8000 and try refreshing the page.
- **`frontend/dist` is not served:** Build the frontend, then restart the backend.
- **Port 8000 is already in use:** Stop the other process or run Uvicorn on a different port. If you do, update the proxy target in `frontend/vite.config.js`.
- **Styling looks wrong:** The page loads Google Fonts; an offline connection will fall back to system fonts.

## 🦢 Final note

No geese were harmed in the making of this project. One was mildly confused.
