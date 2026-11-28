# Operational Lessons and Production Hardening

## Lessons from the lab design

### 1. User risk and sign-in risk are not interchangeable

The original exercise contains two distinct risk responses:
- User risk: require password change.
- Sign-in risk: block access.

Keeping these as separate policies makes their purpose, conditions and expected outcomes clearer. In operational reporting, identify which risk type triggered the decision.

### 2. A VPN/TOR test is not a guaranteed risk simulation

Risk detection is determined by Microsoft's risk engine and available telemetry. An anonymous IP or VPN may contribute to a risk assessment, but the connection method alone does not guarantee a medium/high risk result. Preserve the actual risk detection record and sign-in correlation when claiming a test passed.

### 3. Country-level blocking has operational limitations

Named locations are based on IP address information and geolocation. Mobile carrier egress, corporate proxies, VPNs, IPv6 and IP intelligence changes can lead to unexpected results. A country block can also disrupt travelling employees, support personnel and legitimate third parties.

### 4. Test scope must be explicit

The Nigeria policy in the source lab targets one designated test identity. This is a scoped demonstration, not a production country-blocking baseline.

## Production hardening checklist

- [ ] Validate licensing and prerequisites for risk-based Conditional Access.
- [ ] Define emergency access accounts, monitoring and recovery procedures.
- [ ] Use report-only mode and staged rollout.
- [ ] Review sign-in and Identity Protection detections after each policy change.
- [ ] Scope policies through security groups and documented ownership.
- [ ] Review service accounts, workload identities, automation and legacy authentication.
- [ ] Validate the password-change flow and supported authentication configuration.
- [ ] Define a help-desk process for false positives and account recovery.
- [ ] Treat named locations as contextual signals, not proof of physical location.
- [ ] Document exceptions with an owner, reason and expiry date.
- [ ] Alert on changes to Conditional Access policies and named locations.
- [ ] Periodically review policy effectiveness and sign-in outcomes.

## Suggested monitoring

Monitor:
- Risky users and risky sign-ins.
- Sign-ins blocked by Conditional Access.
- Repeated authentication failures and unfamiliar sign-in properties.
- Changes to Conditional Access policies and named locations.
- Exclusions and emergency access account activity.

Use Entra sign-in logs and Identity Protection risk information as the primary evidence sources. Export to a SIEM where the organisation's monitoring architecture requires central correlation and retention.

## Residual risks

Conditional Access is one layer of identity defence. It does not replace phishing-resistant MFA, endpoint protection, session/token protection, privileged access governance, secure application design, user lifecycle controls or incident response. A compromised session may require additional containment such as session revocation, credential reset and investigation of downstream activity.
