# Troubleshooting and Lessons Learned

## Azure Firewall

| Symptom | Likely cause | Checks |
|---|---|---|
| Deployment fails | Incorrect/missing AzureFirewallSubnet, unsupported size, overlap or SKU/region issue | Exact subnet name, /26 minimum, free address range and supported SKU |
| Allowed TCP connection fails | Wrong source prefix, destination, port, protocol, rule priority or remote service unavailable | Firewall policy/rules, logs, IP test and remote service state |
| Other internet traffic succeeds | UDR not associated, wrong next hop or overly permissive firewall rule | VM1 effective routes, rule priorities and logs |
| Traffic bypasses firewall | More-specific route or incorrect UDR association | Effective routes and route propagation |

## VNet peering

- Confirm address spaces do not overlap.
- Confirm reciprocal peering exists and both sides show Connected.
- Confirm virtual network access is enabled.
- Check NSGs, guest firewalls and service listeners independently.
- Peering is not transitive and does not automatically provide DNS resolution.

## Private DNS

- Confirm zone name is exactly contoso.com.
- Confirm VNet3 and VNet2 links exist.
- Confirm auto-registration is enabled on the VNet3 link.
- Confirm vm2 A record contains VM2's current private IP.
- Query from a VM using Azure-provided DNS or the intended resolver path.
- Compare stale records with the VM NIC and correct the record lifecycle.

## ASG / NSG

- ASG membership is assigned to NICs, not directly to VM resource objects.
- An ASG reference in an NSG rule must be valid within the same VNet scope.
- VNet peering does not make a cross-VNet ASG reference valid.
- If an approved IP workaround is used, maintain the source IP inventory and update rules when VM addresses change.
- Review default NSG rules. AllowVNetInBound can permit more traffic than intended; an explicit deny may be required, but can also block operational traffic.

## Lessons learned

1. Routing and filtering are separate controls: UDRs steer traffic; Azure Firewall enforces the allow/deny decision.
2. VNet peering provides network reachability, not application authorization or DNS configuration.
3. Private DNS registration and resolution are separate capabilities and should be configured intentionally.
4. ASGs are useful for workload-oriented policy, but their VNet scope matters. Validate constraints before designing cross-network rules.
5. Deployment success does not prove end-to-end connectivity or policy enforcement.
6. Evidence must distinguish a configured rule, an effective rule and an observed traffic outcome.
