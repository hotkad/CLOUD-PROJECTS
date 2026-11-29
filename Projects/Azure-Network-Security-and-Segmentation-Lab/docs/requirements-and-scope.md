# Requirements and Scope

| ID | Requirement | Acceptance condition |
|---|---|---|
| NET-01 | Control outbound access from VNet1/Subnet1-1 | Default route points to Azure Firewall; only approved TCP/9000 destination allowed |
| NET-02 | Deploy firewall | Firewall in West Europe/VNet1 with dedicated AzureFirewallSubnet and public IP |
| NET-03 | Support future VM4 in North Europe | New VNet/subnet uses 10.3.1.0/24 |
| NET-04 | Cross-region private connectivity | VNet3 and VNet2 have reciprocal peering in Connected state |
| DNS-01 | Automatically register new-subnet VMs | VNet3 link to contoso.com has auto-registration enabled |
| DNS-02 | Resolve VM2 from new subnet | VNet3 resolves vm2.contoso.com to VM2 private IP |
| SEC-01 | Group VM2 and VM3 in an ASG | Their NICs are members of ASG-SQL-Servers |
| SEC-02 | Allow only ASG members to Subnet1-1 on TCP/1433 | Not directly achievable as stated: ASG and NSG are in different VNets |

## Assumptions to confirm

- VNet1 and VNet2 address spaces do not overlap.
- The chosen AzureFirewallSubnet range is unused and inside VNet1.
- Azure Firewall Standard and its required public IP are available in the lab subscription.
- VM2's private IP is stable or its DNS record is updated when it changes.
- A VM exists in VNet3 before auto-registration and guest connectivity tests can be performed.
- The third-party endpoint is online and listening on TCP/9000 during testing.

## Constraints

- All new resources must be in RG1.
- Existing resources should not be changed unless required.
- Use defaults unless a requirement requires a change.
- VNet3 is North Europe; VNet2 remains West Europe.
- ASG references are constrained to one VNet. The cross-VNet ASG requirement needs clarification or redesign.

## Out of scope

VM4 deployment, App1 deployment, production hub-and-spoke redesign, on-premises connectivity and any claim of completed assessment/testing.
