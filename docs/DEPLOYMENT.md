# Deployment Guidelines

## Local Development (Windows + WSL2)
1.  **Prerequisites**: Windows 10/11, WSL2 enabled, Docker Desktop (with WSL2 backend enabled), VS Code.
2.  **Environment Setup**:
    *   Clone the official `frappe_docker` repository inside the WSL2 file system (e.g., `~/frappe_docker`).
    *   Open with VS Code and use the "Dev Containers" extension to spin up the environment.
3.  **App Installation**:
    *   Create a new site: `bench new-site business1.localhost`
    *   Get ERPNext: `bench get-app erpnext`
    *   Install ERPNext: `bench --site business1.localhost install-app erpnext`
    *   Install custom app: `bench --site business1.localhost install-app simple_uae_accounts`

## Staging & Production
*   Deploy using `frappe_docker` production setups or utilize Frappe Cloud Private Bench for managed hosting.
*   Support for automated scripts to create a new business site, backup, and restore is required.

## Multi-Site Management
*   Scripts should be provided in the repository to automate:
    *   Creating a new client site.
    *   Running backups for a specific site.
    *   Restoring a specific site.
