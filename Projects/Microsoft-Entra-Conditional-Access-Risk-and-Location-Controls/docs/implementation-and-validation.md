# Implementation and Validation Record

## 1. Implementation summary

The original project record describes the following work in a Microsoft Entra test tenant:

1. Created two dedicated test identities and assigned the required test licensing.
2. Configured a user-risk Conditional Access policy for medium and high user risk with a require-password-change grant control.
3. Configured a separate sign-in-risk Conditional Access policy for medium and high sign-in risk with a block grant control.
4. Created a named location representing Nigeria.
5. Configured a location-based Conditional Access policy to block a designated test identity when the sign-in was identified as originating from the Nigeria named location.
6. Used VPN/TOR-based sign-in attempts and Entra sign-in / Identity Protection views as the stated test methods and validation sources.

The source notes identify the policies as enabled. This repository does not independently verify the current state of the source tenant.

## 2. Validation matrix

| ID | Test | Expected result | Evidence to retain | Status in portfolio copy |
|---|---|---|---|---|
| V-01 | Confirm test identities and licensing | Both test identities exist with required test licensing | Sanitised user and license screenshots | Source notes say completed; screenshot import pending |
| V-02 | Inspect user-risk policy configuration | Medium/high user risk; require password change | Policy configuration screenshot/export | Source notes say enabled; independent revalidation pending |
| V-03 | Generate or select a test user-risk event | Identity Protection records user risk | Risk detection record with timestamp and redacted identity | Source notes describe simulation; raw event export pending |
| V-04 | Evaluate user-risk policy | Password-change remediation is required | Sign-in details and user experience | Source notes report password-change prompt; evidence import pending |
| V-05 | Inspect sign-in-risk policy configuration | Medium/high sign-in risk; block access | Policy configuration screenshot/export | Source notes say enabled; independent revalidation pending |
| V-06 | Generate or select a sign-in-risk event | Identity Protection records sign-in risk | Risk detection record with timestamp | Source notes describe VPN/TOR testing; raw event export pending |
| V-07 | Evaluate sign-in-risk policy | Sign-in is blocked | Sign-in log with Conditional Access result | Source notes report blocked access; evidence import pending |
| V-08 | Inspect Nigeria named location | Named location contains intended country/IP configuration | Sanitised named-location screenshot/export | Source notes say configured; independent revalidation pending |
| V-09 | Inspect location policy assignment and condition | Only designated test identity is targeted; Nigeria is included | Policy configuration screenshot/export | Source notes say enabled; independent revalidation pending |
| V-10 | Test sign-in from an IP resolved to Nigeria | Scoped test identity is blocked | Sign-in log, source IP redacted or masked, CA evaluation details | Source notes report blocked sign-in; evidence import pending |

## 3. Validation procedure for a repeatable lab

1. Confirm the tenant is a dedicated test tenant and identify the test accounts.
2. Confirm the required Entra licensing and Identity Protection capabilities are available.
3. Review each policy's users, target resources, conditions, grant controls and state.
4. Use report-only mode first when repeating the exercise in a fresh tenant.
5. Generate controlled risk test events using supported Microsoft test capabilities or a documented test scenario. Do not assume VPN/TOR use automatically creates a specific risk level.
6. Open the Entra sign-in log record and inspect the **Conditional Access** tab for each applicable policy's evaluation.
7. Correlate sign-in events with Identity Protection risk detections.
8. For the location test, verify the IP geolocation/named-location match recorded by Entra; do not infer location solely from the VPN provider's advertised exit country.
9. Capture timestamped, sanitised evidence.
10. Restore test users and policies to the agreed lab baseline after testing.

## 4. Evidence quality requirements

For each test, retain:
- Timestamp and time zone.
- Policy name and policy state.
- Redacted user identity.
- Conditional Access evaluation result.
- Risk type and risk level, where applicable.
- Correlation/sign-in ID only if safe to publish; otherwise retain privately.
- Screenshot or export showing the relevant outcome.

Do not publish access tokens, session identifiers, full IP addresses, tenant IDs, user principal names or personal information.

## 5. Interpretation caveats

- A policy showing **On** proves configuration state in the captured view, not successful enforcement.
- A blocked sign-in alone does not prove which policy caused the block; inspect the Conditional Access evaluation.
- A VPN/TOR sign-in alone does not prove that Entra generated a medium/high risk event.
- A password-change prompt should be correlated with the user-risk policy evaluation, not assumed from a generic sign-in failure.
- A location policy scoped to one test user must not be represented as a tenant-wide restriction.
