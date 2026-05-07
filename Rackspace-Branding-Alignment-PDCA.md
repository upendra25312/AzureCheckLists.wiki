# Rackspace Branding Alignment — PDCA Task Tracker

> **Project**: Align Cloud Architecture Review Intelligence UI/UX with Rackspace Technology brand identity  
> **Started**: 2026-05-07  
> **Status**: 🟡 In Progress  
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
| T1: Replace `--brand` color token from `#0078D4` → `#C8102E` (Rackspace Red) | ⬜ Not Started | UI/UX | Update `:root` and `[data-theme="dark"]` in globals.css |
| T2: Add `--rxt-red` and `--azure-blue` as separate semantic tokens | ⬜ Not Started | UI/UX | Keep Azure blue for Azure-specific badges/content only |
| T3: Replace header logo with official Rackspace Technology wordmark | ⬜ Not Started | UI/UX | Source from rackspace.com/newsroom/media-kit |
| T4: Update primary CTA buttons to Rackspace Red | ⬜ Not Started | UI/UX | `.primary-button`, `.review-btn-primary` |

### P1 — High Priority UX Alignment

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T5: Replace font-family from Segoe UI to Inter | ⬜ Not Started | UI/UX | Add Inter via next/font or CDN |
| T6: Restyle hero section with dark background + white text | ⬜ Not Started | UI/UX | Match rackspace.com hero pattern |
| T7: Update navigation to sticky top bar pattern | ⬜ Not Started | UI/UX | Replace floating pill header |
| T8: Add "Rackspace Technology — Internal" badge in header | ⬜ Not Started | UI/UX | Clear internal positioning |

### P2 — Medium Priority Polish

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T9: Update footer with Rackspace legal text and branding | ⬜ Not Started | UI/UX | Copyright, Fanatical Experience tagline |
| T10: Add cloud partner logos (Azure, AWS planned, GCP planned) | ⬜ Not Started | UI/UX | Similar to rackspace.com strategic partnerships |
| T11: Update dark mode palette to Rackspace navy (#1a1a2e) | ⬜ Not Started | UI/UX | Replace Tailwind slate values |
| T12: Add subtle red accent gradient to section dividers | ⬜ Not Started | UI/UX | Match rackspace.com section transitions |

### P3 — Low Priority Enhancements

| Task | Status | Owner | Notes |
|------|--------|-------|-------|
| T13: Add hover elevation effects matching rackspace.com cards | ⬜ Not Started | UI/UX | Subtle shadow transitions |
| T14: Update status badges to use Rackspace color palette | ⬜ Not Started | UI/UX | Green for live, muted for planned |
| T15: Add Rackspace favicon (red R mark) | ⬜ Not Started | UI/UX | Replace current favicon |

---

## ✅ Check Phase — Validation Criteria

| Criteria | Method | Pass/Fail |
|----------|--------|-----------|
| Brand color is Rackspace Red in all primary elements | Visual inspection | ⬜ |
| Official Rackspace logo displayed in header | Visual inspection | ⬜ |
| Font is Inter (not Segoe UI) | DevTools inspection | ⬜ |
| Hero section matches rackspace.com dark pattern | Side-by-side comparison | ⬜ |
| CTA buttons are red, not blue | Visual inspection | ⬜ |
| Footer contains Rackspace legal text | Content review | ⬜ |
| Tool is immediately recognizable as Rackspace property | Stakeholder review | ⬜ |
| Azure-specific content still uses Azure blue accent | Contextual review | ⬜ |
| No build errors after changes | `npm run build` | ⬜ |
| Responsive layout preserved | Mobile/tablet testing | ⬜ |

---

## 🔄 Act Phase — Iteration Log

| Date | Cycle | Tasks Completed | Issues Found | Next Actions |
|------|-------|-----------------|--------------|--------------|
| 2026-05-07 | Cycle 1 | Planning complete | — | Begin T1-T4 (P0 tasks) |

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
