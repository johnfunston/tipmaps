TipMaps — Build Summary & Engineering Constraints
Project Summary

TipMaps is a full-stack application for service-industry workers to track workplaces, roles, wages, and shifts (including tips), with an emphasis on correctness, historical accuracy, and humane UX around real-world messiness (changing wages, duplicate shifts, missing data).

This project is intentionally built as a portfolio-grade engineering artifact, prioritizing:

clean separation of concerns

explicit domain modeling

stable contracts between client and server

debuggability and long-term maintainability

The MVP is deliberately scoped to demonstrate engineering judgment, not feature sprawl.

Architecture Overview

Monorepo containing two applications:

/server — backend API (source of truth)

/client — frontend application (React as a service)

No shared runtime code in MVP

Clear boundaries between layers

Server enforces correctness; client assists UX

High-level flow:

Client (UX, view state)
↓
API Contracts (HTTP, typed implicitly)
↓
Server Controllers (request/response)
↓
Services (business logic)
↓
Repositories (data access)
↓
Database

Core Architectural Principles (Non-Negotiable)

1. Separation of Concerns

Each layer has a single responsibility:

Server

Routes: map URLs to controllers only

Controllers: parse input, call services, return responses

Services: business logic and orchestration

Repositories: database queries only (no logic)

Models: schema, indexes, constraints

Middleware: cross-cutting concerns (auth, validation, errors)

If business logic appears in controllers or repos, it’s a violation.


Client

Feature-first structure

API calls go through a single API layer

Shared components are true UI primitives only

Client mirrors domain rules for UX, but never enforces them alone

2. Server Is the Source of Truth

All domain correctness is enforced on the server

Client may guide, warn, or prompt — but never silently “fix”

Historical data (e.g. wages at time of shift) is snapshotted server-side

3. Explicit Domain Modeling

The MVP models real-world relationships directly:

Users can belong to multiple workplaces

Users can have multiple roles per workplace

Wages are per-role, per-workplace

Shifts snapshot wages to preserve history

Duplicate shifts are flagged, not blocked

Human messiness is treated as a domain feature, not an edge case.

4. Stable Error Taxonomy

All server errors follow a consistent envelope and include:

a stable error code

a human-safe message

optional structured details

Examples:

VALIDATION_ERROR

WORKPLACE_COORDINATES_REQUIRED

WAGE_REQUIRED

DUPLICATE_SHIFT_SUSPECTED

Clients react to codes, not message strings.

5. Configuration Is an Environment Concern

Secrets and environment-specific values live in env vars

.env.example files document required configuration

No secrets are committed

Code does not branch on environment where avoidable

6. Monorepo With Discipline

Monorepo chosen for single-developer velocity and coherence

Co-location does not imply coupling

Each app remains independently understandable

No premature shared packages in MVP

Build Process Constraints
Incremental, Day-Based Build

Each day has a clear goal and Definition of Done

No skipping foundational steps

Broken invariants block forward progress

Definition of Done (Applied Daily)

Each day ends with:

✅ builds run locally

✅ no broken types

✅ routes tested (Postman or equivalent)

✅ errors handled via taxonomy

✅ clean, descriptive commits

Mentorship Mode Constraints

This project is built under an explicit senior-mentor workflow:

Code is written by the developer, not generated

Each file is preceded by dependency mapping (upstream/downstream)

Debugging focuses on understanding violated assumptions

Tests target correctness, not coverage

Architectural drift is called out immediately

Deferred ideas are tracked, not forgotten

The goal is skill transfer, not just a working app.

MVP Scope Boundaries

Included

User auth (email/password)

Workplaces with location correctness

User–workplace membership with roles and wages

Shift logging with wage snapshots

Duplicate shift detection (signal, not blocker)

Seed data and minimal tests

Explicitly Deferred

Analytics/insights

Aggregations beyond MVP needs

Mobile clients

Shared runtime libraries

Advanced auth flows

Deployment automation

Guiding Principle

This project optimizes for long-term clarity and correctness over short-term speed.

If a choice trades architectural integrity for convenience, integrity wins.
