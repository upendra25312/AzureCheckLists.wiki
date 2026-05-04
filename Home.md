# Azure Review Assistant — Internal Wiki

Working notes, reviews, retrospectives, and decisions for the **Azure Review Assistant** product.

> The product lives at: **https://jolly-sea-014792b10.6.azurestaticapps.net/**  
> Main repo: https://github.com/upendra25312/AzureCheckLists  
> Budget cap: **USD 60 / month** (pilot confirmed < USD 15/month)

---

## Active Sprint

| Item | Status |
|---|---|
| [[PDCA Execution 2026-05-04\|PDCA-Execution-2026-05-04]] | 🟡 Evidence closure in progress |
| [[A+ Elevation Plan 2026-05-04\|A-Plus-Elevation-Plan-2026-05-04]] | 🔵 IN PROGRESS |
| [[Sprint Tracker 2026-05-04\|Sprint-Tracker-2026-05-04]] | 🔵 Live board — updated after every task |
| [[Budget Guard 2026-05-04\|Budget-Guard-2026-05-04]] | 🟢 Under cap ($15/$60 used) |

---

## Pages

### Active Plans & Trackers

- **[[A+ Elevation Plan 2026-05-04|A-Plus-Elevation-Plan-2026-05-04]]** — Full 3-week plan to reach A+ across Concept · Engineering · Production Readiness · Stakeholder Presentation. With per-task status.
- **[[PDCA Execution 2026-05-04|PDCA-Execution-2026-05-04]]** — Plan · Do · Check · Act execution log for the A+ evidence closure pass.
- **[[Sprint Tracker 2026-05-04|Sprint-Tracker-2026-05-04]]** — Live task board. Updated after every completed item.
- **[[Budget Guard 2026-05-04|Budget-Guard-2026-05-04]]** — Per-resource cost tracking. Hard cap USD 60/month.

### Authoritative Decisions

- **[[Product Definition 2026-04-29|Product-Definition-2026-04-29]]** — Canonical identity statement (Azure Review Assistant), two-surface framing, scope boundaries, naming conventions. Closes P0 from senior architect review.
- **[[Cost Narrative Reconciliation 2026-04-29|Cost-Narrative-Reconciliation-2026-04-29]]** — Pilot tier vs Production tier deployment cost framing.

### Reviews

- **[[Senior Architect Review 2026-04-29|Senior-Architect-Review-2026-04-29]]** — Multi-disciplinary review: architecture, agentic AI, website, GitHub readiness, LinkedIn draft. P0/P1/P2 action plan.

### Implementation Updates

- **[[Document Intelligence Upload Integration 2026-05-04|Document-Intelligence-Upload-Integration-2026-05-04]]** — Homepage upload AI summary flow using Azure Document Intelligence.

---

## Conventions

- **Date every page** in the title: `<Topic> YYYY-MM-DD`. Internal documents are point-in-time artifacts.
- **Annotate stale claims, don't delete them.** Add `> Update YYYY-MM-DD: addressed in commit <sha>`.
- **Wiki vs `docs/internal/`.** Both kept in sync. Wiki for in-place browsing; `docs/internal/` travels with `git clone`.
- **Public repo.** This wiki is publicly readable. No confidential content — no credentials, no client names beyond approved examples.
