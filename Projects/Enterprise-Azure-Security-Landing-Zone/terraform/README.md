# Terraform implementation

This directory contains the Terraform implementation for the Enterprise Azure Security Landing Zone.

## Implementation rules

- Pin Terraform and provider versions; upgrades are deliberate changes.
- Use separate environment configuration and reusable modules.
- Keep credentials, secrets, local state and plan files out of Git.
- Use a protected remote backend when supported and configured; do not assume a storage backend exists.
- Review `terraform fmt`, `terraform validate` and `terraform plan` before applying.
- Do not treat a successful apply as proof of security control effectiveness.
- Use explicit cost gates for Azure Firewall, Log Analytics ingestion, Defender paid plans and Sentinel.
- Validate each resource independently with Azure CLI or PowerShell.

## Planned module boundaries

| Module | Responsibility |
|---|---|
| governance | Tags, policy definitions/assignments and guardrails |
| identity | Managed identities and scoped RBAC assignments |
| networking | Hub/spoke VNets, subnets, NSGs, peering and route tables |
| firewall | Azure Firewall and policy; deployed only after cost and permission checks |
| private-endpoints | Private endpoints, DNS zones and VNet links |
| key-vault | Vault configuration, RBAC, network controls and diagnostics |
| monitoring | Log Analytics, diagnostic settings and Azure Monitor |
| defender | Defender for Cloud configuration where subscription and plan allow |
| sentinel | Sentinel enablement, connectors and analytics configuration |

## Environment layout

The first environment will be `environments/lab`. Module implementation will follow the gap register and existing lab reuse map. No module is considered complete until deployment and independent validation evidence are committed.

## Local workflow

```powershell
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

Only apply after reviewing the plan, checking the subscription and confirming the cost gate for all billable resources.

Do not commit `terraform.tfstate`, `terraform.tfstate.backup`, `.terraform/`, `*.tfplan`, `*.tfvars` containing secrets, or credentials.
