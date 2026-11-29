# Azure Network Security and Segmentation Lab

**Scope:** Azure Firewall, user-defined routes, global VNet peering, Azure Private DNS, Application Security Groups and Network Security Groups.  
**Regions:** West Europe and North Europe.  
**Resource group:** RG1.  
**Record status:** Scenario and engineering runbook documented. Actual deployment status and per-control test evidence were not supplied; this repository entry does not claim a deployment or assessment pass.

## Executive summary

This project documents a multi-region Azure networking scenario focused on controlled outbound egress, private cross-region connectivity, private DNS and inbound workload segmentation. It records the design, implementation sequence, security decisions, validation plan and a material Azure platform constraint discovered in the requested ASG design.

The source material was a transcribed lab scenario and a guided implementation procedure. Screenshots, deployment outputs, effective routes, firewall logs and test results must be added from the actual environment before individual controls can be marked verified.

## Business objectives

- Force internet-bound traffic from VNet1/Subnet1-1 through Azure Firewall.
- Permit only TCP traffic to the approved service endpoint 131.107.3.210:9000 and deny other public destinations.
- Create a North Europe VNet/subnet for a future VM4 workload.
- Establish global peering between the new VNet and the existing West Europe VNet2.
- Enable automatic private DNS registration for new VNet hosts and resolve VM2 by FQDN.
- Group VM2 and VM3 in an ASG and evaluate the requested inbound allowlist for Subnet1-1.

## Existing and target environment

| Network | Region | Subnet/workloads |
|---|---|---|
| VNet1 | West Europe | Subnet1-1 / VM1 |
| VNet2 | West Europe | Subnet2-1 / VM2 and VM3 |
| VNet3 (new) | North Europe | Subnet3-1 / future VM4 |

VNet3 is assigned 10.3.1.0/24. The original VNet1/VNet2 address spaces and available range for AzureFirewallSubnet were not supplied and must be inspected before deployment.

## Target architecture

See the editable [Mermaid architecture diagram](diagrams/architecture.mmd).

1. VM1 sends internet-bound traffic through a default UDR to Azure Firewall in VNet1. The firewall permits the narrowly scoped TCP/9000 destination; other public destinations are denied by firewall rule processing.
2. VNet3 is globally peered with VNet2. The scenario does not request peering between VNet1 and VNet2.
3. VNet3 and VNet2 are linked to the contoso.com Private DNS zone. VNet3 has auto-registration enabled; VNet2 is linked for resolution. The vm2 A record points to VM2's current private IP.
4. VM2 and VM3 are intended members of an ASG. However, Azure does not support referencing an ASG populated by NICs in VNet2 from an NSG associated with VNet1. Peering does not remove this limitation.

## Resource/configuration inventory

| Resource | Proposed name | Required configuration |
|---|---|---|
| Firewall subnet | AzureFirewallSubnet | Dedicated subnet in VNet1; /26 or larger; non-overlapping |
| Public IP | FirewallPublicIP | Standard SKU, static IPv4, West Europe |
| Firewall | AzureFirewall1 | Standard SKU; VNet1; West Europe |
| Firewall network rule | Allow-RelecloudDataService | Source Subnet1-1; TCP; destination 131.107.3.210; port 9000 |
| Route table | RT-Subnet1 | 0.0.0.0/0 to firewall private IP |
| New VNet | VNet3 | North Europe; 10.3.1.0/24 |
| New subnet | Subnet3-1 | 10.3.1.0/24 |
| Peerings | VNet3-to-VNet2 and reciprocal | Global peering; virtual network access enabled |
| Private DNS zone | contoso.com | Existing zone to be inspected or created in RG1 |
| DNS links | Link-VNet3 / Link-VNet2 | VNet3 auto-registration enabled; VNet2 resolution-only |
| DNS record | vm2 | A record containing VM2 private IP |
| ASG | ASG-SQL-Servers | Intended membership: VM2 and VM3 NICs |
| NSG | NSG-Subnet1 | Inbound allowlist requirement; see limitation below |

Names are proposed documentation labels unless actual deployment evidence confirms the names used.

## Security design and critical platform constraint

### Firewall and routing

The UDR directs the default route from Subnet1-1 to the Azure Firewall private IP. The UDR steers traffic; the firewall enforces the allow/deny policy. The firewall subnet must be named exactly AzureFirewallSubnet and be at least /26. Do not associate the workload route table with the firewall subnet.

### Global peering

VNet3 and VNet2 require reciprocal peering objects in Connected state. Peering does not automatically configure DNS, NSGs, guest OS firewalls or application listeners.

### Private DNS

Both VNets need links to the private zone to resolve its records. Enable auto-registration on VNet3's link to satisfy the new-host registration requirement. Maintain the vm2 A record against VM2's actual private IP. DNS resolution does not prove network reachability.

### ASG cross-VNet limitation — requirement conflict

ASGs are scoped to a virtual network. An NSG rule can reference an ASG only when the ASG and the referencing NSG are in the same VNet. Here, VM2/VM3 are in VNet2, while the target NSG is associated with Subnet1-1 in VNet1. Global VNet peering does not make this cross-VNet ASG reference valid.

The exact requirement cannot be implemented as written. Do not mark it complete or claim that the cross-VNet ASG rule is supported.

Possible resolution, subject to task-owner approval:
- Use VM2/VM3 private IPs (or tightly controlled source prefixes) in a TCP/1433 allow rule on the VNet1 NSG, followed by an explicit deny rule. This is IP-based filtering, not ASG enforcement, and requires address lifecycle management.
- Redesign the workload placement/security boundary so the ASG and referencing NSG are in the same VNet, if acceptable.

NSGs include default inbound rules such as AllowVNetInBound. An allow rule alone does not restrict all other inbound traffic. Any explicit deny must account for management, health probes and required platform traffic.

## Implementation sequence

1. Inspect VNet1/VNet2 address spaces, subnet allocations and existing DNS resources.
2. Allocate a non-overlapping /26 or larger AzureFirewallSubnet range in VNet1.
3. Create a Standard static public IP and deploy Azure Firewall in VNet1.
4. Add the TCP/9000 network rule for the approved destination.
5. Create RT-Subnet1, route 0.0.0.0/0 to the firewall private IP and associate it only with Subnet1-1.
6. Create VNet3 in North Europe with 10.3.1.0/24.
7. Create reciprocal global peering between VNet3 and VNet2 and verify Connected.
8. Create or inspect contoso.com; link VNet3 with auto-registration and VNet2 for resolution only.
9. Create/verify vm2 A record using VM2's actual private IP.
10. Create the ASG and add VM2/VM3 NICs where permitted; document the cross-VNet rule blocker.
11. Apply only an approved alternative segmentation design.
12. Capture sanitized configuration and validation evidence.

See [implementation runbook](docs/implementation-runbook.md), [validation plan](docs/validation-and-testing.md), [threat model](docs/threat-model.md), [architecture decisions](docs/architecture-decisions.md) and [troubleshooting/lessons](docs/troubleshooting-and-lessons.md).

## Status and evidence integrity

- Scenario documentation: prepared from the supplied task transcription.
- Azure deployment: not independently verified in this repository update.
- Assessment outcome: not provided; no pass/fail claim is made.
- Per-test validation: pending actual lab evidence.
- ASG requirement: blocked by the cross-VNet platform constraint unless the requirement is redesigned or an accepted IP-based workaround is approved.

See [evidence register](evidence/README.md). Do not publish credentials, temporary access passes, tenant/subscription identifiers, user identifiers, customer data, lab public IPs or unsanitized screenshots.

## Microsoft references

- [Azure Firewall overview](https://learn.microsoft.com/azure/firewall/overview)
- [Azure Firewall rule processing](https://learn.microsoft.com/azure/firewall/rule-processing)
- [Azure Firewall deployment and subnet requirements](https://learn.microsoft.com/azure/firewall/tutorial-firewall-deploy-portal)
- [Manage route tables](https://learn.microsoft.com/azure/virtual-network/manage-route-table)
- [Virtual network peering overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Azure Private DNS overview](https://learn.microsoft.com/azure/dns/private-dns-overview)
- [Private DNS virtual network links](https://learn.microsoft.com/azure/dns/private-dns-virtual-network-links)
- [Private DNS auto-registration](https://learn.microsoft.com/azure/dns/private-dns-autoregistration)
- [Application Security Groups](https://learn.microsoft.com/azure/virtual-network/application-security-groups)
- [Network Security Groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
