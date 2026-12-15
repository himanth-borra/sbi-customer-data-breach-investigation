# eMudhra Intermediate CA Key-Generation Incident — October 2026

> Incident record based on public disclosures and advisories. Research snapshot: 15 December 2026. This is a factual incident summary, not an allegation of a confirmed network intrusion or customer-data breach.

## Summary

On 17 October 2026, an independent security researcher reported that private keys associated with eight eMudhra Global TLS intermediate Certificate Authorities (CAs) were cryptographically weak and recoverable. The affected intermediates were created during a key-generation ceremony on 30 April 2025 under eMudhra's public ECC hierarchy.

eMudhra said a flaw in the key-generation ceremony's wrap/unwrap process produced a second set of weak keys alongside the original strong keys; the weak keys were the ones published to browser root stores. The company said the keys were generated using FIPS 140-2 Level 3 Hardware Security Modules (HSMs). The incident therefore concerned key-generation and key-handling procedure, not evidence that an HSM was absent.

The eight affected intermediates comprised six TLS issuing CAs and two code-signing issuing CAs. eMudhra revoked all eight on 18 October 2026. Browser and platform trust programmes took additional steps to block affected certificates and distrust the associated ECC root as a precaution.

## What was affected

- Eight intermediate CA certificates in eMudhra's Global TLS/public-trust business.
- Six TLS intermediates and two code-signing intermediates.
- The published weak private keys could potentially allow an attacker to create fraudulent certificates trusted by systems that continued to trust the affected chain.
- The risk included website/service impersonation and, depending on client trust validation, interception or modification of TLS communications; compromised code-signing intermediates could enable forged signatures.

## What eMudhra said was not affected

According to eMudhra's public statement and CERT-In's advisory:
- The affected root CA private keys were not compromised.
- The affected intermediate CAs had not issued end-entity certificates.
- eMudhra reported no compromise of its infrastructure and no data breach.
- India's domestic Digital Signature Certificate (DSC) and eSign services were separate and unaffected.
- Other named enterprise products/services were reported unaffected.

These are attributed statements from the company and CERT-In; do not rewrite them as an independently audited conclusion.

## Timeline

| Date | Event |
|---|---|
| 30 Apr 2025 | Eight intermediates created during a key-generation ceremony, according to eMudhra. |
| Mid-2025 | The hierarchy entered browser trust lists, according to eMudhra. |
| 17 Oct 2026 | Independent researcher reported weak/recoverable keys to eMudhra and browser/platform vendors. |
| 18 Oct 2026 | eMudhra revoked all eight affected intermediate certificates. |
| 20–21 Oct 2026 | eMudhra published incident updates; CERT-In issued an advisory on 21 October. |
| 26 Oct 2026 | eMudhra leadership publicly described a script error in the ceremony process as the cause of weak keys. |
| 30 Oct 2026 | eMudhra announced KPMG as an independent external reviewer. |
| 5 Nov 2026 | eMudhra's investor presentation summarized customer impact and the external review. |
| 2 Dec 2026 | Company investor presentation described planned changes including cryptanalysis and key attestation at key ceremonies. |

## Root cause — as disclosed by eMudhra

The company said a script error in the key-generation ceremony's wrap/unwrap step generated weak keys alongside the intended strong keys. The weak keys were published in the affected intermediate certificates. The company accepted responsibility and said it would publish a fuller root-cause analysis through the CCADB process.

This is a CA operational/cryptographic key-generation failure. It is not the same thing as an attacker exploiting a web application to obtain shell access, nor is it evidence that eMudhra's network infrastructure was breached.

## Potential security impact

A party able to derive/use an affected intermediate private key could potentially issue certificates for names or services within the trust scope of that intermediate. Clients that continued trusting the affected chain and did not receive updated distrust/revocation information could be exposed to impersonation or man-in-the-middle scenarios. Code-signing trust was also relevant for the two code-signing intermediates.

Actual exploit use against customers was not established in the sources cited here. eMudhra stated that the affected intermediates had not issued end-entity certificates and that it had found no infrastructure compromise or data breach.

## Response and remediation reported

- Revocation of all eight affected intermediate certificates.
- Browser/platform vendor blocking and trust-store changes, including Mozilla OneCRL and NSS updates.
- Replacement certificate pathways for affected TLS customers using alternate publicly trusted providers.
- Appointment of KPMG as independent external reviewer.
- eMudhra announced voluntary discontinuation/wind-down of publicly trusted TLS certificate sales.
- Company presentations described stronger ceremony controls, including cryptanalysis and key attestation for every key ceremony.

## Lessons for defenders and PKI operators

1. **Validate generated keys, not just the hardware boundary.** HSM certification does not guarantee every ceremony script, wrap/unwrap operation, entropy source, or key-export workflow is correct.
2. **Independently verify public key material.** Ceremony output should be checked before certificates are published to public trust stores.
3. **Separate duties and review ceremony code.** Use peer-reviewed scripts, controlled change management, dual control, reproducible logs, and independent cryptographic validation.
4. **Plan for distrust propagation.** Browser root stores, OS trust stores, language runtimes, embedded systems, containers, and offline devices may update at different speeds.
5. **Maintain CA redundancy and customer migration plans.** A single public CA hierarchy should not become a single point of failure for critical services.

## Scope and caveats

- This incident concerns eMudhra's global publicly trusted TLS/code-signing CA hierarchy.
- It should not be described as a breach of eMudhra's Indian DSC/eSign infrastructure; CERT-In explicitly said those services were not impacted.
- Do not claim customer data was stolen; eMudhra said no data was breached.
- Do not claim fraudulent certificates were used in attacks unless supported by further evidence.
- The exact technical defect description above is based on eMudhra's own statements; independent review findings should be added when publicly released.

## Sources

1. [eMudhra — Statement on Recent Certificate Security Incident and updates](https://emudhra.com/en/post/certificate-security-incident/)
2. [eMudhra — Press release on distrust of Global TLS intermediate/root CA](https://emudhra.com/en/press-release/emudhra-statement-distrust-global-tls-intermediate-root-ca)
3. [CERT-In — Compromise of eMudhra Intermediate CA Certificates (21 Oct 2026)](https://www.cert-in.org.in/s2cMainServlet?CACODE=CICA-2026-3649&pageid=PUBADV01)
4. [Kudelski Security Research Center — eMudhra Intermediate CA Private Key Compromise](https://kudelskisecurity.com/research/emudhra-intermediate-ca-private-key-compromise)
5. [Mozilla Bugzilla — eMudhra private key compromise tracking](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449)
6. [eMudhra Q2/H1 FY2027 investor presentation](https://emudhra.com/investor-assets/investors/esg-profile/fy2027/q2-fy2027-earnings-presentation.pdf)

## Disclaimer

This page summarizes public disclosures available through 15 December 2026. It is not a substitute for the full CCADB root-cause report, KPMG review, or official vendor trust-store advisories.