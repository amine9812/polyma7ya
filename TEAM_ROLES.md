# ⚽ Football Prediction Game — Team Role Selection

> **Goal:** Split the project by complete features, not by “frontend vs backend.”  
> Every person owns one major product area and works across the full stack when needed.

---

## 🧭 Quick Role Overview

| Role | Main Mission | Backend | Frontend | Database | Live/Jobs | Best Fit |
|---|---|:---:|:---:|:---:|:---:|---|
| 🔴 **Football Data & Live Matches** | Bring real football competitions, fixtures, scores, and live updates into the app | ✅ | ✅ | ✅ | ✅ | APIs, Go concurrency, real-time systems |
| 🟠 **Predictions & Scoring** | Let users predict scores, lock predictions, and calculate points | ✅ | ✅ | ✅ | ✅ | Business logic, validation, testing |
| 🟢 **Leagues & Leaderboards** | Build private leagues, invitations, rankings, and competition between friends | ✅ | ✅ | ✅ | ⚪ | Social features, SQL, statistics |
| 🟣 **Accounts, Profiles & Notifications** | Handle users, authentication, profiles, app navigation, and alerts | ✅ | ✅ | ✅ | ✅ | Security, UX, shared app features |

**Legend:** ✅ Major responsibility · ⚪ Limited responsibility

---

# 🔴 Role 1 — Football Data & Live Match Center

## 🎯 Mission

Connect the application to the football provider and keep matches synchronized before, during, and after each game.

## 🧩 Main Features

- Competitions and seasons
- Champions League and other leagues
- Teams and fixtures
- Upcoming-match list
- Live scores and match status
- Finished, postponed, and cancelled matches
- Automatic database synchronization
- Provider errors and rate-limit handling

## 🛠 Technologies Touched

| Area | Technologies |
|---|---|
| Backend | Go, Chi, HTTP clients, JSON |
| Database | PostgreSQL, pgx, sqlc, Goose |
| Frontend | React, TypeScript, TanStack Query |
| Live systems | Go workers, Redis, SSE |
| External service | Football API |

## 📦 Main Ownership

```text
backend/internal/competitions/
backend/internal/teams/
backend/internal/fixtures/
backend/internal/footballprovider/
frontend/src/features/fixtures/
```

## ✅ Final Result

Users can select a competition, see its games, follow a match live, and have the final result saved automatically.

---

# 🟠 Role 2 — Predictions & Scoring

## 🎯 Mission

Build the complete prediction lifecycle, from entering a score to receiving points after the match.

## 🧩 Main Features

- Submit and edit predictions
- Prevent duplicate predictions
- Lock predictions at kickoff
- Prediction history
- Exact-score detection
- Correct winner and goal-difference detection
- Automatic point calculation
- Recalculate points after corrected results
- Configurable scoring rules

## 🛠 Technologies Touched

| Area | Technologies |
|---|---|
| Backend | Go, Chi, validation, transactions |
| Database | PostgreSQL, pgx, sqlc, Goose |
| Frontend | React, TypeScript, forms, Zod |
| Background logic | Match settlement worker |
| Testing | Go testing, integration tests |

## 📦 Main Ownership

```text
backend/internal/predictions/
backend/internal/scoring/
frontend/src/features/predictions/
backend/db/queries/predictions.sql
```

## ✅ Final Result

Users can predict before kickoff, cannot modify late predictions, and receive the correct number of points after the match.

---

# 🟢 Role 3 — Private Leagues & Leaderboards

## 🎯 Mission

Create the social and competitive side of the game.

## 🧩 Main Features

- Create private leagues
- Join using an invitation code
- Invite or remove members
- Leave a league
- Global leaderboard
- Private-league leaderboard
- Competition and seasonal rankings
- Tie-breaking rules
- Ranking history and statistics

## 🛠 Technologies Touched

| Area | Technologies |
|---|---|
| Backend | Go, Chi, permissions, ranking logic |
| Database | PostgreSQL, advanced SQL, sqlc |
| Frontend | React, TypeScript, tables, filters |
| Cache | Redis for popular rankings |
| Testing | Ranking and permission tests |

## 📦 Main Ownership

```text
backend/internal/leagues/
backend/internal/leaderboards/
frontend/src/features/leagues/
frontend/src/features/leaderboards/
```

## ✅ Final Result

Friends can create a league, join it, submit predictions, and see rankings update automatically.

---

# 🟣 Role 4 — Accounts, Profiles & Notifications

## 🎯 Mission

Build the secure user system and the shared experience around the game.

## 🧩 Main Features

- Registration, login, and logout
- Secure sessions
- Email verification
- Password reset
- Profiles and settings
- Main navigation and protected pages
- Notification center
- Live browser notifications
- Personal statistics
- Achievements and streaks

## 🛠 Technologies Touched

| Area | Technologies |
|---|---|
| Backend | Go, Chi, authentication, security |
| Database | PostgreSQL, sessions, users, notifications |
| Frontend | React, TypeScript, routing, shared layout |
| Live systems | SSE, Redis Pub/Sub |
| Security | Cookies, CSRF, password hashing, rate limits |

## 📦 Main Ownership

```text
backend/internal/auth/
backend/internal/users/
backend/internal/notifications/
frontend/src/features/authentication/
frontend/src/features/profile/
frontend/src/app/
```

## ✅ Final Result

Users can securely access the app, manage their profiles, receive notifications, and view their personal progress.

---

# 🤝 Shared Rules for Everyone

Every role is **full-stack**. Each person may work on:

```text
✅ Database migrations
✅ SQL queries
✅ Go backend logic
✅ REST API endpoints
✅ React pages and components
✅ Validation and permissions
✅ Tests
✅ Documentation
```

A feature is complete only when it works from the database to the user interface.

---

# 🔄 How the Roles Connect

```text
🔴 Match finishes
        ↓
🟠 Predictions receive points
        ↓
🟢 Leaderboards are recalculated
        ↓
🟣 Users receive notifications
```

The four roles are separate for ownership, but they must agree on shared API formats and events.

---

# 🗳 Role Selection Guide

| Choose this role if you enjoy… | Recommended Role |
|---|---|
| APIs, live data, workers, concurrency | 🔴 Football Data & Live Matches |
| Rules, calculations, validation, testing | 🟠 Predictions & Scoring |
| Social features, rankings, SQL, statistics | 🟢 Leagues & Leaderboards |
| Security, user experience, profiles, shared UI | 🟣 Accounts & Notifications |

---

# 📌 Final Team Assignment

| Team Member | Selected Role |
|---|---|
| Person 1 | ______________________________ |
| Person 2 | ______________________________ |
| Person 3 | ______________________________ |
| Person 4 | ______________________________ |

---

> **Team principle:** one person owns each feature area, but everyone reviews, suggests improvements, and helps across the application.
