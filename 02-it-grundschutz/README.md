# IT-Grundschutz Worked Example – Beispielfirma GmbH (fictional)

Portfolio project by **Jennifer Serrao**: the full BSI IT-Grundschutz Standard Protection method (BSI-Standard 200-2) worked through for a fictional 15-person engineering firm, based on the IT-Grundschutz Compendium, Edition 2023.

> All company data is fictional. No information from real organisations is used.

## Contents

| File | What it is |
|---|---|
| `Grundschutz_Praxisbeispiel_Beispielfirma.xlsx` | Workbook: structure analysis, protection-requirement categories, application ratings, dependency matrix, automatic inheritance to IT systems, modelling (45 modules), IT-Grundschutz check (27 basic requirements), implementation plan and KPI summary |
| `Grundschutz_Praxisbeispiel_Bericht.docx` | Report (German): approach, results, key gaps, implementation plan, ISO 27001 vs. IT-Grundschutz comparison, outlook on Grundschutz++ |

## Method

1. **Structure analysis** – 5 business processes, 8 applications, 11 grouped IT systems, 4 rooms, 4 communication links
2. **Protection requirements** – confidentiality, integrity and availability per application; inherited to IT systems by formula (maximum principle), with documented adjustments for cumulative and distribution effects
3. **Modelling** – modules assigned to target objects
4. **IT-Grundschutz check** – target/actual comparison with status *yes / partly / no / not applicable*
5. **Implementation plan** – prioritised actions with role, deadline and effort

## Key findings

- Implementation level about 54 % (partly counted as half)
- Technical basics are in place (patching, anti-malware, backup, MDM)
- Main gaps are organisational: offboarding, incident reporting, untested backup restore, missing security policy

## Notes

Module and requirement titles are paraphrased; check them against the original Compendium text. Grundschutz++ (BSI-Standard 300-1, 2026) is replacing the Compendium over a transition period.

## Part of a series

Projects 2, 6, 8, 9, 10 and 11 follow the same fictional company through a full ISMS cycle. See the [portfolio overview](../README.md).

---

Jennifer Serrao · M.Sc. Enterprise & IT Security (Hochschule Offenburg) · ISO/IEC 27001 Lead Implementer (TÜV) · ISC2 CC
Built with AI assistance; an illustrative example.
