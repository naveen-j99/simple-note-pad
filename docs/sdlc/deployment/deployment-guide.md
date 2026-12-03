# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build on AWS S3 + CloudFront | Static assets | CDN edge cache | dev |
| API Server | FastAPI 0.115 under Uvicorn on AWS (ECS Fargate or single EC2) | Python 3.12 | 1 task, scale out on CPU if usage grows | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | single instance with automated daily backups | dev |
| SMTP Service | External SMTP server (SaaS) | SMTP over TLS | provider-managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->
