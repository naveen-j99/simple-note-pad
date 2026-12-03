# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Self-service signup and login with email and password so each person has a private account; a signed-in user sees only their own notes.

Covers account creation, sign-in, sign-out, and session security. Assumption: signup/login use email and password; each user sees only their own notes; no regulatory constraints beyond note privacy, region unspecified.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Creating and maintaining plain-text notes with a title and body, supporting create, edit, rename, delete, and autosave.

Assumption: notes have a title and body, both plain text, support create/edit/rename/delete and autosave. Out of scope for this version: rich-text formatting, folders/tags, and file/image attachments.

**Related:** US-005, US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Browsing notes in a scrollable list and finding them via keyword search.

Assumption: no folders or tags; search is by keyword only across the signed-in user's own notes.

**Related:** US-010, US-011

### EPIC-004 · approved · source: planning:EPIC-004

Responsive web app for desktop and mobile browsers, free to use with no payments, with notes synced across any device a user logs into.

Assumption: responsive web app for desktop and mobile browsers at modest individual-user scale, no stated deadline; the app is free with no payments or paid tiers.

**Related:** US-012, US-013, US-014
<!-- sdlc:auto:end narrative -->
