# Backend (Rails API)

## Purpose

Rails API service for the fantasy app backend.

## Local Run (Docker Compose)

From repo root:

```bash
docker compose -f infra/docker-compose.yml up --build
```

Backend is available at `http://localhost:3001`.

## Health Endpoints

- `GET /up`
- `GET /health`

Example:

```bash
curl http://localhost:3001/health
```

## CI Command

The backend CI workflow runs:

```bash
bin/ci
```

`bin/ci` executes setup, linting, security checks, and tests as defined in `config/ci.rb`.
