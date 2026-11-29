# Validation and Testing Plan

**Evidence status:** No live test outputs or screenshots were included with the scenario transcription. Tests remain pending until executed and recorded.

| Test ID | Control | Procedure | Expected result |
|---|---|---|---|
| AZNET-001 | Firewall deployment | Inspect firewall SKU, region, VNet and subnet | Standard firewall in West Europe/VNet1 |
| AZNET-002 | Firewall rule | Inspect network rule collection | TCP/9000 allowed only to 131.107.3.210 from Subnet1-1 |
| AZNET-003 | UDR | Inspect route and subnet association | 0.0.0.0/0 next hop Virtual appliance = firewall private IP; associated only to Subnet1-1 |
| AZNET-004 | Effective route | Inspect VM1 NIC effective routes | Default route uses firewall as next hop |
| AZNET-005 | Allowed egress | Test-NetConnection 131.107.3.210 -Port 9000 from VM1 | TCP succeeds if remote service is available |
| AZNET-006 | Denied egress | Test unrelated public destination/port from VM1 | Connection fails and firewall logs corroborate deny |
| AZNET-007 | VNet3 addressing | Inspect VNet3/subnet properties | North Europe; 10.3.1.0/24 |
| AZNET-008 | Global peering | Inspect peerings on both VNets | Both links Connected |
| AZNET-009 | Private DNS links | Inspect contoso.com links | VNet3 auto-registration on; VNet2 resolution-only |
| AZNET-010 | VM2 record | Inspect record set and VM2 NIC | vm2 A record equals VM2 private IP |
| AZNET-011 | DNS resolution | Resolve-DnsName vm2.contoso.com from VNet3 | Returns VM2 private IP |
| AZNET-012 | Auto-registration | Inspect new VM NIC and zone record | VM record automatically appears |
| AZNET-013 | ASG membership | Inspect VM2/VM3 NIC membership | Both appear in ASG-SQL-Servers |
| AZNET-014 | Cross-VNet ASG limitation | Validate/document platform constraint | Cross-VNet ASG reference is not supported |
| AZNET-015 | Inbound filtering | Inspect effective rules / IP Flow Verify | Approved source design to TCP/1433 only; other inbound denied as approved |

## Useful PowerShell checks

~~~powershell
Resolve-DnsName vm2.contoso.com
nslookup vm2.contoso.com
Test-NetConnection vm2.contoso.com -Port 1433
Test-NetConnection 131.107.3.210 -Port 9000
~~~

Replace placeholders only with actual lab values. Do not publish private/public IPs, tenant identifiers or user identifiers from a customer/lab tenant.

For every test record the test ID, date/time/timezone, source, destination, protocol/port, command or portal blade, expected result, actual result, pass/fail/blocked/not run, evidence filename and dependencies.

A failed connection alone does not prove Azure Firewall or an NSG denied it. Correlate effective routes, firewall logs, NSG diagnostics and guest OS/application state.
