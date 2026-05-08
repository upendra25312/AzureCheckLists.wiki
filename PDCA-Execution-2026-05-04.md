# PDCA Execution — 2026-05-04

**Scope:** A+ evidence closure for Azure Review Assistant  
**Objective:** Convert the wiki plan into verifiable delivery evidence and expose the remaining blockers clearly.

---

## Plan

1. Reconcile the sprint tracker with actual repo evidence.
2. Close lightweight engineering governance gaps immediately.
3. Run local verification that does not require Azure deployment credentials.
4. Record remaining blockers as evidence gaps, not generic backlog.

---

## Do

| Item | Action Taken | Result |
|---|---|---|
| Repo hygiene | Created clean non-OneDrive local clones at `C:\tmp\AzureCheckLists` and `C:\tmp\AzureCheckLists-wiki` | Done; original OneDrive copies not deleted |
| Branch protection | Enabled protection on `main` through GitHub API | Done |
| Required checks | Required `API and export build smoke`, `npm audit`, `Build and Deploy`, `Analyze JavaScript and TypeScript` | Done |
| PR governance | Required 1 approving review, strict up-to-date checks, linear history, conversation resolution | Done |
| Agent eval | Added `npm run eval` and `npm run eval:dry-run`; runner now works under Node 22 type stripping | Done locally |
| Wiki tracker | Updated Week 2 / Week 3 status to match repo evidence | Done |

---

## Check

| Check | Result | Evidence |
|---|---|---|
| Branch protection status | Protected | GitHub API returned branch protection object for `main` |
| Eval schema dry-run | Pass | `npm run eval:dry-run` validates 20 cases |
| Eval fixture readiness | Partial pass | First five committed synthetic fixtures are present and pass `npm run eval:dry-run -- --case eval-001` through `eval-005`; remaining 15 cases still require secured/customer-safe fixtures |
| API tests | Pass | `npm run test:api` passed 17/17 tests |
| Static export build | Pass in clean clone | `npm run build` passed from `C:\tmp\AzureCheckLists` using existing local `source-repo` |
| E2E core | Pass | Stale OneDrive dev-server processes on port 3000 caused the earlier timeout; after serving the clean static export manually, `validation-core.spec.ts` passed 4/4 in 22.7 seconds |
| Current GitHub CI state | Failing on latest `main` runs | Latest remote `Security CI` and `Azure Static Web Apps CI/CD` runs failed before this local fix |
| Bicep deployment proof | Proof-only | Owner confirmed no new deployment should run. `az bicep build --file infrastructure/pilot.bicep --stdout` passed, and existing `Azure-Review-Checklists-RG` inventory plus live `/api/health` proof were captured read-only |

---

## Act

### Immediate Control Actions

1. Commit or migrate the local build fix, then re-run `Security CI` and `Azure Static Web Apps CI/CD`.
2. Re-run full Playwright suite in CI after the build fix lands.
3. Extend the eval runner with an authenticated eval principal/header before running live eval against the deployed API.
4. Do not deploy new infrastructure unless the owner explicitly approves it; continue using read-only proof from existing resources for pilot evidence.
5. Move active development to the clean non-OneDrive clone after current uncommitted OneDrive changes are intentionally migrated or committed.

### Current Quality Gate

The project should not be promoted as A+ complete until these four gates are green:

| Gate | Required Evidence |
|---|---|
| CI | Required checks green on `main` and on a PR |
| E2E | Full Playwright suite passes in CI; local core suite already passes against built export |
| Eval | First five live eval cases pass; 20-case suite dry-run remains green |
| IaC | Local Bicep compile passes and existing Azure resources are verified read-only; a fresh test-RG deployment remains optional and requires owner approval |

---

---

## PDCA Release Pass — 2026-05-06

**Scope:** Rackspace Cloud Architecture Review Intelligence homepage, terminology, governance positioning, wiki alignment, and release validation.

### Plan

1. Reposition the product as **Rackspace Cloud Architecture Review Intelligence**.
2. Preserve Azure as the only available review track today.
3. Show AWS and Google Cloud as planned future tracks only.
4. Remove generic assistant-style wording from visible product copy.
5. Validate build, API tests, and focused E2E coverage before release.

### Do

| Item | Action Taken | Result |
|---|---|---|
| Homepage IA | Rebuilt homepage around hero, platform role, workflow, review tracks, outcomes, Rackspace roles, governance, Azure baselines, and final CTA | Done |
| Track positioning | Azure marked available today; AWS and Google Cloud marked planned and non-clickable | Done |
| Product language | Replaced generic assistant wording with Review Intelligence and governed review language | Done |
| Shell metadata | Updated site name, description, footer, OG copy, README, and visible helper text | Done |
| Wiki alignment | Updated Home, Sidebar, Product Definition, and Product Positioning pages | Done |
| Test coverage | Updated homepage E2E assertion for new product positioning | Done |

### Check

| Check | Result | Evidence |
|---|---|---|
| Generic wording scan | Pass with allowed technical exceptions | Remaining matches are official service names or technical admin/service catalog contexts |
| Production build | Pass | `npm run build` completed successfully |
| API tests | Pass | `npm run test:api` passed 17/17 |
| Core E2E | Pass | `CI=true npm run test:e2e:core` passed 4/4 |
| Build warning | Existing warning remains | Turbopack NFT tracing warning from `next.config.ts -> src/lib/catalog.ts -> app/technologies/[slug]/page.tsx` |

### Act

1. App changes pushed to PR #23: `feature/review-intelligence-homepage`.
2. Wiki updates committed and pushed to the wiki repository.
3. PR checks passed after updating the SWA workflow to build PRs but deploy only on `main` pushes.
4. PR #23 was approved and merged to `main` at `2026-05-06T08:04:50Z` with merge commit `a5055b58b4bcc4b72c70b5b65b1dc5c6d384d450`.
5. Main-branch `Security CI`, `CodeQL`, `Azure Static Web Apps CI/CD`, and `E2E Tests (Playwright)` completed successfully.
6. Live smoke test passed for `/`, `/arb`, `/services`, `/demo`, and `/services/azure-application-gateway`.
7. Live homepage content check confirmed product name, Azure available-today status, AWS/Google Cloud planned status, and primary CTAs.

*PDCA owner: Codex execution pass. Last updated: 2026-05-06.*

---

## PDCA Proof Pass — 2026-05-08

**Scope:** Close the next wiki-track proof items without deploying new Azure resources.

### Check

| Check | Result | Evidence |
|---|---|---|
| Homepage release PR | Pass | PR #28 merged to `main` after green CI |
| Eval fixtures 1–5 | Pass | `npm run eval:fixtures` generated deterministic PDFs; `npm run eval:dry-run -- --case eval-001` through `eval-005` each reported all fixture files present |
| Live eval readiness | Pass | PR #29 added synthetic eval-principal support; `ARB_BASE_URL=http://127.0.0.1:7071 ARB_EVAL_AUTH=synthetic npm run eval -- --first 5` passed 5/5 via local Functions host using existing deployed app settings |
| Extraction confidence | Pass | PR #31 added backend-owned `extractionConfidencePercent`, surfaced it in the upload step, emitted it in telemetry, and passed `npm run test:api` plus `npm run build` |
| Bicep syntax | Pass | `az bicep build --file infrastructure/pilot.bicep --stdout` compiled successfully; no deployment command was run |
| Existing Azure resource proof | Pass | `Azure-Review-Checklists-RG` contains SWA, Function App, storage, App Insights, Search, Azure OpenAI, Document Intelligence, and Vision resources |
| Live health | Pass | `https://jolly-sea-014792b10.6.azurestaticapps.net/api/health` returned `status: Healthy`, dedicated Function backend, App Insights configured, copilot configured, and storage configured |
| Retention proof | Pass | Existing storage management policy has 7-day delete rules for `arb-inputfiles/` and `arb-outputfiles/` |

### Act

1. Keep `W3-01` closed for the first five synthetic fixtures.
2. Close `W3-03`; PR #29 merged as `22725436` after green CI, and the live first-five eval proof passed without running an Azure deployment.
3. Close `W3-04`; PR #31 merged as `c3f98e7` after green CI, with no post-merge deployment run triggered.
4. Keep `W2-09` proof-only unless the owner later approves a fresh test-resource-group deployment.

*PDCA owner: Codex execution pass. Last updated: 2026-05-08.*
