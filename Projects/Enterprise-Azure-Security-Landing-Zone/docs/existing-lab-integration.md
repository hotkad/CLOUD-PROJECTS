# Existing Lab Integration Map

This landing zone is an integration and architecture exercise, not a repetition of completed labs. The links below identify existing work that can supply implementation patterns, validation approaches and evidence.

| Landing zone capability | Existing project | Reuse in this project | Additional work required |
|---|---|---|---|
| Entra identity and access design | [Conditional Access](../../Microsoft-Entra-Conditional-Access-Risk-and-Location-Controls), [GSA](../../Microsoft-Entra-GSA-ZTNA-Lab) | Identity-centric access, policy design, Zero Trust concepts | Define landing-zone RBAC scopes, role assignments and workload identity boundaries |
| RBAC and privileged access | [RBAC/PIM internship project](../../../INTERNSHIP%20PROJECTS/Get2Cloud-Cohort-2-Project-Implementing-RBAC-and-PIM-in-Azure%20(1)%20-%20converted.pdf), [Secure Cloud Architecture](https://github.com/hotkad/Secure-Cloud-Architecture) | Existing RBAC/PIM knowledge and design | Terraform-managed role assignments and least-privilege validation |
| Managed identities | [Azure Storage Security](../../Azure-Storage-Security-Implementation), [Secure Cloud Architecture](https://github.com/hotkad/Secure-Cloud-Architecture) | Identity-based access patterns | Workload identity deployment and proof that secrets are not embedded |
| Hub-spoke, NSGs and routing | [Azure Network Security and Segmentation](../../Azure-Network-Security-and-Segmentation-Lab) | VNet, subnet, NSG, routing, peering and firewall design experience | Terraform composition, route-path validation and centralised policy |
| Azure Firewall | [Azure Network Security and Segmentation](../../Azure-Network-Security-and-Segmentation-Lab) | Firewall and forced-egress lab patterns | Verify current deployment evidence, rules, routes, effective paths and cost |
| Private Endpoints and Private DNS | [Azure Storage Security](../../Azure-Storage-Security-Implementation), [Azure Network Security](../../Azure-Network-Security-and-Segmentation-Lab) | Private connectivity and DNS patterns | Cross-service DNS integration and end-to-end name-resolution tests |
| Key Vault | [Defender for Cloud hardening](../../Microsoft-Defender-for-Cloud-Contoso-Lab), [Secure Cloud Architecture](https://github.com/hotkad/Secure-Cloud-Architecture) | Vault hardening, network restrictions, purge protection and secret access patterns | Terraform module, RBAC mode, diagnostics and managed identity access test |
| Defender for Cloud | [Defender for Cloud hardening](../../Microsoft-Defender-for-Cloud-Contoso-Lab) | Defender posture, JIT, recommendations and workload protection | Landing-zone scope, plan/licence review and evidence of recommendations |
| Azure Policy | Existing governance and RBAC work; subscription policy constraints | Understand policy-driven restrictions and governance | Build policy assignments/initiatives where permitted and test deny/audit effects |
| Log Analytics and Azure Monitor | [Azure Monitor](../../Azure-Monitor-Centralized-Observability-Lab) | Workspace, AMA/DCR, retention and alerting patterns | Standardise diagnostic settings and validate resource-to-workspace flow |
| Sentinel | [Hybrid SIEM](../../Microsoft-Sentinel-Hybrid-SIEM-Implementation) | Workspace, connectors, KQL and incident investigation | Integrate landing-zone telemetry and test analytics/incident workflow |
| Endpoint security | [Intune and Defender for Endpoint](../../Microsoft-Intune-Endpoint-Security-Management), [Defender XDR](../../Microsoft-Defender-XDR-Endpoint-Detection-Response-Lab) | Endpoint baseline and investigation patterns | Treat as a connected workload security plane, not duplicate endpoint deployment |
| Threat modelling | [Secure Cloud Architecture](https://github.com/hotkad/Secure-Cloud-Architecture) | Existing threat model and trust-boundary thinking | Extend STRIDE across the full landing-zone control and data planes |

## Evidence reuse rules

- Existing screenshots and reports may be linked as evidence of the earlier lab only.
- Do not copy an old screenshot into this project and imply that it proves a new Terraform deployment.
- Reuse implementation knowledge and patterns, but independently validate the integrated architecture.
- Where the earlier project records a limitation or incomplete state, preserve that qualification.
- Mark every capability as **reused design**, **deployed in this project**, **validated in this project**, or **not deployed / constrained**.

## Integration questions to close

1. Which subscription and tenant scopes can the current identity administer?
2. Which Terraform resources are allowed by inherited Azure Policy?
3. Can the lab subscription deploy Azure Firewall and Private Endpoints in the selected region?
4. Which diagnostic categories are supported by each resource type?
5. Is Sentinel enabled and billable in the intended workspace?
6. Can role assignments be created, or is a separate privileged identity required?
