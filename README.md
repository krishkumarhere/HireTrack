# HireTrack — Intelligent Job Pipeline Engine

HireTrack is a backend system for tracking and analyzing job and internship applications through a structured, state-driven pipeline.
It is designed as an extensible platform that goes beyond CRUD by modeling lifecycle transitions, capturing domain events, and exposing actionable analytics.

---

## Overview

Most job tracking tools focus on storing application data. HireTrack treats the application process as a **state machine with observable transitions**, enabling:

* Lifecycle traceability
* Stage-wise analytics
* Event-driven extensions
* Future automation and intelligence layers

---

## Core Features

### Authentication and Authorization

* JWT-based authentication (access + refresh tokens)
* Per-user data isolation
* Custom permission handling

### Application Lifecycle Management

* Structured pipeline:

  * Applied → Online Assessment → Interview → Offer / Rejected
* Stage transition tracking with historical records
* Priority flags and deadline tracking

### Event Logging

* Domain events captured for every critical action:

  * ApplicationCreated
  * StageUpdated
  * InterviewScheduled
* Enables auditability and future event-driven workflows

### Analytics Engine

* Stage-wise conversion rates
* Offer rate and response rate
* Pipeline drop-off analysis
* Aggregated statistics via API endpoints

### Asynchronous Processing

* Background task execution using Celery and Redis
* Decoupled analytics computation
* Scheduled reminders and follow-ups

### Containerization and Deployment

* Dockerized multi-service architecture
* Environment-specific configurations (local, staging, production)
* Production-ready deployment on Railway / Render

---

## Architecture

The system follows a modular Django architecture with clear separation of concerns:

* `accounts` — authentication, user management
* `applications` — core domain logic (applications, lifecycle, analytics)
* `ai` — future scoring and recommendation engine

Business logic is implemented outside views using a service layer to maintain clean boundaries and testability.

---

## Project Structure

```
hiretrack/
│
├── apps/
│   ├── accounts/
│   ├── applications/
│   │   ├── services/
│   │   ├── api/
│   └── ai/
│
├── config/
│   ├── settings/
│   ├── urls.py
│   ├── celery.py
│
├── infra/
│   ├── nginx/
│   ├── scripts/
│
├── tests/
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
└── README.md
```

---

## Data Model (High-Level)

Core entities:

* **User**
* **Company**
* **JobApplication**
* **StageHistory**
* **EventLog**

Key design principles:

* Normalized schema
* Immutable stage history
* Event-based traceability
* Analytics-friendly structure

---

## API Design

The API follows RESTful principles with clear resource boundaries.

Example endpoints:

* `POST /api/auth/login`
* `POST /api/applications/`
* `PATCH /api/applications/{id}/stage`
* `GET /api/applications/analytics/overview`

All endpoints return structured JSON and are designed for frontend or external integration.

---

## Running Locally

### Prerequisites

* Docker
* Docker Compose

### Setup

```
git clone https://github.com/<your-username>/HireTrack.git
cd HireTrack
cp .env.example .env
docker-compose up --build
```

Application will be available at:

```
http://localhost:8000
```

---

## Environment Configuration

Environment variables are managed via `.env` files.

Key variables include:

* `SECRET_KEY`
* `DEBUG`
* `DATABASE_URL`
* `REDIS_URL`

Separate configurations exist for:

* Local development
* Production deployment

---

## Testing

Tests are organized per app and at the integration level.

Run tests using:

```
pytest
```

Focus areas:

* Model validation
* API behavior
* Analytics correctness

---

## Deployment

The application is containerized and can be deployed to platforms such as Railway or Render.

Production setup includes:

* Gunicorn
* Nginx (optional)
* Managed PostgreSQL
* Redis instance

---

## Roadmap

Planned enhancements:

* AI-based application scoring
* Resume-job matching
* Automated follow-up recommendations
* Email parsing for status updates
* Advanced pipeline visualization

---

## Why This Project

This project is built to demonstrate:

* Backend system design beyond CRUD
* Event-driven thinking
* Clean architecture and separation of concerns
* Real-world deployment and containerization

---

## License

MIT License
