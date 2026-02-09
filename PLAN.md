# Cricket Fantasy App - System Design and Build Plan

## 1) Product Scope (Current)
- Only free contests
- Each user can join only one contest per match
- Cricket fantasy scoring with live leaderboard

## 2) Recommended Tech Stack

### Frontend
- React (TypeScript)
- Next.js (for routing, SSR where useful, good DX)
- Tailwind CSS (fast UI development)
- React Query (server state)

### Backend
- Ruby on Rails API-only mode
- PostgreSQL (primary relational DB)
- Redis (caching + background jobs)
- Sidekiq (background workers)

### Infra
- Docker + docker-compose for local setup
- Render/Railway/Fly or AWS for deployment
- S3-compatible storage for static assets
- OpenAPI/Swagger for API documentation

## 3) Why React + Rails is a strong choice
- Rails gives fast backend development and mature conventions.
- ActiveRecord fits contest/team/leaderboard relational models well.
- React gives flexibility for rich live fantasy UI.
- Your existing Rails experience reduces delivery risk and onboarding time.

## 4) User Flow (Free Single-Contest)
1. User signs up/logs in.
2. User opens Match Lobby (upcoming/live/completed).
3. User selects an upcoming match.
4. User creates fantasy team with constraints:
   - total credits cap
   - role constraints
   - max players per real team
   - captain/vice-captain
5. User joins the single free contest for that match.
6. At deadline, team is locked.
7. During match, points update live and leaderboard rank changes.
8. After match completion and scoring finalization, final leaderboard is shown.
9. User sees contest history and performance stats.

## 5) Step-by-Step Delivery Plan

### Phase 0: Project Setup
- Create frontend and backend repos/services
- Setup monorepo or two-repo structure
- Add Docker for Postgres + Redis + app services
- CI setup (lint + tests)
- Detailed execution checklist: `plans/phase-0/PHASE0_PLAN.md`

### Phase 1: Core Foundation
- Auth (email/phone OTP or simple email/password for MVP)
- Basic user profile
- Match ingestion service (external cricket feed stub first)
- Admin panel (minimal) to create matches manually if feed not ready

### Phase 2: Team Builder
- Player catalog per match
- Team creation constraints engine
- Save/edit team until lock deadline
- Prevent invalid team submissions

### Phase 3: Contest Join (Single Free)
- Exactly one contest per match
- One entry per user per match
- Join flow with validations
- Contest participation tracking

### Phase 4: Live Scoring + Leaderboard
- Ball/event ingestion pipeline
- Rules-based scoring engine
- Incremental leaderboard updates (Redis + DB persistence)
- Live API/WebSocket updates to frontend

### Phase 5: Results + History
- Match close + score finalization workflow
- Final leaderboard snapshot
- User history page (past contests, rank, total points)

### Phase 6: Reliability + Security
- Rate limits, audit logs, input validation
- Background job retries + dead-letter handling
- Monitoring, error tracking, alerts
- Load/performance testing for live matches

## 6) High-Level Architecture

```mermaid
flowchart LR
    UI[React App] --> API[Rails API]

    API --> AUTH[Auth Module]
    API --> MATCH[Match Module]
    API --> TEAM[Team Module]
    API --> CONTEST[Single Free Contest Module]
    API --> SCORE[Scoring Engine]
    API --> LEAD[Leaderboard Module]
    API --> ADMIN[Admin Module]

    MATCH --> FEED[Cricket Data Feed]
    SCORE --> FEED

    API --> PG[(PostgreSQL)]
    SCORE --> REDIS[(Redis)]
    LEAD --> REDIS

    API --> JOBS[Sidekiq Workers]
    JOBS --> PG
    JOBS --> REDIS
```

## 7) Initial Data Model (MVP)
- users
- matches
- players
- match_players (player availability per match)
- fantasy_teams
- fantasy_team_players
- contests (single free contest per match)
- contest_entries (unique: user_id + match_id)
- scoring_events
- leaderboard_snapshots

## 8) API Surface (First Cut)
- `POST /auth/signup`
- `POST /auth/login`
- `GET /matches`
- `GET /matches/:id/players`
- `POST /matches/:id/team`
- `PUT /matches/:id/team` (before lock)
- `POST /matches/:id/join`
- `GET /matches/:id/leaderboard`
- `GET /me/history`

## 9) Non-Goals (for now)
- Paid contests and wallet
- Multi-contest entry
- Referral/coupon systems
- Advanced analytics and social features

## 10) Immediate Next Tasks
1. Scaffold Rails API app and React app.
2. Implement database schema and migrations for core entities.
3. Build auth + matches list endpoints.
4. Build team creation validations.
5. Build join contest API with uniqueness constraints.

## 11) Phase 0 Detailed Plan
- Folder: `plans/phase-0/`
- Primary doc: `plans/phase-0/PHASE0_PLAN.md`
- Scope: actionable setup checklist for repo layout, service scaffolding, Docker stack, env setup, CI, and Definition of Done for Phase 0.
