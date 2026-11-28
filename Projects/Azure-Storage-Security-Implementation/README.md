# Azure Storage Security Implementation Lab

**Status: Completed — Azure Storage assessment passed.**

## 1. Executive summary

This practical Azure Storage lab implemented security controls across three assessment workstreams: resilient storage and customer-managed encryption; lifecycle management, immutable retention and private connectivity; and encryption scopes, object replication and network restrictions.

The project demonstrates the application of identity-based access control, managed identities, encryption, data lifecycle governance, network isolation, resilience and replication across Azure Storage.

## 2. Business problem and objectives

Cloud storage services hold application assets, backup data, audit records and shared files. Weak identity boundaries, excessive network exposure, inadequate retention controls, poor encryption governance or missing replication can expose data to unauthorised access, tampering, deletion or service disruption.

The objectives were to:

- Configure storage redundancy appropriate to zone and regional failure requirements.
- Use a customer-managed Key Vault key with a system-assigned managed identity.
- Apply least-privilege blob data access through a user-assigned managed identity.
- Select a cost-appropriate Azure Files access tier.
- Apply prefix-scoped lifecycle management to backup data.
- Protect audit records with time-based immutable retention.
- Provide private blob connectivity from a designated virtual network subnet.
- Apply a dedicated encryption scope with infrastructure encryption.
- Configure object replication between existing storage accounts.
- Restrict destination network access using default-deny and an explicit IP allow rule.

## 3. Architecture and resource inventory

### Task 1 — Resilience, customer-managed keys and identity

| Resource | Required configuration |
|---|---|
| `app1-storage-account` | Standard StorageV2; GZRS redundancy |
| Key Vault key `existing-customer-managed-key` | Customer-managed encryption key |
| Storage account system-assigned identity | Identity used for Key Vault key operations |
| `images` | Private blob container |
| `App1-Reader-Identity` | User-assigned managed identity |
| `images` role assignment | Storage Blob Data Reader at container scope |
| `share1` | Azure Files share; Cool tier |

**Security implementation rationale**

- GZRS provides zone-level resilience in the primary region and geo-replication to a secondary region.
- The storage account uses the existing Key Vault key `existing-customer-managed-key` through its system-assigned managed identity.
- The separate user-assigned identity `App1-Reader-Identity` receives Storage Blob Data Reader at the `images` container scope. This is intended to allow reading without granting blob write or delete permissions.
- The `images` container is private, preventing anonymous public blob access.
- The Azure Files share uses Cool tier to reduce capacity cost for less frequently accessed data, accepting higher transaction costs.

**Identity boundary:** The system-assigned identity used for customer-managed key operations and the user-assigned identity used for blob data access are different principals with separate responsibilities. Azure RBAC is additive, so broader inherited permissions must be considered when evaluating effective access.

### Task 2 — Lifecycle, immutability and private connectivity

| Resource | Required configuration |
|---|---|
| `app2-storage-account` | Standard StorageV2; LRS |
| `backups` | Private container; lifecycle rule targets `backups/` |
| `auditlogs` | Private container; 10-year time-based retention |
| Blob private endpoint | private-vnet / private-subnet |
| Private DNS zone | `privatelink.blob.core.windows.net` |

**Security implementation rationale**

- The lifecycle rule targets block-blob base blobs under the `backups/` prefix and tiers eligible data to Archive after more than 90 days from creation.
- The prefix filter avoids unintentionally applying the backup lifecycle action to `auditlogs` or unrelated containers.
- The `auditlogs` container is configured for a 10-year retention period (3,650 days).
- A private endpoint provides a private network path to the Blob service from private-vnet / private-subnet, with private DNS integration.

**Important service behaviour:** Archive tiering and immutability are different controls. Archive is an offline access tier with retrieval latency, rehydration considerations and a 180-day minimum billable retention period. A lifecycle rule that moves data to Archive after 90 days does not itself enforce a one-year prohibition on deletion or tier changes. A locked time-based immutability policy is a separate governance control and should be recorded with its actual lock state.

A private endpoint does not automatically disable the public endpoint and does not grant data-plane permissions. Network connectivity and identity authorisation must both be considered.

### Task 3 — Encryption scope, object replication and network restrictions

| Resource | Required configuration |
|---|---|
| `source-storage-account` | Existing source storage account |
| `destination-storage-account` | Existing destination storage account |
| `container4scope` | Microsoft-managed keys; infrastructure encryption enabled |
| `container4` | Default encryption scope set to `container4scope` |
| `container1` | Source/destination object replication container pair |
| `REDACTED-SOURCE-IP/32` | Explicit destination network allow rule |

**Security implementation rationale**

- The encryption scope applies the required encryption configuration to the target container; infrastructure encryption adds a second layer of encryption at rest.
- The `container4` container is associated with `container4scope` as its default encryption scope.
- Object replication is configured from `source-storage-account/container1` to `destination-storage-account/container1`.
- The destination storage account applies a default-deny network posture and allows the specified IP address.

**Object replication prerequisites:** Blob versioning must be enabled on both source and destination accounts, and Change Feed must be enabled on the source account. Object replication is asynchronous and is not a substitute for backup or point-in-time recovery.

## 4. Security architecture decisions

| Decision | Security rationale | Operational trade-off |
|---|---|---|
| GZRS redundancy | Supports zone resilience and regional recovery | Higher cost than locally redundant storage |
| Customer-managed key | Adds customer control over key governance and lifecycle | Key availability and permissions become operational dependencies |
| System-assigned identity for CMK | Avoids stored credentials and uses workload identity | Identity lifecycle is tied to the storage account |
| Container-scoped Blob Data Reader | Restricts the intended data role to the required container | Broader inherited roles can still grant additional access |
| Cool Azure Files tier | Reduces capacity costs for less frequently accessed files | Higher transaction costs |
| Prefix-scoped lifecycle rule | Limits Archive tiering to backup objects | Archive retrieval and rehydration have latency and cost implications |
| Time-based immutable retention | Protects audit records from modification or deletion during retention | Locking the policy is a consequential governance action |
| Blob private endpoint | Provides private network connectivity | Requires correct routing, DNS and endpoint approval |
| Encryption scope and infrastructure encryption | Applies explicit encryption settings to the target container | Scope association must be verified |
| Object replication | Supports asynchronous cross-account replication | Replication lag and service prerequisites must be monitored |
| Default-deny network rules | Reduces exposure to unapproved network sources | Network rules do not replace identity-based authorisation |

## 5. Implementation summary

The assessment was completed across the following work sequence:

1. Configured the first storage account with the required redundancy and encryption settings.
2. Enabled the storage account's system-assigned identity and configured its access to the existing Key Vault key.
3. Created the private blob container and assigned the user-assigned identity the required container-scoped data role.
4. Created the Azure Files share using the required access tier.
5. Configured the second storage account and created the backup and audit-log containers.
6. Applied the backup lifecycle management rule and audit-log retention configuration.
7. Created the blob private endpoint and private DNS integration for the designated virtual network subnet.
8. Configured the encryption scope, infrastructure encryption and container association on the existing source account.
9. Configured object replication between the source and destination container pair.
10. Applied the destination storage account's network access restrictions.

**Assessment outcome: Passed.** The lab is complete. The evidence directory below is provided for adding sanitised screenshots and outputs from the completed environment.

## 6. Validation and evidence matrix

| Test ID | Validation target | Evidence to retain |
|---|---|---|
| AZST-001 | GZRS redundancy on `app1-storage-account` | Storage account redundancy configuration |
| AZST-002 | Customer-managed key and system identity | Encryption configuration and Key Vault identity permissions |
| AZST-003 | Private `images` container | Container access configuration |
| AZST-004 | Container-scoped Storage Blob Data Reader | Role assignment scope and controlled read/write test |
| AZST-005 | `share1` Cool tier | File share properties |
| AZST-006 | Backup lifecycle rule | Filter, blob type, age condition and Archive action |
| AZST-007 | 10-year audit retention | Immutability duration and lock state |
| AZST-008 | Private endpoint connectivity | Endpoint approval, private DNS resolution and connectivity from private-vnet |
| AZST-009 | Encryption scope | Scope configuration, infrastructure encryption and container association |
| AZST-010 | Object replication | Replication policy and destination test object |
| AZST-011 | Destination network restrictions | Default-deny setting and allowed IP rule |

The assessment was passed. Attach the corresponding sanitised deployment screenshots and command output to make each individual control independently reviewable. Do not claim a particular negative or end-to-end test was performed unless its result is available.

## 7. Troubleshooting and security considerations

- **RBAC is additive:** a container-scoped Reader assignment does not cancel broader inherited permissions.
- **Managed identities:** separate the identity used for Key Vault encryption operations from the identity used for blob data access.
- **Customer-managed keys:** disabling, deleting or revoking access to the key can affect storage data availability.
- **Private endpoints:** verify private DNS resolution and routing from the intended client network; endpoint creation alone does not prove end-to-end access.
- **Lifecycle rules:** verify filters carefully to prevent actions affecting unintended containers or prefixes.
- **Archive tier:** account for offline retrieval, rehydration latency and minimum billable duration.
- **Immutable retention:** verify retention duration and lock state; a locked policy has significant governance implications.
- **Object replication:** validate versioning, source Change Feed, policy status and actual destination replication.
- **Network controls:** an IP allow rule controls network reachability, not the identity's data permissions.

## 8. Limitations and residual risk

- This repository entry records the completed assessment and passed result. Sanitised screenshots and detailed test outputs should be added to support independent review.
- The project does not claim a production disaster-recovery exercise or measured recovery time / recovery point objectives.
- Object replication is asynchronous and is not a complete backup strategy.
- Archive lifecycle tiering does not independently enforce a one-year immutability requirement.
- Production use would require operational processes for key rotation and recovery, access reviews, immutable-retention governance, lifecycle monitoring, private DNS management, replication health and cost monitoring.

## 9. Evidence directory

Add genuine, sanitised evidence from the completed lab under this project:

- `evidence/task1-gzrs-customer-managed-key.png`
- `evidence/task1-managed-identity-rbac.png`
- `evidence/task1-azure-files-cool-tier.png`
- `evidence/task2-lifecycle-management.png`
- `evidence/task2-immutable-audit-retention.png`
- `evidence/task2-private-endpoint-dns-validation.png`
- `evidence/task3-encryption-scope.png`
- `evidence/task3-object-replication.png`
- `evidence/task3-storage-network-rules.png`

Never publish storage account keys, SAS tokens, credentials, tenant/subscription IDs, personal information or customer data.

## 10. Microsoft references

- [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
- [Customer-managed keys for Azure Storage](https://learn.microsoft.com/azure/storage/common/customer-managed-keys-overview)
- [Assign Azure roles for access to blob data](https://learn.microsoft.com/azure/storage/blobs/assign-azure-role-data-access)
- [Azure Blob Storage lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Immutable storage for blob data](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)
- [Private endpoints for Azure Storage](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
- [Azure Storage encryption scopes](https://learn.microsoft.com/azure/storage/blobs/encryption-scope-overview)
- [Object replication for block blobs](https://learn.microsoft.com/azure/storage/blobs/object-replication-overview)
- [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/azure/storage/common/storage-network-security)


## 11. Supporting project documentation

This project is organised into supporting engineering documents:

- [Requirements and scope](docs/requirements-and-scope.md) — business context, acceptance criteria, constraints and service behaviours.
- [Architecture diagram source](diagrams/architecture.mmd) — editable Mermaid architecture covering all three workstreams.
- [Threat model](docs/threat-model.md) — assets, trust boundaries, STRIDE threats, mitigations and residual risk.
- [Architecture decision records](docs/architecture-decisions.md) — rationale, alternatives and trade-offs for the key security decisions.
- [Implementation runbook and CLI reference](docs/implementation-runbook.md) — prerequisites, ordered inspection and implementation guidance, validation commands and cleanup cautions.
- [Validation and testing plan](docs/validation-and-testing.md) — test IDs, expected results and evidence requirements.
- [Troubleshooting and remediation](docs/troubleshooting-and-remediation.md) — likely failure modes, diagnostic checks and corrective actions.
- [Limitations and lessons learned](docs/limitations-and-lessons.md) — residual risk, production hardening and next steps.
- [Evidence register](evidence/README.md) — actual screenshot checklist and sanitisation requirements.

The supporting documents distinguish assessment completion from independent evidence of each individual test. The assessment pass is recorded; original screenshots and per-test outputs remain to be attached from the actual environment.

---

**Outcome: Assessment completed and passed.** This is a standalone Azure Storage security project and is not part of the GSA implementation.
