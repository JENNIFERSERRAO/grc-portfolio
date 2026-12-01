# DORA Readiness Check – MusterPay (fictional)

A gap analysis against the Digital Operational Resilience Act (DORA) for a fictional 40-person payment institution in Stuttgart, supervised by BaFin.

**Result:** 52 % DORA readiness. Protection is strong because the company already meets PCI DSS; the gaps are in incident reporting, exit plans for key providers, and dependence on a single cloud provider.

> All company data is fictional. No information from real organisations is used.

## Contents

| File | What it is |
|---|---|
| `DORA_Readiness_MusterPay.xlsx` | Workbook: gap analysis of 32 requirements across the 5 DORA pillars; simplified register of information (7 contracts) with a formula that flags contracts needing action; incident calculator that works out whether an incident is reportable and when each report to BaFin is due (3 example incidents); testing programme; 14-step action plan (about 49 person-days); summary chart |
| `DORA_Readiness_Bericht_MusterPay.docx` | 3-page report (German): deadline timeline for the example incident, and how DORA relates to NIS2, ISO 27001 and PCI DSS |

## Key findings

- Internal incident priorities P1–P4 don't map to the DORA classification criteria
- No exit plan for any critical ICT provider
- The payment platform runs on the same cloud provider as the company's own hosting

## Notes

- Reporting deadlines follow Delegated Regulation (EU) 2025/301: initial notification within 4 hours of classification (at the latest 24 hours after becoming aware), intermediate report within 72 hours, final report within one month.
- The thresholds for a major incident are simplified; compare them with Delegated Regulation (EU) 2024/1772.

---

Jennifer Serrao · M.Sc. Enterprise & IT Security (Hochschule Offenburg) · ISO/IEC 27001 Lead Implementer (TÜV) · ISC2 CC
Built with AI assistance; an illustrative example, not legal advice.
