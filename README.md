# TubeDrop

TubeDrop is a self-hosted YouTube downloader featuring a React + Vite frontend, FastAPI backend, and Python worker powered by yt-dlp and ffmpeg. Jobs are queued through Redis with real-time progress delivered over WebSockets. Artifacts and metadata are stored on a durable volume backed by SQLite.

## Features

- Submit single URLs, playlists, or multi-line batches for video/audio downloads.
- Choose presets (e.g., 1080p MP4, MP3 320kbps) with advanced options (metadata embedding, audio normalization, trim ranges).
- Live queue dashboard with progress bars, retry/cancel actions, and sticky active summary.
- Job detail view including metadata, logs, artifacts, and raw error traces.
- Settings UI for concurrency, retention, output directory, and allowed formats.
- Dockerized deployment with persistent `/data` volume for SQLite DB and artifacts.

### Feature Details

- **Submission**: Single video, playlist, or multi-line batch input; server validates and queues jobs.
- **Formats & presets**: Quick presets for common targets plus advanced toggles for metadata embedding and normalization.
- **Progress & control**: WebSocket-powered progress updates, active queue summary, and per-job retry/cancel.
- **Artifacts & logs**: Per-job output folder with downloadable artifacts, along with log stream and error trace.
- **Persistence**: SQLite-backed metadata plus `/data` volume for durable artifacts across restarts.
- **Configuration**: UI controls for worker concurrency, retention, output directory, and allowed formats.

## Architecture

| Component | Tech | Description |
|-----------|------|-------------|
| `frontend` | React, Vite, Tailwind, Zustand | SPA that consumes REST + WebSocket APIs. |
| `api` | FastAPI, SQLModel, Redis | REST/WS endpoints, SQLite persistence, progress fan-out. |
| `worker` | Python + yt-dlp + ffmpeg | Consumes Redis queue, performs downloads, emits progress/logs. |
| `redis` | Redis 7 | Queue and pub/sub backbone. |

Artifacts live under `/data/artifacts/<jobId>` while SQLite is stored at `/data/app.db`. Containers share the `data` volume ensuring restarts are safe.

## Getting Started

### Prerequisites

- Docker & Docker Compose v2
- (Optional) Node.js 20+ and Python 3.12+ for local dev without containers

### Environment

Copy `.env.example` to `.env` and adjust as needed (ports, directories, concurrency). Core values:

```
VITE_API_BASE=/api/v1
VITE_API_PROXY_TARGET=http://localhost:8001
DATABASE_URL=sqlite+aiosqlite:///data/app.db
REDIS_URL=redis://redis:6379/0
FILES_DIR=/data/artifacts
WORKER_CONCURRENCY=2
```

### Run via Docker Compose

```bash
docker compose up --build
```

Services:

- Frontend: http://localhost:5173
- API: http://localhost:8001/api/v1
- Redis: localhost:6379

### Local Development

1. **Backend**
   ```bash
   cd api
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Worker**
   ```bash
   cd worker
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   python -m app.main
   ```

3. **Frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

Ensure Redis is running locally (`docker run -p 6379:6379 redis:7-alpine`) and that `/data` directories exist or adjust `FILES_DIR`.

### Testing

API tests:
```bash
cd api
pytest
```

## Legal Notice

TubeDrop is intended for personal, lawful use only. Some platforms forbid downloading or redistributing content. TubeDrop does not bypass DRM. Operators are responsible for complying with YouTube and other platform terms.

## Roadmap Highlights

- v1.1: Playlist auto-expansion UI, subtitle downloads, enhanced batch submission.
- v1.2: Optional S3/MinIO storage with signed URLs.
- v1.3: Optional OIDC auth and per-user quotas for multi-user deployments.



