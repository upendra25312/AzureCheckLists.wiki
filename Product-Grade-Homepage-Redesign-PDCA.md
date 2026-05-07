# Product-Grade Homepage Redesign — PDCA

## Context

- **Spec folder**: `.kiro/specs/product-grade-homepage-redesign/`
- **Requirements**: 22 EARS requirements + 11 correctness properties (P1–P11)
- **Live URL**: https://jolly-sea-014792b10.6.azurestaticapps.net/
- **Pre-redesign baseline SHA**: `792318bc18c893da0e1868cd4117e88aecdbf6489`
- **Baseline wordcount**: 563 words (P10 target: ≤ 365 words)
- **Feature branch**: `feature/homepage-redesign-product-grade`
- **Methodology**: PDCA (Plan → Do → Check → Act) across 7 delivery increments
- **Started**: 2026-05-07

---

## 📋 Plan

| Item | Owner | Status | Target date |
|------|-------|--------|-------------|
| Capture Baseline_Wordcount | UI/UX | ✅ Done | 2026-05-07 |
| Capture baseline screenshots (360/768/1440) | UI/UX | 🟡 Script ready, capture pending | 2026-05-07 |
| Scaffold `home/` folder + HeroSection | UI/UX | ⬜ Not started | — |
| PlatformValueCards + WorkflowDiagram | UI/UX | ⬜ Not started | — |
| ReviewCockpitPreview + SampleFindingCard | UI/UX | ⬜ Not started | — |
| FrameworkAlignment + CloudReviewTracks | UI/UX | ⬜ Not started | — |
| LandingZoneDiagram | UI/UX | ⬜ Not started | — |
| ReportPackPreview + TrustTiles + FinalCtaSection | UI/UX | ⬜ Not started | — |
| Playwright regression suite (P1, P3, P4, P5, P6, P7, P8, P9, P10, P11) | QA | ⬜ Not started | — |
| Lighthouse CI budget | SRE | ⬜ Not started | — |
| Visual snapshot baseline refresh | QA | ⬜ Not started | — |
| Before/after screenshots committed | UI/UX | ⬜ Not started | — |

---

## 🔨 Do

| Increment | PR link | Merged SHA | Notes |
|-----------|---------|------------|-------|
| 0 Baseline capture + wiki bootstrap | *(this PR)* | — | Baseline wordcount 563, SHA 792318b recorded |
| 1 Scaffold + Hero + HeroDashboardMockup | — | — | — |
| 2 PlatformValueCards + WorkflowDiagram | — | — | — |
| 3 ReviewCockpitPreview + SampleFindingCard + SeverityBadge | — | — | — |
| 4 FrameworkAlignment + CloudReviewTracks | — | — | — |
| 5 LandingZoneDiagram | — | — | — |
| 6 ReportPackPreview + TrustTiles + FinalCtaSection | — | — | — |
| 7 Regression tests + A11y + Lighthouse | — | — | — |

---

## ✅ Check

| Gate | Result | Evidence |
|------|--------|----------|
| axe-core zero violations at / | ⬜ Pending | — |
| Lighthouse Perf ≥ 90 | ⬜ Pending | — |
| Lighthouse A11y ≥ 90 | ⬜ Pending | — |
| Lighthouse Best Practices ≥ 90 | ⬜ Pending | — |
| Lighthouse SEO ≥ 90 | ⬜ Pending | — |
| P1 Forbidden Terminology (`AI`, `artificial intelligence`) | ⬜ Pending | — |
| P2 Card description word ceilings | ⬜ Pending | — |
| P3 WAF pillar closure (5 official pillars exactly) | ⬜ Pending | — |
| P4 No emoji in Cloud Review Tracks + Framework | ⬜ Pending | — |
| P5 No horizontal overflow × 6 viewports | ⬜ Pending | — |
| P6 Heading hierarchy integrity | ⬜ Pending | — |
| P7 Image alt text completeness | ⬜ Pending | — |
| P8 First-party image sources | ⬜ Pending | — |
| P9 No hyperbole / endorsement phrases | ⬜ Pending | — |
| P10 Text volume reduction ≥ 35% (≤ 365 words) | ⬜ Pending | Baseline: 563 words |
| P11 Focus ring integrity | ⬜ Pending | — |

---

## 🔄 Act

| Learning | Follow-up spec | Owner |
|----------|----------------|-------|
| *(captured after final merge)* | — | — |

---

## 🔗 References

- [Requirements](https://github.com/upendra25312/AzureCheckLists/blob/main/.kiro/specs/product-grade-homepage-redesign/requirements.md) *(once merged)*
- [Design](https://github.com/upendra25312/AzureCheckLists/blob/main/.kiro/specs/product-grade-homepage-redesign/design.md) *(once merged)*
- [Tasks](https://github.com/upendra25312/AzureCheckLists/blob/main/.kiro/specs/product-grade-homepage-redesign/tasks.md) *(once merged)*
- [Rollback plan](https://github.com/upendra25312/AzureCheckLists/blob/main/.kiro/specs/product-grade-homepage-redesign/rollback.md) *(once merged)*
- [CAST Highlight](https://www.castsoftware.com/highlight) — product maturity benchmark (not copied)
- [Live site](https://jolly-sea-014792b10.6.azurestaticapps.net/)
