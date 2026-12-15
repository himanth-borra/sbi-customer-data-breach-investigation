# SBI Customer Data Breach — October 2026

> Independent, public-source incident case study. Research snapshot: 15 December 2026. The investigation and legal process were reported as ongoing. This is not an official SBI or law-enforcement report.

## Executive summary

In October 2026, customer information associated with State Bank of India (SBI) was reported circulating online. Reuters reported on 21 October that SBI's preliminary assessment identified **3,897 customer records containing personally identifiable information (PII)**.

Later police-linked reporting described a broader dataset of approximately **375,000 records** across 32 CSV files, two JSON files and 2,721 PDFs, and separately referred to approximately **4,280 customer records containing PII**. These figures describe different reported measures and must not be conflated.

On 11 December 2026, Maharashtra Cyber's arrest of a 20-year-old BCA student from Aluva, Kerala, identified in reports as Mohammed Ansil, was reported. Police allege he used the online alias `drazexx` and developed an API to distribute or commercialise the data. Reporting describes covert engagement, sample verification, digital-footprint analysis and IP attribution.

**Important:** The arrest and alleged resale activity do not independently establish the precise initial access method or prove the accused's exact role in the original extraction. Those questions remained under investigation in the public reporting reviewed.

## Key facts

| Item | Publicly reported information |
|---|---|
| Organisation | State Bank of India |
| Alleged incident window | 9–15 October 2026 (police-linked reporting) |
| SBI preliminary figure | 3,897 PII-containing customer records (Reuters, 21 Oct) |
| Later dataset description | ~375,000 records; 32 CSV, 2 JSON, 2,721 PDF files |
| Later PII count | ~4,280 customer records |
| Reported applications | YONO 2.0 and Retail Asset Acquisition Solution (RAAS), in one police/FIR-attributed report |
| Investigating agency | Maharashtra Cyber |
| Arrest reported | 11 December 2026 |
| Person named in reporting | Mohammed Ansil, alleged alias `drazexx` |
| Status | Allegations; no conviction implied |

## Incident records

- [eMudhra Intermediate CA Key-Generation Incident — October 2026](incidents/emudhra/README.md)
- [eMudhra PKI/SOC Defensive Notes](incidents/emudhra/soc-defensive-notes.md)

## Repository contents

- [Timeline](docs/timeline.md)
- [Investigation and attribution](docs/investigation.md)
- [Technical analysis](docs/technical-analysis.md)
- [SOC detection and response](docs/soc-detection-and-response.md)
- [Impact and risk](docs/impact-and-risk.md)
- [Sources](docs/sources.md)
- [User-provided LinkedIn screenshot notes](evidence/source-notes.md)

## Analytical guardrails

- Do not call the arrest a conviction.
- Do not claim the complete breach is solved.
- Do not label the initial vector as SQL injection, IDOR/BOLA, RCE, credential theft, or another technique without primary technical evidence.
- Keep the alleged initial compromise separate from the alleged API used for resale/distribution.
- Attribute each statistic to its source and definition.
- This repository contains no leaked customer records, credentials, marketplace links, or sample PII.

## Questions still requiring authoritative answers

1. What exact initial-access path was used?
2. Which identity, application, endpoint and privileges were involved?
3. How were the 3,897, ~4,280 and ~375,000 figures defined and reconciled?
4. What logs establish access, collection, staging and exfiltration?
5. What was the accused's precise role in original extraction versus later distribution?
6. What remediation and customer-protection measures were implemented?

## Disclaimer

This case study summarizes public reporting available through 15 December 2026. News reports are not substitutes for police case files, bank disclosures, regulator notices or court findings. Treat allegations as allegations unless established by authoritative records.
