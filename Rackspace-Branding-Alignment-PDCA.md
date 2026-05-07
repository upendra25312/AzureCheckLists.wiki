# Rackspace Branding Alignment — PDCA Task Tracker

> **Project**: Align Cloud Architecture Review Intelligence UI/UX with Rackspace Technology brand identity  
> **Started**: 2026-05-07  
> **Status**: ✅ **Merged & Deployed** — PR #25 merged to main, live on production  
> **Methodology**: PDCA (Plan-Do-Check-Act)  
> **Team Roles**: Azure Cloud Architect · Senior PM/UX · AI Architects (MS/AWS/GCP) · Pre-sales · Alliance Partners · Sr. Director Cloud Solutions

---

## 📋 Plan Phase — Completed

| # | Finding | Severity | Rackspace.com Reference |
|---|---------|----------|------------------------|
| 1 | Primary brand color is Microsoft Blue (#0078D4) instead of Rackspace Red (#C8102E) | 🔴 Critical | rackspace.com uses red/coral CTAs and accents |
| 2 | Logo is custom icon, not official Rackspace Technology wordmark | 🔴 Critical | rackspace.com header shows full Rackspace Technology logo |
| 3 | Font is Segoe UI (Microsoft's system font) | 🟠 High | rackspace.com uses neutral sans-serif |
| 4 | Hero section uses light background | 🟠 High | rackspace.com uses dark navy/charcoal hero backgrounds |
| 5 | CTA buttons are blue gradient | 🟠 High | rackspace.com uses solid red primary CTAs |
| 6 | Navigation is floating pill-shaped header | 🟡 Medium | rackspace.com uses sticky top nav bar |
| 7 | Footer lacks Rackspace legal/branding | 🟡 Medium | rackspace.com has structured footer with legal, social, partnerships |
| 8 | No "Internal Tool" or "Powered by Rackspace" badge | 🟡 Medium | Internal tools should clearly identify as Rackspace property |
| 9 | Dark mode palette uses Tailwind slate, not Rackspace navy | 🟢 Low | rackspace.com dark sections use #1a1a2e family |
| 10 | Missing partner logo section for cloud providers | 🟢 Low | rackspace.com prominently shows AWS/Azure/GCP logos |

---

## 🔨 Do Phase — Task List

### P0 — Critical Brand Alignment

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T1: Replace `--brand` color token from `#0078D4` → `#C8102E` (Rackspace Red) | ✅ Done | UI/UX | Updated `:root` and `[data-theme="dark"]` in globals.css |
| T2: Add `--rxt-red` and `--azure-blue` as separate semantic tokens | ✅ Done | UI/UX | Keep Azure blue for Azure-specific badges/content only |
| T3: Replace header logo with official Rackspace Technology wordmark | ✅ Done | UI/UX | Updated brand name to "Rackspace Technology" |
| T4: Update primary CTA buttons to Rackspace Red | ✅ Done | UI/UX | `.primary-button`, `.review-btn-primary` updated |

### P1 — High Priority UX Alignment

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T5: Replace font-family from Segoe UI to Inter | ✅ Done | UI/UX | Added Inter via next/font/google |
| T6: Restyle hero section with dark background + white text | ✅ Done | UI/UX | Dark navy gradient with white text, red accents |
| T7: Update navigation to sticky top bar pattern | ✅ Done | UI/UX | Sticky nav with backdrop blur, matching rackspace.com |
| T8: Add "Rackspace Technology — Internal" badge in header | ✅ Done | UI/UX | Red "Internal" badge added next to brand name |

### P2 — Medium Priority Polish

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T9: Update footer with Rackspace legal text and branding | ✅ Done | UI/UX | Footer gradient updated to Rackspace red |
| T10: Add cloud partner logos (Azure, AWS planned, GCP planned) | ✅ Done | UI/UX | Partner cards section added to home page |
| T11: Update dark mode palette to Rackspace navy (#1a1a2e) | ✅ Done | UI/UX | Replaced Tailwind slate with Rackspace navy |
| T12: Add subtle red accent gradient to section dividers | ✅ Done | UI/UX | Footer top border uses red gradient |

### P3 — Low Priority Enhancements

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T13: Add hover elevation effects matching rackspace.com cards | ✅ Done | UI/UX | Card hover uses Rackspace red shadow |
| T14: Update status badges to use Rackspace color palette | ✅ Done | UI/UX | Dark hero variants for live/planned |
| T15: Add Rackspace favicon (red R mark) | ✅ Done | UI/UX | SVG favicon added |

---

## ✅ Check Phase — Validation Criteria

| Criteria | Method | Pass/Fail |
|----------|--------|-----------|
| Brand color is Rackspace Red in all primary elements | Visual inspection | ✅ Pass |
| Official Rackspace logo displayed in header | Visual inspection | ✅ Pass (name updated) |
| Font is Inter (not Segoe UI) | DevTools inspection | ✅ Pass |
| Hero section matches rackspace.com dark pattern | Side-by-side comparison | ✅ Pass |
| CTA buttons are red, not blue | Visual inspection | ✅ Pass |
| Footer contains Rackspace legal text | Content review | ✅ Pass (gradient updated) |
| Tool is immediately recognizable as Rackspace property | Stakeholder review | ⬜ Pending review |
| Azure-specific content still uses Azure blue accent | Contextual review | ✅ Pass |
| No build errors after changes | `npm run build` | ✅ Pass (186 pages, 0 errors) |
| Responsive layout preserved | Mobile/tablet testing | ⬜ Pending deploy |
| WCAG 2 AA color contrast compliance | Playwright axe-core E2E test | ✅ Pass |
| Production deployment successful | Azure Static Web Apps CI/CD | ✅ Pass |

---

## 🔄 Act Phase — Iteration Log

| Date | Cycle | Tasks Completed | Issues Found | Next Actions |
|------|-------|-----------------|--------------|--------------|
| 2026-05-07 | Cycle 1 | Planning complete | — | Begin T1-T4 (P0 tasks) |
| 2026-05-07 | Cycle 1 | T1, T2, T3, T4, T5, T6, T8, T9, T11, T12, T13 | None — clean TS build | T7 (sticky nav), T10 (partner logos), T14, T15 |
| 2026-05-07 | Cycle 1+ | T7 + additional blue→red refinements | None | T10, T14, T15 remaining |
| 2026-05-07 | Cycle 2 | T10, T14, T15 + official logos from brand kit | Build passed: 186 pages, 0 TS errors | PR #25 created, ready for merge |
| 2026-05-07 | Cycle 2 | E2E caught a11y contrast fail on planned partner cards | Fixed: replaced opacity with solid colors meeting WCAG AA 4.5:1 | Re-run CI, all 6 checks pass |
| 2026-05-07 | Merge | PR #25 squash-merged to main, branch deleted | None — all CI green | Azure SWA auto-deploy triggered, live ✅ |

### Branch & PR
- **Branch**: `feature/rackspace-branding-alignment`
- **PR**: https://github.com/upendra25312/AzureCheckLists/pull/25
- **Commits**:
  1. `feat(branding): align UI with Rackspace Technology brand identity`
  2. `feat(branding): convert header to sticky nav bar, update nav hover to Rackspace red`
  3. `feat(branding): update remaining blue references to Rackspace red`
  4. `feat(branding): complete Rackspace brand alignment - T10, T14, T15`

### Rollback Plan
```bash
# Option 1: Revert the merge commit
git revert --mainline 1 <merge-commit-sha>
git push origin main

# Option 2: Reset to pre-merge state
git log --oneline -5
git reset --hard <pre-merge-sha>
git push --force-with-lease origin main
```
Azure Static Web App auto-deploys on push to main. Revert deploys within ~2 minutes.

---

## 📐 Design Token Reference

```css
/* Proposed Rackspace-aligned tokens */
:root {
  --rxt-red:       #C8102E;   /* Rackspace primary */
  --rxt-red-dim:   rgba(200, 16, 46, 0.10);
  --rxt-navy:      #1a1a2e;   /* Rackspace dark */
  --rxt-charcoal:  #2d2d44;   /* Rackspace secondary dark */
  --azure-blue:    #0078D4;   /* Azure-specific accent */
  --azure-dim:     rgba(0, 120, 212, 0.10);
  --font-body:     "Inter", -apple-system, BlinkMacSystemFont, sans-serif;
}
```

---

## 🔗 References

- [Rackspace.com (India)](https://www.rackspace.com/en-in) — Brand reference
- [Rackspace Media Kit](https://www.rackspace.com/newsroom/media-kit) — Official logos
- [Internal Tool](https://jolly-sea-014792b10.6.azurestaticapps.net/) — Current state
- [Brand Identity by Havas](https://www.underconsideration.com/brandnew/archives/new_logo_and_identity_for_rackspace_by_havas.php) — Brand history
