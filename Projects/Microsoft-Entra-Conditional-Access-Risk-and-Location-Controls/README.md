# Microsoft Entra ID — Risk-Based and Location-Based Conditional Access

## Project overview

This project demonstrates the configuration and validation of Microsoft Entra Conditional Access controls using a dedicated test tenant. It focuses on two identity-risk scenarios:

1. **Risk-based access control:** require a password change when a user-risk condition reaches the configured threshold, and block sign-ins assessed at medium or high sign-in risk.
2. **Location-based access control:** block a designated test account when the sign-in originates from the configured Nigeria named location.

The implementation illustrates how identity signals can be used as policy conditions and how grant controls enforce access decisions.

## Security objectives

- Apply risk-aware access decisions rather than relying only on static credentials.
- Demonstrate the distinction between **user risk** and **sign-in risk**.
- Use Entra named locations as a Conditional Access condition.
- Validate policy outcomes through sign-in and Identity Protection evidence.
- Keep testing isolated to designated test identities rather than production users.

## Architecture and policy design

| Control | Scope | Condition | Access decision |
|---|---|---|---|
| User-risk remediation | Designated test user | Medium or high user risk | Require password change |
| Sign-in-risk restriction | Designated test user | Medium or high sign-in risk | Block access |
| Geographic restriction | Designated test user | Sign-in from Nigeria named location | Block access |

**Target resources:** All cloud apps, as configured in the test policies.

## Repository contents

- `policies/` — policy configuration records with test identifiers redacted.
- `docs/implementation-and-validation.md` — implementation sequence, test approach, observed outcomes and evidence references.

## Implementation summary

1. Created two dedicated test identities and assigned the required evaluation licenses in the lab tenant.
2. Configured a user-risk Conditional Access policy with medium and high risk levels and a password-change grant control.
3. Configured a separate sign-in-risk policy with medium and high risk levels and a block grant control.
4. Created a named location for Nigeria and configured a location-based block policy for the second test identity.
5. Exercised the policies using controlled test sign-ins and reviewed the resulting sign-in and Identity Protection records.

## Validation approach

- Confirm that each policy is enabled and targets only its intended test identity.
- Verify the configured risk level or named-location condition.
- Verify the grant control and policy result in the sign-in record.
- Review Identity Protection risk detections where applicable.
- Retain screenshots as supporting evidence; screenshots are linked from the implementation record.

## Security considerations and limitations

- This is a **lab demonstration**, not a production-ready Conditional Access baseline.
- Blocking an entire country can disrupt legitimate users, roaming staff, partners and VPN users. Production deployment requires business approval, impact analysis, emergency-access exclusions, report-only evaluation and staged rollout.
- Risk detection is performed by Microsoft Entra ID; a VPN or Tor connection does not guarantee a particular risk classification. Risk outcomes depend on Microsoft's detection signals and tenant licensing/configuration.
- User risk and sign-in risk are different signals and should not be treated as interchangeable.
- The test tenant domain and individual test account identifiers have been removed from the published documentation.
- No production credentials, tenant secrets, tokens or private keys are included.

## Further improvements

- Add emergency-access account exclusions and document break-glass testing.
- Deploy policies in report-only mode before enforcement.
- Use authentication strengths and phishing-resistant MFA where appropriate.
- Add named-location governance, exception ownership and periodic review.
- Automate policy deployment and drift detection with Microsoft Graph / Infrastructure as Code.
- Capture policy evaluation results and sign-in correlation IDs in a structured validation log.

## References

- [Microsoft Learn — Conditional Access overview](https://learn.microsoft.com/entra/identity/conditional-access/overview)
- [Microsoft Learn — Risk-based Conditional Access](https://learn.microsoft.com/entra/id-protection/concept-identity-protection-policies)
- [Microsoft Learn — What is Identity Protection?](https://learn.microsoft.com/entra/id-protection/overview-identity-protection)
- [Microsoft Learn — Named locations](https://learn.microsoft.com/entra/identity/conditional-access/concept-assignment-network)

---
**Project classification:** Identity and access management / Zero Trust  
**Environment:** Microsoft Entra ID test tenant  
**Status:** Lab implementation and validation documented
