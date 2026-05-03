# Azure Review Dashboard — Internal Wiki

Working notes, reviews, retrospectives, and decisions for the **Azure Review Dashboard / ARB Review Agentic Solution**.

> The product itself lives in the main repo: <https://github.com/upendra25312/AzureCheckLists>
> Public-facing engineering documentation lives in [`README.md`](https://github.com/upendra25312/AzureCheckLists/blob/main/README.md), [`docs/`](https://github.com/upendra25312/AzureCheckLists/tree/main/docs/), and [`Architecture/`](https://github.com/upendra25312/AzureCheckLists/tree/main/Architecture/).
> This wiki is for **team-internal** working content — reviews, retrospectives, decisions, and stale-but-historic context.

## Pages

### Reviews

- **[[Senior Architect Review 2026-04-29|Senior-Architect-Review-2026-04-29]]** — Multi-disciplinary expert team review covering architecture, agentic AI design, website, GitHub readiness, LinkedIn thought-leadership draft, and a P0/P1/P2 action plan. Snapshot: `cfbca25`.

### Coming next

- Threat model (STRIDE) — *not yet written*
- Operational runbook — *not yet written*
- Application Insights / KQL query catalog — *not yet written*
- Cost narrative reconciliation memo — *not yet written* (resolves the USD 60 vs USD 500–700 discrepancy flagged in the senior architect review)

## Conventions

- **Date every page** in the title: `<Topic> YYYY-MM-DD`. Internal documents are point-in-time artifacts; the date prevents confusion when later commits make earlier observations stale.
- **Annotate stale claims, don't delete them.** If a recommendation has been actioned, leave the original text and add an inline note (`> Update YYYY-MM-DD: addressed in commit <sha>`).
- **Wiki vs `docs/internal/` in the main repo.** Both exist. Use this wiki for browseable, hyperlinked working content (reviews, retros, decisions). Use [`docs/internal/`](https://github.com/upendra25312/AzureCheckLists/tree/main/docs/internal/) in the main repo for content that should travel with a checkout — for example, anything a contributor needs offline. Mirror short-lived content here; mirror durable content in both locations.

## Public visibility

This repo is **public**. Anything in this wiki is publicly readable. The "internal" label is a folder convention, not access control. If a future document needs to be truly private, put it in a separate private repo, not here.

## Editing

- Click **Edit** on any page in the GitHub UI for quick edits.
- For larger changes or new pages, clone the wiki locally:
  ```bash
  git clone https://github.com/upendra25312/AzureCheckLists.wiki.git
  ```
- New pages are created by adding a new `.md` file. Filenames map to URL slugs (spaces become dashes).
