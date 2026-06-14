# Test Plan

## Accounting Correctness (Mandatory)
*   **Sales/Purchase Invoices**: Verify correct GL entries are posted to AR/AP, Revenue/Expense, and VAT Output/Input accounts.
*   **Payments/Receipts**: Verify payment against invoice clears the receivable/payable.
*   **Expenses**: Verify expense posts to correct expense account.
*   **Credit Notes**: Verify they reverse transactions correctly.
*   **Reports**: Ensure Trial Balance, P&L, Balance Sheet match the underlying transactions.

## Setup & Infrastructure
*   **App Installation**: App installs successfully on top of ERPNext.
*   **Roles & Permissions**: Roles exist, workspace/menu appears. One business site cannot access another business site's data.
*   **Setup Wizard**: Validations work (TRN required for VAT businesses, default currency is AED, invoice prefix works, logo/letterhead saves).

## UI / Features
*   **Dashboard**: Cards calculate correctly from ERPNext records.
*   **Templates/PDF**: Invoice, Quote, Delivery Note, and Receipt PDFs work. Default template selection works.

## E-Invoicing & Compliance
*   **Mock ASP Connector**: Accepted flow works, rejected flow works.
*   **Retry Logic**: Failed e-invoice retry mechanism works.

## DevOps
*   **Backup/Restore**: Backup process works, and restoring a site works successfully without data loss.
