# Business Continuity (BSI 200-4) – Beispielfirma GmbH (fictional)

A business impact analysis and emergency handbook for a fictional 15-person engineering firm, following BSI-Standard 200-4 with a comparison to ISO 22301.

**Result:** of 5 business processes, 3 are time-critical, and 3 resources cannot be restored in time.

> All company data is fictional. No information from real organisations is used.

## Contents

| File | What it is |
|---|---|
| `BCM_BIA_Beispielfirma.xlsx` | Workbook: impact scale, BIA with impact over 5 time intervals in 4 areas, maximum tolerable downtime and recovery targets (RTO/RPO) per process by formula, dependency check of 11 resources, 4 outage scenarios, tabletop exercise, 8 actions (about 2,200 EUR), summary |
| `BCM_Konzept_Notfallhandbuch_Beispielfirma.docx` | 3-page BCM concept and emergency handbook (German): roles, alerting chain, first steps after ransomware, restore order, results of the tabletop exercise "Ransomware am Montagmorgen", BSI 200-4 vs. ISO 22301 |

## Key findings

- The file server must be back within 8 hours but takes 48 hours to restore
- The CAD licence service runs on that same server
- No deputy for the head of the emergency team

## Part of a series

Projects 2, 6, 8, 9, 10 and 11 follow the same fictional company through a full ISMS cycle. This project follows up audit finding F-09 (recovery targets set but never tested). See the [portfolio overview](../README.md).

---

Jennifer Serrao · M.Sc. Enterprise & IT Security (Hochschule Offenburg) · ISO/IEC 27001 Lead Implementer (TÜV) · ISC2 CC
Built with AI assistance; an illustrative example, not a plan for a real organisation.
