# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Self-service signup and login with email and password so each person has a private account; a signed-in user sees only their own notes.

Covers account creation, sign-in, sign-out, and session security as checkable outcomes. Confirmed assumption: signup/login use email and password; each user sees only their own notes; no regulatory constraints beyond keeping note content private, region unspecified. Stories: US-001 Sign up with email and password, US-002 Log in to my account, US-003 Sign out and session expiry, US-004 See only my own notes.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Creating and maintaining plain-text notes, each with a title and body, with create/edit/rename/delete and automatic saving.

Confirmed assumption: notes have a title and body, both plain text; support create/edit/rename/delete and autosave. Out of scope for this version: rich-text formatting, folders/tags, and file/image attachments. Stories: US-005 Create a new note, US-006 Edit a note body, US-007 Rename a note, US-008 Delete a note, US-009 Automatic saving of changes.

**Related:** US-005, US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Browsing and searching notes: notes appear in a scrollable list, and users can find notes by keyword search across their own notes.

Confirmed assumption: no folders or tags; search is by keyword only across the signed-in user's own notes. Stories: US-010 Browse notes in a scrollable list, US-011 Find notes by keyword search.

**Related:** US-010, US-011

### EPIC-004 · approved · source: planning:EPIC-004

Responsive web application for desktop and mobile browsers, free to use with no payments, with notes syncing across any device a user logs into.

Confirmed assumption: responsive web app for desktop and mobile browsers at modest individual-user scale, no stated deadline; app is free with no payments or paid tiers. Stories: US-012 Access the same notes across devices, US-013 Use the app on desktop and mobile browsers, US-014 Use the app free of charge.

**Related:** US-012, US-013, US-014

### SPRINT-1 · approved · source: planning:Sprint 1

First sprint of the approved v1 plan; stands up email/password signup, login and per-user data isolation.

Goal: Stand up email/password signup, login and per-user data isolation so every user has a private, working account. Capacity: 20 points. Story points in plan: US-001 (8, backend-agent) with tasks US-001-T1 (signup endpoint with email format/uniqueness validation, backend-agent), US-001-T2 (users table migration with hashed password storage, security-agent), US-001-T3 (signup screen with inline validation messaging, frontend-agent); US-002 (5, backend-agent); US-004 (5, backend-agent). Mapping of stories to this sprint is inferred from the sprint goal text matching story titles; the plan did not give an explicit item-to-sprint list.

**Related:** EPIC-001, US-001, US-002, US-004

### SPRINT-2 · approved · source: planning:Sprint 2

Second sprint of the approved v1 plan; adds session sign-out/expiry and the core note lifecycle.

Goal: Add session sign-out/expiry and the core note lifecycle: create, edit, rename, delete. Capacity: 20 points. Story points in plan: US-003 (5, backend-agent), US-005 (5, backend-agent), US-006 (3, backend-agent), US-007 (3, frontend-agent), US-008 (3, backend-agent). Mapping of stories to this sprint is inferred from the sprint goal text matching story titles; no explicit item-to-sprint list was given.

**Related:** US-003, US-005, US-006, US-007, US-008

### SPRINT-3 · approved · source: planning:Sprint 3

Third sprint of the approved v1 plan; delivers autosave, the scrollable note list, keyword search, and validates cross-device sync.

Goal: Deliver autosave, the scrollable note list, keyword search, and validate cross-device sync. Capacity: 20 points. Story points in plan: US-009 (5, frontend-agent), US-010 (5, frontend-agent), US-011 (5, backend-agent), US-012 (3, integration-agent). Mapping of stories to this sprint is inferred from the sprint goal text matching story titles; no explicit item-to-sprint list was given.

**Related:** US-009, US-010, US-011, US-012

### SPRINT-4 · approved · source: planning:Sprint 4

Fourth sprint of the approved v1 plan; polishes the responsive layout for desktop and mobile browsers.

Goal: Polish the responsive layout for desktop and mobile browsers. Capacity: 20 points. Story points in plan: US-013 (5, frontend-agent). Mapping inferred from the sprint goal text matching the story title; no explicit item-to-sprint list was given. Note: US-014 'Use the app free of charge' (1 point, qa-agent) appears in the plan item list but is not referenced by any sprint goal, so it is not linked to a specific sprint here.

**Related:** US-013
<!-- sdlc:auto:end narrative -->
