# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up email/password signup, login and per-user data isolation so every user has a private, working account.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Implement POST /auth/signup endpoint with email format and uniqueness validation | — | backend-agent | — |
| ↳ US-001-T2 | Task | Add users table migration with hashed password storage | — | security-agent | — |
| ↳ US-001-T3 | Task | Build signup screen with inline validation messaging | — | frontend-agent | — |
| US-002 | Story | Log in to my account | 5 | backend-agent | US-001 |
| US-004 | Story | See only my own notes | 5 | backend-agent | US-001, US-002 |
| US-014 | Story | Use the app free of charge | 1 | qa-agent | US-001 |

## Sprint 2: Sprint 2

Add session sign-out/expiry and the core note lifecycle: create, edit, rename, delete.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-003 | Story | Sign out and session expiry | 5 | backend-agent | US-002 |
| US-005 | Story | Create a new note | 5 | backend-agent | US-004 |
| US-006 | Story | Edit a note body | 3 | backend-agent | US-005 |
| US-007 | Story | Rename a note | 3 | frontend-agent | US-005 |
| US-008 | Story | Delete a note | 3 | backend-agent | US-005 |

## Sprint 3: Sprint 3

Deliver autosave, the scrollable note list, keyword search, and validate cross-device sync.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-009 | Story | Automatic saving of changes | 5 | frontend-agent | US-006, US-007 |
| US-010 | Story | Browse notes in a scrollable list | 5 | frontend-agent | US-005 |
| US-011 | Story | Find notes by keyword search | 5 | backend-agent | US-010 |
| US-012 | Story | Access the same notes across devices | 3 | integration-agent | US-004, US-005 |

## Sprint 4: Sprint 4

Polish the responsive layout for desktop and mobile browsers.

Capacity: 20 points · Committed: 5

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-013 | Story | Use the app on desktop and mobile browsers | 5 | frontend-agent | US-010, US-011 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
