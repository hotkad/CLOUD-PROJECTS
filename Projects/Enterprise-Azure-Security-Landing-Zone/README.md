# Enterprise Azure Security Landing Zone

An enterprise-oriented Azure security architecture project that integrates and extends existing hands-on Microsoft cloud security labs into a coherent landing zone design.

The purpose is to demonstrate the ability to design, deploy, govern, secure, monitor, validate and troubleshoot Azure infrastructure using Terraform and Microsoft security services.

> **Project status:** Architecture and portfolio integration initiated. Existing capabilities are referenced as prior lab work. A capability is not labelled as deployed in this landing zone unless it is independently deployed and validated in this project. Deployment evidence and gaps will be recorded as implementation progresses.

## Objectives

- Establish a governed Azure foundation using Azure Policy and least-privilege RBAC.
- Design a hub-and-spoke network with controlled ingress, egress and workload segmentation.
- Use managed identities instead of embedded credentials wherever supported.
- Protect PaaS services through Private Endpoints and Private DNS.
- Secure secrets with Azure Key Vault.
- Integrate Defender for Cloud, Log Analytics and Microsoft Sentinel.
- Implement infrastructure as code with reusable Terraform modules.
- Test preventive, detective and corrective controls using controlled security exercises.
- Document subscription constraints, cost decisions, deployment outcomes and residual risks.

## Architecture scope

| Domain | Target capabilities |
|---|---|
| Identity and access | Microsoft Entra ID, Azure RBAC, managed identities, privileged access design |
| Governance | Azure Policy, resource tagging, allowed locations/SKUs, deployment guardrails |
| Network | Hub-and-spoke VNets, subnet segmentation, NSGs, route tables, Azure Firewall |
| Private connectivity | Private Endpoints, Private DNS zones and VNet links |
| Secrets | Key Vault, RBAC authorization, network restrictions, diagnostic settings |
| Security posture | Defender for Cloud recommendations and workload protection where licensed |
| Monitoring | Log Analytics, diagnostic settings, Azure Monitor |
| SIEM | Microsoft Sentinel workspace integration, analytics and incident investigation |
| Automation | Terraform modules, PowerShell validation, Azure CLI checks |
| Assurance | Threat model, attack scenarios, control tests, remediation and evidence |

## Existing labs reused as project inputs

This project deliberately builds on work already documented in this repository:

- [Microsoft Entra Global Secure Access — Zero Trust Network Access](../Microsoft-Entra-GSA-ZTNA-Lab)
- [Microsoft Entra Conditional Access — Risk and Location Controls](../Microsoft-Entra-Conditional-Access-Risk-and-Location-Controls)
- [Microsoft Defender for Cloud — Contoso Security Hardening](../Microsoft-Defender-for-Cloud-Contoso-Lab)
- [Microsoft Defender XDR — Endpoint Detection and Response](../Microsoft-Defender-XDR-Endpoint-Detection-Response-Lab)
- [Microsoft Sentinel — Hybrid SIEM Implementation](../Microsoft-Sentinel-Hybrid-SIEM-Implementation)
- [Microsoft Intune & Defender for Endpoint — Enterprise Endpoint Security](../Microsoft-Intune-Endpoint-Security-Management)
- [Azure Storage Security Implementation](../Azure-Storage-Security-Implementation)
- [Azure Network Security and Segmentation](../Azure-Network-Security-and-Segmentation-Lab)
- [Azure Monitor — Centralized Observability and Alerting](../Azure-Monitor-Centralized-Observability-Lab)
- [Active Directory — Paris Branch Office Deployment](../Active-Directory-Paris-Branch-Deployment)
- [Secure Cloud Architecture](https://github.com/hotkad/Secure-Cloud-Architecture)

See [existing lab integration](docs/existing-lab-integration.md) for the mapping and reuse boundaries.

## Terraform structure

The intended structure is modular and environment-specific:

```text
terraform/
├── bootstrap/
├── environments/
│   └── lab/
│       ├── main.tf
│       ├── providers.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── terraform.tfvars.example
└── modules/
    ├── governance/
    ├── identity/
    ├── networking/
    ├── firewall/
    ├── private-endpoints/
    ├── key-vault/
    ├── monitoring/
    ├── defender/
    └── sentinel/
```

Modules will be implemented and validated incrementally. See [Terraform implementation notes](terraform/README.md).

## Subscription and cost constraints

The lab subscription has previously enforced restrictions including:

- Managed disks limited to 128 GB.
- Premium managed disks disallowed.
- Standard_LRS or Standard_RAGRS storage redundancy requirements.
- Potential RBAC, provider-registration, region and resource-type restrictions.

These are historical observations and must be rechecked before each deployment. The project will not assume that a resource is permitted merely because it exists in the target architecture.

Azure Firewall, Private Endpoints, Defender paid plans, Log Analytics ingestion and Sentinel can incur charges. Expensive components are gated behind pre-deployment permission, quota and cost checks. Where a component cannot be deployed, the limitation will be disclosed rather than represented as a successful implementation.

## Threat modelling

The project uses STRIDE to organise threats across identity, network, workload, data and monitoring boundaries.

Planned scenarios include:

1. Public network exposure of a storage service.
2. Unauthorized Key Vault access.
3. Excessive permissions assigned to a workload identity.
4. Overly permissive NSG rules.
5. Unintended routing that bypasses inspection.
6. Unmonitored control-plane changes.
7. Detection and investigation of suspicious activity.
8. Remediation and re-validation of each introduced weakness.

Only controlled tests in resources owned by this lab will be performed.

## Evidence and validation standard

Each implemented capability must have:

1. Design rationale and relevant architecture decision.
2. Terraform configuration and reviewed plan.
3. Deployment result.
4. Independent Azure CLI or PowerShell validation.
5. Security test with expected and observed results.
6. Sanitised evidence (screenshots, logs, query output or test report).
7. Known limitations and remediation notes.

Terraform apply success alone is not proof that a security control works.

## Implementation status

| Workstream | Status |
|---|---|
| Existing lab inventory and reuse mapping | Documented |
| Architecture and trust boundaries | To be baselined |
| Subscription preflight and cost gates | Pending |
| Terraform foundation and state strategy | Pending |
| Governance and identity modules | Pending |
| Hub-and-spoke and network controls | Pending |
| Private connectivity and Key Vault | Pending |
| Defender, Log Analytics and Sentinel integration | Pending |
| Security exercises and evidence | Pending |

Status will be updated only when implementation evidence supports the change.

## Security hygiene

Never commit credentials, access tokens, Terraform state, private keys, unredacted tenant/subscription identifiers, customer data or production configuration. Use example variable files and sanitised evidence. Keep remote state in a protected backend when the subscription and access model support it; do not commit local state.

## References

- [Azure landing zone design principles](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- [Azure hub-spoke network topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke)
- [Azure Well-Architected Framework — Security](https://learn.microsoft.com/azure/well-architected/security/)
- [Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/overview)
- [Terraform AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
