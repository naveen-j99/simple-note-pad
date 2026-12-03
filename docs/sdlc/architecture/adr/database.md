<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Approved stack. One durable shared store gives private per-user storage, foreign-key-enforced note ownership and cross-device sync, and its built-in full-text search covers keyword lookup with no separate search product.

## Consequences

Full-text ranking is simpler than a dedicated engine, but more than enough for a single user's personal notes at modest volume.
<!-- sdlc:auto:end adr -->