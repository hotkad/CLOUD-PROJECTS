# Validation and Testing Plan

## Status integrity
The assessment was completed and passed, as reported by the project owner. This document defines repeatable checks. Mark an individual test Passed only after executing it and recording the observed result and evidence.

Status definitions:
- **Passed:** test executed and observed result matched expected result.
- **Failed:** test executed and result did not match.
- **Blocked:** dependency prevented execution.
- **Not run:** no execution evidence available.
- **Configuration observed:** setting inspected, but end-to-end behaviour not tested.

| Test | Target | Procedure | Expected result |
|---|---|---|---|
| VAL-001 | GZRS | Inspect app1 account SKU | GZRS |
| VAL-002 | CMK | Inspect encryption configuration and key reference | existing-customer-managed-key is configured |
| VAL-003 | Key permissions | Inspect Key Vault RBAC/access policy | Required crypto permissions only |
| VAL-004 | Private container | Inspect images access and attempt anonymous request | Anonymous access denied |
| VAL-005 | Reader identity | Authenticate as App1-Reader-Identity and read test blob | Read succeeds |
| VAL-006 | Reader write denial | Attempt upload, overwrite and delete | Operations denied |
| VAL-007 | Files tier | Inspect share1 properties | Cool |
| VAL-008 | Lifecycle | Inspect policy filters and action | backups/ block-blob base blobs to Archive after 90 days |
| VAL-009 | Audit retention | Inspect auditlogs immutability policy | 3,650 days and lock state recorded |
| VAL-010 | Immutability behaviour | Attempt delete/overwrite of disposable protected blob | Operation denied |
| VAL-011 | Private endpoint | Inspect endpoint connection | Approved |
| VAL-012 | Private DNS | Resolve Blob FQDN from private-vnet/private-subnet | Private endpoint IP returned |
| VAL-013 | Private access | Authenticated read from target subnet | Read succeeds over private path |
| VAL-014 | Encryption scope | Inspect container4scope | Microsoft-managed key mode; infrastructure encryption enabled |
| VAL-015 | Container association | Inspect container4 properties | Default scope is container4scope |
| VAL-016 | Replication prerequisites | Inspect both versioning settings and source Change Feed | Prerequisites enabled |
| VAL-017 | Replication | Upload harmless test blob and inspect destination | Object arrives; replication status healthy |
| VAL-018 | Firewall default | Inspect destination network rules | Default Deny |
| VAL-019 | IP allow-list | Inspect destination IP rules | REDACTED-SOURCE-IP/32 present |
| VAL-020 | Network denial | Test from non-allow-listed source | Network request denied |

## Interpretation
- A role assignment does not prove least privilege if broader inherited roles exist.
- Private endpoint approval does not prove DNS or routing.
- DNS resolution does not prove data-plane authorisation.
- A lifecycle policy does not prove an aged object has transitioned.
- Immutability configuration does not prove deletion/overwrite denial.
- A replication policy does not prove that an object has arrived.
- A firewall allow rule does not grant blob permissions.

## Evidence record template
For every test record: test ID, requirement, date/time, sanitised environment, test identity, preconditions, exact steps, expected result, actual result, status, evidence filename and remediation/retest notes.

## Current evidence state
The assessment pass is recorded in the project README. Original portal screenshots and individual test outputs have not been supplied for this repository update. Add genuine, sanitised evidence from the assessment environment; do not fabricate or infer test outcomes.
