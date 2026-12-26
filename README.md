# Cybersecurity strategy and plan of action

Part 1 of 3 of my capstone for CSIA 485 at University of Maryland Global Campus. Next: [Implementation plan](https://github.com/edisonm86/Implementation-Plan) · [Board presentation](https://github.com/edisonm86/Summary-Presentation)

**[Read the full report (PDF, 24 pages)](Cyber%20Security%20Plan%20of%20Action.pdf)**

## The scenario

Padgett-Beale, a hospitality company, buys the assets of Island Banking Services, a bankrupt financial firm. The bank had no security program, and insider crime had gone unnoticed for some time. My job was to design the security program for the new subsidiary, PBI Financial Services (PBI-FS).

## What I found

The gap analysis turned up ten problems, and each became an entry in the risk register with a severity rating, a NIST CSF mapping, and the regulations it touches. Three of the most severe:

| ID | Risk | Severity | NIST CSF | Regulation |
|---|---|---|---|---|
| 001 | No cybersecurity governance | 5 | ID.GV-1 | GLBA, SOX |
| 003 | Weak access controls | 5 | PR.AC-1 | GLBA, SOX |
| 006 | Unencrypted customer data | 5 | PR.DS-2 | GLBA |

## What I recommended

The work runs over 12 months, with some overlap between phases:

| Months | Phase |
|---|---|
| 1–3 | **Governance:** appoint a CISO, form a governance committee, publish policies |
| 3–5 | **Training:** security awareness and insider threat training, with phishing simulations |
| 5–7 | **Identity and access:** role-based access, MFA, automated provisioning |
| 6–9 | **Monitoring and response:** SOC, SIEM, live incident response |
| 8–12 | **Infrastructure:** replace legacy systems, encrypt data, test disaster recovery |

The report also covers the legal analysis (GLBA, SOX, BSA, SEC, IRS) and closes with a recommendation memo to the CEO.

## References

[NIST CSF v1.1](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.04162018.pdf) · [NIST SP 800-53 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) · [FTC guidance on GLBA](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act)

---

Edison Maniwang · [LinkedIn](https://www.linkedin.com/in/edisonmaniwang)

*Academic project. The companies and scenario are fictional.*
