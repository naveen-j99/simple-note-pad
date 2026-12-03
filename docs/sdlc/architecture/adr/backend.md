<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Flask
- Express

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. A lean Python API that covers the whole job -- signup, login, server-side session issue/revoke, per-user note CRUD, rename, autosave and owner-scoped search -- with very little code and Pydantic validation for email/password rules.

## Consequences

Being stateless, session state and expiry live in PostgreSQL rather than in the process, which is the right trade for clean cross-device revoke.
<!-- sdlc:auto:end adr -->