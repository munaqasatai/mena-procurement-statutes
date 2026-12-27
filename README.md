# MENA Public Procurement Statutory Dataset (2026 - v1.1.0)

Open, machine-readable **CC BY 4.0** statutory compliance dataset covering public procurement laws, contracting thresholds, bid and performance bonds, VAT/GST/WHT/customs mechanics, e-invoicing mandates, and data privacy obligations across five MENA jurisdictions: **Jordan (JO), Bahrain (BH), Oman (OM), Qatar (QA), and Kuwait (KW)** across **67+ verified public procurement portals** (zero login-gated corporate/government portals).

Published by **[MunaqasatAI](https://munaqasatai.com)** (Amman, Jordan).

## Point-in-Time Notice (`as_of_date: 2026-12-27`)

- **Kuwait Decree-Law No. 94 of 2026** (published September 27, 2026 in Kuwait Al-Youm Issue 1810) **entered into force on December 27, 2026** (Article 5), with Article 3(3) applying Articles 62 and 62-bis transitionally to tenders announced prior to commencement.
- **Bahrain Decree No. 37 of 2002** (Executive Regulations) remains pending formal amendment following Law No. 30 of 2026.
- **Qatar ICV:** Energy Sector (QatarEnergy/Tawteen) ICV and `ICV+ 50%` are active; government-wide MoF mandatory ICV rollout is postponed to early 2027 pending official MoF circular confirmation.
- **Kuwait State Audit Bureau** December 1, 2026 prior-audit draft remains pending Official Gazette publication.

## 5-Country Summary

| Code | Jurisdiction | Currency & Regime | Primary Procurement Framework | Tax / VAT Status |
| :--- | :--- | :--- | :--- | :--- |
| **JO** | Jordan | `JOD` (3 dec, USD peg `0.709`) | By-Law No. 8/2022 (amended by By-Law 15/2022), 2022 Instructions Art. 6 / SBD 30.1.9 & GTD Annex 2 | `16%` GST (`7%` ASEZA); `0.6%` public / `0.3%` private stamp (`1.000 JOD` min); Solar By-Laws 58/2024 & 110/2024 (`0%` duty & GST) |
| **BH** | Bahrain | `BHD` (3 dec, USD peg `0.376`) | Decree-Law 36/2002 amended by Law 30/2026 (Gazette 3889) | `10%` NBR VAT (`15.50%` MFN compound); Fixed BHD initial bond; `10%` non-cumulative preference |
| **OM** | Oman | `OMR` (3 dec, USD peg `0.3845`) | RD 36/2008, RD 60/2013 (`OMR 3M`), PTLC RD 57/2025 | `5%` OTA VAT; PTLC Circ. 13/2024 `1.2%` deduction on contracts `> OMR 10,000`; Fawtara Apr/Oct 2027 |
| **QA** | Qatar | `QAR` (2 dec, USD peg `3.64`) | Law 24/2015 amended by DL 18/2018 & Law 17/2024 (`2024-10-17`) | `VAT: Not Applicable`; `5%` WHT + Cabinet Dec. 4/2026 Accredited Payer; MoF Dec. 9/2026 `QAR 5M` MSME waiver |
| **KW** | Kuwait | `KWD` (3 dec, CBK basket; ref `0.3095` as of `2026-12-18`) | Law 49/2016 amended by Decree-Law 94/2026 (in force `2026-12-27`) | `VAT: Not Applicable`; `0%` retention for DMTT MNEs & NLST entities (`5%` others, Mar 29, 2026 MoF Budget Regs); tax gross-up clauses invalid |

## Verification Taxonomy & Provenance Hygiene

Every jurisdiction object shares uniform top-level keys (`country`, `currency`, `primary_portal`, `primary_law`, `tax_bonds`, `privacy_law`, `common_misconceptions`, `primary_sources`, `secondary_references`), with `classification_ceilings` included on `JO` only (Jordan-specific GTD Annex 2 limits), and `primary_law` sharing `base_law_year`, `latest_amendment_effective_date`, and `key_rules`. Nested `tax_bonds`, `privacy_law`, and FX-regime fields (`usd_peg` vs. `reference_usd_rate` for KWD basket) reflect jurisdiction-specific mechanics. Note: certain MENA government gazette portals apply WAF/geo-filtering or require client-side SPA rendering when accessed from non-MENA cloud IPs.

- `gazette_primary`: Verified directly against an official government gazette, official portal PDF, or statutory regulation linked in `primary_sources`.
- `secondary_corroborated`: Corroborated across multiple independent legal/regulatory publications or entity guides (linked in `secondary_references`) where a direct Official Gazette PDF permalink is not publicly indexable or is geo-restricted.

### Regional Accessibility Notes (Verified 2026-12-19 from Amman Residential ISP)

- **`lob.gov.jo` (Jordan Legislation & Opinion Bureau)** and **`kuwaitalyawm.media.gov.kw` (Kuwait Al-Youm Official Gazette)** loaded cleanly from an Amman residential ISP (they may time out or throttle requests from non-MENA cloud IPs).
- **`https://www.mof.gov.kw/MofBudget/PDF/T2027_2026.pdf`** timed out from both non-MENA cloud IPs and an Amman residential ISP (geo-restricted or intermittent outside Kuwait). Accordingly, `KW.tax_bonds.retention_and_dmtt` remains classified as `secondary_corroborated`, corroborated by the live KPMG Kuwait April 2026 Tax Alert PDF: [Kuwait Tax Alert (April 2026, PDF)](https://assets.kpmg.com/content/dam/kpmgsites/kw/pdf/insights/2026/04/kuwait-tax-alert-april-2026.pdf.coredownload.inline.pdf).

## Reproducibility & Data Integrity

- **Jordan GTD Annex 2 Reconciliation:** `JO.classification_ceilings.grades_jod` encodes the exact sector-specific single-project and concurrent portfolio ceilings across Buildings, Roads, Water & Sewage, Electromechanical, and Maintenance (Grades 1 to 6, incorporating the May 27, 2023 MPWH Ministerial Decision under Art. 32(B)), internally cross-checked against production calculation tables.
- **Verified Public Portal Coverage (`67+` Active Portals):** JO (`32+` portals, `34` Buyer Desks), BH (`4` portals incl. TRA Bahrain, `15` Buyer Desks), OM (`10` portals incl. SQU, ROP, Nama Water Services, be'ah BIDMATE, OMRAN, Muscat Municipality Quotations & SOHAR Port, `19` Buyer Desks), QA (`9` portals incl. WOQOD, PHCC, QAFCO, QAPCO & Lusail City, `16` Buyer Desks), KW (`12` portals incl. CAPT, Kuwait Al-Youm, PAHW, MEW, MoI, KISR, PAS/PAYS, Baladia, MPW, KAPP, MoE BidsGate & DGCA, `16` Buyer Desks).
- **Source Link Audit (2026-12-19, re-verified against live statutory locks 2026-12-27):** Automated HTTP `GET` checks audited all 38 URLs across `primary_sources` and `secondary_references` (29 returned HTTP 200 directly from non-MENA cloud egress, including `almeezan.qa/legislations/ministerial-decision/2026/9/general` which returns 200 on `GET` and 500 on `HEAD`; 6 returned WAF HTTP 403 and 3 timed out due to regional geo-filtering, including `mof.gov.kw/MofBudget/PDF/T2027_2026.pdf` noted above). All files are UTF-8 encoded, machine-parseable, and audited for zero Unicode em dashes.

## Included Files

- `mena_procurement_statutes_2026.json` - Full structured 5-country dataset (`v1.1.0`).
- `CITATION.cff` - Machine-readable citation metadata (GitHub, Zenodo & OpenAlex).
- `LICENSE` - Creative Commons Attribution 4.0 International (`CC-BY-4.0`).

## How to Cite

### BibTeX

```bibtex
@dataset{aldabbas_2026_mena_procurement_statutes,
  author       = {AlDabbas, Amro},
  title        = {MENA Public Procurement Statutory Dataset (Jordan, Bahrain, Oman, Qatar, Kuwait - 2026)},
  year         = {2026},
  month        = dec,
  version      = {1.1.0},
  publisher    = {MunaqasatAI (Zenodo)},
  license      = {CC-BY-4.0},
  url          = {https://github.com/munaqasatai/mena-procurement-statutes}
}
```

### APA

AlDabbas, A. (2026). *MENA Public Procurement Statutory Dataset (Jordan, Bahrain, Oman, Qatar, Kuwait - 2026)* (Version 1.1.0) [Data set]. MunaqasatAI / Zenodo. https://github.com/munaqasatai/mena-procurement-statutes

## Disclaimer & License

Licensed under **CC BY 4.0** (free to cite, adapt, and redistribute with attribution linking to `https://munaqasatai.com`). Provided **"AS IS"** without warranty of any kind (CC BY 4.0 Section 5). Informational reference only - not legal, tax, or customs brokerage advice. Always verify against the operative Official Gazette text and each tender's Instructions to Bidders (ITB).
