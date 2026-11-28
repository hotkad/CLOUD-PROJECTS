# Evidence Register

This register defines the evidence expected for the Entra Conditional Access Risk and Location Controls project.

## Evidence status

The original working repository contains screenshots embedded in `Answer/ANSWERS.md`. Those images have not been copied into this portfolio folder because they require a privacy review before republication. The source notes and policy descriptions have been redacted in this project copy.

| Evidence ID | Evidence item | What it should prove | Status |
|---|---|---|---|
| E-01 | Test identity and licensing view | Dedicated test identities and required lab licensing | Awaiting sanitised screenshot |
| E-02 | User-risk policy configuration | Medium/high user risk and require-password-change control | Awaiting sanitised screenshot |
| E-03 | Sign-in-risk policy configuration | Medium/high sign-in risk and block control | Awaiting sanitised screenshot |
| E-04 | User-risk detection | Actual risk event and risk level | Awaiting sanitised screenshot/export |
| E-05 | Password-change enforcement | User-risk policy evaluation and remediation outcome | Awaiting sanitised screenshot |
| E-06 | Sign-in-risk enforcement | Sign-in-risk policy evaluation and block outcome | Awaiting sanitised screenshot |
| E-07 | Nigeria named location | Named location configuration | Awaiting sanitised screenshot |
| E-08 | Location policy configuration | Test-user assignment, location condition and block control | Awaiting sanitised screenshot |
| E-09 | Location-based sign-in result | Sign-in log showing location match and policy block | Awaiting sanitised screenshot/export |

## Sanitisation requirements

Before committing screenshots or exports, remove or mask:
- Tenant domain and tenant ID.
- Test-user UPNs and display names if they identify real people.
- Full public IP addresses where disclosure is unnecessary.
- Correlation IDs, request IDs and device identifiers if they could expose tenant activity.
- Any tokens, secrets, QR codes, recovery codes or authentication artefacts.

Retain timestamps, policy names, risk type/level and the Conditional Access result where they are necessary to demonstrate the test. Do not alter the technical outcome or fabricate missing evidence.

## Source evidence

Original source project: [Cloud-Project — Answers](https://github.com/hotkad/Cloud-Project/blob/main/Answer/ANSWERS.md)

The original answer file is a source archive, not a substitute for the sanitised evidence set in this portfolio folder.
