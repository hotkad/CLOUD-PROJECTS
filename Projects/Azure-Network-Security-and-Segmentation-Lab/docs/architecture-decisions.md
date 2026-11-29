# Architecture Decision Records

## ADR-001 — Force outbound traffic through Azure Firewall

**Status:** Required by scenario.  
**Decision:** Associate a route table with Subnet1-1 containing 0.0.0.0/0 with next hop Virtual appliance and the Azure Firewall private IP.  
**Rationale:** Centralizes outbound inspection and sends internet-bound traffic through the enforcement point.  
**Trade-offs:** Firewall cost/capacity/availability dependency; UDR correctness must be maintained. Direct internet routing with NSGs alone does not meet the stated centralized inspection requirement.

## ADR-002 — Separate North Europe VNet and global peering

**Status:** Required by scenario.  
**Decision:** Create VNet3 in North Europe with 10.3.1.0/24 and peer it with VNet2 in West Europe.  
**Rationale:** VNets are regional resources; the workload needs a regional network in North Europe.  
**Trade-offs:** Applicable peering data transfer charges. Peering does not automatically configure DNS, NSGs or guest firewall rules.

## ADR-003 — Split Private DNS registration and resolution

**Status:** Required by scenario.  
**Decision:** Link VNet3 to contoso.com with auto-registration enabled; link VNet2 for resolution only; maintain the vm2 A record.  
**Rationale:** New VNet hosts register automatically and can resolve the existing VM2 name.  
**Trade-offs:** VM2's A record must remain aligned with its current private IP.

## ADR-004 — Do not claim cross-VNet ASG enforcement

**Status:** Platform constraint / design blocker.  
**Decision:** Record the requested VNet2 ASG to VNet1 NSG reference as unsupported. Seek approval for an IP-based source rule or redesign the network/security boundary.  
**Rationale:** ASGs and NSG rules referencing them are scoped to the same VNet. VNet peering does not make a cross-VNet ASG reference valid.  
**Rejected approach:** Selecting an ASG populated by VNet2 NICs as the source of an NSG rule associated with VNet1.  
**Trade-offs:** IP workaround rules are tied to addresses rather than workload group membership; IP changes require rule maintenance and revalidation.
