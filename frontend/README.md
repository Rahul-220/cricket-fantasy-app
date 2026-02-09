# Frontend (Next.js)

## Purpose

Next.js frontend for the fantasy app UI.

## Local Run (Docker Compose)

From repo root:

```bash
docker compose -f infra/docker-compose.yml up --build
```

Frontend is available at `http://localhost:3000`.

## Frontend Health Endpoint

- `GET /api/health`

Example:

```bash
curl http://localhost:3000/api/health
```

## CI Commands

The frontend CI workflow runs:

```bash
npm ci
npm run lint
npm run build
```
