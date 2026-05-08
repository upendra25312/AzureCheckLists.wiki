# Sprint Tracker — 2026-05-04

**Sprint goal:** A+ across Concept · Engineering Quality · Production Readiness · Stakeholder Presentation  
**Budget cap:** < USD 60 / month  
**Plan:** [[A+ Elevation Plan 2026-05-04|A-Plus-Elevation-Plan-2026-05-04]]  
**Budget:** [[Budget Guard 2026-05-04|Budget-Guard-2026-05-04]]

---

## Week 1 — Stakeholder Presentation + Observability Foundation

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| W1-01 | Repo description + topics + homepage URL | 2 min | ✅ Done | `gh repo edit` |
| W1-02 | Tag v0.1.0 release | 10 min | ✅ Done | `gh release create v0.1.0` |
| W1-03 | Write root README.md | 60 min | ✅ Done | — |
| W1-04 | Open 6 GitHub issues for backlog | 20 min | ✅ Done | Issues #10–#15 |
| W1-05 | Fix WAF score inconsistency (78 vs 72) | 10 min | ✅ Done | — |
| W1-06 | Add site footer | 45 min | ✅ Done | — |
| W1-07 | Service Explorer anonymous vs signed-in CTA | 45 min | ✅ Done | Explorer auth-aware CTA |
| W1-08 | Unauthenticated hero visitor explanation | 30 min | ✅ Done | Homepage guest explainer |
| W1-09 | Application Insights + 5 custom events | 4 h | ✅ Done | Telemetry events + homepage page-view |
| W1-10 | `/api/health` endpoint | 30 min | ✅ Done | — |
| W1-11 | Rate limiting on `/api/analyze` | 2 h | ✅ Done | — |

## Week 2 — Production Readiness

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| W2-01 | CSP headers in `staticwebapp.config.json` | 1 h | ✅ Done | `public/staticwebapp.config.json` has CSP + security headers |
| W2-02 | Server-side input validation (file size + MIME) | 1 h | ✅ Done | `/api/analyze` enforces 50 MB + MIME allowlist; ARB upload path has size guard |
| W2-03 | STRIDE threat model (`docs/security/threat-model.md`) | 4 h | ✅ Done | Threat model present; residual risks listed |
| W2-04 | Verify + document 7-day file deletion | 2 h | ✅ Done | 7-day lifecycle in `infrastructure/pilot.bicep`; runbook/security docs reference it |
| W2-05 | Operational runbook (`docs/operations/runbook.md`) | 4 h | ✅ Done | Runbook includes health, rollback, incidents, weekly checks |
| W2-06 | KQL query catalog (`docs/operations/kql-queries.md`) | 2 h | ✅ Done | 10 App Insights KQL queries committed |
| W2-07 | API key rotation docs | 1 h | ✅ Done | Runbook includes DI + Computer Vision key rotation |
| W2-08 | Complete `infrastructure/pilot.bicep` | 1 day | ✅ Done | Pilot IaC includes SWA, Functions, Storage lifecycle, App Insights, DI, Vision, Key Vault |
| W2-09 | Verify Bicep deploys to test resource group | 2 h | 🟡 Proof-only | No new deployment per owner instruction; `az bicep build --file infrastructure/pilot.bicep --stdout` passed; existing `Azure-Review-Checklists-RG` inventory and live health proof captured |

## Week 3 — Engineering Quality

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| W3-01 | 5 sample architecture document fixtures | 3 h | ✅ Done | First five synthetic fixtures exist in `tests/agent-eval/fixtures/`; `npm run eval:dry-run -- --case eval-001` through `eval-005` passed |
| W3-02 | 20 deterministic eval test cases (`cases.json`) | 4 h | ✅ Done | `tests/agent-eval/cases.json` has 20 cases |
| W3-03 | Eval runner (`runner.ts`) + `npm run eval` CI | 4 h | ✅ Done | PR #29 merged as `22725436`; live first-five eval passed 5/5 via local Functions host using existing deployed app settings; no Azure deployment was run |
| W3-04 | Extraction confidence % in backend | 2 h | ✅ Done | PR #31 merged as `c3f98e7`; backend returns `extractionConfidencePercent`, upload UI displays it, telemetry emits it; `npm run test:api` and `npm run build` passed |
| W3-05 | Coverage % on finding cards + low-coverage banner | 3 h | ⬜ Pending | — |
| W3-06 | Branch protection on `main` | 1 h | ✅ Done | Requires PR review + strict CI checks + linear history |
| W3-07 | Graceful DI fallback UX + Vision retry option | 3 h | ⬜ Pending | — |

---

## Running Log

| Date | What was done |
|---|---|
| 2026-05-04 | Expert team analysis completed. A+ plan written. Wiki created. W1-01 through W1-06 completed. |
| 2026-05-04 | PDCA closure pass: reconciled tracker with repo evidence, enabled `main` branch protection, added local `npm run eval` wiring, confirmed eval schema dry-run passes but fixture files are missing. |
| 2026-05-04 | Check phase: `npm run test:api` passed 17/17; clean-clone `npm run build` passed; Playwright core passed 4/4 after stale OneDrive dev-server processes on port 3000 were stopped. |
| 2026-05-06 | PDCA release pass closed: PR #23 approved, merged, deployed, and smoke-tested live. Homepage now positions Rackspace Cloud Architecture Review Intelligence with Azure available today and AWS/Google Cloud planned. |
| 2026-05-08 | Product-grade homepage PR #28 merged after green CI. Eval fixture proof updated: first five synthetic fixtures dry-run validated. Existing Azure deployment proof collected read-only from `Azure-Review-Checklists-RG`; no new deployment was executed per owner instruction. |
| 2026-05-08 | Live eval readiness PR #29 merged after green CI. First five live eval cases passed 5/5 against existing resources through a local Functions host; the merge commit used `[skip ci]` to avoid triggering a post-merge Azure deployment. |
| 2026-05-08 | W3-04 extraction confidence completed in PR #31. The backend now persists an extraction confidence percentage, the upload step shows it after extraction, and CI passed before merge. |

---

*This page is updated after every task completes. Last updated: 2026-05-08 after W3-04 extraction confidence proof and PR #31 merge*
