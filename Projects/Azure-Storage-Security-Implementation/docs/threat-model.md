# Threat Model

## Scope and assets
This model covers the three Azure Storage assessment workstreams. Protected assets include application images, shared files, backup objects, audit records, Key Vault key material, managed identity tokens, replication data and storage network configuration.

## Trust boundaries
1. Identity boundary: Entra ID principals and Azure RBAC govern management- and data-plane access.
2. Key-management boundary: the storage account system identity accesses the customer-managed key in Key Vault.
3. Network boundary: VNET, subnet, private endpoint, DNS and storage firewall rules determine reachability.
4. Data-governance boundary: lifecycle and immutability policies govern tiering and retention.
5. Replication boundary: source and destination accounts exchange object data asynchronously.

## Threat scenarios

| ID | Threat | Impact | Mitigations | Residual risk / test |
|---|---|---|---|---|
| TM-01 | Overprivileged principal writes or deletes blobs | Data theft or tampering | Container-scoped Blob Data Reader; review inherited roles | RBAC is additive; test write/delete denial |
| TM-02 | Anonymous container access | Public disclosure | Private container access | Verify anonymous requests are denied |
| TM-03 | CMK identity lacks key permissions | Encryption operations fail or data unavailable | Managed identity and least-privilege Key Vault permissions | Monitor key availability and permissions |
| TM-04 | Key disabled, deleted or access revoked | Storage availability impact | Key governance, deletion protection and recovery process | Production key recovery drill required |
| TM-05 | Public endpoint bypasses intended private route | Unintended exposure | Private endpoint and explicit public network policy | Private endpoint alone does not disable public access |
| TM-06 | DNS resolves to public endpoint | Private path bypass or failure | Private DNS zone and VNET link | Resolve FQDN from target subnet |
| TM-07 | Lifecycle prefix too broad | Unintended archival | Filter to backups/ and blockBlob base blobs | Inspect policy and test representative names |
| TM-08 | Audit records deleted before retention expires | Loss of evidence | 3,650-day time-based immutability | Verify policy scope, duration and lock state |
| TM-09 | Archive assumed to be immediately readable | Recovery delay and unexpected cost | Document rehydration and minimum billable period | Archive does not enforce one-year tier residence |
| TM-10 | Replication prerequisites or policy fail | Stale or missing destination data | Versioning on both accounts; source Change Feed | Replication is asynchronous; test with disposable blob |
| TM-11 | Destination firewall too permissive | Unwanted network reachability | Default deny and explicit /32 rule | Network rule is not data authorisation |
| TM-12 | Administrator changes controls maliciously or accidentally | Exposure, deletion or outage | Least privilege, privileged access governance and audit logging | Production monitoring and approval process required |

## STRIDE summary
- Spoofing: stolen workload tokens or administrator credentials. Use managed identities, strong Entra controls and least privilege.
- Tampering: blob overwrite, deletion or policy changes. Use narrow data roles, immutability and change monitoring.
- Repudiation: insufficient audit coverage. Centralise relevant activity and data-plane logs.
- Information disclosure: public access, broad RBAC or unintended network paths. Use private containers, role-scope review and network policy.
- Denial of service: key unavailability, deletion or regional outage. Use key recovery, redundancy, replication and tested recovery.
- Elevation of privilege: inherited roles or privileged role assignment. Use PIM, least privilege and alerts for role changes.

## Priority security tests
1. Verify the reader identity can read but cannot upload, overwrite or delete.
2. Verify anonymous access is denied.
3. Verify CMK reference and identity permissions.
4. Resolve the Blob hostname from private-vnet/private-subnet and confirm private IP.
5. Verify lifecycle filters and immutable policy lock state.
6. Replicate a harmless test blob and verify destination arrival.
7. Test allowed and disallowed source IPs.
8. Review direct and inherited role assignments at all relevant scopes.

This is a design-level threat model, not a claim that a formal penetration test was performed.
