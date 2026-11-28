# Conditional Access Policy Inventory

This inventory translates the source lab notes into a consistent policy record. User identifiers and tenant-specific values are deliberately redacted.

## CA-01 — User risk password remediation

| Attribute | Configuration |
|---|---|
| Policy purpose | Remediate identities assessed as potentially compromised |
| User assignment | Dedicated test user (UPN redacted) |
| Target resources | All cloud apps, as recorded in the lab |
| Condition | User risk: Medium and High |
| Grant control | Require password change |
| Policy state in source record | On |
| Validation source | Identity Protection risk information and sign-in experience |

**Security interpretation:** User risk is an assessment about the likelihood that an identity's credentials or account have been compromised. Requiring a password change is a remediation control. It should be deployed only after confirming the tenant's authentication and password-remediation prerequisites, user communications, emergency access arrangements and impact on service accounts.

## CA-02 — Sign-in risk block

| Attribute | Configuration |
|---|---|
| Policy purpose | Prevent access from sign-ins assessed as risky |
| User assignment | Dedicated test user (UPN redacted) |
| Target resources | All cloud apps, as recorded in the lab |
| Condition | Sign-in risk: Medium and High |
| Grant control | Block access |
| Policy state in source record | On |
| Validation source | Sign-in logs and Conditional Access evaluation details |

**Security interpretation:** Sign-in risk describes the risk associated with a particular authentication attempt. It is distinct from user risk, which concerns the identity's overall compromise likelihood. The source task notes also describe a separate sign-in-risk policy that blocks access; do not conflate this with the user-risk password-change policy.

## CA-03 — Named location block

| Attribute | Configuration |
|---|---|
| Policy purpose | Demonstrate location-based Conditional Access |
| User assignment | Dedicated test user (UPN redacted) |
| Target resources | All cloud apps, as recorded in the lab |
| Named location | Nigeria |
| Location condition | Nigeria included |
| Grant control | Block access |
| Policy state in source record | Enabled |
| Validation source | Sign-in logs and Conditional Access insights |

**Scope warning:** The original policy was assigned to a single test identity. It is not evidence of an organisation-wide Nigeria block. Named locations rely on IP-based geolocation and can be affected by VPN egress, carrier NAT, proxies, IPv6, IP intelligence quality and changes in provider routing.

## Production rollout controls

Before adapting these examples to a production tenant:

1. Start with report-only mode where available and inspect policy impact.
2. Exclude or otherwise protect emergency access accounts according to a documented break-glass design.
3. Use dedicated test groups and staged deployment rings rather than direct broad user targeting.
4. Confirm licensing and prerequisites for Identity Protection risk conditions and password-change remediation.
5. Check service accounts, workload identities, automation, legacy authentication and non-interactive sign-ins for unintended impact.
6. Define support and recovery procedures for users blocked by false-positive risk or inaccurate location.
7. Review sign-in logs and policy insights after each deployment stage.
8. Record the policy owner, change approval, review date and exception expiry.

## Important distinction

- **User risk**: risk associated with the identity.
- **Sign-in risk**: risk associated with an individual sign-in attempt.
- **Named location**: a location classification based on source IP ranges/geolocation; it is not proof of a user's physical location.

A VPN/TOR attempt may contribute to risk detection, but it does not guarantee a medium/high risk result. Use the actual Identity Protection risk event and Conditional Access evaluation as the validation evidence.
