# AI Governance Kit: Internal Knowledge Assistant

**"Our staff use AI every day. What are the rules, what can go wrong, and are we compliant with the EU AI Act?"**

This kit answers that question for one concrete system: an internal knowledge assistant, a chatbot that answers staff questions from company documents (retrieval-augmented generation, RAG). It has two parts, a company-wide AI usage policy and a risk assessment of the chatbot, both mapped to ISO/IEC 42001, the EU AI Act and the OWASP Top 10 for LLM Applications 2026.

## What's inside

| File | Content |
|---|---|
| [`AI-Usage-Policy.md`](AI-Usage-Policy.md) | 10 sections: purpose and scope, roles, approved tools and the AI register, data rules per data class, human oversight, prohibited uses, transparency and AI literacy, suppliers, incidents, review. Each section mapped to ISO/IEC 42001 and the EU AI Act |
| `AI-Risk-Assessment.xlsx` | System profile and EU AI Act classification, plus a register of 14 risks scored likelihood × impact before and after controls, each linked to OWASP, ISO/IEC 42001 Annex A and the relevant law |
| `AI-Governance-One-Pager.png` | The results on one page |

## The example case: Musterfirma GmbH (fictional)

- Pump manufacturer in Baden-Württemberg, 180 employees (the same fictional company as in my [NIS2 gap check](https://github.com/JENNIFERSERRAO/nis2-iso27001-gap-check))
- **The system:** an in-house RAG assistant on a company server: open-weight language model, vector database, three SharePoint libraries (product documentation, process handbook, IT knowledge base). About 120 staff use it. No data leaves the company network.
- **Not intended for:** HR or applicant decisions, legal advice, customer-facing use, acting on its own

## Results

| | High | Medium | Low |
|---|---|---|---|
| Before controls | 2 | 9 | 3 |
| After controls | 0 | 2 | 12 |

Score = likelihood × impact (1–5 each): High ≥ 15, Medium 8–14, Low ≤ 7. A High residual risk is not accepted; a Medium one needs management sign-off.

**The three risks that matter most**

| Risk | Score before → after | Main controls | Reference |
|---|---|---|---|
| The assistant answers from documents the user may not open | 20 → 10 | Retrieval filters by the user's SharePoint rights; HR, finance and management libraries not indexed; quarterly access test | OWASP LLM02, LLM09; ISO/IEC 42001 A.4.3 |
| Hidden instructions in a document (indirect prompt injection) | 16 → 9 | Retrieved text passed as data; only named editors add documents; red-team test before each release | OWASP LLM01; ISO/IEC 42001 A.6.2.4 |
| Staff use it to judge applicants or colleagues | 10 → 5 | Written intended-use statement; HR data excluded; banned by the policy | EU AI Act Art. 6, Annex III no. 4 |

## EU AI Act classification

- **Role:** provider and deployer (built in-house for own use)
- **Classification:** no prohibited practice (Art. 5); not high-risk, as no Annex III use is intended
- **Duties that apply:** measures to support AI literacy (Art. 4) and telling users they are dealing with AI (Art. 50(1))
- **Status, November 2026:** prohibitions and AI literacy since 2 February 2025; Art. 50 transparency since 2 August 2026; the Digital Omnibus, Regulation (EU) 2026/1744, moved Annex III high-risk obligations to 2 December 2027 and replaced Article 4 (measures to support AI literacy, no specific level guaranteed)

## Key findings

1. **Access rights are the biggest risk, not the model.** A RAG assistant that ignores document permissions turns into a search engine for confidential files.
2. **Excessive Agency rose to #3 in the OWASP 2026 list.** The assistant is read-only by design; any tool or write access needs approval and a new risk assessment.
3. **Governance risks sit outside OWASP.** Misuse for HR decisions, employee monitoring through query logs (works council, BetrVG § 87(1) Nr. 6) and missing AI notices are policy and process questions.

## Sources

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2026/1744 (Digital Omnibus on AI)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/)
- [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- ISO/IEC 42001:2023, clauses and Annex A (control titles shortened)

## Limits

An illustrative assessment by the author, not legal advice. Musterfirma GmbH and its system are fictional; the scores are example values. No data from a real organisation is used.

Built with AI assistance; references checked against the primary sources in November 2026.

## Author

Jennifer Serrao · M.Sc. Enterprise & IT Security (Hochschule Offenburg) · ISO/IEC 27001 Lead Implementer (TÜV) · ISC2 CC
Version 1.0, November 2026
