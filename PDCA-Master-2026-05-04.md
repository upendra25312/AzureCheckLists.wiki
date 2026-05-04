# PDCA Master — Expert Panel To-Do 2026-05-04

**Prepared by:** Microsoft Expert Azure Cloud Architect · Senior PM · AI Architects (Microsoft / Google / AWS) · Pre-Sales Architects · Alliance Partners · Senior Director, Cloud Solutions Architecture  
**Based on:** Expert review of wiki, live site, GitHub repo, and codebase — 2026-05-04  
**Budget cap:** USD 60 / month  
**Sprint:** [[Sprint Tracker 2026-05-04|Sprint-Tracker-2026-05-04]]  
**Live site:** https://jolly-sea-014792b10.6.azurestaticapps.net/  
**Repo:** https://github.com/upendra25312/AzureCheckLists

---

## PLAN — What We Are Fixing and Why

### Expert Panel Findings Summary

| Finding | Source | Severity |
|---|---|---|
| Homepage "Get Started" (auth wall) is primary CTA — demo is buried | Senior Director + PM | P0 |
| `/arb` shows "Loading review workspace…" to unauthenticated visitors — no explanation | Cloud Architect + PM | P0 |
| Multi-persona framing ("board of experts") is a single-prompt technique — will be called out by any senior AI reviewer | AI Architects panel | P0 |
| Managed Identity + RBAC not in `main.bicep` — bicep non-deployable in clean subscription | Cloud Architect | P1 |
| 7-day blob deletion claimed in docs but no lifecycle policy in bicep — unenforced claim | Cloud Architect | P1 |
| No `/api/health` endpoint — no uptime signal | PM | P1 |
| No rate limiting on `/api/analyze` — abuse vector before any external traffic | PM + Cloud Architect | P1 |
| Application Insights not wired with custom events — no funnel observability | PM | P1 |
| Retrieval trust tier not documented — top question from every alliance partner | AI Architects | P1 |
| No SLO table — observability has no thresholds to alert against | Cloud Architect | P1 |
| Agent eval framework missing — P1 for Microsoft Foundry partnership track | AI Architects | P1 |
| STRIDE threat model marked "in progress" — not completed | Cloud Architect | P2 |
| AI Search Free tier upgrade trigger not documented — risk of silent index-full failure | Cloud Architect | P2 |
| A+ Elevation Plan wiki page returns 404 | PM | P2 |
| Commercial intent ambiguous (internal tool vs portfolio vs product) | Senior Director | P2 |

### What Was Already Fixed Today (PDCA Cycle 1)

| Item | Status |
|---|---|
| Cost narrative reconciliation (README two-tier statement) | ✅ Done |
| AI Search SKU changed from Standard → Free in `main.bicep` | ✅ Done |
| E2E Playwright suite unblocked (build decoupled from webServer) | ✅ Done |
| New `playwright.yml` CI workflow added | ✅ Done |
| All 6 silent `.catch(() => {})` blocks wired with `console.warn` telemetry | ✅ Done |
| Azure AI Search added to README services table | ✅ Done |

---

## DO — Task List by Priority

### 🔴 P0 — Do First (Today)

| # | Task | Effort | Owner Role | Success Criteria |
|---|---|---|---|---|
| P0-01 | **Verify leaked PAT revoked** — `github.com/settings/tokens`, find `ghp_If5lNo9Q…` | 5 min | PM | Token no longer active |
| P0-02 | **Fix homepage CTA order** — "View Live Demo" primary button, "Get Started" secondary | 30 min | Senior Director | First CTA on homepage leads to `/demo` |
| P0-03 | **Add unauthenticated explanation on `/arb`** — signed-out visitor sees message + link to demo instead of infinite spinner | 30 min | Cloud Architect | Unauthenticated visit to `/arb` shows clear prompt |
| P0-04 | **Clarify multi-persona language** — remove "board of experts" claim; replace with "AI-generated findings reviewed by a human" | 30 min | AI Architects | No multi-persona claim in README or live site |

### 🟠 P1 — This Week (Sprint Week 1 Completions + New)

| # | Task | Effort | Owner Role | Success Criteria |
|---|---|---|---|---|
| P1-01 | **`/api/health` endpoint** — returns `{"status":"ok","version":"0.1.0","timestamp":"…"}` | 30 min | Cloud Architect | `curl /api/health` returns 200 |
| P1-02 | **Rate limiting on `/api/analyze`** — max 10 requests/min per IP using in-memory token bucket | 2 h | Cloud Architect | 429 returned on 11th request within 60s |
| P1-03 | **Application Insights — 5 custom events** — review_started, document_uploaded, extraction_completed, findings_generated, scorecard_exported | 4 h | PM + Cloud Architect | Events visible in App Insights Live Metrics |
| P1-04 | **Managed Identity + RBAC in `main.bicep`** — Function App MI → Storage Blob Data Contributor, Search Index Data Contributor, Cognitive Services User | 2–3 h | Cloud Architect | `az deployment group validate` passes in clean subscription |
| P1-05 | **Blob lifecycle management in `main.bicep`** — `managementPolicies` resource, delete blobs in input container after 7 days | 1 h | Cloud Architect | Policy visible in Azure Portal Storage → Lifecycle management |
| P1-06 | **Retrieval trust tier diagram** — four tiers: uploaded evidence → checklist catalog → Learn MCP → parametric. Add to `docs/architecture/architecture-design.md` | 1 h | AI Architects | Diagram renders in GitHub markdown |
| P1-07 | **SLO table** — 95th percentile extraction <60s, first finding <10 min, uptime >99.5%. Add to `docs/operations/runbook.md` | 1 h | Cloud Architect | SLOs documented with App Insights alert queries |
| P1-08 | **Service Explorer CTA variations** — anonymous visitor sees "No sign-in needed" badge; signed-in sees "Start a real review" | 45 min | PM | Both states render correctly |
| P1-09 | **CSP headers** in `staticwebapp.config.json` | 1 h | Cloud Architect | Security headers pass `securityheaders.com` scan |

### 🟡 P2 — Next Sprint (Engineering Quality + Governance)

| # | Task | Effort | Owner Role | Success Criteria |
|---|---|---|---|---|
| P2-01 | **Agent eval: 20 deterministic test cases** in `tests/agent-eval/cases.json` + runner | 4 h | AI Architects | `npm run eval` runs 20 cases, outputs pass/fail |
| P2-02 | **STRIDE threat model** — complete `docs/security/threat-model.md` with all 6 threat categories, mitigations, and residual risk | 4 h | Cloud Architect | Document covers all attack surfaces |
| P2-03 | **AI Search upgrade trigger documented** — 40 MB / 20 reviews threshold, index cleanup policy | 30 min | Cloud Architect | Trigger in cost-narrative-reconciliation doc |
| P2-04 | **Fix A+ Elevation Plan wiki page** — page currently returns 404 | 10 min | PM | Page loads in wiki sidebar |
| P2-05 | **Resolve commercial intent** — decision: internal tool / portfolio / product | Discussion | Senior Director | One-line statement added to README |
| P2-06 | **Branch protection on `main`** — require PR + CI pass before merge | 1 h | PM | Direct push to main rejected |
| P2-07 | **Server-side input validation** — file size cap (25 MB), MIME type allowlist | 1 h | Cloud Architect | Oversized/wrong-type files rejected with 400 |
| P2-08 | **API key rotation runbook** — `docs/operations/runbook.md` section for key rotation for DI, Vision, Search | 1 h | PM | Runbook covers key rotation steps |
| P2-09 | **Extraction confidence % in backend** | 2 h | AI Architects | Each extraction returns a confidence score |
| P2-10 | **Coverage % on finding cards + low-coverage banner** | 3 h | AI Architects | Low-evidence findings visually flagged |

---

## CHECK — How We Verify Each Phase

| Phase | Verification method |
|---|---|
| P0 complete | Homepage CTA leads to demo; `/arb` unauthenticated shows explanation; no multi-persona language in README; PAT verified revoked |
| P1 complete | `curl /api/health` → 200; rate limit test → 429 on 11th req; App Insights shows 5 events; `az deployment group validate` passes; lifecycle policy in portal; SLO table in docs |
| P2 complete | `npm run eval` → 20/20 pass; threat model reviewed by team; wiki pages all load; branch protection active |
| Budget | Monthly Azure Cost Management pull confirms < USD 60 |
| CI | All 4 CI/CD pipelines green; new Playwright workflow passes |

---

## ACT — How We Close the Loop

After each P-level is complete:
1. Update [[Sprint Tracker 2026-05-04|Sprint-Tracker-2026-05-04]] with commit links
2. Update [[Budget Guard 2026-05-04|Budget-Guard-2026-05-04]] if any new resources added
3. Update this page — mark tasks ✅ and add date
4. If a task reveals a new gap → add it to the next P-level below the current one

---

## Running Status

| Date | What completed |
|---|---|
| 2026-05-04 | Expert panel review completed (wiki + live site + repo + codebase). PDCA Cycle 1 closed: cost narrative, AI Search Free tier, E2E unblock, observability catch wiring. PDCA Master page created. |

---

*This page is the authoritative PDCA tracker. Last updated: 2026-05-04*
