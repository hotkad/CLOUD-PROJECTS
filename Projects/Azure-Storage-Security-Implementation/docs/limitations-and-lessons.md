# Limitations, Residual Risk and Lessons Learned

## Outcome
The Azure Storage assessment was completed and passed, as reported by the project owner. This project records the assessment scope and security reasoning.

## Lessons learned

### Identity boundaries matter
The system-assigned identity used for CMK operations is separate from the user-assigned identity used for blob reads. This separation improves responsibility boundaries. Azure RBAC is additive, so inherited permissions must be reviewed.

### Network access is not data authorisation
A private endpoint or IP rule determines reachability. It does not grant permission to read or modify blobs. Both network controls and data-plane authorisation must be validated.

### Lifecycle and immutability are different
Lifecycle management automates tier transitions. Immutable storage protects data against modification/deletion during a retention period. Archive after 90 days does not guarantee one year in Archive. Archive is offline and has a 180-day minimum billable period.

### Replication is not backup
Object replication is asynchronous and can propagate changes according to its policy. It does not replace backup, point-in-time recovery or a tested restore process.

### Configuration evidence differs from functional evidence
A screenshot can show a selected setting. Functional tests are needed to prove denied writes, private DNS resolution, immutability enforcement and successful replication.

## Limitations
- Original assessment screenshots and per-test outputs have not yet been added to the public repository.
- The assessment pass is reported by the project owner; this repository does not independently reproduce assessment scoring.
- No production-scale failover, measured RTO/RPO, restore test or ransomware recovery exercise is claimed.
- No formal penetration test or independent security review is claimed.
- Long-duration lifecycle transition is not claimed unless actual transition evidence is attached.
- CLI examples are inspection/evidence guidance; they do not claim the original lab was deployed using CLI.

## Production hardening recommendations
1. Review role assignments, managed identity permissions and group membership periodically.
2. Protect Key Vault keys with deletion protection, restricted administration, monitoring and documented recovery.
3. Monitor key expiry, disablement and access failures.
4. Centralise relevant storage resource and activity logs in Log Analytics or a SIEM.
5. Alert on public access, firewall, role assignment, key and immutability policy changes.
6. Test private DNS and routing from each intended client network.
7. Test backup restore and regional recovery; define business RTO/RPO.
8. Monitor replication health and define response to lag/failure.
9. Review lifecycle cost impacts, Archive rehydration and early deletion charges.
10. Establish approval and change control for locked retention policies.

## Next steps
Capture genuine, sanitised screenshots during assessment review; attach test outputs; add a production threat-monitoring design; and consider an IaC reconstruction as a separate reproducibility exercise.
