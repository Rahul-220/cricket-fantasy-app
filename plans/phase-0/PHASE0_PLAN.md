# Phase 0 Detailed Plan - Project Setup

This document expands Phase 0 from the main roadmap in `PLAN.md`.

## Goal
Set up a reliable local and CI-ready foundation so Phase 1 can start without setup blockers.

## Step-by-Step Instructions

1. Define repository layout
- Choose `monorepo` (recommended) or `two-repo` structure.
- If monorepo, use:
  - `frontend/` for Next.js + TypeScript
  - `backend/` for Rails API
  - `infra/` for Docker and local infra scripts
  - `.github/workflows/` for CI

2. Initialize frontend service
- Scaffold Next.js app in `frontend/`.
- Enable ESLint, Prettier, strict TypeScript config.
- Add a simple health page/route to confirm startup.

3. Initialize backend service
- Scaffold Rails API app in `backend/`.
- Configure PostgreSQL as primary database.
- Add Redis and Sidekiq base setup.
- Add `/health` endpoint.

4. Build local container stack
- Create `infra/docker-compose.yml` with:
  - `postgres`
  - `redis`
  - `backend`
  - `frontend`
- Add Dockerfiles for backend and frontend.
- Use named volumes for persistence.

5. Standardize environment variables
- Add `.env.example` at root and service level as needed.
- Define `DATABASE_URL`, `REDIS_URL`, app ports, and environment values.
- Ensure container-to-container hostnames are used in Docker context.

6. Wire service startup and connectivity
- Verify `docker compose up` starts all services.
- Verify backend connects to Postgres and Redis.
- Verify frontend can reach backend API URL.

7. Add CI for lint and tests
- Add GitHub Actions workflows for frontend and backend.
- Frontend checks: install, lint, typecheck, tests.
- Backend checks: bundle install, lint, tests.
- Run workflows on pull requests and main pushes.

8. Add developer onboarding docs and scripts
- Update root `README.md` with quickstart.
- Include setup, run, test, and lint commands.
- Optionally add helper scripts or Make targets.

## Definition of Done
- Fresh clone setup works via documented steps.
- `docker compose up` starts core services.
- Health endpoints pass for frontend/backend.
- CI passes on a sample PR.
- Phase 1 work can begin without infra blockers.
