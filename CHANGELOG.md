# Changelog

All notable changes to this toolkit are documented here. Version numbers match the tag used on the corresponding GitHub Release.

## [2.1] - Executive Dashboard vendor recommendation
### Added
- Vendor Recommendation table on the Executive Dashboard: pulls each vendor's overall weighted score, rank, Regulatory Compliance domain score, and weakest relative domain live from the Vendor Comparison Dashboard, with a formula-generated recommendation reason per vendor.
- Top-recommendation banner naming the highest-ranked vendor.
- Two ranking charts: overall weighted score, and a regulatory-compliance-specific score, so a decision-maker can reach a conclusion from the charts independent of the written recommendation.
- All new formulas wrapped in `IFERROR` so a blank template shows a friendly prompt instead of `#N/A`.

## [2.0] - Major expansion
### Added
- AI Risk Classification Wizard (EU AI Act tiering + Colorado/NYC/Illinois/GDPR triggers)
- Legal, Contractual & IP Rights Checklist
- Global Regulatory Horizon Scan (multi-jurisdiction tracker)
- OWASP Top 10 for LLM Applications Security Assessment (2025 taxonomy)
- Model Card & Vendor Claims Verification
- Explainability & Interpretability Deep-Dive
- SBOM & Third-Party Component Register
- Ongoing Monitoring Log
- Incident & Breach Register
- Vendor Scoring Weights (editable, regulation-derived domain weighting)
- Vendor Comparison Dashboard (multi-vendor, weighted, ranked, charted)
- Governance RACI & Version Log

## [1.0] - Initial release
### Added
- Cover & Instructions
- Qualitative Assessment
- Quantitative Scoring
- Architectural Assessment
- GenAI Model Evaluation Metrics
- Regulatory Compliance Mapping
- Risk Register
- Executive Dashboard (category scores + overall recommendation)
