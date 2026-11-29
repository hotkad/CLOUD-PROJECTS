# Implementation Runbook

This is a portal-oriented runbook derived from the supplied scenario. It is not evidence that the steps have been executed.

## Phase 0 — Inspect before changing

1. Open the lab subscription and resource group RG1.
2. Inspect VNet1 and VNet2 address spaces and subnet allocations.
3. Record VM2 and VM3 NIC private IPs.
4. Inspect whether contoso.com already exists and review its VNet links and records.
5. Check for an existing firewall or firewall policy in RG1.
6. Confirm a non-overlapping /26 or larger range is available in VNet1 for AzureFirewallSubnet.

Do not create duplicate zones or alter existing address ranges without a requirement.

## Phase 1 — Azure Firewall and forced egress

1. In VNet1, create a subnet named exactly AzureFirewallSubnet. Use /26 or larger and an unused range.
2. Create a Standard SKU static IPv4 public IP in West Europe.
3. Deploy Azure Firewall Standard in RG1/West Europe and associate it with VNet1, AzureFirewallSubnet and the public IP.
4. Record the firewall private IP.
5. Add a network rule: source = Subnet1-1 prefix; protocol = TCP; destination = 131.107.3.210; destination port = 9000; action = Allow.
6. Do not add broad internet allow rules. Traffic not permitted by firewall rules is denied.
7. Create route table RT-Subnet1 in West Europe.
8. Add route 0.0.0.0/0; next hop type Virtual appliance; next hop address = firewall private IP.
9. Associate RT-Subnet1 only with Subnet1-1.
10. Inspect VM1 NIC effective routes and confirm the default route uses the firewall as next hop.

The route table steers traffic; Azure Firewall enforces the policy. Do not associate the workload route table with AzureFirewallSubnet.

## Phase 2 — North Europe VNet and global peering

1. Create VNet3 in RG1, North Europe.
2. Set the IPv4 address space to 10.3.1.0/24.
3. Create Subnet3-1 using 10.3.1.0/24.
4. Open VNet3 > Peerings > Add; select VNet2 as remote VNet and enable virtual network access.
5. Ensure the reciprocal peering exists from VNet2 to VNet3. If not created automatically, create it manually.
6. Confirm both peering objects show Connected.
7. Check NSGs, guest firewalls and service listeners independently.

## Phase 3 — Private DNS

1. Inspect Private DNS zones for contoso.com. Create it in RG1 only if it does not already exist.
2. Create a VNet link from contoso.com to VNet3 and enable auto-registration.
3. Create a separate link to VNet2 with auto-registration disabled (resolution-only).
4. Retrieve VM2's actual private IP from its NIC.
5. In contoso.com, create or update an A record named vm2 pointing to that IP.
6. After a VM exists in VNet3, verify its automatic registration record.
7. From a VM in VNet3, run Resolve-DnsName vm2.contoso.com and confirm the result matches VM2's current private IP.

## Phase 4 — ASG/NSG requirement review

1. Create ASG-SQL-Servers in the appropriate region/VNet scope, if the lab permits.
2. Add VM2 and VM3 network interfaces to the ASG.
3. Create or inspect the NSG intended for Subnet1-1.
4. Stop before attempting to reference the VNet2 ASG from the VNet1 NSG. Azure does not support this cross-VNet ASG reference.
5. Record the blocker and obtain approval for an alternative.
6. If approved, use VM2/VM3 private IPs as the source in a TCP/1433 allow rule followed by an explicit deny rule. Label this accurately as IP-based filtering, not ASG enforcement.
7. Before applying deny-all inbound, identify required management, health-probe and platform traffic.
8. Associate the approved NSG with Subnet1-1 only.

## Phase 5 — Verification

- Review VM1 effective routes.
- Review Azure Firewall rule configuration and diagnostic logs.
- Verify both peering states.
- Verify Private DNS links and the VM2 A record.
- Test DNS from VNet3.
- Review effective NSG rules and use Network Watcher IP Flow Verify.
- Record source, destination, protocol, port, timestamp and outcome for every test.

## Rollback cautions

Changing a UDR association changes the traffic path. Removing peering interrupts cross-VNet connectivity. Removing a Private DNS link changes name resolution. Deny-all NSG rules can block administration and application access. Do not delete shared resources without confirming ownership and dependencies.
