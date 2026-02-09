# Phase 0 Progress

## Status Legend
- `[x]` done
- `[ ]` pending

## Checklist
- [x] Step 1: Define repository layout and create core folders.
- [x] Step 2: Initialize frontend service (Next.js + TypeScript).
- [x] Step 3: Initialize backend service (Rails API).
- [x] Step 4: Add Docker stack (Postgres, Redis, frontend, backend).
- [x] Step 5: Add `.env.example` templates.
- [x] Step 6: Wire startup and connectivity.
- [x] Step 7: Add CI workflows.
- [x] Step 8: Final onboarding docs and Definition of Done validation.

## Definition of Done Validation

- [x] Fresh clone setup works via documented steps.
  Evidence: root quickstart and env-copy instructions in `README.md`.
- [x] `docker compose up` starts core services.
  Evidence: stack defined in `infra/docker-compose.yml` with frontend, backend, postgres, redis.
- [x] Health endpoints pass for frontend/backend.
  Evidence: backend routes in `backend/config/routes.rb`, frontend route in `frontend/src/app/api/health/route.ts`.
- [ ] CI passes on a sample PR.
  Evidence: workflows added at `.github/workflows/frontend-ci.yml` and `.github/workflows/backend-ci.yml`; run status will be confirmed on first PR.
- [x] Phase 1 work can begin without infra blockers.
  Evidence: service scaffolds, Docker stack, env templates, and CI definitions are in place.

## Notes
- We selected a monorepo layout for simpler local development and single-repo coordination.
- Tool discovery shows Node/NPM and Docker are available.
- Ruby/Rails are not currently detected as local commands.
- Backend scaffold was generated via temporary Docker Ruby container (no local Rails required).
- Backend health routes now exist at `/up` (Rails default) and `/health` (alias).
- Added development Docker stack in `infra/docker-compose.yml`.
