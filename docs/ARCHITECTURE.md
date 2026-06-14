# Architecture

## Overview
The application follows a layered architecture using the **Frappe Framework** and **ERPNext**.

*   **Database Level**: MariaDB (standard Frappe stack).
*   **Framework**: Frappe (provides ORM, multi-tenancy, user roles, routing).
*   **Backend Engine**: ERPNext (handles all core accounting logic, GL entries, stock, etc.). `erpnext_uae` app for regional features.
*   **Frontend Product Layer**: `simple_uae_accounts` (Our custom Frappe app).

## Multi-Site Tenancy (Option B)
*   The system uses Frappe's native multi-site capabilities.
*   Each business/client gets its own isolated site (e.g., `business1.localhost`, `business2.localhost`).
*   This ensures complete separation of databases, files, and users.
*   No Central SaaS portal or SSO is implemented in the first version. Accountants will have separate logins on each site.

## Design Philosophy
*   **Don't Touch Core**: Never modify ERPNext or Frappe core files.
*   **Wrappers**: Build custom Doctype forms or pages in `simple_uae_accounts` that wrap or interact cleanly with standard ERPNext Doctypes.
