# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-001 · approved · source: requirements:technology-stack

Approved technology stack for the notepad app: FastAPI backend, AWS hosting, PostgreSQL database, React frontend.

- Backend: FastAPI 0.115 -- lean Python API for signup, login, and per-user note CRUD/search; platform default.
- Cloud: AWS -- cheap at low volume, scales quietly if usage grows; hosts app server, PostgreSQL and backups; platform default.
- Database: PostgreSQL 16 -- durable, private per-user storage synced across devices; enforces one-owner-per-note; built-in full-text search covers keyword lookup; platform default.
- Frontend: React 19 -- responsive single-page app for instant typing with autosave, scrollable note list, live keyword search; platform default.
Design must use exactly these, no substitutions.

### REQ-SVC-001 · approved · source: requirements:services

One approved runtime service: an SMTP email sender, needed so users are never locked out after forgetting a password.

- Email: SMTP server (SaaS), configured via env vars SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD.
- Purpose: send password-reset (and optional verification) messages for email/password signup.
- Required API keys/secrets: SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER (store as <smtp-host>, <smtp-port>, <smtp-user>, <smtp-password> placeholders, never literal values).

### REQ-SCOPE-001 · approved · source: requirements:scope

Defines what this lightweight-delivery notepad version does and does not cover.

In scope: email/password signup and login; private per-user note storage; create/edit/rename/delete notes; plain-text title and body; automatic saving; scrollable note list; keyword search across notes; sync across devices; responsive desktop/mobile layout; free to use with no payments or paid tiers.
Out of scope -- not to be designed or built: rich-text formatting, folders/tags, and file/image attachments on notes.
Delivery scope: lightweight. Requirements version: 1.

### REQ-FEAT-001 · approved · source: requirements:feature:Sign-in & accounts

Email/password account creation, login, sign-out, and strict per-user note isolation.

- Sign up with email and password: new visitor creates an account with valid email and non-empty password, is signed in to an empty notes area; refused with a clear message if email already registered, missing, malformed, or password empty.
- Log in: returning user signs in with email/password and reaches their note list; mismatched credentials show one generic 'incorrect credentials' message (no indication of which field was wrong).
- Sign out: ends the session; user must log in again before seeing any note.
- See only my own notes: a signed-in user reaches only their own notes, never another user's; anyone not signed in sees no note content and is prompted to log in.

### REQ-FEAT-002 · approved · source: requirements:feature:Writing notes

Core note-authoring capabilities: create, edit, rename, delete, and autosave, all plain text.

- Create a new note: signed-in user creates a new empty note, ready for title/body; once saved it appears only in that user's own list.
- Edit a note body: plain-text body can be changed and the update is retained; no rich-text formatting applied.
- Rename a note: title can be changed and is retained/shown in the list; clearing the title still saves the note, shown with a clear placeholder label.
- Delete a note: requires confirmation before permanent removal; once deleted, the note is gone from the list and inaccessible from any device.
- Automatic saving: title/body changes save automatically when typing pauses, no save button; reopening the note or reloading the app while signed in shows the most recently saved version.

### REQ-FEAT-003 · approved · source: requirements:feature:Finding notes

Browsing notes in a scrollable list and finding them via keyword search.

- Browse notes in a scrollable list: notes shown in a single scrollable list identified by title; user can scroll to reach and open every note; an empty state invites creating the first note when there are none.
- Find notes by keyword search: typing a keyword filters to the user's own notes whose title or body matches; no-match shows a clear no-results message; clearing the search restores the full list.

### REQ-FEAT-004 · approved · source: requirements:feature:Devices & access

Cross-device sync, responsive layout, and free access with no payment steps.

- Access the same notes across devices: most recently saved changes appear on any device the same account logs into; an update on one device is reflected on another.
- Use the app on desktop and mobile: layout adapts to screen size so note list, editor, and search remain usable on both large desktop screens and small mobile screens.
- Use the app free of charge: every feature (signup, login, create/edit/search notes) usable with no payment, no paid tiers, no billing steps.

### REQ-NFR-001 · approved · source: requirements:NFR-001

[security] Passwords must be stored only in hashed form.

Account passwords are kept only in hashed form and are never stored or shown in readable text.

### REQ-NFR-002 · approved · source: requirements:NFR-002

[security] Sessions must end on sign-out and expire after inactivity.

A user's session ends when they sign out and expires after a period of inactivity; after sign-out or after being idle beyond the session validity period, the user must log in again before viewing or editing any note.

### REQ-NFR-003 · approved · source: requirements:NFR-003

[privacy] Notes must remain private to their owner.

Each signed-in user can access only the notes belonging to their own account, never another user's notes; anyone not signed in is shown no note content and is prompted to log in.

### REQ-NFR-004 · approved · source: requirements:NFR-004

[security] Login failure messages must not reveal which field was wrong.

When login credentials do not match an account, the user is told the credentials are incorrect without revealing whether the email or the password was wrong.

### REQ-NFR-005 · approved · source: requirements:NFR-005

[usability] Layout must be responsive on desktop and mobile.

The layout adapts to screen size so that on mobile all core actions (create, edit, rename, delete, search) remain usable without horizontal scrolling, and on desktop the note list, editor and search are laid out for a large screen.

### REQ-NFR-006 · approved · source: requirements:NFR-006

[performance] Edits must save automatically without a save button.

Changes to a note's title or body are saved automatically when the user pauses or stops typing, so work is not lost by forgetting to save.

### REQ-NFR-007 · approved · source: requirements:NFR-007

[compliance] Accepted risk: no regulatory obligations beyond note privacy are assumed.

The app is assumed to have no regulatory constraints beyond keeping personal note content private; no region-specific compliance work is planned for this version. This is an accepted-risk assumption for a human to confirm, not legal advice.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-03

**Capabilities in scope:** Email and password signup and login, Private per-user note storage (each user sees only their own notes), Create, edit, rename and delete notes, Note title and body (plain text), Automatic saving of changes, Scrollable list of a user's notes, Keyword search across notes, Notes synced across any device the user logs into, Responsive layout for desktop and mobile browsers, Free to use, with no payments or paid tiers

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The server's whole job is small and well-defined: sign users up, log them in, and serve each person only their own notes with create/edit/rename/delete and search. FastAPI is a lean Python API layer that does this with very little code, and it is the platform default, so there is no reason to reach past it for a product this size. |
| cloud | AWS | A free personal app with modest, individual-user traffic needs hosting that is cheap at low volume and can scale quietly if usage grows. AWS covers the app server, the PostgreSQL database and backups in one place, and is the platform default, so it is the straightforward home for this product. |
| database | PostgreSQL | You need durable, private per-user storage that syncs across every device someone logs in from, which is exactly a reliable shared database. PostgreSQL stores users and notes safely, enforces that each note belongs to one owner, and its built-in full-text search covers your keyword lookup without adding a separate search product. It is also the platform default. |
| frontend | React | Your notepad is a responsive web app that has to feel instant on both desktop and mobile: typing with autosave, a scrollable list of notes, and live keyword search. React handles exactly this kind of interactive, single-page editing without full page reloads, and it is the platform default so it builds cleanly here. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Accounts and Authentication

Self-service signup and login with email and password so each person has a private account. A signed-in user sees only their own notes. Covers account creation, sign-in, sign-out, and session security stated as checkable outcomes.

Assumption (from confirmed understanding): signup and login use email and password; each user sees only their own notes. The app has no regulatory constraints beyond keeping personal note content private; region is not specified.

### US-001: Sign up with email and password

**Priority:** critical

> As a new visitor, I want to create an account using my email address and a password, so that I can start keeping my own private notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the signup screen and have not registered before | I enter a valid email address and a password (for example <choose-a-password>) and submit | my account is created and I am signed in to my own empty notes area |
| AC-002 | I am on the signup screen | I enter an email address that is already registered | the account is not created and I see a message that the email is already in use |
| AC-003 | I am on the signup screen | I submit with a missing or malformed email or an empty password | the account is not created and I see which field needs correcting |
| AC-004 | an account has been created | the account is stored | the password is kept only in hashed form and never stored or displayed in readable text |

### US-002: Log in to my account

**Priority:** critical

> As a returning user, I want to log in with my email and password, so that I can access my notes from any device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have a registered account | I enter my correct email and password and submit | I am signed in and taken to my list of notes |
| AC-006 | I am on the login screen | I enter an email or password that does not match an account | I am not signed in and I see a message that the credentials are incorrect, without revealing which field was wrong |

### US-003: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out and to expire after a period of inactivity, so that no one else using my device can read my notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I am signed in | I choose to sign out | my session ends and I must log in again before I can see any of my notes |
| AC-008 | I am signed in and have been inactive beyond the session validity period | I next try to view or edit a note | my session is treated as expired and I am required to log in again |

### US-004: See only my own notes

**Priority:** critical

> As a signed-in user, I want to access only the notes belonging to my own account, so that my personal notes stay private to me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | two users each have their own notes | I am signed in as one of them | I see only my own notes and never any note belonging to the other user |
| AC-010 | I am not signed in | I attempt to reach the notes area or a specific note directly | I am not shown any note content and am prompted to log in |

## EPIC-002: Note Management

Creating and maintaining plain-text notes. Each note has a title and a body, both plain text. Users can create, edit, rename, and delete notes, with changes saved automatically.

Assumption (from confirmed understanding): notes have a title and body, support create/edit/rename/delete, and autosave. Out of scope for this version: rich-text formatting, folders/tags, and file/image attachments.

### US-005: Create a new note

**Priority:** critical

> As a signed-in user, I want to create a new note with a title and body, so that I can capture something I want to remember.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | I am signed in and viewing my notes | I choose to create a new note | a new empty note is created under my account and opened ready for me to type a title and body |
| AC-012 | I have created a new note | the note is saved | it appears in my note list and is associated only with my account |

### US-006: Edit a note body

**Priority:** critical

> As a signed-in user, I want to edit the plain-text body of an existing note, so that I can keep its content up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I have an existing note open | I change the text of its body | the updated body is retained for that note |
| AC-014 | I type text into a note body | the text is stored | it is kept as plain text with no rich-text formatting applied |

### US-007: Rename a note

**Priority:** high

> As a signed-in user, I want to change the title of a note, so that I can give it a name that helps me find it later.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I have an existing note open | I change its title | the new title is retained and shown for that note in the note list |
| AC-016 | I have an existing note | I clear the title and leave it empty | the note is still saved and shown in the list with a clear placeholder label rather than being lost |

### US-008: Delete a note

**Priority:** high

> As a signed-in user, I want to delete a note I no longer need, so that my list stays limited to notes I care about.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I have an existing note | I choose to delete it and confirm | the note is removed from my list and is no longer accessible from any device I log into |
| AC-018 | I am about to delete a note | the deletion requires confirmation | I am asked to confirm before the note is permanently removed |

### US-009: Automatic saving of changes

**Priority:** critical

> As a signed-in user, I want my changes to a note's title and body to be saved automatically, so that I never lose work by forgetting to save.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I am editing a note's title or body | I pause or stop typing | my changes are saved automatically without my having to press a save button |
| AC-020 | I have made changes that have been saved automatically | I close and reopen the note or reload the app while signed in | I see the most recently saved version of the note |

## EPIC-003: Finding Notes

Browsing and searching notes. Notes appear in a scrollable list, and users can find notes by keyword search across their own notes.

Assumption (from confirmed understanding): no folders or tags; search is by keyword only across the signed-in user's own notes.

### US-010: Browse notes in a scrollable list

**Priority:** high

> As a signed-in user, I want to see my notes in a scrollable list, so that I can browse and open any of them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I am signed in and have several notes | I view my notes area | my notes are shown in a single scrollable list, each identified by its title |
| AC-022 | the list is longer than the screen | I scroll | I can reach every one of my notes |
| AC-023 | I select a note in the list | I open it | its title and body are shown ready to read or edit |
| AC-024 | I am signed in and have no notes yet | I view my notes area | I see an empty state that invites me to create my first note |

### US-011: Find notes by keyword search

**Priority:** high

> As a signed-in user, I want to search my notes by keyword, so that I can quickly find a note without scrolling.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I have notes whose title or body contains a word I remember | I enter that keyword in the search | the list shows only my notes whose title or body matches the keyword |
| AC-026 | I enter a keyword that matches none of my notes | the search runs | I see a clear message that no notes match, and no other user's notes ever appear |
| AC-027 | I clear the search field | the search is reset | the full scrollable list of my notes is shown again |

## EPIC-004: Cross-Device Access and Platform

The app is a responsive web application for desktop and mobile browsers, free to use with no payments. A user's notes sync across any device they log into.

Assumption (from confirmed understanding): responsive web app for desktop and mobile browsers at modest individual-user scale, no stated deadline; the app is free with no payments or paid tiers.

### US-012: Access the same notes across devices

**Priority:** critical

> As a signed-in user, I want my notes to be available on any device I log into, so that I can read and update them wherever I am.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I created or edited notes while signed in on one device | I sign in with the same account on another device | I see the same notes with my most recently saved changes |
| AC-029 | I update a note on one device | I next open the app on another device where I am signed in | that device reflects the updated note content |

### US-013: Use the app on desktop and mobile browsers

**Priority:** high

> As a user, I want the app to adapt to the size of my screen, so that it is usable on both a desktop and a phone.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I open the app in a desktop browser | the page loads | the note list, editor, and search are laid out and usable for a large screen |
| AC-031 | I open the app in a mobile browser | the page loads | the layout adapts to the small screen and all core actions (create, edit, rename, delete, search) remain usable without horizontal scrolling |

### US-014: Use the app free of charge

**Priority:** medium

> As a user, I want to use the app without any payment, so that I can keep notes without cost.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am signing up or using the app | I use any feature (signup, login, creating, editing, searching notes) | I am never asked for payment and there are no paid tiers or billing steps |
<!-- sdlc:auto:end epics -->
