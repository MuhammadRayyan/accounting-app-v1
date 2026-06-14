# Reuse Matrix

Before building any feature, we evaluate if ERPNext/Frappe already handles it.

## 🟢 Reuse (ERPNext/Frappe Core)
*   Company, Chart of Accounts, Fiscal Year, Accounting Period
*   Customers, Suppliers, Items/services
*   Quotations, Sales Orders, Sales Invoices, Delivery Notes
*   Purchase Orders, Purchase Invoices, Expenses, Payment Entries, Journal Entries
*   Credit Notes, Debit Notes
*   GL Entries, Bank Accounts, Bank Reconciliation
*   Trial Balance, Profit and Loss, Balance Sheet
*   Accounts Receivable, Accounts Payable, General Ledger
*   VAT/tax templates, Item tax templates
*   Print formats, Print Format Builder, Jinja/HTML print formats, Letterhead, Print Settings, Terms and Conditions
*   PDF generation, Emailing documents
*   User roles, User permissions, Reports
*   Backups, Data import/export

## 🟠 Reuse + Simplify (Custom UI Wrapper)
*   Dashboard (create a Manager-like summary)
*   Navigation (simplified sidebar/workspace)
*   Transaction Screens (Quotes, Invoices, Delivery Notes, Purchases, Expenses, Payments) -> simplify forms, hide complex fields.
*   Customer/Supplier/Item forms -> minimal fields.
*   Reports -> simpler views of complex ERPNext reports.
*   UAE VAT helper screens -> wrap the `erpnext_uae` VAT 201 report and provide clear Output/Input/Payable summaries.
*   Document template selection -> simplified layer on top of Frappe Print Formats.

## 🔴 Custom Build (simple_uae_accounts app)
*   Simple UAE business setup wizard (Business name, TRN, VAT registration, Bank details, Default templates, Invoice Prefix).
*   Accountant access workflow.
*   E-invoicing readiness layer (Mock ASP connector, E-Invoice Log, Payload storage, Accepted/Rejected status flow, Retry mechanism).
*   Multi-site deployment and backup/restore automation scripts.
