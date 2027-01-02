# Pulse

Personal health and habit tracker. Log sleep, wake time, workouts, focus score, and energy; view trends. Also a portfolio project — should look and feel like production software.

**Target:** deployed with a live demo link and clear README by March 2027.

## Stack

- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL, Pydantic, pytest
- **Frontend:** React + TypeScript (Vite)
- **Infra:** Docker + Docker Compose, GitHub Actions CI

## Project structure

```
Pulse/
  backend/
    app/
      main.py          # FastAPI app, router registration
      config.py        # settings from env vars
      database.py      # engine, session, Base
      auth.py          # JWT and password hashing
      models/          # SQLAlchemy models
      schemas/         # Pydantic request/response models
      routers/         # API endpoints, one file per resource
      services/        # business logic (streaks, summaries, insights)
    tests/
    requirements.txt
    Dockerfile
  frontend/            # React + TypeScript app
  docker-compose.yml
  .env.example
  .gitignore
  .github/workflows/ci.yml
```

## Code standards

- Routers stay thin; business logic lives in `services/`.
- Validate all input with Pydantic; return clear HTTP errors.
- Secrets from environment variables, never committed.
- Type hints everywhere; small, single-purpose functions.
- Every endpoint gets tests (success + failure cases).
- Alembic migrations once models stabilize.

## Collaboration rules

- Jonah writes all implementation code. Claude does not write logic or full files.
- Claude may create empty folders, placeholder files, `.gitignore`, and config scaffolding (no logic).
- Claude reviews code, explains concepts, describes approaches, and points to docs.
- Be honest about weaknesses.

## Milestones

1. Repo setup, virtual env, FastAPI app with `GET /health`
2. Database models and daily check-in endpoint
3. Validation, error handling, auth
4. Tests and CI
5. Frontend: check-in form, then charts
6. Dockerize, deploy, README with screenshot or demo GIF
7. Insights and polish

## Features

- **MVP:** daily check-in (form + API), habit streak counter, weekly summary
- **Next:** user accounts (JWT auth), trend charts, sleep vs. energy insight, goal tracking
- **Later:** wearables, mobile app, AI features
