# ADR 001: Backend Architecture

## Status

Accepted

## Context

The initial scope mentioned Supabase and PostgreSQL. During implementation, the project adopted its own API built with FastAPI, SQLAlchemy, and Alembic. It uses SQLite for development and remains compatible with PostgreSQL.

## Decision

Keep the custom backend as the official MVP architecture. The frontend communicates only with the HTTP API. The API owns staff authentication, pricing rules, orders, and persistence. Deployed environments use PostgreSQL; SQLite is limited to local development and tests.

## Consequences

- Business rules are explicit and testable in the backend.
- The project must deploy and operate two services: the frontend and the API.
- The project is responsible for migrations, credentials, CORS, logs, backups, and database availability.
- A future migration to Supabase would require a new architectural decision.
