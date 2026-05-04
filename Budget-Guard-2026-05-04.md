# Budget Guard — 2026-05-04

**Hard cap:** USD 60 / month  
**Pilot baseline (confirmed 2026-05-03):** < USD 15 / month  
**Available headroom:** USD 45 / month

All new Azure resources added during the A+ sprint must be costed here before provisioning.

---

## Current Pilot Resource Costs

| Resource | SKU / Tier | Est. USD/month | Notes |
|---|---|---|---|
| Azure Static Web App | Standard | ~$9 | Includes auth, custom domain, CI/CD |
| Azure Document Intelligence | S0 (pay-per-use) | ~$2–4 | ~500 pages/month at $1.50/1000 pages |
| Azure Computer Vision | S1 | ~$1 | OCR fallback, low volume |
| Azure Storage Account | LRS, hot | ~$0.50 | Review file staging, 7-day TTL |
| Azure Functions | Consumption | ~$0 | Well within free tier |
| **Pilot total** | | **~$13–15** | Confirmed < $15 |

---

## Proposed Additions (A+ Sprint)

| Resource | SKU / Tier | Est. USD/month | Justification | Decision |
|---|---|---|---|---|
| Application Insights | Pay-per-use (5 GB free/month) | ~$0–3 | Observability — production readiness requirement | ✅ Approved — within free tier for pilot volume |
| Log Analytics Workspace | Pay-per-use (5 GB free/month) | ~$0–2 | Required for App Insights | ✅ Approved — within free tier |
| Azure OpenAI (if needed) | Pay-per-token | ~$5–15 | Agent inference — only if switching from current model | ⚠️ Evaluate — use existing model, do not add without cost check |

**Projected total with additions: ~$15–20 / month**  
**Remaining headroom: ~$40 / month**

---

## Budget Rules

1. **No new resource without a cost estimate on this page first.**
2. **Free tiers first.** Application Insights, Log Analytics, and Functions all have generous free tiers that cover pilot volume.
3. **Application Insights data cap:** Set daily cap to 500 MB in Azure Portal to prevent runaway telemetry cost.
4. **Document Intelligence:** Monitor monthly page volume. At >3,000 pages/month, cost crosses $5. Alert at 2,500 pages/month.
5. **No Azure OpenAI Provisioned Throughput Units (PTUs)** — pay-per-token only until production scale is proven.
6. **Review costs monthly** using Azure Cost Management. Target: actual spend visible in the Cost Narrative wiki page.

---

## Cost Guardrails in Code

- `/api/analyze` rate limiting: max 5 requests/minute per IP → prevents runaway DI charges
- File size cap: 50 MB max upload → limits DI page count per call
- 7-day file auto-deletion in storage → no accumulating storage cost
- App Insights daily cap: 500 MB → no log explosion cost

---

## Headroom Allocation (what we can still afford)

| Potential future resource | Est. cost | Status |
|---|---|---|
| Azure AI Search (if added for retrieval) | $25–75/month | ⚠️ Over budget at Basic tier — defer to production |
| Staging environment (second SWA) | $9/month | ✅ Fits within headroom |
| Azure Key Vault | <$1/month | ✅ Add when IaC is complete |
| Email alerting via Azure Monitor | ~$1/month | ✅ Fits |

---

*Last updated: 2026-05-04. Update this page before provisioning any new Azure resource.*
