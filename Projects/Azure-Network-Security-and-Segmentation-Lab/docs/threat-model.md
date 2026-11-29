# Threat Model

## Assets

VM1 and its workload; VM2 and VM3; future VM4/App1; private addressing and routing; firewall and NSG policies; peering configuration; Private DNS zone and records.

## Trust boundaries

1. Workload subnet to Azure Firewall.
2. Regional virtual networks connected through peering.
3. Private DNS namespace and linked VNets.
4. Inbound boundary protecting Subnet1-1.
5. Public internet and the approved third-party endpoint.

## STRIDE-oriented threat analysis

| Threat | Example | Mitigation and validation |
|---|---|---|
| Spoofing | Untrusted source attempts to reach workload | Restrict source networks/IPs; verify effective NSG rules and guest firewall |
| Tampering | Route/firewall rule modified to allow broad egress | Restrict control-plane RBAC; review change history; alert on route/rule changes |
| Repudiation | No record of allowed/denied egress | Enable Azure Firewall diagnostics and retain logs in Log Analytics |
| Information disclosure | VM1 reaches arbitrary internet destinations | Force default route through firewall; narrowly allow required destination/port |
| Denial of service | Firewall throughput or subnet capacity exhausted | Monitor health, throughput and subnet capacity; size for workload |
| Elevation of privilege | Broad inbound rule exposes management/database services | Explicit allowlist, deny other inbound as approved, least-privilege administration |

## Specific failure modes

- **Route bypass:** Missing or incorrectly associated UDR allows traffic to use another route. Validate VM1 effective routes and next hop.
- **Firewall over-permission:** Broad rule defeats egress restriction. Review source, destination, protocol, port, priorities and logs.
- **Peering mistaken for authorization:** Peering provides IP connectivity, not application authorization. Review NSGs, guest firewalls and service authentication.
- **DNS record drift:** Manually maintained VM2 A record becomes stale after IP change. Compare record with NIC configuration.
- **ASG scope mismatch:** VNet1 NSG cannot reference an ASG populated by VNet2 NICs. Treat as a design blocker, not a successful control.

## Residual risks

- Address-space details, firewall logs, screenshots and test outputs were not supplied.
- DNS resolution does not prove TCP reachability.
- NSGs do not replace guest firewalls or application authentication.
- IP-based workaround rules can become stale when VM addresses change.
- Deny-all inbound may block management, health probes or platform traffic.

## Operational controls

Restrict write access to network resources. Review route, firewall, peering, DNS and NSG changes. Enable firewall diagnostics. Recheck effective routes and effective security rules after changes. Periodically verify DNS records against private IP assignments.
