# Technical analysis: reported, inferred and unknown

## Publicly reported technical allegations

A Times of India report dated 12 December 2026, citing police/FIR details, says the accused allegedly used malicious code and an authentication-bypass technique to access SBI's YONO 2.0 and Retail Asset Acquisition Solution (RAAS) applications and extract information.

The public reporting reviewed does **not** provide:
- a CVE identifier or named software vulnerability;
- an affected endpoint/API route;
- request/response evidence or source code;
- a reproducible proof of concept;
- a confirmed initial-access timeline;
- a complete technical description of the alleged malicious code;
- forensic artefacts proving the exact extraction mechanism.

Therefore this repository does not classify the incident as SQL injection, IDOR/BOLA, SSRF, RCE, credential theft or any other specific exploit. That would be speculation.

## High-level lifecycle model (not a confirmed sequence)

1. **Initial access:** Unauthorized access was allegedly obtained; the exact method is not publicly established.
2. **Identity and authorization boundary:** Determine whether authentication, authorization, or both were bypassed. These are different controls.
3. **Discovery and collection:** Determine which applications, records and document stores were queried.
4. **Staging and exfiltration:** Determine how data was packaged and transferred outside the environment.
5. **Monetization/distribution:** Public reporting alleges dark-web/Telegram marketing and an API used to distribute or commercialise data.
6. **Detection and investigation:** Data appeared online; the bank, security partner and law enforcement investigated.

## Authentication vs authorization

- **Authentication:** establishes who a user or service is.
- **Authorization:** decides which records, actions and resources that identity may access.

A user can authenticate correctly and still access other customers' records if object-level authorization is missing. Conversely, an authentication bypass may permit access without valid identity verification. The reported phrase "authentication-bypass technique" is not enough to identify the underlying flaw.

## Key unanswered technical questions

- Which application/API components were affected?
- Was access unauthenticated, based on compromised credentials, or caused by a logic flaw?
- Were object-level checks applied to every customer record?
- Were bulk exports rate-limited and monitored?
- Did logs record principal, object, query volume and export events?
- Were documents held in a separate store with independent access controls?
- What egress telemetry establishes exfiltration?
- Was the alleged resale API separate from the initial access mechanism?

**Do not confuse the alleged API used for distribution with the initial entry point into SBI.**
