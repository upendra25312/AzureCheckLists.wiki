# Rackspace Cloud Architecture Review Intelligence — Internal Wiki

This page is the authoritative project overview and navigation hub for Rackspace Cloud Architecture Review Intelligence.

> Product: Rackspace Cloud Architecture Review Intelligence  
> Current track: Azure Architecture Review Intelligence  
> Live pilot: https://jolly-sea-014792b10.6.azurestaticapps.net/  
> Main repo: https://github.com/upendra25312/AzureCheckLists  
> Status: Production readiness assessment active. Pilot deployment live. Board review preparation in progress.

---

## Executive Summary

Rackspace Cloud Architecture Review Intelligence is a Rackspace internal cloud architecture governance product that turns cloud architecture evidence into structured findings, human-approved decisions, and board-ready outputs.

Azure is the first supported review track. AWS Architecture Review Intelligence and Google Cloud Architecture Review Intelligence are planned future review tracks and should not be represented as live capabilities until implemented baseline content exists.

---

## What it does

- Ingests architecture artifacts: **PDF, DOCX, PPTX, XLSX, TXT, HTML, images, IaC, notebooks, archives**
- Produces findings across the supported **Azure Well-Architected Framework** review domains
- Builds a **review scorecard** with issue severity, remediation guidance, and traceable evidence links
- Supports human review with **accept / reject / override**, reviewer notes, and final sign-off workflows
- Exports **CSV, HTML, Markdown** for technical, executive, and board-ready deliverables
- Includes a **public Service Explorer** for Azure service guidance without sign-in
- Provides a **no-auth demo** for stakeholder briefings and partner validation

---

## Current status (May 5, 2026)

- **Live deployment:** https://jolly-sea-014792b10.6.azurestaticapps.net/
- **Demo site:** https://jolly-sea-014792b10.6.azurestaticapps.net/demo
- **Internal adoption:** 50+ architecture reviews monthly
- **Pilot cost:** Verified at **< USD 15/month**
- **CI/CD maturity:** 600+ workflow runs through GitHub Actions
- **Security:** Zero hardcoded secrets, CodeQL clean, STRIDE threat model in progress
- **Board readiness:** Executive summary and funding motions prepared for steering committee review

---

## Architecture and cloud alignment

Built as an Azure-native serverless application for the current Azure review track, with product positioning that allows AWS and Google Cloud review tracks to be added later.

### Core stack
- **Azure Static Web Apps** — frontend hosting and Microsoft Entra ID auth
- **Azure Functions** — serverless API backend
- **Azure Document Intelligence** — document extraction and parsing
- **Azure Computer Vision** — OCR fallback for images and diagrams
- **Azure AI Search** — semantic indexing and contextual lookup
- **Azure Storage** — file staging with **7-day auto-deletion**
- **Application Insights** — telemetry and observability

### Enterprise value
- Validates architecture against **WAF, CAF, ALZ, and Zero Trust**
- Produces outputs suitable for **technical review, compliance, and executive decision-making**
- Designed for future extension to **AWS and Google Cloud review tracks**
- Supports alliance-level partner positioning for **Microsoft, AWS, and Google Cloud**

---

## Latest strategic documentation

- **[[Executive Summary: Azure Review Assistant Production Assessment 2026-05-05|Cloud Architecture Review Intelligence Executive Summary 2026-05-05]]** — board-ready assessment, risk scorecard, funding motions
- **[[Board Review Agenda 2026-05-05|Board Review Agenda 2026-05-05]]** — executive steering committee agenda and approval package
- **[[CI/CD Pipeline Architecture & Deployment Strategy 2026-05-05|CI/CD Pipeline Architecture 2026-05-05]]** — workflow metrics, deployment strategy, optimization
- **[[Security & Compliance Posture Assessment 2026-05-05|Security & Compliance Assessment 2026-05-05]]** — Zero Trust, STRIDE, compliance mapping
- **[[Product Positioning & Enterprise Architecture Assessment 2026-05-05|Product Positioning 2026-05-05]]** — market sizing, partner strategy, multi-cloud roadmap
- **[[GitHub Actions Workflow Configuration 2026-05-05|GitHub Actions Workflow Configuration 2026-05-05]]** — CI/CD governance, cost analysis, best practices
- **[[Documentation Index & Master Reference 2026-05-05|Documentation Index 2026-05-05]]** — navigation guide, stakeholder matrix, next steps

---

## Project structure

The current codebase is organized to support rapid development, review automation, and operational maturity.

- `app/` — Next.js 16 app router for UI and workflow pages
- `src/` — shared React components, auth helpers, telemetry, and business logic
- `api/` — Azure Functions backend for document analysis and exports
- `docs/` — references, architecture decisions, security, and operations
- `infrastructure/` — deployment guidance and IaC
- `tests/` — Playwright E2E and evaluation automation

---

## Where to look next

- **Active sprint:** [[PDCA Execution 2026-05-04|PDCA Execution 2026-05-04]]
- **Project plan:** [[A+ Elevation Plan 2026-05-04|A+ Elevation Plan 2026-05-04]]
- **Task board:** [[Sprint Tracker 2026-05-04|Sprint Tracker 2026-05-04]]
- **Cost tracking:** [[Budget Guard 2026-05-04|Budget Guard 2026-05-04]]
- **Product definition:** [[Product Definition 2026-04-29|Product Definition 2026-04-29]]
- **Cost narrative:** [[Cost Narrative Reconciliation 2026-04-29|Cost Narrative Reconciliation 2026-04-29]]
- **Architecture docs:** [`docs/architecture/README.md`](https://github.com/upendra25312/AzureCheckLists/blob/main/docs/architecture/README.md)
- **Security model:** [`docs/security/threat-model.md`](https://github.com/upendra25312/AzureCheckLists/blob/main/docs/security/threat-model.md)

---

## Contribution and governance

- Open issues and pull requests in the main repo
- CI must pass before merge
- Follow the guidance in `CONTRIBUTING.md`
- Update this wiki and related docs whenever architecture or product scope changes

---

*Updated May 5, 2026 — aligned by expert team across cloud architecture, project management, AI, pre-sales, alliance, and cloud solutions leadership.*
