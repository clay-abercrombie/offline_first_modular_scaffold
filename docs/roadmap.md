# Roadmap (Template)

This roadmap is a reusable milestone plan for building an offline-capable, self-hostable, modular product with a web UI, API, and background worker.

## Milestones

### M0 — Scaffold and Standards
**Goal:** Establish a repeatable project foundation.
- Repository structure in place (apps/, packages/, infra/, docs/)
- `.gitignore` and `.env.example` present (no secrets committed)
- ADR template created
- Minimal docs contract established:
  - `docs/state.md` (source of truth)
  - `docs/roadmap.md` (this file)
  - `docs/runbook.md` (how to run/deploy)

**Exit criteria**
- Fresh clone can run through the docs and understand structure + commands

---

### M1 — Local Dev Baseline
**Goal:** A clean, repeatable local dev experience.
- `infra/` provides local dependencies (e.g., Postgres) via Docker Compose
- API service runs locally with `GET /health`
- Basic logging + request correlation ID

**Exit criteria**
- From a clean environment: install → start deps → run services → verify `/health`

---

### M2 — Persistence + Migrations
**Goal:** End-to-end persistence for one stable entity.
- Database schema + migrations (repeatable)
- One “core entity” implemented end-to-end (API + DB + validation)
- Shared schemas/types live in `packages/shared`

**Exit criteria**
- Migrations run reliably
- Create + read flows work with validation and consistent errors

---

### M3 — Authentication Baseline
**Goal:** Authenticate users and protect routes.
- Auth provider integrated (JWT verification at API boundary)
- One protected endpoint (e.g., `/me`)
- Basic role/claims model defined

**Exit criteria**
- Authenticated access works; unauthenticated fails consistently

---

### M4 — Web App Shell
**Goal:** Web UI proves the stack hangs together.
- Web app boots and can authenticate (if applicable)
- One screen for the core entity (list + create/edit)

**Exit criteria**
- UI can create/read the core entity via API

---

### M5 — Offline Capability v1
**Goal:** App remains usable with intermittent connectivity.
- Local persistence in the client (e.g., IndexedDB)
- Sync strategy v1 (queue writes, background flush)
- Conflict strategy v1 documented (simple + explicit)

**Exit criteria**
- Can create data offline, refresh, and still see it
- Sync occurs when connectivity returns

---

### M6 — First Modular Feature Slice
**Goal:** Deliver one complete feature module.
- Choose one module and implement end-to-end (UI + API + DB + offline support)
- Document module boundaries and interfaces

**Exit criteria**
- Module is demoable and isolated enough to replicate

---

### M7 — Self-Hosting + Operations
**Goal:** Repeatable deployment and recoverability.
- Deployment documented (compose/systemd/whatever you choose)
- Backup + restore procedure tested
- Operational runbook completed

**Exit criteria**
- Can deploy, reboot, and restore from backup without guessing

---

## Status
- current_milestone: M0
- next_milestone: M1

## Notes
- Keep this file product-agnostic.
- Put project-specific priorities in a private doc/repo.