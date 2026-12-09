<div align="center">

# RentClear — TDS-Compliant Rent Payments for India (s.194-IB)

**Combining UPI rent payments with automated s.194-IB TDS calculation, Form 26QC compliance, and Form 16C generation.**

<p>
  <img src="https://img.shields.io/badge/Domain-PropTech_%26_Tax_Compliance-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phase_1_%C2%B7_Schema%2C_Calculators_%26_Compliance_Flows-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `rentclear`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `rentclear-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Indian tenants paying over ₹50,000/month in rent are legally required to deduct TDS under Section 194-IB, deposit Form 26QC once per financial year, and issue Form 16C—yet consumer rent-payment apps ignore tax compliance and tax portals ignore rent rails, leaving tenants exposed to penalties.

### The Solution
**RentClear** joins UPI/Razorpay rent payments with automated **s.194-IB** TDS computation, deadline reminders, Edge-Function PAN verification, and **Form 26QC / Form 16C** receipt workflows re-grounded against the Income-tax Act 2025.

### Key Capabilities
- **Compliance-First Rent Rail**: Built specifically for Indian tenants paying > ₹50,000/month subject to Section 194-IB TDS.
- **Guided Statutory Workflow**: Automated TDS calculators, edge-case corpus, deadline reminders, Form 26QC prep, and Form 16C receipt previews.
- **Secure Verification**: PAN verification executed behind a Supabase Edge Function with biometric app lock.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Compliance Scope** | `s.194-IB / Form 26QC / 16C` | Covers annual deduction timing, partial-year edge cases, and landlord certificates |
| **Identity Security** | `Edge Function PAN check` | PAN verification isolated server-side with biometric mobile app lock |
| **Payment Rail** | `UPI / Razorpay` | Direct landlord payout preview with automated TDS split |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Tenant["Flutter Tenant & Landlord Flows"] --> Calc["s.194-IB Calculator & Deadline Engine"]
  Tenant --> Edge["Supabase Edge Function (PAN Verification)"]
  Calc --> Rail["UPI / Razorpay Rent Rail + Form 16C Preview"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Tenant as Tenant (Flutter + Biometric Lock)
  participant Calc as s.194-IB Calculator
  participant Edge as Supabase Edge Function
  participant Rail as UPI / Razorpay Rail
  Tenant->>Edge: Verify landlord PAN securely
  Edge-->>Calc: Return verified tax profile
  Calc-->>Tenant: Split net rent vs TDS reserve + deadline
  Tenant->>Rail: Pay landlord & log Form 26QC/16C readiness
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> RentConfigured: Monthly Rent > 50k INR
  RentConfigured --> PANVerified: Edge Function Check
  PANVerified --> MonthlyPaid: Net Rent via UPI + TDS Tracked
  MonthlyPaid --> AnnualFilingDue: Financial Year End / Move-Out
  AnnualFilingDue --> Form16CIssued: Form 26QC Deposited
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **TDS Rules Engine** | Edge-Case Corpus | Handles mid-year move-ins, March final-month deduction spikes, and threshold checks. |
| **Verification Edge Layer** | Supabase Edge Functions | Keeps PAN verification credentials off the mobile client. |
| **Landlord & Tenant App** | Flutter Mobile UI | Deadline reminders, receipt previews, and Form 16C audit history. |

### Technology Stack
`Flutter` `Supabase` `Supabase Edge Functions` `Razorpay / UPI` `PostgreSQL`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phase 0 Schema, Calculators & PAN Edge Function** | `Completed` | Built calculators, edge-case corpus, landlord home, reminders, and biometric lock. |
| **User Interview Validation & Phase 1 Production** | `In Progress` | Validating compliance UX with high-rent tenants before production launch. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Launched public product showcase and compliance overview; private source code remains in `rentclear-core`.

### Phase 1 Compliance & UI Flows (2026-08-04)
- Implemented s.194-IB calculators, receipt previews, landlord home, deadline reminders, biometric lock, and Edge Function PAN verification.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Why isn't Form 26QC deducted monthly by default?</strong></summary>

Under Section 194-IB, TDS is typically deducted once at financial year-end or tenancy termination—RentClear models that exact timing.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `rentclear-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

