# Azure Review Assistant — Internal Wiki

Working notes, reviews, retrospectives, and decisions for the **Azure Review Assistant** product.

> The product itself lives in the main repo: <https://github.com/upendra25312/AzureCheckLists>
> Public-facing engineering documentation lives in [`README.md`](https://github.com/upendra25312/AzureCheckLists/blob/main/README.md), [`docs/`](https://github.com/upendra25312/AzureCheckLists/tree/main/docs/), and [`infrastructure/`](https://github.com/upendra25312/AzureCheckLists/tree/main/infrastructure/).
> This wiki is for **team-internal** working content — reviews, retrospectives, decisions, and stale-but-historic context.

## Pages

### Authoritative decisions

- **[[Product Definition 2026-04-29|Product-Definition-2026-04-29]]** — **Authoritative.** Canonical identity statement (Azure Review Assistant), two-surface framing, scope boundaries, naming conventions, rejected framings. Closes a P0 from the senior architect review.
- **[[Cost Narrative Reconciliation 2026-04-29|Cost-Narrative-Reconciliation-2026-04-29]]** — **Authoritative.** Pilot tier vs Production tier deployment cost framing. *Note: a follow-up correction is in progress based on actual deployed resources observed 2026-05-03.* Closes a P0 from the senior architect review.

### Reviews

- **[[Senior Architect Review 2026-04-29|Senior-Architect-Review-2026-04-29]]** — Multi-disciplinary expert team review covering architecture, agentic AI design, website, GitHub readiness, LinkedIn thought-leadership draft, and a P0/P1/P2 action plan. Source of the P0 findings closed by the two memos above.

### Latest implementation updates

- **[[Document Intelligence Upload Integration 2026-05-04|Document-Intelligence-Upload-Integration-2026-05-04]]** — Added homepage upload AI summary flow using existing Azure Document Intelligence service, with build validation and rollback plan.

### Coming next

- **Cost reconciliation correction** — based on actual deployed pilot resources (includes Azure AI Search, Document Intelligence, Foundry; design docs said otherwise)
- Threat model (STRIDE)
- Operational runbook
- Application Insights / KQL query catalog
- Agent contract (input/output schema, model pin, prompt version)
- Tier 1 IaC (`infrastructure/pilot.bicep`)

## Conventions

- **Date every page** in the title: `<Topic> YYYY-MM-DD`. Internal documents are point-in-time artifacts; the date prevents confusion when later commits make earlier observations stale.
- **Annotate stale claims, don't delete them.** If a recommendation has been actioned, leave the original text and add an inline note (`> Update YYYY-MM-DD: addressed in commit <sha>`).
- **Wiki vs `docs/internal/` in the main repo.** Both are kept in sync. Use this wiki for browseable in-place editing; use [`docs/internal/`](https://github.com/upendra25312/AzureCheckLists/tree/main/docs/internal/) when you need the content to travel with a `git clone`. Authoritative copy is in `docs/internal/`; the wiki mirrors it.

## Public visibility

This repo is **public**. Anything in this wiki is publicly readable. The "internal" label is a folder convention, not access control. If a future document needs to be truly private, put it in a separate private repo, not here.
