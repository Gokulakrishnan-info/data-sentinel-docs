# Data Sentinel Support

**Audience:** Customers, support engineers, Solutions Architects  
**Product:** Data Sentinel — Enterprise Data Quality for Databricks

---

## Support model

| Tier | Scope |
|------|--------|
| **Self-service** | This documentation site (Quick Start, Admin Guide, FAQ) |
| **Workspace admin** | Databricks workspace issues, UC grants, warehouse binding |
| **Product support** | Data Sentinel App behavior, bugs, licensing |

---

## Contact

| Channel | Value |
|---------|-------|
| Support email | [gokulakrishnan@infoservices.com](mailto:gokulakrishnan@infoservices.com) |
| Documentation | This site (GitHub Pages) |
| Privacy Policy | [Privacy Policy](legal/privacy.md) *(pending legal approval)* |
| Terms | [Terms of Service](legal/terms.md) *(pending legal approval)* |

---

## Information to include in support requests

1. Databricks workspace region and workspace ID (not tokens)
2. Data Sentinel App version (About panel or sidebar)
3. User role (Admin / Editor / Viewer)
4. Screenshot or description of the issue
5. Whether Setup Wizard is complete
6. Relevant App logs from **Databricks Apps ? Logs**

**Never send:** PATs, OBO tokens, client secrets, or customer data samples in tickets.

---

## Health checks (Admin / operator)

| Check | Expected |
|-------|----------|
| App opens in workspace | Authenticated Databricks user |
| Setup Wizard complete | Dashboard accessible |
| SQL warehouse bound | Warehouse validation passes in Setup / Integrations |
| UC permissions | GRANT SQL executed by metastore admin; validation green |

---

## Common issues

### Authentication

| Issue | Resolution |
|-------|------------|
| "Not authenticated" in App | Ensure User authorization is enabled on the App; restart after resource changes |
| Wrong role | Admin assigns role in **Administration ? Access Management** |

### Warehouse / permissions

| Issue | Resolution |
|-------|------------|
| Warehouse validation fails | Confirm SQL warehouse resource is bound to the App |
| Permission check fails | Run the generated GRANT SQL as metastore admin; revalidate in Integrations |

### Rules / Dashboard

| Issue | Resolution |
|-------|------------|
| No tables visible | Complete scopes in Setup or Integrations; refresh metadata |
| Empty Dashboard | Run at least one rule from Asset Catalog |

---

## Related guides

- [Quick Start](quick-start.md)
- [Installation Guide](installation.md)
- [Administration Guide](administration.md)
- [FAQ](faq.md)
