# Requirements and Scope

## Business problem
An enterprise application platform needs protected object storage for application images, shared files, backups and audit records. The design must address confidentiality, integrity, availability, cost, retention, replication and controlled network access.

## Objectives
- Provide zone and regional resilience for the application storage account.
- Encrypt application storage with the existing Key Vault key and a managed identity.
- Separate key-management identity from blob data-access identity.
- Restrict the image reader to container-scoped read access.
- Apply cost-appropriate Azure Files and Blob tiers.
- Protect audit records with time-based immutable retention.
- Provide private Blob connectivity from the designated VNET subnet.
- Apply a dedicated encryption scope and infrastructure encryption.
- Replicate a designated container between existing storage accounts.
- Restrict destination network access using default deny and the prescribed IP allow rule.

## Requirements and acceptance criteria

| ID | Requirement | Acceptance criteria |
|---|---|---|
| STG-01 | app1-storage-account redundancy | GZRS configured |
| STG-02 | Customer-managed key | Existing Key Vault key existing-customer-managed-key configured; storage system identity authorised |
| STG-03 | images container | Private access; anonymous access disabled |
| STG-04 | App1-Reader-Identity | Storage Blob Data Reader assigned at images container scope; inherited roles reviewed |
| STG-05 | share1 | Azure Files Cool tier |
| STG-06 | app2-storage-account | Standard StorageV2 with LRS |
| STG-07 | backups and auditlogs | Both containers private |
| STG-08 | Backup lifecycle | Block-blob base blobs under backups/ tier to Archive after 90 days |
| STG-09 | Audit retention | auditlogs time-based retention configured for 3,650 days; lock state recorded |
| STG-10 | Private connectivity | Blob private endpoint in private-vnet/private-subnet, approved and resolvable through private DNS |
| STG-11 | container4scope | Microsoft-managed key mode and infrastructure encryption enabled |
| STG-12 | container4 | Default encryption scope set to container4scope |
| STG-13 | Object replication | source-storage-account/container1 replicates to destination-storage-account/container1 |
| STG-14 | Destination firewall | Default action Deny; REDACTED-SOURCE-IP/32 explicitly allowed |

## Constraints
- Preserve the assessment resource names and required values.
- Prefer defaults unless a requirement demands a change.
- Do not modify unrelated resources or broaden access to work around a problem.
- Do not publish credentials, tokens, tenant/subscription IDs, customer data or sensitive identifiers.
- The assessment was completed and passed, as reported by the project owner.

## Important service distinctions
Archive is an offline tier with rehydration latency and a 180-day minimum billable retention period. A lifecycle rule moving blobs to Archive after 90 days does not enforce a one-year prohibition on tier changes or deletion. Immutability is a separate control.

Object replication is asynchronous, requires versioning on both accounts and Change Feed on the source, and is not a substitute for backup or point-in-time recovery.

A private endpoint provides a private network path. It does not automatically disable public network access or grant data-plane permissions.

## Scope exclusions
This project does not claim a production-scale failover exercise, measured RTO/RPO, complete backup/restore programme, formal penetration test, independent audit or full production IaC reconstruction.
