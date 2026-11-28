# Architecture and Security Design

## 1. Business problem

Cloud identities are a high-value attack target. Password compromise, credential stuffing, token theft and anomalous authentication can provide attackers with access to Microsoft 365 and other cloud applications. Organisations may also apply location-aware access restrictions where there is a justified business or regulatory requirement.

This lab demonstrates how Microsoft Entra Conditional Access can evaluate identity risk, sign-in risk and named-location context before granting access.

## 2. Logical architecture

```mermaid
flowchart TD
    U1[Dedicated test identity A] --> AUTH[Microsoft Entra authentication]
    U2[Dedicated test identity B] --> AUTH
    AUTH --> SIGNALS[Identity Protection and sign-in context]
    SIGNALS --> CA[Conditional Access evaluation]
    CA --> UR[User risk: medium/high]
    CA --> SR[Sign-in risk: medium/high]
    CA --> LOC[Named location: Nigeria]
    UR -->|Require password change| OUT1[Remediation challenge]
    SR -->|Block| OUT2[Access denied]
    LOC -->|Block for scoped test user| OUT3[Access denied]
    AUTH --> LOGS[Sign-in logs and risk detections]
    CA --> LOGS
```

The diagram is a logical representation of the lab design, not an export of a live tenant configuration.

## 3. Trust boundaries and security signals

- **Identity boundary:** Test identities are isolated from production users.
- **Authentication boundary:** Entra ID processes the authentication attempt and associated context.
- **Risk signal boundary:** Identity Protection evaluates user and sign-in risk using available Microsoft signals.
- **Policy decision boundary:** Conditional Access combines assignments, target resources, conditions and grant controls.
- **Evidence boundary:** Sign-in logs, risk detections and Conditional Access details provide the basis for validation.

## 4. Design decisions

| Decision | Rationale | Trade-off / risk |
|---|---|---|
| Separate user-risk and sign-in-risk policies | They represent different risk scopes and require different responses | More policies to maintain and test |
| Password change for medium/high user risk | Provides a remediation path for a potentially compromised identity | May disrupt users and depends on supported authentication/password configuration |
| Block medium/high sign-in risk | Denies an individual risky authentication attempt | Can block legitimate users if risk is misclassified |
| Named location for Nigeria | Demonstrates location-aware access decisions | IP geolocation is imperfect and VPN/proxy routing can affect results |
| Dedicated test users | Limits impact and makes outcomes easier to observe | Test behaviour may not represent all production identity types |
| All cloud apps in the recorded policy scope | Makes the lab outcome easy to observe | Broad scope requires careful exclusions and staged rollout in production |

## 5. Threat model

| Threat | Relevant control | Residual risk |
|---|---|---|
| Stolen credentials | User-risk remediation and sign-in-risk block | Risk engines may not identify every compromised session |
| Credential stuffing / anonymous infrastructure | Sign-in risk evaluation | A VPN/TOR connection does not guarantee risk detection |
| Account takeover | Password-change remediation and monitoring | Existing sessions/tokens may require separate revocation and response |
| Access from restricted geography | Named-location policy | IP geolocation can be inaccurate or bypassed through routing infrastructure |
| Policy misconfiguration | Report-only testing, staged rollout, sign-in log review | Incorrect exclusions or assignments can weaken enforcement |
| Emergency access lockout | Protected emergency access design and documented recovery | Poorly maintained emergency accounts can become an attack path |

## 6. Operational safeguards

- Maintain at least two appropriately secured emergency access accounts, excluded from policies only where required by the emergency access design and monitored with high-priority alerts.
- Avoid applying location blocks as a substitute for strong authentication, device compliance, session controls or risk-based evaluation.
- Do not assume country-level blocking is a reliable standalone security boundary.
- Review policy impact using report-only mode and sign-in logs before enabling broadly.
- Keep policy scope, exceptions and ownership documented.
- Revalidate after changes to authentication methods, licensing, named locations or network egress.

## 7. Limitations

This lab is a test-tenant exercise. It does not establish that every risky sign-in will be detected, that IP geolocation is always accurate, or that the policies are suitable for production without further design and testing. The diagram is authored documentation and should not be represented as a live exported architecture.
