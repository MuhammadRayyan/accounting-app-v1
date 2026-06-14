# Backlog & Implementation Roadmap

Priority list of tasks to build `simple_uae_accounts`.

1.  **Docker/Frappe/ERPNext development foundation**: Set up WSL2 + Docker dev containers.
2.  **simple_uae_accounts app skeleton**: Create the boilerplate custom Frappe app.
3.  **One local test site**: Provision `business1.localhost`.
4.  **Install ERPNext**: On the local test site.
5.  **Install simple_uae_accounts**: On the local test site.
6.  **Simple Manager-like workspace/menu**: Create the custom sidebar/dashboard routing.
7.  **UAE business setup wizard**: Create setup screen (TRN, VAT, Currency, Logo, default templates).
8.  **Simplified dashboard**: Metrics and cards reading from ERPNext data.
9.  **Simplified transaction screens**: Wrappers for Quotes, Sales Invoices, Purchase Invoices, Expenses, Payments.
10. **Accounting logic tests**: Mandatory automated and manual testing of GL impact.
11. **Document template management**: Wrapper for ERPNext print formats.
12. **UAE VAT helper screens**: Summaries using `erpnext_uae` base data.
13. **E-invoicing readiness**: Mock ASP connector and E-Invoice Log.
14. **Multi-site deployment scripts**: Automation for adding/managing clients.
15. **Backup/restore process**: Scripts for reliable data recovery.

## Future / Deferred
*   Central portal for managing all sites.
*   Single Sign-On (SSO).
*   Subscription billing.
*   Automatic site provisioning.
*   White-label customer domains.
