# CLOUD-PROJECTS

A practical engineering portfolio covering cloud security architecture, Microsoft security services, identity and access management, Azure infrastructure, network security, monitoring, SIEM engineering and foundational AWS implementations.

The repository is organised around independently documented projects. Each project has its own scope, implementation notes, architecture decisions, validation evidence and known limitations. Implementation status is stated explicitly; planned or partially validated controls are not presented as completed deployments.

## Portfolio at a glance

| Domain | Focus areas |
|---|---|
| Identity and Zero Trust | Microsoft Entra ID, Global Secure Access, Conditional Access, RBAC, PIM, Active Directory |
| Cloud security posture | Microsoft Defender for Cloud, CSPM, workload protection, Key Vault and storage security |
| Detection and response | Microsoft Defender XDR, Microsoft Sentinel, KQL, endpoint investigation, SIEM |
| Azure infrastructure | Storage security, network segmentation, private endpoints, private DNS, firewall and routing |
| Monitoring and observability | Azure Monitor, Log Analytics, Azure Monitor Agent, Data Collection Rules, alerting |
| AI security | Microsoft Foundry security configuration, AI workload protection and content safety controls |
| AWS foundations | IAM, VPC networking, EC2, S3 static website hosting and QuickSight analytics |

## Projects

### 1. Microsoft security engineering

- [Microsoft Entra Global Secure Access — Zero Trust Network Access Lab](Projects/Microsoft-Entra-GSA-ZTNA-Lab) — explores identity-centric private access, Zero Trust network access, client deployment considerations, application access and policy validation.
- [Microsoft Entra ID — Risk-Based and Location-Based Conditional Access](Projects/Microsoft-Entra-Conditional-Access-Risk-and-Location-Controls) — Conditional Access design using sign-in risk, user risk and named-location controls to strengthen identity protection.
- [Microsoft Defender for Cloud — Contoso Security Hardening Lab](Projects/Microsoft-Defender-for-Cloud-Contoso-Lab) — Defender for Servers Plan 2, Just-in-Time VM access, Key Vault network restrictions and purge protection, SQL private endpoint configuration, and Guest Configuration. The project records validation outcomes and outstanding posture checks.
- [Microsoft Defender XDR — Endpoint Detection, Investigation & Response Lab](Projects/Microsoft-Defender-XDR-Endpoint-Detection-Response-Lab) — endpoint security operations, detection engineering, investigation workflows, response actions and KQL-based hunting.
- [Microsoft Sentinel — Hybrid SIEM Implementation Lab](Projects/Microsoft-Sentinel-Hybrid-SIEM-Implementation) — Log Analytics, Sentinel data connectors, AMA/DCR, Windows and Linux telemetry, KQL validation, hybrid log-forwarding design, analytics and automation. Hybrid forwarding and some automation tasks remain explicitly identified as in progress or partially complete.
- [Microsoft Foundry — AI Security Configuration Lab](Projects/Microsoft-Foundry-AI-Security-Configuration-Lab) — AI workload protection, Defender for Cloud controls, Foundry RBAC, diagnostic logging, Entra-authenticated storage connections and AI safety guardrails. The custom restricted-term blocklist requirement remains unverified and is documented as an outstanding issue.

- [Microsoft Intune & Defender for Endpoint — Enterprise Endpoint Security Management](Projects/Microsoft-Intune-Endpoint-Security-Management) — documents Windows enrollment, Entra ID device groups and RBAC, Defender onboarding, Antivirus, ASR, Windows Firewall, BitLocker, compliance, Conditional Access integration, endpoint investigation and security validation.

### 2. Azure infrastructure, storage and network security

- [Azure Storage Security Implementation](Projects/Azure-Storage-Security-Implementation) — completed and passed assessment covering GZRS resilience, customer-managed encryption, managed identity and container-scoped RBAC, Azure Files tiering, Blob lifecycle management and immutable retention, private endpoints and DNS, encryption scopes, object replication and storage network restrictions.
- [Azure Network Security and Segmentation Lab](Projects/Azure-Network-Security-and-Segmentation-Lab) — Azure Firewall forced egress, user-defined routes, cross-region VNet peering, Azure Private DNS, application security groups and network security groups. Includes an implementation runbook, threat model, architecture decisions and validation plan; the cross-VNet ASG limitation and deployment-verification boundaries are documented.

### 3. Azure monitoring and observability

- [Azure Monitor — Centralized Observability and Alerting Lab](Projects/Azure-Monitor-Centralized-Observability-Lab) — workspace-based monitoring, Log Analytics retention and ingestion controls, Azure Monitor Agent and Data Collection Rules, VM Insights, availability monitoring and metric alerts. Implementation status and evidence are tracked; intermediate configuration screenshots are not treated as proof of completed deployment.

### 4. Active Directory and identity infrastructure

- [Active Directory Domain Services — Paris Branch Office Deployment](Projects/Active-Directory-Paris-Branch-Deployment) — GUI-based deployment of an additional domain controller, AD Sites and Services topology, subnet mapping, FSMO role transfer, delegated OU administration, password policy, Active Directory Recycle Bin and Group Policy hardening.

### 5. Internship and foundational cloud projects

The following earlier hands-on exercises are retained separately from the more extensively documented engineering projects.

- [Implementing RBAC and PIM in Azure](INTERNSHIP%20PROJECTS/Get2Cloud-Cohort-2-Project-Implementing-RBAC-and-PIM-in-Azure%20(1)%20-%20converted.pdf) — role-based access control, privileged identity management and privileged-access governance.
- [AWS — Host a Website on Amazon S3](INTERNSHIP%20PROJECTS/legendary-aws-host-a-website-on-s3.pdf) — foundational static website hosting using Amazon S3.
- [AWS — IAM Security](INTERNSHIP%20PROJECTS/legendary-aws-security-iam.pdf) — foundational AWS identity and access management.
- [AWS — VPC Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-vpc.pdf) — virtual private cloud networking fundamentals.
- [AWS — Network Connectivity](INTERNSHIP%20PROJECTS/legendary-aws-networks-connectivity.pdf) — foundational network connectivity concepts and configuration.
- [AWS — EC2 Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-ec2.pdf) — EC2 and network configuration exercises.
- [AWS — Private Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-private.pdf) — private network design and connectivity.
- [AWS — Network Security](INTERNSHIP%20PROJECTS/legendary-aws-networks-security.pdf) — foundational AWS network security controls.
- [AWS — Analytics with QuickSight](INTERNSHIP%20PROJECTS/legendary-aws-analytics-quicksight.pdf) — introductory analytics and visualisation using Amazon QuickSight.

### Enterprise architecture integration

- [Enterprise Azure Security Landing Zone — Terraform](Projects/Enterprise-Azure-Security-Landing-Zone) — an integration project that brings the repository's existing Entra ID, RBAC, managed identity, hub-spoke networking, NSG/firewall, Private Endpoint/DNS, Key Vault, Defender for Cloud, Azure Policy, Log Analytics and Sentinel work into one governed architecture. It reuses existing lab evidence and focuses new implementation on Terraform orchestration, integration testing, security validation, threat modelling, cost controls and documented gaps. Prior lab work is not represented as a new landing-zone deployment.

## Engineering approach

Projects are documented, where applicable, using a consistent engineering structure:

1. **Problem statement and requirements** — business context, objectives, scope and assumptions.
2. **Architecture** — logical design, trust boundaries, network flows and component relationships.
3. **Security design** — identity, least privilege, segmentation, encryption, logging and control rationale.
4. **Implementation** — ordered configuration steps, scripts and relevant platform settings.
5. **Validation** — configuration checks, test cases, expected results and observed outcomes.
6. **Evidence** — sanitised screenshots, diagrams, logs and supporting implementation artefacts.
7. **Limitations and remediation** — blockers, platform constraints, deviations, lessons learned and recommended next steps.

Not every legacy exercise has the same documentation depth. The repository distinguishes foundational exercises from projects with fuller architecture, implementation and validation records.

## Security and evidence handling

- Tenant IDs, subscription IDs, public IP addresses, credentials, access tokens, personal information and customer-specific identifiers must be removed or sanitised before publication.
- Screenshots are supporting evidence, not a substitute for a successful configuration or functional test.
- Assessment completion is distinguished from production readiness.
- Known deployment gaps, service limitations and incomplete validation are disclosed in the relevant project documentation.
- No customer confidential information or production secrets should be committed to this repository.

## Professional focus

Cloud Security Engineering · Microsoft Azure · Microsoft Entra ID · Zero Trust · Microsoft Defender · Microsoft Sentinel · SIEM · IAM/PIM · Network Security · Infrastructure Security · AI Security · AWS

---

**Repository:** [github.com/hotkad/Cloud-Projects](https://github.com/hotkad/Cloud-Projects)
