# Microsoft Intune & Defender for Endpoint — Enterprise Endpoint Security Management

## Project overview

This project documents hands-on endpoint security engineering work using Microsoft Intune, Microsoft Defender for Endpoint, Microsoft Entra ID and Windows security controls.

The objective is to establish and validate a centrally managed Windows endpoint security baseline. The design brings device identity, endpoint configuration, threat protection, compliance evaluation and Conditional Access together to reduce endpoint risk and limit access from unmanaged or non-compliant devices.

**Project status:** Completed hands-on work documented retrospectively. This repository entry records the areas worked on; environment-specific screenshots, exported policy configurations and test artefacts should be added only where available and sanitised.

## Business problem

Organisations need consistent security controls across employee endpoints. Devices that are unmanaged, incorrectly configured, unencrypted or missing endpoint protection can expose corporate identities, applications and data.

A central endpoint management and protection approach helps the organisation:

- Establish device ownership, identity and administrative boundaries.
- Enrol and manage Windows endpoints centrally.
- Apply consistent endpoint protection and hardening policies.
- Detect, investigate and respond to endpoint threats.
- Evaluate device compliance before granting access to protected resources.
- Reduce the impact of malware, credential theft, unauthorised changes and compromised devices.

## Scope and technologies

| Area | Technology / control |
|---|---|
| Identity and device organisation | Microsoft Entra ID, device groups |
| Administrative access | Intune RBAC, least-privilege administration |
| Device management | Microsoft Intune, Windows enrollment |
| Endpoint detection and response | Microsoft Defender for Endpoint |
| Malware protection | Microsoft Defender Antivirus |
| Attack surface reduction | Defender ASR rules |
| Network protection | Microsoft Defender Firewall |
| Data-at-rest protection | BitLocker Drive Encryption |
| Device trust | Intune compliance policies |
| Access enforcement | Microsoft Entra Conditional Access |
| Investigation | Microsoft Defender portal, endpoint alerts and incident investigation |

## Architecture

The solution uses Entra ID as the identity and device directory, Intune as the endpoint management control plane, and Defender for Endpoint as the endpoint detection and response platform.

Typical control flow:

1. A Windows device is joined or registered with the organisation's Entra ID environment.
2. The device is enrolled into Intune and placed into the appropriate management scope.
3. Intune delivers configuration, compliance and endpoint security policies.
4. Defender for Endpoint provides endpoint protection, telemetry, detection and response capabilities.
5. Intune evaluates device compliance against the organisation's requirements.
6. Conditional Access uses the device's compliance state as an access signal for supported protected resources.
7. Security personnel investigate endpoint alerts and take appropriate containment or remediation actions.

> Architecture note: Exact tenant topology, licensing, enrollment method, policy assignments and integration settings depend on the implementation environment. No tenant-specific configuration is assumed in this generic project record.

## Implementation areas

### 1. Entra ID device groups and administrative RBAC

- Organised endpoint targeting through Entra ID device groups.
- Used administrative role separation to scope endpoint management responsibilities.
- Applied least-privilege principles to administrative access.
- Considered assignment scope and policy targeting to reduce unintended impact.

**Security rationale:** Group-based targeting and scoped administration reduce configuration sprawl and limit the number of administrators with broad control over endpoints.

### 2. Windows device enrollment into Intune

- Worked with Windows endpoint enrollment and device management.
- Considered enrollment state, device identity and management visibility.
- Used Intune as the central location for endpoint configuration and policy delivery.
- Considered enrollment and assignment prerequisites when troubleshooting policy deployment.

**Security rationale:** An endpoint cannot be consistently governed if it is outside the organisation's management plane.

### 3. Microsoft Defender for Endpoint onboarding

- Worked with onboarding Windows endpoints into Defender for Endpoint.
- Considered the relationship between endpoint onboarding, sensor health and security visibility.
- Used Defender capabilities for endpoint protection, detection and investigation.

**Security rationale:** Onboarding provides the endpoint telemetry and protection capabilities required for detection and response.

### 4. Microsoft Defender Antivirus

Worked with endpoint antivirus configuration, including policy-based management of:

- Real-time protection.
- Cloud-delivered protection.
- Protection against potentially unwanted applications.
- Antivirus scanning and protection settings.
- Tamper-protection considerations.

**Security rationale:** Centrally managed malware protection reduces reliance on inconsistent local endpoint settings.

### 5. Attack Surface Reduction (ASR)

Worked with ASR policy configuration to reduce common attack paths, including controls designed to restrict risky application and script behaviour.

ASR policy design requires consideration of:

- Rule selection and supported operating-system versions.
- Block, audit and warn modes.
- Business application compatibility.
- Policy conflicts and effective configuration.
- Controlled testing before broad enforcement.

**Security rationale:** ASR reduces exposure to techniques frequently used by malware, malicious documents and compromised applications.

### 6. Windows Defender Firewall

Worked with Windows Defender Firewall policy management, including:

- Firewall profile configuration.
- Inbound and outbound traffic control.
- Rule scope and application/service considerations.
- Consistent policy deployment through endpoint management.

**Security rationale:** Host-based firewall controls provide an additional enforcement layer even when devices move between corporate, home and public networks.

### 7. BitLocker disk encryption

Worked with BitLocker policy configuration and endpoint encryption considerations.

Key security areas include:

- Operating-system drive encryption.
- Encryption policy and recovery configuration.
- Recovery-key escrow and authorised recovery access.
- Encryption status and reporting.
- Hardware and operating-system prerequisites.

**Security rationale:** Full-volume encryption helps protect data at rest if a device is lost, stolen or accessed without authorisation.

### 8. Intune compliance policies

Worked with compliance policy configuration and device posture evaluation.

Relevant compliance signals include:

- Supported operating-system version.
- Encryption status.
- Secure configuration requirements.
- Antivirus and endpoint protection posture.
- Other organisation-defined device health requirements.

**Security rationale:** Compliance policies provide a measurable device trust signal that can be used by access-control policies.

### 9. Conditional Access integration

Worked with the relationship between Intune compliance and Microsoft Entra Conditional Access.

The intended access-control pattern is:

1. Define device compliance requirements in Intune.
2. Evaluate device compliance.
3. Configure Conditional Access to require a compliant device for selected protected resources.
4. Validate access from compliant and non-compliant device states.
5. Account for exclusions, emergency access, supported platforms and user impact.

**Security rationale:** Authentication alone does not establish endpoint trust. Access decisions should consider the security posture of the device requesting access.

### 10. Endpoint threat detection and investigation

Worked with Defender for Endpoint security visibility and investigation workflows, including:

- Reviewing endpoint security alerts and incidents.
- Examining affected devices and alert context.
- Reviewing available device and process evidence.
- Assessing incident severity and scope.
- Considering containment, investigation and remediation actions.
- Using endpoint telemetry to support threat hunting and incident analysis.

**Security rationale:** Preventive controls reduce attack likelihood, while detection and response controls help identify and contain activity that bypasses prevention.

## Security validation and testing

The following validation areas form the project's test record. Record actual observed results and attach sanitised evidence where available; do not treat a policy assignment or configuration screenshot alone as proof of enforcement.

| Test area | Validation objective | Evidence to retain |
|---|---|---|
| Policy deployment | Confirm the intended device receives its assigned configuration | Intune device configuration and deployment status |
| Compliance | Confirm compliant and non-compliant states are evaluated as expected | Device compliance report |
| Defender onboarding | Confirm endpoint appears with expected onboarding and sensor health status | Defender device inventory |
| Antivirus | Confirm effective protection settings | Endpoint security policy and device status |
| ASR | Validate selected rules in audit or enforcement mode | Policy status and relevant event evidence |
| Firewall | Confirm firewall profiles and intended rules are effective | Effective policy and firewall status |
| BitLocker | Confirm encryption state and recovery-key handling | Encryption status; never publish recovery keys |
| Conditional Access | Compare access behaviour for compliant and non-compliant device states | Sanitised sign-in and policy evaluation details |
| Threat investigation | Review a safe test alert or approved simulation | Alert/incident record and investigation notes |
| Remediation | Confirm the selected response action and post-remediation state | Sanitised action history and validation result |

### Safe simulation and response

Endpoint security testing should use approved, non-destructive test methods in a controlled environment. Do not deploy live malware or execute destructive payloads.

A suitable exercise is to use a recognised benign security test or approved simulation, observe the resulting Defender telemetry, investigate the alert, document the response decision and verify the endpoint's resulting state.

## Security design considerations

- **Least privilege:** Scope Intune administration and Entra roles to the responsibilities required.
- **Policy precedence:** Review overlapping configuration profiles, endpoint security policies and security baselines to identify conflicts.
- **Controlled rollout:** Use pilot groups before broad policy deployment, particularly for ASR and firewall enforcement.
- **Recovery planning:** Protect BitLocker recovery information and restrict access to authorised personnel.
- **Access resilience:** Maintain documented emergency-access procedures and carefully scoped Conditional Access exclusions.
- **Device lifecycle:** Define how lost, retired, replaced or compromised devices are handled.
- **Monitoring:** Review endpoint health, onboarding status, alert volume and policy deployment failures.
- **Evidence protection:** Sanitise device names, usernames, tenant identifiers, IP addresses and customer information before publication.

## Common operational issues to consider

| Issue | Investigation direction |
|---|---|
| Device not appearing in Intune | Check enrollment state, licensing, MDM scope and enrollment restrictions |
| Policy not applying | Review assignment scope, filters, device check-in and deployment status |
| Conflicting endpoint policies | Identify overlapping settings and review effective policy behaviour |
| Defender device missing or unhealthy | Review onboarding state, connectivity, sensor health and service prerequisites |
| ASR blocks a business workflow | Review event evidence, rule scope and application compatibility before changing enforcement |
| BitLocker not encrypting | Check hardware readiness, policy requirements, encryption status and recovery configuration |
| Conditional Access blocks access | Review sign-in logs, device identity, compliance state and policy evaluation |
| Unexpected firewall behaviour | Review active profiles, rule precedence, scope and effective configuration |

These are troubleshooting considerations, not claims that every issue occurred in the implementation.

## Project outcomes

The work covered the endpoint security lifecycle across identity, enrollment, configuration, protection, compliance, access enforcement and investigation.

The key engineering outcome is an understanding of how endpoint controls work together rather than as isolated settings:

- Entra ID establishes device identity and administrative boundaries.
- Intune manages endpoint configuration and compliance.
- Defender for Endpoint provides endpoint protection and detection capabilities.
- Windows security controls harden the operating system and protect data.
- Conditional Access uses device posture as an access decision signal.
- Investigation and response processes address threats that preventive controls do not stop.

## Limitations and evidence status

This document is a consolidated portfolio record, not a claim that every listed control was deployed in one production tenant or that every validation test produced a particular result.

Add implementation-specific evidence only when it is available and can be safely published. Where a control was configured but not independently validated, identify it as configured rather than validated. Do not publish customer data, secrets, BitLocker recovery keys, access tokens or identifiable endpoint information.

## References

- [Microsoft Intune documentation](https://learn.microsoft.com/mem/intune/)
- [Microsoft Intune endpoint security](https://learn.microsoft.com/mem/intune/protect/endpoint-security)
- [Microsoft Defender for Endpoint documentation](https://learn.microsoft.com/defender-endpoint/)
- [Attack Surface Reduction rules](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference)
- [Microsoft Defender Antivirus](https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-windows)
- [Windows Firewall documentation](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/)
- [BitLocker overview](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/)
- [Intune compliance policies](https://learn.microsoft.com/mem/intune/protect/device-compliance-get-started)
- [Conditional Access: Require compliant devices](https://learn.microsoft.com/entra/identity/conditional-access/policy-all-users-device-compliance)

---

**Portfolio domain:** Endpoint & Device Management · Microsoft Intune · Microsoft Defender for Endpoint · Entra ID · Windows Security · Zero Trust
