<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Approved stack. Built as a Vite SPA, it delivers the instant, no-reload editing the notepad needs: debounced autosave, a scrollable note list and live keyword search, with a responsive layout for desktop and mobile. It stores the opaque session token and sends it as Authorization: Bearer, and reads the API origin from VITE_API_BASE_URL.

## Consequences

A client-rendered SPA needs the session token managed in the browser rather than a shared-origin cookie, which is exactly how the two-origin deployment requires auth to work.
<!-- sdlc:auto:end adr -->