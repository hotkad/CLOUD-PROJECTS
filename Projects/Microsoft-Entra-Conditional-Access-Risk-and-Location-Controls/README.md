# Microsoft Entra ID — Risk-Based and Location-Based Conditional Access

## Project overview

This lab demonstrates the design, configuration and validation of Microsoft Entra Conditional Access controls for identity risk and sign-in geography. It is a standalone identity-security project and is separate from the **Microsoft Entra Global Secure Access (GSA) / Zero Trust Network Access** project in this portfolio.

The work focuses on two policy scenarios:

1. **Risk-based access control**
   - A user-risk policy targets medium and high user risk and requires a password change.
   - A separate sign-in-risk policy targets medium and high sign-in risk and blocks access.
2. **Named-location access control**
   - A named location representing Nigeria is used in a Conditional Access policy.
   - The policy blocks access for a designated test account when the sign-in is identified as originating from that location.

## Objectives

- Configure Conditional Access policies using user-risk, sign-in-risk and named-location conditions.
- Understand the difference between user risk and sign-in risk.
- Apply different grant controls to different risk signals.
- Validate policy evaluation using Entra sign-in logs and Identity Protection risk information.
- Document operational safeguards, limitations and production-hardening considerations.

## Environment and scope

| Item | Lab design |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant | Dedicated test tenant; tenant-specific identifiers intentionally redacted |
| Test identities | Two dedicated test accounts; UPNs intentionally redacted |
| Licensing assumption | Microsoft Entra ID P2-capable licensing for Identity Protection risk-based policies |
| Management plane | Entra admin center; Microsoft Graph may be used for controlled test setup |
| Policy targets | Test users and cloud applications as configured in the lab |
| Production impact | None intended; this is a test-tenant exercise |

**Important:** The Nigeria location policy in this lab was scoped to a designated test user. It must not be described as a tenant-wide country-blocking control.

## Policy summary

| Policy scenario | Condition | Grant control | Intended outcome |
|---|---|---|---|
| User risk remediation | Medium or high **user risk** | Require password change | Remediate a potentially compromised identity |
| Sign-in risk restriction | Medium or high **sign-in risk** | Block access | Deny a sign-in assessed as risky |
| Named location restriction | Sign-in from the Nigeria named location; designated test user | Block access | Demonstrate location-based policy evaluation |

The source lab records these policies as enabled and describes tests using VPN/TOR-based sign-in attempts and sign-in/Identity Protection logs. Risk detection is determined by Microsoft's risk engine; using a VPN or TOR does not guarantee that a particular risk level will be generated.

## Repository structure

- [Policy inventory](policies/conditional-access-policy-inventory.md)
- [Architecture and security design](docs/architecture-and-design.md)
- [Implementation and validation record](docs/implementation-and-validation.md)
- [Operational lessons and hardening](docs/lessons-and-hardening.md)
- [Evidence register](evidence/README.md)

## Security and privacy

- Test-user UPNs, tenant domains, tenant IDs, subscription identifiers, IP addresses and other environment-specific values must be removed from published artefacts unless explicitly approved for disclosure.
- No production credentials, access tokens, secrets or personal data belong in this repository.
- Screenshots from the original lab are not copied into this project folder yet. Review and sanitise them before adding them; the evidence register identifies what should be retained.
- Policy examples are reference configurations, not a recommendation to block an entire country or automatically force password resets across a production tenant.

## Status and evidence boundary

The source repository contains a task record and screenshots embedded in its answer document. This portfolio copy records the stated configuration and outcomes, but does not independently re-run the tenant or verify current policy state. Evidence images are pending sanitisation and import. Do not interpret the documentation as a fresh production validation.

## Source

Original working repository: [hotkad/Cloud-Project](https://github.com/hotkad/Cloud-Project)

The source repository is retained as the original working record. This portfolio folder provides a structured, redacted project presentation.
