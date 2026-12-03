# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Approved v1 architecture for a lightweight responsive single-page notepad: React 19 SPA on one origin, FastAPI 0.115 API on another, PostgreSQL 16 storage, all on AWS, with SMTP for password-reset email.

Users sign up and log in with email and password; the API issues an opaque server-side session token returned in the login/signup body, which the SPA stores and sends as Authorization: Bearer on every call, so sign-out and idle expiry revoke access cleanly. Each note belongs to one owner and is never visible to another user. Notes support create, edit (plain-text body), rename, delete and autosave, appear in a scrollable list, and are searchable by keyword using PostgreSQL full-text search. An approved SMTP server sends password-reset email. The app is free with no payments or paid tiers.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009, US-010, US-011, US-012, US-013, US-014

### ARCH-COMP-web · approved · source: architecture:components:web

Notepad SPA built on React 19, responsive single-page UI covering signup, login, note list, editor, and search.

Responsive single-page UI for signup, login, the scrollable note list, the plain-text editor with debounced autosave, rename/delete, and keyword search. Stores the opaque session token and sends it as Authorization: Bearer on every API call. Reads the API base URL from the VITE_API_BASE_URL environment variable.

### ARCH-COMP-api · approved · source: architecture:components:api

Stateless FastAPI 0.115 API handling auth, sessions, and per-user note operations.

Stateless HTTP API: account signup/login/logout, server-side session issue and revoke with idle expiry, per-user note CRUD and rename, autosave writes, and keyword search scoped to the signed-in owner. Hashes passwords, enforces that each note belongs to exactly one owner, and triggers password-reset email.

### ARCH-COMP-db · approved · source: architecture:components:db

PostgreSQL 16 as the single durable, private per-user data store.

Durable private per-user storage of users, notes and sessions. Enforces note ownership via foreign keys, backs cross-device sync as the single shared store, and provides built-in full-text search for keyword lookup.

### ARCH-COMP-email · approved · source: architecture:components:email

SaaS SMTP server used to send password-reset (and optional verification) email.

Sends password-reset (and optional verification) messages so a user who forgets their password can regain access. Reached outbound from the API over SMTP.

### ARCH-PATH-signup-login · approved · source: architecture:critical_paths:Signup and login with opaque session token

Signup and login flow issuing an opaque server-side session token.

New visitor signs up with email and password; the API validates the email format and non-empty password, rejects a duplicate email, hashes the password with bcrypt, creates the user, opens a session row with an expiry, and returns the opaque token plus user in the response body. Login verifies the hash and returns a token the same way; a mismatch returns one generic 'credentials are incorrect' message without revealing which field was wrong.

### ARCH-PATH-autosave · approved · source: architecture:critical_paths:Autosave an edited note scoped to its owner

Debounced autosave of note title/body, strictly scoped to the owning user, enabling cross-device sync.

While the user types a title or body, the SPA debounces and sends a PATCH with the Bearer token. The API resolves the session to a user, loads the note only if its user_id matches, and persists the plain-text title and body with a fresh updated_at. An empty title is accepted and shown with a placeholder label. Reopening on any device reads the most recently saved version, giving cross-device sync.

### ARCH-PATH-search · approved · source: architecture:critical_paths:Owner-scoped keyword search

Keyword search over notes using PostgreSQL full-text search, always filtered to the signed-in user.

The user types a keyword; the SPA sends GET /notes?q=... with the Bearer token. The API runs a PostgreSQL full-text query restricted to the signed-in user's rows, returning only matching notes. No match yields an empty list the SPA renders as a clear no-results message; clearing the field re-requests the full list. Another user's notes can never appear because every query is filtered by user_id.

### ARCH-DATA · approved · source: architecture:entities

Data model covering users, notes, sessions and password resets.

users: id, email, password_hash, created_at. notes: id, user_id, title, body, search_tsv, created_at, updated_at. sessions: token, user_id, created_at, last_seen_at, expires_at, revoked_at. password_resets: token, user_id, expires_at, used_at, created_at.

### ARCH-API · approved · source: architecture:endpoints

Full REST API surface for auth, session, and note operations.

POST /auth/signup - create account + sign in, rejects duplicate email and invalid email/empty password with field-level messages. POST /auth/login - verify credentials, return opaque token; mismatch returns one generic message. POST /auth/logout - revoke current session token. GET /auth/me - return signed-in user for session validation on app load. POST /auth/password-reset/request - send reset email via SMTP if registered; always returns 202 to avoid revealing which emails exist. POST /auth/password-reset/confirm - set new password using a valid, unexpired reset token. GET /notes - list signed-in user's notes newest first; ?q=keyword filters via full-text search to that user's matches only. POST /notes - create a new empty note under the signed-in user, ready to edit. GET /notes/{id} - return one note only if owned by the signed-in user, else 404. PATCH /notes/{id} - autosave title and/or body of the user's own note, empty title accepted, returns saved version with fresh updated_at. DELETE /notes/{id} - permanently delete the user's own note after client-side confirmation; gone from every device.

### ARCH-DEPLOY · approved · source: architecture:deployment_nodes

Deployment topology: static SPA on S3/CloudFront, API on ECS Fargate or EC2, RDS PostgreSQL, external SMTP.

SPA Host: React 19 static build on AWS S3 + CloudFront serving static assets. API Server: FastAPI 0.115 under Uvicorn on AWS (ECS Fargate or single EC2), Python 3.12. Database: Amazon RDS for PostgreSQL 16. SMTP Service: External SMTP server (SaaS), reached over SMTP over TLS.

### ARCH-TECH-frontend · approved · source: architecture:technology_decisions:Frontend

React 19 chosen for the frontend over Vue and Svelte.

Approved stack. Built as a Vite SPA, it delivers the instant, no-reload editing the notepad needs: debounced autosave, a scrollable note list and live keyword search, with a responsive layout for desktop and mobile. It stores the opaque session token and sends it as Authorization: Bearer, and reads the API origin from VITE_API_BASE_URL.

### ARCH-TECH-backend · approved · source: architecture:technology_decisions:Backend

FastAPI 0.115 chosen for the backend over Flask and Express.

Approved stack. A lean Python API that covers the whole job -- signup, login, server-side session issue/revoke, per-user note CRUD, rename, autosave and owner-scoped search -- with very little code and Pydantic validation for email/password rules.

### ARCH-TECH-database · approved · source: architecture:technology_decisions:Database

PostgreSQL 16 chosen for storage over MySQL and SQLite.

Approved stack. One durable shared store gives private per-user storage, foreign-key-enforced note ownership and cross-device sync, and its built-in full-text search covers keyword lookup with no separate search product.

### ARCH-TECH-cloud · approved · source: architecture:technology_decisions:Cloud

AWS chosen as the cloud provider over GCP and Azure.

Approved stack. Hosts the static SPA (S3/CloudFront), the FastAPI app server and RDS PostgreSQL with automated backups in one place, cheap at low volume and able to scale quietly if usage grows.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Notepad SPA | React 19 | Responsive single-page UI for signup, login, the scrollable note list, the plain-text editor with debounced autosave, rename/delete, and keyword search. Stores the opaque session token and sends it as Authorization: Bearer on every API call. Reads the API base URL from VITE_API_BASE_URL. | api |
| api | Notepad API | FastAPI 0.115 | Stateless HTTP API: account signup/login/logout, server-side session issue and revoke with idle expiry, per-user note CRUD and rename, autosave writes, and keyword search scoped to the signed-in owner. Hashes passwords, enforces that each note belongs to exactly one owner, and triggers password-reset email. | db, email |
| db | PostgreSQL Database | PostgreSQL 16 | Durable private per-user storage of users, notes and sessions. Enforces note ownership via foreign keys, backs cross-device sync as the single shared store, and provides built-in full-text search for keyword lookup. | — |
| email | SMTP Email Sender | SMTP server (SaaS) | Sends password-reset (and optional verification) messages so a user who forgets their password can regain access. Reached outbound from the API over SMTP. | — |

```mermaid
graph TD
  c_web["Notepad SPA"]
  c_api["Notepad API"]
  c_db["PostgreSQL Database"]
  c_email["SMTP Email Sender"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Signup and login with opaque session token

New visitor signs up with email and password; the API validates the email format and non-empty password, rejects a duplicate email, hashes the password with bcrypt, creates the user, opens a session row with an expiry, and returns the opaque token plus user in the response body. Login verifies the hash and returns a token the same way; a mismatch returns one generic 'credentials are incorrect' message without revealing which field was wrong.

- **Components:** web, api, db
- **Modules:** auth_router, auth_service, security, session_store, user_repository
- **Key functions:** signup(email, password), login(email, password), hash_password(password), verify_password(password, hash), issue_session(user_id), revoke_session(token)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: POST /auth/login email and password
  A->>D: SELECT user by email
  D-->>A: user row with password_hash
  A->>A: verify_password - generic error on mismatch
  A->>D: INSERT session token and expires_at
  D-->>A: session stored
  A-->>U: 200 token and user in body
  U->>U: store token, send Bearer on every call
```

### Autosave an edited note scoped to its owner

While the user types a title or body, the SPA debounces and sends a PATCH with the Bearer token. The API resolves the session to a user, loads the note only if its user_id matches, and persists the plain-text title and body with a fresh updated_at. An empty title is accepted and shown with a placeholder label. Reopening on any device reads the most recently saved version, giving cross-device sync.

- **Components:** web, api, db
- **Modules:** session_middleware, notes_router, notes_service, note_repository
- **Key functions:** resolve_session(token), update_note(user_id, note_id, title, body), get_note(user_id, note_id)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: PATCH /notes/{id} Bearer token, title and body
  A->>D: SELECT session, check not expired
  D-->>A: user_id
  A->>D: UPDATE note WHERE id and user_id match
  D-->>A: updated row
  A-->>U: 200 saved note with updated_at
```

### Owner-scoped keyword search

The user types a keyword; the SPA sends GET /notes?q=... with the Bearer token. The API runs a PostgreSQL full-text query restricted to the signed-in user's rows, returning only matching notes. No match yields an empty list the SPA renders as a clear no-results message; clearing the field re-requests the full list. Another user's notes can never appear because every query is filtered by user_id.

- **Components:** web, api, db
- **Modules:** notes_router, notes_service, note_repository, search
- **Key functions:** list_notes(user_id), search_notes(user_id, query)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: GET /notes?q=keyword Bearer token
  A->>D: SELECT notes WHERE user_id and to_tsvector matches query
  D-->>A: matching rows only
  A-->>U: 200 list - empty means no matches
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build on AWS S3 + CloudFront | Static assets | CDN edge cache | dev |
| API Server | FastAPI 0.115 under Uvicorn on AWS (ECS Fargate or single EC2) | Python 3.12 | 1 task, scale out on CPU if usage grows | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | single instance with automated daily backups | dev |
| SMTP Service | External SMTP server (SaaS) | SMTP over TLS | provider-managed | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Host | API Server | HTTPS |
| API Server | Database | PostgreSQL/TLS |
| API Server | SMTP Service | SMTP/TLS |

```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React 19 static build on AWS S3 + CloudFront"]
  n_API_Server["API Server<br/>FastAPI 0.115 under Uvicorn on AWS (ECS Fargate or single EC2)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_SMTP_Service["SMTP Service<br/>External SMTP server (SaaS)"]
  n_SPA_Host -->|"HTTPS"| n_API_Server
  n_API_Server -->|"PostgreSQL/TLS"| n_Database
  n_API_Server -->|"SMTP/TLS"| n_SMTP_Service
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
