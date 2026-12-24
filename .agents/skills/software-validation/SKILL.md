---
name: software-validation
description: Shared governed software production and validation workflow.
version: 1.0.0
---
# Software Production & Validation Skill

## Goal
Minimize repeated deployments to the Iran testing server. Develop projects in parallel on GitHub, validate page-by-page visual fidelity against Figma on Render Hobby, then test each **complete** product sequentially on an Iran staging server. This is not a permanent split frontend/backend hosting architecture.

## Pre-Iran quality gates
1. Backend: API contracts, business logic, real PostgreSQL, migrations, authentication, RBAC, failure and concurrency tests.
2. Frontend: Figma parity, forms, responsiveness, loading/empty/error states, navigation and accessibility, visually checked on Render.
3. Integration: Docker and GitHub Actions, real frontend + backend + PostgreSQL, browser E2E (Playwright when appropriate). Mock-only tests are insufficient.
4. Deployment: reproducible install from scratch, environment configuration, migrations, health checks, restart, backup/recovery rehearsal, rollback plan.
5. Real Environment: complete frontend, backend, database and required services together on Iran Stage; verify real network, security, performance, integrations and business journeys.

## Delivery discipline
Business → Technical → Backlog/Sprint → Code → Code Review → Gates → Iran Stage → QA and batch debugging → explicit Release Approval → Production → Monitoring and Improvement.
Build Once, Deploy Anywhere: pin immutable image/artifact digest; deploy the same tested artifact, with environment-specific config and secrets separated.
Run a full QA pass; record defects, fix in batches, rerun CI, then redeploy. Prioritize security-critical and blocking faults. Keep version, test evidence, deployment logs and rollback instructions.
GitHub-controlled deployment and sanitized logs are preferred; do not claim direct SSH. Any self-hosted runner needs least privilege and must not run untrusted PR code with deployment secrets.
Never fabricate external integrations, credentials, approvals, or successful tests.

## Governance precedence
This process never overrides project-specific business/technical contracts, deferred Stage, Draft/Open PR rules, human approvals, release gates, or explicit no-merge/no-deploy decisions. A passing gate never authorizes Production by itself. No automatic merge, Stage, QA approval, or Production deployment.
