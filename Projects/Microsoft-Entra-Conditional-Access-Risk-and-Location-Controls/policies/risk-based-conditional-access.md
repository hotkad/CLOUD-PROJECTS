# Risk-Based Conditional Access Policies

## 1. User-risk remediation

| Setting | Configuration |
|---|---|
| Policy name | `User_Risk_PasswordReset` |
| User assignment | Designated test identity (identifier redacted) |
| Target resources | All cloud apps |
| User-risk levels | Medium and High |
| Grant control | Require password change |
| Policy state | Enabled |

**Purpose:** Require remediation when the designated test identity is assessed as having medium or high user risk.

## 2. Sign-in-risk restriction

| Setting | Configuration |
|---|---|
| Policy name | `User_SignIn_Risk_Block` |
| User assignment | Designated test identity (identifier redacted) |
| Target resources | All cloud apps |
| Sign-in-risk levels | Medium and High |
| Grant control | Block access |
| Policy state | Enabled |

**Purpose:** Block sign-in attempts assessed as medium or high risk for the designated test identity.

## Validation notes

- Validate the user-risk and sign-in-risk policies independently.
- Confirm the sign-in record identifies the expected policy and grant-control result.
- Review Identity Protection risk detections and remediation status.
- Risk simulation through VPN/Tor is not deterministic; the service decides risk based on available telemetry.

## Production safeguards

- Use report-only mode before enforcement.
- Exclude and test emergency-access accounts according to the organization's break-glass standard.
- Confirm the tenant has the required Entra ID licensing.
- Document user impact, remediation ownership and exception expiry.
