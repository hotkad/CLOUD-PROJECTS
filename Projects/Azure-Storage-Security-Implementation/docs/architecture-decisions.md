# Architecture Decision Records

## ADR-001 — GZRS for application storage
**Context:** App1 requires zone resilience and regional recovery capability.  
**Decision:** Configure app1-storage-account with GZRS.  
**Alternatives:** LRS, ZRS and GRS.  
**Consequences:** Higher cost; redundancy does not replace backup or a tested recovery plan.

## ADR-002 — System-assigned identity for CMK
**Context:** The account must use existing Key Vault key existing-customer-managed-key.  
**Decision:** Use the storage account system-assigned managed identity for key operations.  
**Consequences:** No stored client secret; identity lifecycle is coupled to the account. Key permissions and availability become critical dependencies.

## ADR-003 — Separate user-assigned identity for blob read
**Context:** App1-Reader-Identity requires read-only access to images.  
**Decision:** Assign Storage Blob Data Reader at the container scope.  
**Consequences:** Narrower intended scope, but inherited roles can still broaden effective permissions because Azure RBAC is additive.

## ADR-004 — Cool tier for Azure Files
**Context:** Minimise long-term capacity cost for share1.  
**Decision:** Use Cool tier.  
**Consequences:** Lower capacity cost and higher transaction costs; validate against actual access patterns.

## ADR-005 — Prefix-scoped Archive lifecycle
**Context:** Backup objects should transition after 90 days without affecting audit data.  
**Decision:** Filter to block-blob base blobs under backups/ and tier to Archive.  
**Consequences:** Archive is offline, requires rehydration and has a 180-day minimum billable period. Lifecycle does not enforce a one-year immutability lock.

## ADR-006 — Ten-year immutable audit retention
**Context:** Audit records must be retained for ten years.  
**Decision:** Configure a 3,650-day time-based retention policy on auditlogs and record the lock state.  
**Consequences:** A locked policy is a consequential governance action; verify scope and duration before locking.

## ADR-007 — Blob private endpoint
**Context:** Blob access is required from private-vnet/private-subnet using a private IP.  
**Decision:** Create a Blob private endpoint and integrate privatelink.blob.core.windows.net.  
**Consequences:** Requires correct approval, DNS and routing. Does not automatically disable the public endpoint or authorise data access.

## ADR-008 — Dedicated encryption scope
**Context:** container4 requires a named scope with infrastructure encryption.  
**Decision:** Create container4scope with Microsoft-managed keys and infrastructure encryption, then associate it as container4's default scope.  
**Consequences:** Verify the container association; creating a scope alone does not apply it to the container.

## ADR-009 — Object replication
**Context:** Replicate source-storage-account/container1 to destination-storage-account/container1.  
**Decision:** Configure object replication after enabling versioning on both accounts and Change Feed on the source.  
**Consequences:** Replication is asynchronous and not a backup or point-in-time recovery mechanism.

## ADR-010 — Default-deny destination network rules
**Context:** Only the prescribed source IP should be allowed by the assessment network rule.  
**Decision:** Set default action to Deny and allow REDACTED-SOURCE-IP/32.  
**Consequences:** The allowed source still requires valid data-plane authentication and authorisation.
