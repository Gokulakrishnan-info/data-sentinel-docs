# Marketplace Screenshot Checklist

Capture from a **deployed Data Sentinel App** in a clean demo workspace.  
Resolution: **1920×1080** (or Marketplace-required size). Format: **PNG**.  
Do not include tokens, PII, or internal hostnames in committed files when publishing publicly (demo workspace hosts may appear in RC packs).

## QA review (2026-07-20)

Product / Marketplace screenshot review — all listed surfaces **Good or Excellent**.

| Screenshot | Status | File | Comments |
| ---------- | ------ | ---- | -------- |
| Dashboard | Excellent | `01-dashboard.png` | Overall DQ health, KPIs, monitored assets. Good landing page. |
| Marketplace Setup Wizard | Excellent | `02-setup-wizard.png` | Onboarding and SQL Warehouse validation. High Marketplace value. |
| Asset Catalog | Excellent | `05-rule-management.png` | Inventory, rule management, table hierarchy. |
| Rule Management | Covered | *(same as Asset Catalog)* | Included within the Asset Catalog screenshot. |
| Table Details / Summary | Excellent | `08-dashboard-kpis.png` | Health score, incident status, reliability snapshot. |
| Impact Analysis / Lineage | Excellent | `08b-impact-lineage.png` | Governance and downstream impact — strong enterprise feature. |
| Access Management | Excellent | `04-access-management.png` | Enterprise RBAC with roles and users. |
| Workspace Settings | Good | `09-settings.png` | Runtime configuration and preferences. |
| Licensing | Good | `10-licensing.png` | Licensing capability and enterprise/trial model. |

**Listing pack status:** **8 / 8 QA-approved screenshots captured** (Rule Management does not need a separate file).

## Optional extras (not in QA-approved listing set)

| # | Filename | Page / state | Status |
|---|----------|--------------|--------|
| — | `03-integrations.png` | Integrations (day-2 scope / GRANT) | ⏳ Not required for current listing review |
| — | `06-rule-execution.png` | Rule run in progress / completed | ⏳ Optional |
| — | `07-dq-results.png` | Results / history | ⏳ Optional |

## Source drops

Raw captures also kept under repo root `Screenshots/` (operator drop folder).

| Drop file | Mapped to |
|-----------|-----------|
| `Screenshot 2026-07-20 113620.png` | `01-dashboard.png` |
| `Screenshot 2026-07-20 120631.png` | `02-setup-wizard.png` |
| `Screenshot 2026-07-20 232032.png` | `04-access-management.png` |
| `Screenshot 2026-07-20 113137.png` | `05-rule-management.png` |
| `Screenshot 2026-07-20 113456.png` | `08-dashboard-kpis.png` |
| `Screenshot 2026-07-20 113732.png` | `08b-impact-lineage.png` |
| `Screenshot 2026-07-20 232016.png` | `09-settings.png` |
| `Screenshot 2026-07-20 232554.png` | `10-licensing.png` |

## Status summary

| Item | Status |
|------|--------|
| Checklist defined | ✅ |
| QA review (listing set) | ✅ Pass — Excellent / Good / Covered |
| Live PNG captures (this folder) | **8 QA-approved** (+ optional slots open) |
| Remaining for listing GO | Legal URLs + live P0 (screenshots no longer blocking if this set is accepted) |
