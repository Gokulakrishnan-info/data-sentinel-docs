# Data Sentinel — Marketplace Installation Flow

**Audience:** Customers, Solutions Architects, Marketplace reviewers  
**Product:** Data Sentinel (Databricks Native App)  
**Auth:** Databricks Workspace Identity (OBO) — no application login

---

## Overview

```text
Databricks Marketplace
        │
        ▼
Customer clicks Install
        │
        ▼
Databricks provisions the App in the customer workspace
        │
        ▼
Workspace user opens the App
        │
        ▼
Databricks authenticates the user (OBO)
        │
        ▼
GET /api/auth/me  →  Workspace Identity
        │
        ▼
Setup Wizard (first run only)
        │
        ├── Validate workspace
        ├── Validate SQL warehouse
        ├── Build Data Sentinel infrastructure
        ├── Choose catalogs & schemas
        ├── Validate Unity Catalog permissions
        ├── Generate GRANT SQL (admin runs manually)
        └── Finish installation
        │
        ▼
Claim Admin (if no Admin exists yet)
        │
        ▼
License check
        │
        ▼
Dashboard  →  Asset Catalog  →  Rules & monitoring
        │
        ▼
Day-2: Integrations (Admin)
        • Add/remove catalogs & schemas
        • Refresh metadata
        • Validate permissions & GRANT SQL
        • Repair infrastructure
        │
        ▼
Day-2: Settings (Admin)
        • Access Management (roles)
        • Workspace preferences
        • License
```

---

## Step-by-step (customer view)

### 1. Install from Marketplace

Databricks installs the **Data Sentinel** App into the customer workspace. Prerequisites (documented in Install Guide):

- SQL warehouse bound to the App
- Secret scope (scheduler, Redis URL as required)
- App service principal with ability to create/read `dq_bootstrap` control catalog

### 2. Open the App

The customer opens the App from **Databricks Apps**. Databricks provides identity automatically. There is **no** username/password or PAT screen inside Data Sentinel.

### 3. Setup Wizard (one-time)

| Step | What happens | Who |
|------|--------------|-----|
| Workspace | Confirms App runs in workspace, identity works | Any user (first opener) |
| SQL Warehouse | Confirms warehouse is bound and reachable | Any user |
| Build infrastructure | Creates Data Sentinel tables (`dq_bootstrap`, control/metadata) — **not** UC grants on customer data | Any user with provision path |
| Data scopes | Select Unity Catalog catalogs/schemas to monitor | Typically Admin |
| Permissions | App checks App SP for USE CATALOG / USE SCHEMA / SELECT; shows **GRANT SQL** | Databricks admin runs SQL |
| Finish | Marks install complete | User completing wizard |

**Important:** Build infrastructure and Unity Catalog permissions are **separate**. The App never runs `GRANT` automatically.

### 4. Application roles (not Databricks users)

Users already exist in the workspace. Data Sentinel only assigns:

| Role | Capabilities |
|------|--------------|
| **Viewer** | Dashboard, Asset Catalog, history (read) |
| **Editor** | Viewer + create/edit/run rules |
| **Admin** | Editor + Integrations, Settings, license, Access Management |

- First user may **Claim Admin** if no Admin exists.
- New users are **JIT provisioned as Viewer** on first App open.
- Admin assigns roles in **Settings → Access Management**.

### 5. Daily use

- **Dashboard** — KPIs, failures, governance signals  
- **Asset Catalog** — select tables, rules, schedules, history  
- **Integrations** (Admin) — expand monitoring scope, refresh metadata, revalidate permissions  
- **Settings** (Admin) — preferences, notifications, cache TTLs, license, users  

### 6. What Settings does NOT do

- Build infrastructure (Setup / Integrations repair only)  
- Unity Catalog GRANTs (Setup / Integrations permissions only)  
- Create Databricks users  

---

## Separation of responsibilities

| Surface | When | Purpose |
|---------|------|---------|
| **Setup Wizard** | First install | One-time onboarding |
| **Integrations** | After install | Day-2 scope & permission lifecycle |
| **Settings** | After install | Application administration |

---

## Related documents

| Doc | Role |
|-----|------|
| [`IMPLEMENTATION_ROADMAP.md`](IMPLEMENTATION_ROADMAP.md) | Engineering phases 7–13 |
| [`MARKETPLACE_QUICK_START.md`](MARKETPLACE_QUICK_START.md) | Customer quick start |
| [`MARKETPLACE_ADMIN_GUIDE.md`](MARKETPLACE_ADMIN_GUIDE.md) | Administrator operations |
| [`MARKETPLACE_SUPPORT_GUIDE.md`](MARKETPLACE_SUPPORT_GUIDE.md) | Support and escalation |
| [`MARKETPLACE_FAQ.md`](MARKETPLACE_FAQ.md) | Frequently asked questions |
| [`MARKETPLACE_RELEASE_NOTES.md`](MARKETPLACE_RELEASE_NOTES.md) | Version 1.0.0 release notes |
| [`../archive/marketplace-phases/MARKETPLACE_PHASE_6_2_SETUP_WIZARD.md`](../archive/marketplace-phases/MARKETPLACE_PHASE_6_2_SETUP_WIZARD.md) | Setup design |
| [`../RBAC_DESIGN.md`](../RBAC_DESIGN.md) | Roles & permissions |
| [`../../demo/DEMO_WALKTHROUGH.md`](../../demo/DEMO_WALKTHROUGH.md) | Demo script |
| [`../../marketplace/listing-description.md`](../../marketplace/listing-description.md) | Marketplace listing copy |
