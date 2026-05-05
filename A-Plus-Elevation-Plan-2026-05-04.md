# A+ Elevation Plan — 2026-05-04

**Status:** IN PROGRESS — PDCA closure pass completed 2026-05-04  
**Author:** Expert team (Azure Cloud Architect · PM · UI/UX · Azure AI Architect · Full Stack · Senior Director Cloud Solutions Architecture)  
**Budget constraint:** < USD 60 / month total (pilot target confirmed < USD 15/month; headroom = USD 45/month for additions)  
**Live site:** https://jolly-sea-014792b10.6.azurestaticapps.net/  
**Tracker:** [[Sprint Tracker 2026-05-04|Sprint-Tracker-2026-05-04]]  
**Budget page:** [[Budget Guard 2026-05-04|Budget-Guard-2026-05-04]]

---

## Current Ratings (baseline 2026-05-04)

| Category | Score | Why |
|---|---|---|
| Concept | A+ | Clear differentiation, strong USP, compelling narrative |
| Engineering Quality | B+ | Good stack, tests exist, no eval framework, no observability |
| Production Readiness | B− | No App Insights, no IaC, no runbook, STRIDE pending |
| Stakeholder Presentation | C+ | Blank repo surface, score inconsistency, no README |

**Target:** A+ across all four by end of 3-week sprint.

> **PDCA update 2026-05-04:** Repo evidence now shows observability, CSP, STRIDE, runbook, KQL, pilot IaC, CodeQL, security CI, Playwright workflow, and a 20-case eval framework are present. Remaining proof gaps are: test resource group Bicep deployment, passing E2E/build pipeline, real eval fixtures, and extraction-coverage UI.

---

## Phase 1 — Stakeholder Presentation (C+ → A+)
*Goal: Any stakeholder who lands on GitHub or the homepage understands the product immediately.*

### 1.1 Repository Surface (2 hours)

| Task | Owner | Status |
|---|---|---|
| Add repo description | Dev | ✅ Done |
| Add 8 repo topics (azure, arb, waf, ai, nextjs, typescript, rackspace, azure-static-web-apps) | Dev | ✅ Done |
| Set homepage URL | Dev | ✅ Done |
| Tag v0.1.0 release with changelog | Dev | ✅ Done |
| Write root README.md (screenshot, live URL, services, run-locally, demo link) | Dev | ✅ Done |
| Open 6 GitHub issues for known backlog (STRIDE, runbook, IaC, KQL, eval tests, extraction confidence) | PM | ✅ Done |

### 1.2 Website Polish (3 hours)

| Task | Owner | Status |
|---|---|---|
| Fix WAF score inconsistency (homepage mockup 78 vs demo page 72) | Dev | ✅ Done |
| Add site footer (GitHub link, privacy notice, 7-day file deletion, security policy) | Dev | ✅ Done |
| Fix Service Explorer CTA: anonymous → "View findings", signed-in → "Add to review" | Dev | ✅ Done |
| Add "What happens after sign-in" explanation for unauthenticated hero visitors | Dev | ✅ Done |

---

## Phase 2 — Production Readiness (B− → A+)
*Goal: Answer in 2 minutes — is it up, how many reviews today, what failed, can I reprovision, is data being deleted.*

### 2.1 Observability (1 day)

| Task | Owner | Status |
|---|---|---|
| Add Application Insights npm package + connection string env var | Dev | ✅ Done |
| Initialise AppInsights in layout.tsx client wrapper | Dev | ✅ Done |
| Emit 5 custom events: `arb_review_started`, `arb_review_completed`, `arb_export_triggered`, `arb_finding_overridden`, `arb_signin_initiated` | Dev | ✅ Done |
| Add `/api/health` endpoint returning `{ status, version, timestamp }` | Dev | ✅ Done |
| Write KQL query catalog (`docs/operations/kql-queries.md`) | Dev | ✅ Done |

### 2.2 Security & Compliance (2 days)

| Task | Owner | Status |
|---|---|---|
| Write STRIDE threat model (`docs/security/threat-model.md`) | Architect | ✅ Done |
| Verify + document 7-day file deletion in code and policy | Dev | ✅ Done |
| Add Content Security Policy headers to `staticwebapp.config.json` | Dev | ✅ Done |
| Add rate limiting on `/api/analyze` (max 5 req/min per IP) | Dev | ✅ Done |
| Add server-side input validation (file size max 50MB, MIME type allowlist) | Dev | ✅ Done |

### 2.3 Operations (1 day)

| Task | Owner | Status |
|---|---|---|
| Write operational runbook (`docs/operations/runbook.md`) | PM + Dev | ✅ Done |
| Document rollback procedure (revert commit → CI/CD re-run) | Dev | ✅ Done |
| Document API key rotation steps for DI + Vision | Architect | ✅ Done |

### 2.4 Infrastructure as Code (2 days)

| Task | Owner | Status |
|---|---|---|
| Complete `infrastructure/pilot.bicep` (SWA + DI + Vision + Storage + App Insights) | Architect | ✅ Done |
| Verify Bicep deploys cleanly to a test resource group | Dev | ⬜ Pending |
| Document deployment steps in `infrastructure/DEPLOYMENT_GUIDE.md` | Dev | ⬜ Pending |

---

## Phase 3 — Engineering Quality (B+ → A+)
*Goal: Agent produces consistent, verifiable output. Every change goes through a PR. Reviewers see extraction coverage.*

### 3.1 Agent Evaluation Framework (3 days)

| Task | Owner | Status |
|---|---|---|
| Create `tests/agent-eval/fixtures/` with 5 sample architecture documents | AI Architect | ⬜ Pending |
| Write `tests/agent-eval/cases.json` with 20 deterministic test cases | AI Architect | ✅ Done |
| Write `tests/agent-eval/runner.ts` to run fixtures through agent and diff output | Dev | ✅ Done |
| Add `npm run eval` script and wire to CI | Dev | 🟡 Partial |
| Set CI to fail if any `must_not_contain` term appears in agent output | Dev | 🟡 Partial |

### 3.2 Extraction Confidence UI (1 day)

| Task | Owner | Status |
|---|---|---|
| Compute extraction coverage % (pages extracted / total pages) in backend | Dev | ⬜ Pending |
| Surface coverage % on each finding card: "Based on X of Y pages (Z% coverage)" | UI/UX | ⬜ Pending |
| Add yellow warning banner when coverage < 60% | UI/UX | ⬜ Pending |

### 3.3 Development Discipline (1 hour)

| Task | Owner | Status |
|---|---|---|
| Enable branch protection on `main` (require PR + CI green before merge) | PM | ✅ Done |
| Move all future work to feature branches | Dev | ⬜ Pending |

### 3.4 Error Boundaries & Fallback UX (half day)

| Task | Owner | Status |
|---|---|---|
| Add graceful fallback when DI extraction fails (show partial results, not blank error) | Dev | ⬜ Pending |
| Surface Vision OCR retry as explicit user option | Dev | ⬜ Pending |
| Store failed extraction metadata for debugging (not silently discarded) | Dev | ⬜ Pending |

---

## A+ Definition per Category

| Category | A+ means |
|---|---|
| **Concept** | Any architect understands the value in 30 seconds. Clear USP vs Advisor, WAF Assessment tool, GPT chat. |
| **Engineering Quality** | Agent is deterministically correct on 20 known fixtures. Reviewer sees extraction coverage. Every change goes through a PR with CI green. |
| **Production Readiness** | Is it up? How many reviews today? What failed? Can I reprovision? Is data deleted after 7 days? — all answerable in < 2 minutes. |
| **Stakeholder Presentation** | Land on GitHub → understand immediately. Land on homepage → know what to do in 5 seconds. Demo closes the deal. |

---

## Budget Guard

All new Azure resources must keep total monthly cost under **USD 60**.  
Current pilot baseline: **< USD 15/month**.  
Headroom: **USD 45/month** for additions.

See [[Budget Guard 2026-05-04|Budget-Guard-2026-05-04]] for per-service cost tracking.
