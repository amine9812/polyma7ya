# ⚽ Football Prediction Game

A social football prediction web game where players predict match scores, earn points based on prediction accuracy, and compete with friends in private leagues.

This project does **not** involve real-money betting. It is a competitive prediction game built for entertainment, learning, and friendly competition.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Core Features](#core-features)
- [Scoring System](#scoring-system)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Data Flow](#data-flow)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database and Migrations](#database-and-migrations)
- [Development Commands](#development-commands)
- [API Overview](#api-overview)
- [Football Data Synchronization](#football-data-synchronization)
- [Prediction Locking](#prediction-locking)
- [Real-Time Updates](#real-time-updates)
- [Testing](#testing)
- [Security](#security)
- [Deployment](#deployment)
- [Development Roadmap](#development-roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

The Football Prediction Game allows users to:

1. Create an account.
2. View upcoming football matches.
3. Predict the final score before kickoff.
4. Earn points according to prediction accuracy.
5. Join private leagues with friends.
6. Follow live match status and score updates.
7. Compare results through leaderboards and personal statistics.

The first supported competition can be the UEFA Champions League. The architecture is designed so that additional leagues and competitions can be added later.

---

## Core Features

### Authentication

- User registration
- Login and logout
- Secure session-based authentication
- Email verification
- Password reset
- User profile management

### Match Predictions

- Browse upcoming fixtures
- Submit a predicted home and away score
- Edit predictions before the lock deadline
- Automatically lock predictions at kickoff
- View prediction history
- Display earned points after settlement

### Football Data

- Import competitions, seasons, teams, and fixtures
- Synchronize kickoff times and match status
- Retrieve live scores
- Detect postponed, cancelled, and finished matches
- Reconcile corrected results after the match

### Private Leagues

- Create a private league
- Invite friends using an invitation code
- Join or leave a league
- View league members
- View league-specific rankings

### Leaderboards

- Global leaderboard
- Private league leaderboards
- Competition-specific standings
- Weekly and seasonal rankings
- Tie-breaking rules
- Personal performance statistics

### Live Experience

- Live score updates
- Match-status updates
- Prediction-lock notifications
- Automatic leaderboard refresh
- Server-Sent Events for browser updates

### Administration

- Manage competitions and seasons
- Review synchronization runs
- Retry failed synchronization jobs
- Configure scoring rules
- Inspect provider errors
- View audit logs

---

## Scoring System

The scoring system is configurable and stored in the database.

A suggested default:

| Prediction Result | Points |
|---|---:|
| Exact score | 5 |
| Correct result and goal difference | 3 |
| Correct winner | 2 |
| Correct draw, wrong score | 2 |
| Incorrect result | 0 |

### Example

Final score:

```text
Real Madrid 3-1 Inter
```

Predictions:

| Prediction | Result | Points |
|---|---|---:|
| 3-1 | Exact score | 5 |
| 2-0 | Correct winner and goal difference | 3 |
| 2-1 | Correct winner | 2 |
| 1-1 | Incorrect result | 0 |

The scoring engine should be implemented as a pure Go function so it can be tested independently from the database and HTTP layers.

---

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- React Hook Form
- Zod
- Vitest
- React Testing Library
- Playwright

### Backend

- Go
- `net/http`
- Chi Router
- PostgreSQL
- `pgx/v5`
- `sqlc`
- Goose migrations
- Redis
- Server-Sent Events
- Go structured logging with `slog`

### Infrastructure

- Docker
- Docker Compose
- Caddy
- GitHub Actions
- OpenTelemetry
- Prometheus
- Grafana

### External Football Provider

The application uses a provider abstraction so it is not permanently tied to one football API.

The first implementation can use API-Football for:

- Competitions
- Teams
- Fixtures
- Match status
- Live scores
- Final results

---

## Architecture

The application follows a modular monolith architecture.

```text
React Web Application
        |
        | HTTPS / JSON / SSE
        v
Go Application
├── Authentication
├── Users
├── Competitions
├── Teams
├── Fixtures
├── Predictions
├── Scoring
├── Leagues
├── Leaderboards
├── Notifications
└── Football Provider Integration
        |
        ├── PostgreSQL
        ├── Redis
        └── External Football API
```

The API and background worker are separate processes built from the same Go codebase.

### Main Processes

```text
API process
├── Handles HTTP requests
├── Validates authentication
├── Accepts predictions
├── Returns fixtures and leaderboards
└── Streams live events

Worker process
├── Imports fixtures
├── Polls live matches
├── Updates match status
├── Settles predictions
├── Recalculates leaderboards
└── Retries failed jobs
```

---

## Project Structure

```text
football-prediction-game/
├── backend/
│   ├── cmd/
│   │   ├── api/
│   │   │   └── main.go
│   │   ├── worker/
│   │   │   └── main.go
│   │   └── migrate/
│   │       └── main.go
│   │
│   ├── internal/
│   │   ├── config/
│   │   ├── platform/
│   │   │   ├── database/
│   │   │   ├── redis/
│   │   │   ├── logging/
│   │   │   └── httpserver/
│   │   │
│   │   ├── auth/
│   │   ├── users/
│   │   ├── competitions/
│   │   ├── teams/
│   │   ├── fixtures/
│   │   ├── predictions/
│   │   ├── scoring/
│   │   ├── leagues/
│   │   ├── leaderboards/
│   │   ├── notifications/
│   │   └── footballprovider/
│   │       ├── provider.go
│   │       └── apifootball/
│   │
│   ├── db/
│   │   ├── migrations/
│   │   ├── queries/
│   │   └── generated/
│   │
│   ├── tests/
│   ├── sqlc.yaml
│   ├── go.mod
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── api/
│   │   ├── components/
│   │   ├── features/
│   │   │   ├── authentication/
│   │   │   ├── fixtures/
│   │   │   ├── predictions/
│   │   │   ├── leagues/
│   │   │   ├── leaderboard/
│   │   │   └── profile/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── schemas/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── deployments/
│   ├── caddy/
│   └── docker/
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── database.md
│   └── scoring-rules.md
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
├── Makefile
├── .env.example
├── .gitignore
└── README.md
```

---

## Data Flow

### Prediction Submission

```text
User selects a fixture
        |
        v
React validates the score
        |
        v
PUT /api/v1/fixtures/{fixtureID}/prediction
        |
        v
Go verifies:
- User is authenticated
- Fixture exists
- Fixture is still open
- Scores are valid
        |
        v
Prediction is inserted or updated in PostgreSQL
        |
        v
API returns the saved prediction
```

### Match Settlement

```text
External football provider marks match as finished
        |
        v
Worker retrieves final result
        |
        v
Fixture is updated in PostgreSQL
        |
        v
All predictions are loaded
        |
        v
Scoring engine calculates points
        |
        v
Prediction scores are stored
        |
        v
Leaderboards are recalculated
        |
        v
Redis event is published
        |
        v
Connected browsers receive an SSE update
```

---

## Getting Started

### Prerequisites

Install:

- Go 1.24 or later
- Node.js 22 or later
- npm 10 or later
- Docker
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/your-organization/football-prediction-game.git
cd football-prediction-game
```

### 2. Create the Environment File

```bash
cp .env.example .env
```

Update the values inside `.env`.

### 3. Start the Development Environment

```bash
docker compose up --build
```

Expected local services:

| Service | Address |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend API | `http://localhost:8080` |
| PostgreSQL | `localhost:5432` |
| Redis | `localhost:6379` |

### 4. Run Database Migrations

```bash
make migrate-up
```

### 5. Seed Development Data

```bash
make seed
```

### 6. Open the Application

Visit:

```text
http://localhost:5173
```

---

## Environment Variables

Example `.env` file:

```env
APP_ENV=development
HTTP_PORT=8080

FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:8080

DATABASE_URL=postgres://game:password@postgres:5432/game?sslmode=disable
REDIS_URL=redis://redis:6379

SESSION_SECRET=replace-with-a-long-random-value
SESSION_COOKIE_NAME=football_game_session
SESSION_DURATION_HOURS=168

FOOTBALL_PROVIDER=api_football
API_FOOTBALL_BASE_URL=https://v3.football.api-sports.io
API_FOOTBALL_KEY=replace-with-your-provider-key

PREDICTION_LOCK_MINUTES_BEFORE_KICKOFF=0

LOG_LEVEL=debug
OTEL_ENABLED=false
```

Never commit real secrets to the repository.

---

## Database and Migrations

### Main Tables

```text
users
sessions
competitions
seasons
teams
fixtures
predictions
scoring_rules
prediction_scores
leagues
league_members
league_invitations
leaderboard_snapshots
provider_sync_runs
notifications
audit_logs
```

### Run Migrations

```bash
make migrate-up
```

### Roll Back the Latest Migration

```bash
make migrate-down
```

### Create a New Migration

```bash
make migration name=create_predictions_table
```

### Generate Go Code from SQL

```bash
make sqlc
```

---

## Development Commands

Recommended Makefile commands:

```bash
make dev
make build
make test
make test-backend
make test-frontend
make test-e2e
make lint
make format
make migrate-up
make migrate-down
make seed
make sqlc
make docker-up
make docker-down
make logs
```

### Run the Backend API Without Docker

```bash
cd backend
go run ./cmd/api
```

### Run the Worker Without Docker

```bash
cd backend
go run ./cmd/worker
```

### Run the Frontend Without Docker

```bash
cd frontend
npm install
npm run dev
```

---

## API Overview

Base URL:

```text
/api/v1
```

### Authentication

```http
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/verify-email
POST /api/v1/auth/request-password-reset
POST /api/v1/auth/reset-password
GET  /api/v1/me
```

### Competitions and Fixtures

```http
GET /api/v1/competitions
GET /api/v1/competitions/{competitionID}
GET /api/v1/competitions/{competitionID}/fixtures
GET /api/v1/fixtures/upcoming
GET /api/v1/fixtures/live
GET /api/v1/fixtures/{fixtureID}
```

### Predictions

```http
PUT /api/v1/fixtures/{fixtureID}/prediction
GET /api/v1/fixtures/{fixtureID}/prediction
GET /api/v1/predictions/me
DELETE /api/v1/fixtures/{fixtureID}/prediction
```

Deleting or changing a prediction is allowed only before the lock deadline.

### Leagues

```http
POST   /api/v1/leagues
GET    /api/v1/leagues
GET    /api/v1/leagues/{leagueID}
PATCH  /api/v1/leagues/{leagueID}
POST   /api/v1/leagues/{leagueID}/join
POST   /api/v1/leagues/{leagueID}/invite
DELETE /api/v1/leagues/{leagueID}/leave
```

### Leaderboards

```http
GET /api/v1/leaderboards/global
GET /api/v1/leagues/{leagueID}/leaderboard
GET /api/v1/competitions/{competitionID}/leaderboard
```

### Live Events

```http
GET /api/v1/events
```

Possible event types:

```text
fixture.updated
fixture.started
fixture.finished
prediction.locked
leaderboard.updated
notification.created
```

---

## Football Data Synchronization

The frontend must never call the external football API directly.

Correct flow:

```text
External Football API
        |
        v
Go Worker
        |
        v
PostgreSQL
        |
        v
Go API
        |
        v
React Frontend
```

### Synchronization Schedules

#### Upcoming Fixtures

Run every 6 to 12 hours.

Responsibilities:

- Import new fixtures
- Update kickoff times
- Update venues
- Detect postponed matches
- Detect cancelled matches

#### Pre-Match Verification

Run every 5 minutes for fixtures starting within the next two hours.

Responsibilities:

- Confirm kickoff time
- Confirm match status
- Trigger prediction locking

#### Live Matches

Run every 15 to 60 seconds while at least one tracked match is live.

Responsibilities:

- Update score
- Update match period
- Update match status
- Publish live events

#### Final Result Settlement

Run immediately after a match is marked as finished.

Responsibilities:

- Save the final score
- Calculate prediction points
- Recalculate leaderboards
- Publish settlement events

#### Reconciliation

Run several hours after settlement.

Responsibilities:

- Detect provider corrections
- Recalculate affected predictions
- Update leaderboards safely
- Record changes in audit logs

---

## Prediction Locking

Prediction locking must be enforced by the backend.

A prediction is accepted only when:

```text
fixture.status = scheduled
AND
current server time < prediction lock deadline
```

Recommended initial rule:

```text
Lock predictions exactly at kickoff.
```

Alternative:

```text
Lock predictions five minutes before kickoff.
```

All dates should be stored in UTC.

The frontend may disable the form for usability, but the backend remains the authority.

---

## Real-Time Updates

The first version uses Server-Sent Events.

SSE is appropriate for:

- Live scores
- Match-status changes
- Prediction locking
- Leaderboard updates
- User notifications

WebSockets are not required unless the application later adds:

- Live chat
- Two-way match rooms
- Multiplayer interactions
- Real-time reactions

Redis Pub/Sub distributes events between the worker and one or more API instances.

---

## Testing

### Backend Tests

Use:

- Go `testing`
- `httptest`
- `testcontainers-go`
- `go-cmp`

Test categories:

```text
Unit tests
├── Scoring rules
├── Outcome calculation
├── Prediction deadlines
├── Tie-breaking
└── Match-state transitions

Integration tests
├── PostgreSQL repositories
├── Session creation
├── Prediction submission
├── League membership
└── Match settlement

API tests
├── Authentication
├── Authorization
├── Input validation
├── Late prediction rejection
└── Duplicate request handling
```

### Frontend Tests

Use:

- Vitest
- React Testing Library
- Playwright

Critical end-to-end scenario:

```text
Register
→ Log in
→ Join a private league
→ Submit a prediction
→ Fixture becomes locked
→ Match result is synchronized
→ Points are awarded
→ Leaderboard is updated
```

### Run Tests

```bash
make test
```

---

## Security

The application should implement:

- Secure password hashing
- Opaque server-side sessions
- `HttpOnly` cookies
- `Secure` cookies in production
- `SameSite=Lax`
- CSRF protection
- Request validation
- Rate limiting
- Login attempt throttling
- Email verification
- Password reset token expiration
- API timeout limits
- External provider retry limits
- Audit logging
- Secret management
- Database transaction boundaries

Do not store authentication tokens in browser `localStorage`.

Do not expose the external football provider key to the frontend.

---

## Deployment

Recommended production flow:

```text
Cloudflare
    |
    v
Caddy
    |
    ├── React static files
    └── Go API
            |
            ├── PostgreSQL
            ├── Redis
            └── Worker
```

### Production Services

```text
frontend
backend-api
backend-worker
postgres
redis
caddy
```

For production, PostgreSQL and Redis may be replaced with managed services.

### Build

```bash
make build
```

### Production Start

```bash
docker compose -f docker-compose.production.yml up -d
```

### CI/CD Pipeline

GitHub Actions should:

1. Install dependencies.
2. Run backend tests.
3. Run frontend tests.
4. Run linters.
5. Build Docker images.
6. Run database migration checks.
7. Push images to a registry.
8. Deploy to the production environment.

---

## Development Roadmap

### Phase 1 — Foundation

- [ ] Initialize Go backend
- [ ] Initialize React frontend
- [ ] Add PostgreSQL
- [ ] Add Redis
- [ ] Add Docker Compose
- [ ] Add migrations
- [ ] Add structured logging
- [ ] Add health-check endpoints

### Phase 2 — Authentication

- [ ] Registration
- [ ] Login
- [ ] Logout
- [ ] Session management
- [ ] Email verification
- [ ] Password reset
- [ ] User profile

### Phase 3 — Football Data

- [ ] Provider interface
- [ ] API-Football implementation
- [ ] Competition import
- [ ] Team import
- [ ] Fixture synchronization
- [ ] Live match synchronization
- [ ] Synchronization monitoring

### Phase 4 — Predictions

- [ ] Prediction submission
- [ ] Prediction editing
- [ ] Prediction locking
- [ ] Prediction history
- [ ] Scoring engine
- [ ] Match settlement

### Phase 5 — Social Competition

- [ ] Private leagues
- [ ] Invitation codes
- [ ] League membership
- [ ] Global leaderboard
- [ ] League leaderboard
- [ ] Player statistics

### Phase 6 — Live Experience

- [ ] Server-Sent Events
- [ ] Live scores
- [ ] Live match status
- [ ] Leaderboard refresh
- [ ] Notifications

### Phase 7 — Production Readiness

- [ ] Integration tests
- [ ] End-to-end tests
- [ ] Rate limiting
- [ ] Monitoring
- [ ] Metrics
- [ ] Tracing
- [ ] CI/CD
- [ ] Production deployment
- [ ] Backups
- [ ] Incident documentation

### Future Features

- [ ] Additional competitions
- [ ] Tournament brackets
- [ ] Player and event predictions
- [ ] Achievement system
- [ ] Badges
- [ ] Streaks
- [ ] Weekly challenges
- [ ] Public leagues
- [ ] Mobile application
- [ ] Push notifications
- [ ] Match discussion rooms

---

## Contributing

### Branch Naming

```text
feature/prediction-submission
fix/late-prediction-validation
refactor/scoring-engine
docs/api-documentation
test/fixture-settlement
```

### Commit Style

Use clear, focused commit messages:

```text
feat: add prediction submission endpoint
fix: reject predictions after kickoff
refactor: extract scoring engine
test: add exact score settlement cases
docs: document football provider integration
```

### Pull Request Requirements

A pull request should:

- Explain the problem being solved
- Describe the implementation
- Include tests
- Pass linting and CI
- Avoid unrelated changes
- Include screenshots for UI changes
- Document database migrations
- Mention any new environment variables

---

## License

Add the selected license before publishing the repository.

Suggested options:

- MIT for a permissive open-source project
- Apache 2.0 for a permissive license with explicit patent terms
- Private repository with no public license during early development

---

## Project Status

The project is currently in the architecture and initial implementation stage.

Initial objective:

> Deliver a reliable Champions League score-prediction game with secure accounts, automatic fixture synchronization, private friend leagues, configurable scoring, and live leaderboard updates.

---

## Team

Add the project members here:

```text
Product and Game Design:
- Name

Backend Development:
- Name

Frontend Development:
- Name

Infrastructure and DevOps:
- Name
```

---

## Important Product Rule

This application is a prediction game only.

It does not process wagers, deposits, withdrawals, financial rewards, or real-money betting transactions.
