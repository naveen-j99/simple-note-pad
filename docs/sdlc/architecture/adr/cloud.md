<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- GCP
- Azure

## Decision Outcome

Chosen option: AWS, because Approved stack. Hosts the static SPA (S3/CloudFront), the FastAPI app server and RDS PostgreSQL with automated backups in one place, cheap at low volume and able to scale quietly if usage grows.

## Consequences

Managed RDS adds a small baseline cost versus a self-hosted database, bought back in durability and backups for a free app.
<!-- sdlc:auto:end adr -->