# Data Sentinel User Guide - Quick Start

**Audience:** Workspace users after Marketplace install  
**Product:** Data Sentinel - Enterprise Data Quality for Databricks  
**Time:** ~15 minutes for first Admin  
**Auth:** Databricks Workspace Identity - no application login

---

## Prerequisites

| Requirement | Notes |
|-------------|--------|
| Databricks workspace with **Apps** enabled | Marketplace install provisions the App |
| **SQL warehouse** bound to the App | Configured in App resources (`sql-warehouse`) |
| **Secret scope** | Scheduler token, Redis URL (per `deployment/app.yaml`) |
| Unity Catalog metastore | Customer business catalogs for monitoring |
| Metastore admin (for GRANT SQL) | Runs generated SQL manually — App never auto-GRANTs |

---

## 5-minute path

### 1. Open the App

From **Databricks ? Apps**, open **Data Sentinel**. You are authenticated automatically.

### 2. Complete Setup Wizard (first run)

| Step | Action |
|------|--------|
| Workspace | Confirm identity and workspace context |
| SQL Warehouse | Confirm warehouse is reachable |
| Build infrastructure | Creates `dq_bootstrap` control tables (Data Sentinel only) |
| Data scopes | Select catalogs/schemas to monitor |
| Permissions | Review check results; copy **GRANT SQL** for your metastore admin |
| Finish | Mark installation complete |

### 3. Claim Admin (if prompted)

If no Admin exists, click **Claim Admin** in the banner. Future users default to **Viewer**.

### 4. Assign roles

**Settings ? Access Management** — promote Editors or additional Admins as needed.

### 5. Add rules and run

1. **Asset Catalog** — select a table in scope  
2. Create a data quality rule (Great Expectations expectation)  
3. **Run** the rule  
4. **Dashboard** — view KPIs and failures  

---

## Day-2 operations (Admin)

| Task | Where |
|------|--------|
| Add monitoring scope | **Integrations** ? Scope Tables |
| Revalidate UC permissions | **Integrations** ? Validate Permissions |
| Repair control infrastructure | **Integrations** ? Repair infrastructure |
| Workspace preferences | **Settings** |
| License | **Settings** or `/license` |

---

## Roles at a glance

| Role | Can do |
|------|--------|
| **Viewer** | Dashboard, Asset Catalog (read), history |
| **Editor** | Viewer + create/edit/run rules |
| **Admin** | Editor + Integrations, Settings, Access Management, license |

---

## Related guides

| Document | Purpose |
|----------|---------|
| [`MARKETPLACE_INSTALLATION_FLOW.md`](MARKETPLACE_INSTALLATION_FLOW.md) | Full install journey |
| [`MARKETPLACE_ADMIN_GUIDE.md`](MARKETPLACE_ADMIN_GUIDE.md) | Administrator operations |
| [`MARKETPLACE_FAQ.md`](MARKETPLACE_FAQ.md) | Common questions |
| [`../../demo/DEMO_WALKTHROUGH.md`](../../demo/DEMO_WALKTHROUGH.md) | Demo workspace script |
