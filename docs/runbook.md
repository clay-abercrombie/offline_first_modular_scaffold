# Runbook (Template)

This runbook documents how to run the project locally and how to deploy it in a self-hosted setup.
Keep this file product-agnostic and free of secrets.

## Local development
### Prereqs
- Git
- Node.js (LTS)
- Docker Desktop

### Quick start (target)
1) Start dependencies
2) Run API
3) Run Web
4) Verify health endpoints

> Note: Commands will be filled in during M1.

## Environments
- local: docker compose dependencies + dev servers
- prod: self-hosted (compose/systemd) + backups

## Backups & restore (target)
- database backup command
- restore procedure
- verification checklist
