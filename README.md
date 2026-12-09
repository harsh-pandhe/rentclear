<div align="center">

# RentClear — TDS-Compliant Rent Payments for India (s.194-IB)

**Combining UPI rent payments with automated s.194-IB TDS calculation, Form 26QC compliance, and Form 16C generation.**

<p>
  <img src="https://img.shields.io/badge/Status-Phase_1_%C2%B7_Schema%2C_Calculators_%26_Compliance_Flows-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `rentclear`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `rentclear-core`.

## Overview

RentClear: TDS-compliant Indian rent payment platform automating s.194-IB calculations, Form 26QC/16C workflows, PAN verification, and UPI rails on Flutter & Supabase. Public docs & updates.

## Key Capabilities

- **Compliance-First Rent Rail**: Built specifically for Indian tenants paying > ₹50,000/month subject to Section 194-IB TDS.
- **Guided Statutory Workflow**: Automated TDS calculators, edge-case corpus, deadline reminders, Form 26QC prep, and Form 16C receipt previews.
- **Secure Verification**: PAN verification executed behind a Supabase Edge Function with biometric app lock.

## High-Level Architecture

```mermaid
flowchart LR
  Tenant["Flutter Tenant & Landlord Flows"] --> Calc["s.194-IB Calculator & Deadline Engine"]
  Tenant --> Edge["Supabase Edge Function (PAN Verification)"]
  Calc --> Rail["UPI / Razorpay Rent Rail + Form 16C Preview"]
```

## Technology Stack

| Component / Technology |
|---|
| `Flutter` |
| `Supabase` |
| `Supabase Edge Functions` |
| `Razorpay / UPI` |
| `PostgreSQL` |

## Latest Updates

### Phase 1 Compliance & UI Flows (2026-08-04)
- Implemented s.194-IB calculators, receipt previews, landlord home, deadline reminders, biometric lock, and Edge Function PAN verification.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
