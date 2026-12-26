# Simulated Vendor Risk Assessment

> Simulated portfolio exercise. Vendor and findings are fictional.

**Vendor:** Example Cloud HR Provider  
**Service:** Hosted HR records  
**Data:** Employee personal data  
**Criticality:** High

| Area | Finding | Risk | Action |
|---|---|---|---|
| Access control | MFA available but not enforced for admins | High | Require MFA in contract and verify configuration |
| Encryption | TLS in transit; encryption at rest claimed | Medium | Request architecture evidence |
| Subprocessors | List provided, change notice 15 days | Medium | Require 30-day notice and objection right |
| Incident notification | 72 hours | Medium | Negotiate 48 hours for confirmed personal-data incidents |
| Backup/DR | Daily backups, annual DR test | Medium | Request latest DR test summary |
| Audit assurance | ISO 27001 certificate provided | Low | Verify scope, expiry and issuing body |
| Exit/deletion | Deletion within 90 days | Medium | Require deletion certificate |

**Recommendation:** Approve with conditions: enforce MFA, verify ISO 27001 scope, improve incident-notification and deletion terms, review annually.
