# Decisions Log

## Architecture
*   **Multi-tenant Model**: Option B selected. One Frappe site per business/client.
    *   *Reasoning*: Ensures isolated databases, users, files, invoices, reports, settings, and backups per client. Much safer and easier to manage compliance and backups per entity.
*   **Core Modification**: Do not modify ERPNext core. Do not fork ERPNext unless absolutely unavoidable.
    *   *Reasoning*: Ensures upgradability and maintainability.
*   **Custom App Layer**: `simple_uae_accounts` will act as a simplified product layer (custom app) installed alongside ERPNext.

## UI / UX
*   **Form Design**: Show only important fields by default. Provide an "Open full ERPNext record" link for advanced users.
*   **Central Portal**: Deferred. Central portal/SSO can be added later; the first version will use separate logins on each business site.

## Development Environment
*   **Stack**: Windows + WSL2 + Docker (Frappe Docker repository). VS Code Dev Containers recommended for local development.
