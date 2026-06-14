# UAE Compliance Notes

## UAE VAT
*   **Standard Rate**: 5%
*   **Other Rates**: Zero-rated, Exempt. Reverse charge mechanism may apply.
*   **Reporting**: VAT 201 return.
*   **App Integration**: We will reuse `erpnext_uae` features where possible. The setup wizard must enforce TRN collection and default VAT accounts/templates if the business is VAT registered.

## UAE E-Invoicing (2026/2027)
*   **Model**: Decentralized 5-corner Continuous Transaction Control (CTC) model.
*   **Network/Format**: Peppol network, using the PINT-AE (Peppol International Invoice – UAE) XML specification based on UBL 2.1. PDFs are not compliant for the electronic layer.
*   **Timeline**:
    *   *Pilot*: July 1, 2026
    *   *Phase 1* (Revenue >= AED 50M): January 1, 2027 (ASP appointment by Oct 2026).
    *   *Phase 2* (Revenue < AED 50M): July 1, 2027 (ASP appointment by Mar 2027).
*   **ASP Requirement**: Businesses must route invoices through an Accredited Service Provider (ASP).
*   **Our Readiness Approach**:
    *   Do not claim full compliance yet.
    *   Build ASP-ready structure (E-Invoicing Settings, E-Invoice Log).
    *   Create a mock ASP connector to test payload generation (XML), accepted/rejected statuses, and retry logic.
    *   Do not hardcode a single ASP provider.
