> **LEGAL PLACEHOLDER — REQUIRES COUNSEL APPROVAL**  
> This page is published for Marketplace packaging readiness. Bracketed fields and scaffold text must be replaced by legal counsel before treating this as a binding customer policy.

---
# Privacy Policy — Data Sentinel

**Effective date:** [DATE]  
**Last updated:** 2026-07-16 (placeholder scaffold)  
**Vendor:** [YOUR COMPANY NAME]  
**Product:** Data Sentinel (Databricks Native App)

> **Placeholder:** Replace with counsel-approved text before Marketplace listing.

---

## 1. Purpose

This Privacy Policy describes how [YOUR COMPANY NAME] ("we", "us") handles information in connection with the Data Sentinel application distributed via Databricks Marketplace.

---

## 2. Data processing model

Data Sentinel runs **inside the customer's Databricks workspace**. Customer data processed by the application:

- Remains in the customer's Unity Catalog and workspace infrastructure
- Is not transmitted to a separate vendor-hosted multi-tenant SaaS for primary storage
- Is accessed under the customer's Databricks identity and governance policies

---

## 3. Information we may collect

| Category | Examples | Location |
|----------|----------|----------|
| Application metadata | Rule definitions, run results, user roles | Customer Delta tables (`dq_bootstrap`) |
| Identity | Workspace username/email via OBO | Databricks-provided headers |
| Support data | Information customer voluntarily provides in support tickets | Support systems |

We do **not** require customers to create a separate Data Sentinel login for Marketplace deployments.

---

## 4. Credentials

- We do not store Databricks PATs in the Marketplace native path
- App service principal credentials are managed by Databricks Apps runtime
- Customers configure secret scopes in their workspace

---

## 5. Logging

Application logs may include usernames, API paths, and error messages. Customers control log retention via Databricks Apps logging. **Tokens must not be logged.**

---

## 6. Subprocessors

| Subprocessor | Role |
|--------------|------|
| Databricks | Hosting, identity, compute |
| [YOUR COMPANY NAME] | Software vendor, support |

List updated at: [PRIVACY URL]

---

## 7. Customer responsibilities

Customers are responsible for UC grants, workspace access control, and compliance with their internal policies.

---

## 8. Contact

Privacy inquiries: privacy@[YOUR-DOMAIN].com  
[YOUR COMPANY NAME], [ADDRESS]

---

## 9. Changes

We will post updates to this policy at [PRIVACY URL] with a revised effective date.
