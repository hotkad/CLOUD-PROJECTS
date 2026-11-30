# Cloud Security Engineering Portfolio

A technical portfolio of hands-on cloud security, identity, infrastructure, monitoring and security operations work. The repository focuses primarily on Microsoft Azure and Microsoft security technologies, with supporting AWS and identity administration projects.

The projects document practical implementation decisions, security controls, deployment procedures, validation evidence, troubleshooting and known limitations. Completion status is stated per project; planned or partially validated work is not presented as production-ready implementation.

## Portfolio areas

- **Identity and Zero Trust:** Microsoft Entra ID, Conditional Access, Global Secure Access and Active Directory.
- **Cloud security posture and workload protection:** Microsoft Defender for Cloud, Defender XDR and AI workload security.
- **Network and data security:** Azure network segmentation, private connectivity, storage security and access control.
- **Monitoring and detection:** Azure Monitor, Log Analytics, Microsoft Sentinel, KQL and hybrid telemetry.
- **AWS foundations:** IAM, VPC networking, EC2, S3 and analytics exercises.

---

## Projects

### 1. Microsoft security engineering

| Project | Scope |
|---|---|
| [Microsoft Entra Global Secure Access — Zero Trust Network Access Lab](Projects/Microsoft-Entra-GSA-ZTNA-Lab) | Entra Private Access / Global Secure Access concepts, secure private application access, traffic profiles, client deployment considerations and Zero Trust access design. |
| [Microsoft Entra ID — Risk-Based and Location-Based Conditional Access](Projects/Microsoft-Entra-Conditional-Access-Risk-and-Location-Controls) | Conditional Access policy design using sign-in risk, user risk and named-location controls to strengthen identity-based access decisions. |
| [Microsoft Defender for Cloud — Contoso Security Hardening Lab](Projects/Microsoft-Defender-for-Cloud-Contoso-Lab) | Defender for Servers Plan 2, Just-in-Time VM access, Key Vault network restrictions and purge protection, SQL private endpoint approval, and Guest Configuration. |
| [Microsoft Defender XDR — Endpoint Detection, Investigation & Response Lab](Projects/Microsoft-Defender-XDR-Endpoint-Detection-Response-Lab) | Endpoint security configuration, alert investigation, incident response workflows and detection engineering with KQL. |
| [Microsoft Sentinel — Hybrid SIEM Implementation Lab](Projects/Microsoft-Sentinel-Hybrid-SIEM-Implementation) | Sentinel and Log Analytics deployment, Entra ID and Defender data connectors, AMA/DCR, Windows and Linux telemetry, KQL validation, hybrid forwarding and automation. Hybrid and automation modules retain their documented partial/in-progress status. |
| [Microsoft Foundry — AI Security Configuration Lab](Projects/Microsoft-Foundry-AI-Security-Configuration-Lab) | AI workload protection, Defender for Cloud plans, Foundry RBAC, diagnostic logging, Entra-authenticated storage connections and AI safety guardrails. **In progress:** custom blocklist creation and input/output filtering remain unverified. |

### 2. Azure monitoring and observability

| Project | Scope |
|---|---|
| [Azure Monitor — Centralized Observability and Alerting Lab](Projects/Azure-Monitor-Centralized-Observability-Lab) | Log Analytics workspace configuration, retention and ingestion controls, Azure Monitor Agent (AMA), Data Collection Rules (DCR), VM Insights, availability monitoring and metric alerts. The repository records implementation status and distinguishes intermediate configuration evidence from completed deployment validation. |

### 3. Azure infrastructure, network and data security

| Project | Scope |
|---|---|
| [Azure Storage Security Implementation](Projects/Azure-Storage-Security-Implementation) | Completed assessment covering GZRS resilience, customer-managed encryption, managed identity and container-scoped RBAC, Azure Files tiering, Blob lifecycle management and immutable retention, private endpoints and DNS, encryption scopes, object replication and storage network restrictions. |
| [Azure Network Security and Segmentation Lab](Projects/Azure-Network-Security-and-Segmentation-Lab) | Azure Firewall forced egress, user-defined routes, cross-region VNet peering, Private DNS, application security groups and network security groups. Includes requirements, threat model, architecture decisions, runbook and validation plan. Known platform constraints and unverified deployment items are documented. |

### 4. Active Directory and identity infrastructure

| Project | Scope |
|---|---|
| [Active Directory Domain Services — Paris Branch Office Deployment](Projects/Active-Directory-Paris-Branch-Deployment) | GUI-based additional domain controller deployment, AD Sites and Services topology, subnet mapping, FSMO role transfer, delegated OU administration, password policy, Active Directory Recycle Bin and Group Policy hardening. |

---

## Supporting projects and technical exercises

The following are retained as supporting internship and cloud-foundations deliverables. They complement the deeper implementation projects above and are grouped separately so they are not mistaken for equivalent enterprise security engagements.

### Identity and access administration

- [Implementing RBAC and PIM in Azure — project report](INTERNSHIP%20PROJECTS/Get2Cloud-Cohort-2-Project-Implementing-RBAC-and-PIM-in-Azure%20(1)%20-%20converted.pdf) — Azure role-based access control, privileged identity management and just-in-time privileged access concepts.

### AWS infrastructure, networking and analytics

- [AWS — Host a Website on Amazon S3](INTERNSHIP%20PROJECTS/legendary-aws-host-a-website-on-s3.pdf)
- [AWS — IAM Security](INTERNSHIP%20PROJECTS/legendary-aws-security-iam.pdf)
- [AWS — VPC Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-vpc.pdf)
- [AWS — EC2 Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-ec2.pdf)
- [AWS — Private Networking](INTERNSHIP%20PROJECTS/legendary-aws-networks-private.pdf)
- [AWS — Network Security](INTERNSHIP%20PROJECTS/legendary-aws-networks-security.pdf)
- [AWS — Network Connectivity](INTERNSHIP%20PROJECTS/legendary-aws-networks-connectivity.pdf)
- [AWS — Analytics with QuickSight](INTERNSHIP%20PROJECTS/legendary-aws-analytics-quicksight.pdf)

---

## Engineering and documentation standards

Projects are maintained as independent workstreams. Where applicable, each project includes:

1. Problem statement, scope and business or technical requirements.
2. Architecture diagrams and security design rationale.
3. Implementation runbooks and configuration details.
4. Validation procedures, test results and evidence references.
5. Threat considerations, limitations, troubleshooting and lessons learned.
6. Sanitisation of sensitive information before publication.

**Status and evidence discipline:** A configured resource is not automatically a validated control. Project documentation distinguishes completed, partially completed, planned and unverified work. Screenshots and examples are sanitised; credentials, tenant and subscription identifiers, public IP addresses and other sensitive environment details should not be published.

## Repository structure

- `Projects/` — detailed, standalone cloud security and infrastructure projects.
- `INTERNSHIP PROJECTS/` — supporting internship reports and AWS exercises.
- `README.md` — portfolio index and project navigation.

## Author

**Honesty Dogunro**  
Cloud Security Engineering | Microsoft Azure | Microsoft Security | Identity and Zero Trust | Infrastructure Security

