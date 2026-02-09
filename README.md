# Cricket Fantasy App

A full-stack fantasy cricket app built in phases.

## Current Focus

Phase 0 is foundation work: project structure, local containerized setup, environment templates, and CI.

## Repository Layout

- `frontend/`: Next.js (React + TypeScript) app
- `backend/`: Rails API app
- `infra/`: Docker and local infrastructure files
- `.github/workflows/`: CI pipelines
- `plans/`: planning docs and phase checklists

## Planning Docs

- Main roadmap: `PLAN.md`
- Phase 0 checklist: `plans/phase-0/PHASE0_PLAN.md`
- Phase 0 progress: `plans/phase-0/PROGRESS.md`

## Prerequisites

- Docker Desktop (or Docker Engine + Compose)
- Git

## Setup

Copy environment templates:

```bash
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

PowerShell:

```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env.local
```

## Run Locally

From repository root:

```bash
docker compose -f infra/docker-compose.yml up --build
```

Service URLs:
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:3001`

## Health Checks

Backend:

```bash
curl http://localhost:3001/health
```

Frontend:

```bash
curl http://localhost:3000/api/health
```

PowerShell:

```powershell
Invoke-RestMethod http://localhost:3001/health
Invoke-RestMethod http://localhost:3000/api/health
```

## CI Workflows

- Frontend checks: `.github/workflows/frontend-ci.yml`
- Backend checks: `.github/workflows/backend-ci.yml`

Triggers:
- Pull requests
- Pushes to `main`

## Local Development Notes

- Backend container runs on internal `3000`, mapped to host `3001`.
- Docker service hostnames used in container network:
  - Postgres: `postgres`
  - Redis: `redis`
- Frontend browser requests should target `http://localhost:3001`.
