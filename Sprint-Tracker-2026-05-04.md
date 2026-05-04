# Sprint Tracker — 2026-05-04

**Sprint goal:** A+ across Concept · Engineering Quality · Production Readiness · Stakeholder Presentation  
**Budget cap:** < USD 60 / month  
**PDCA Master:** [[PDCA Master 2026-05-04|PDCA-Master-2026-05-04]]  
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
| W1-08 | Unauthenticated hero visitor explanation on `/arb` | 30 min | ✅ Done | Homepage guest explainer |
| W1-09 | Application Insights + 5 custom events | 4 h | ✅ Done | Telemetry events + homepage page-view |
| W1-10 | `/api/health` endpoint | 30 min | ✅ Done | PR #16 |
| W1-11 | Rate limiting on `/api/analyze` | 2 h | ✅ Done | PR #16 |

---

## PDCA Cycle 1 — Completed 2026-05-04

> Added and completed in expert-panel PDCA session (session 2).

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| C1-01 | Cost narrative reconciled — README two-tier statement | 30 min | ✅ Done | README.md |
| C1-02 | AI Search SKU Standard → Free in `main.bicep` | 10 min | ✅ Done | main.bicep |
| C1-03 | AI Search added to README services table | 5 min | ✅ Done | README.md |
| C1-04 | E2E Playwright suite unblocked — build decoupled from webServer | 30 min | ✅ Done | playwright.config.ts |
| C1-05 | New `playwright.yml` CI workflow added | 20 min | ✅ Done | .github/workflows/ |
| C1-06 | All 6 silent `.catch(() => {})` wired with `console.warn` telemetry | 45 min | ✅ Done | arb-review-store.js, arb-foundry-agent.js |

---

## PDCA Cycle 2 — In Progress 2026-05-04

> From expert panel full review (wiki + live site + GitHub + codebase). See [[PDCA Master 2026-05-04|PDCA-Master-2026-05-04]].

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| C2-01 | Homepage CTA — Demo primary, Get Started secondary | 30 min | 🔵 In Progress | — |
| C2-02 | Unauthenticated `/arb` explanation | 30 min | 🔵 In Progress | — |
| C2-03 | `/api/health` endpoint | 30 min | 🔵 In Progress | — |
| C2-04 | Rate limiting on `/api/analyze` | 2 h | 🔵 In Progress | — |
| C2-05 | Multi-persona language clarified | 30 min | 🔵 In Progress | — |
| C2-06 | Managed Identity + RBAC in `main.bicep` | 3 h | ⬜ Pending | — |
| C2-07 | Blob lifecycle management in `main.bicep` | 1 h | ⬜ Pending | — |
| C2-08 | Retrieval trust tier diagram in architecture docs | 1 h | ⬜ Pending | — |
| C2-09 | SLO table in `docs/operations/runbook.md` | 1 h | ⬜ Pending | — |
| C2-10 | Application Insights 5 custom events | 4 h | ⬜ Pending | — |
| C2-11 | CSP headers in `staticwebapp.config.json` | 1 h | ⬜ Pending | — |

---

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
| W2-09 | Verify Bicep deploys to test resource group | 2 h | ⬜ Pending | — |

## Week 3 — Engineering Quality

| # | Task | Effort | Status | Commit / Note |
|---|---|---|---|---|
| W3-01 | 5 sample architecture document fixtures | 3 h | ✅ Done | PR #16 adds 5 synthetic, non-customer PDFs |
| W3-02 | 20 deterministic eval test cases (`cases.json`) | 4 h | ✅ Done | `tests/agent-eval/cases.json` has 20 cases |
| W3-03 | Eval runner (`runner.ts`) + `npm run eval` CI | 4 h | 🟡 Partial | PR #16 adds scripts, Node 22 fix, and first 5 fixtures; full eval still waits for API and remaining fixtures |
| W3-04 | Extraction confidence % in backend | 2 h | ⬜ Pending | — |
| W3-05 | Coverage % on finding cards + low-coverage banner | 3 h | ⬜ Pending | — |
| W3-06 | Branch protection on `main` | 1 h | ✅ Done | Requires PR review + strict CI checks + linear history |
| W3-07 | Graceful DI fallback UX + Vision retry option | 3 h | ⬜ Pending | — |

---

## Running Log

| Date | What was done |
|---|---|
| 2026-05-04 | Expert team analysis completed. A+ plan written. Wiki created. W1-01 through W1-06 completed. |
| 2026-05-04 | PDCA Cycle 1 closed (C1-01 to C1-06). Expert panel full review (wiki + live site + GitHub + codebase). PDCA Master page created. PDCA Cycle 2 started (C2-01 to C2-11). |
| 2026-05-04 | PDCA closure pass: reconciled tracker with repo evidence, enabled `main` branch protection, added local `npm run eval` wiring, confirmed eval schema dry-run passes but fixture files are missing. |
| 2026-05-04 | Check phase: `npm run test:api` passed 17/17; clean-clone `npm run build` passed; Playwright core passed 4/4 after stale OneDrive dev-server processes on port 3000 were stopped. |
| 2026-05-04 | Act phase: opened PR #16; `Security CI`, `Azure Static Web Apps CI/CD`, and `CodeQL` all passed on the PR branch. |
| 2026-05-04 | Act phase extension: added 5 synthetic eval fixture PDFs to PR #16; dry-run confirms eval-001 fixture is present and full suite now has 15 remaining missing fixtures. |

---

*This page is updated after every task completes. Last updated: 2026-05-04 after first 5 synthetic eval fixtures were added*
