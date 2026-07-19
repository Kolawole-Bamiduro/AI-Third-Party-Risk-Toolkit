# AI Third-Party Evaluation & Risk Management Toolkit

**A commercial-standard Excel + Word toolkit for evaluating and managing risk from third-party AI and generative-AI vendors — built against the EU AI Act, NIST AI RMF, ISO/IEC 42001, GDPR, and the OWASP Top 10 for LLM Applications.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-2.1-blue)
![Format](https://img.shields.io/badge/formats-xlsx%20%7C%20docx-success)

---

## Download

| File | Format | Description |
|---|---|---|
| **AI_Third_Party_Risk_Management_Toolkit.xlsx** | Excel | The full 20-tab working toolkit — live formulas, dropdowns, conditional formatting, and charts. |
| **AI_Third_Party_Risk_Management_Framework.docx** | Word | Companion governance framework — narrative methodology, regulatory background, and sign-off workflow for every tab. |
| **AI_Third_Party_Toolkit_LinkedIn_Preview.pdf** | PDF | A short, illustrative preview of key tabs (sample data) — useful for a quick look before opening the full workbook. |

➡️ **[Go to the latest Release to download all three files directly](../../releases/latest)**

No GitHub account is required to download — click the file name under **Assets** on the release page.

---

## Why this exists

Most AI vendor risk assessments are an existing security questionnaire with a few bias or hallucination questions bolted on. That approach rarely holds up once a regulator, auditor, or client legal team asks to see the supporting evidence — because a single GenAI vendor deployment can simultaneously fall under the EU AI Act, the Colorado AI Act and its successor legislation, NYC Local Law 144, Illinois BIPA, and GDPR.

This toolkit treats AI vendor risk as what it actually is: a cross-disciplinary problem spanning legal, technical, statistical, and operational risk — not a single checklist column.

📄 Read the full write-up: [`docs/article.md`](docs/article.md)

---

## What's inside

![Cover page](docs/images/cover.png)

The Excel workbook contains **20 linked, colour-coded tabs**:

| # | Tab | What it does |
|---|---|---|
| 1 | Cover & Instructions | Legend, contents, and a quick vendor-info intake block |
| 2 | Qualitative Assessment | 20-question Yes/Partial/No governance questionnaire, auto-scored |
| 3 | Quantitative Scoring | 13 weighted 1–5 vendor risk metrics → overall % and risk tier |
| 4 | Architectural Assessment | 17 technical domains — model design, infrastructure, security, monitoring, BCP/DR |
| 5 | GenAI Model Evaluation Metrics | 14 metrics (hallucination rate, groundedness, bias disparity, jailbreak resistance...) with automatic Pass/Fail |
| 6 | Regulatory Compliance Mapping | Cross-walk of obligations to EU AI Act / NIST AI RMF / ISO 42001 / GDPR |
| 7 | Risk Register | Likelihood × Impact heat-map, inherent vs. residual |
| 8 | AI Risk Classification Wizard | Guided Yes/No questionnaire that classifies the system under the EU AI Act, and flags Colorado/NYC/Illinois/GDPR triggers |
| 9 | Legal, Contractual & IP Rights Checklist | Audit rights, liability, training-data rights, sub-processor flow-down |
| 10 | Global Regulatory Horizon Scan | Colorado, NYC, Illinois, UK, China, Singapore, Canada, alongside the EU |
| 11 | OWASP LLM Top 10 Assessment | Current 2025 taxonomy: prompt injection, data leakage, supply chain, poisoning... |
| 12 | Model Card & Vendor Claims Verification | Independently verifies vendor-asserted claims — not taken at face value |
| 13 | Explainability Deep-Dive | Global vs. local XAI, faithfulness testing, audience-appropriateness |
| 14 | SBOM & Third-Party Component Register | Every embedded model, OSS library, and foundation-model dependency, with licence + CVE tracking |
| 15 | Ongoing Monitoring Log | Recurring post-deployment KPI/drift review log |
| 16 | Incident & Breach Register | Reactive log of actual incidents, severity, and regulatory notification status |
| 17 | Vendor Scoring Weights | Editable domain-weighting table — recommended weight shown in red, selection via dropdown |
| 18 | **Vendor Comparison Dashboard** | Side-by-side scoring of up to 4 vendors across 14 domains, auto-weighted, ranked, charted |
| 19 | Governance RACI & Version Log | Roles matrix + toolkit change history |
| 20 | **Executive Dashboard** | Auto-populated scores, vendor recommendation with reasons, and two ranking charts |

### Vendor Comparison Dashboard

![Vendor comparison table](docs/images/vendor-comparison-table.png)

Every domain weight is a **regulation-derived recommended default, shown in red**, with a fully editable dropdown selection next to it — a live check flags if selections don't sum to 100%.

![Vendor ranking chart](docs/images/vendor-ranking-chart.png)

### Executive Dashboard

![Executive dashboard](docs/images/executive-dashboard.png)

The Executive Dashboard pulls every score live into one page: an overall Approve / Conditional Approval / Do Not Approve recommendation, a per-vendor recommendation table with a formula-generated reason for each ranking, and two ranking charts — so a decision-maker can reach a conclusion from the charts alone, independent of the written recommendation.

---

## Regulatory and standards alignment

Every question, metric, and weight in this toolkit is mapped explicitly to a real, current reference:

- **EU AI Act** (Regulation (EU) 2024/1689) — Articles 5, 6, 9–15, 25, 50–55, 61, 72–73
- **NIST AI Risk Management Framework 1.0** + Generative AI Profile
- **ISO/IEC 42001:2023** — AI Management System
- **GDPR** — Articles 5, 13–15, 22, 30, 32–35
- **OWASP Top 10 for LLM Applications (2025)**
- **Colorado AI Act (SB24-205)** and successor ADMT legislation, **NYC Local Law 144**, **Illinois BIPA**

See [`docs/article.md`](docs/article.md) for the full discussion, and the Word framework document for a section-by-section walkthrough.

---

## Usage

**If you just want the templates:** download the two files above, open in Excel/Word, and start with the Cover tab's instructions.

**If you want to see how it's built / adapt it programmatically:** the `/scripts` folder contains the actual generation code:

```
scripts/
├── build_workbook.py   # openpyxl — generates the full 20-tab .xlsx (formulas, charts, conditional formatting, data validation)
└── build_docx.js       # docx.js (Node) — generates the companion governance framework .docx
```

To regenerate the workbook:
```bash
pip install openpyxl
python3 scripts/build_workbook.py
```

To regenerate the Word document:
```bash
npm install docx
node scripts/build_docx.js
```

---

## Important note on compliance

This toolkit operationalises published AI/GenAI regulatory and standards requirements into assessable, scorable criteria. It is a **structured starting framework, not a legal compliance certificate**. Final compliance determinations must be made by your legal, privacy, and compliance functions, taking into account your jurisdiction, use case, and the AI system's specific risk classification. AI/GenAI regulation moves quickly — re-verify time-sensitive items (see the Global Regulatory Horizon Scan tab) against a current legal source before relying on them.

---

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md).

## License

Released under [CC BY 4.0](LICENSE) — free to use, adapt, and redistribute, including commercially, with attribution.

## Author

Built by Kolawole Bamiduro — Quantitative Researcher | Model Validation & Governance | AI/ML Testing | GenAI Assurance.
Feedback and contributions welcome via Issues or Pull Requests.
