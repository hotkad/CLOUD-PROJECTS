# Troubleshooting and Remediation

This guide records likely failure modes and corrective checks. It does not claim every scenario was deliberately introduced or encountered during the assessment.

## Customer-managed key cannot be configured
**Check:** storage system identity, Key Vault authorisation model, key name and enabled state, required crypto permissions, vault network restrictions.  
**Remediate:** grant only the required cryptographic permissions using the vault's existing authorisation model and narrowest supported scope. Do not switch the vault model or grant broad administrator roles as a workaround.

## Reader identity can write blobs
**Risk:** broader inherited role grants additional data permissions.  
**Check:** inspect assignments at container, storage account, resource group and subscription scopes; inspect group membership.  
**Remediate:** remove unnecessary data write roles at their source scope with approval; retain container-scoped Storage Blob Data Reader; retest read, upload, overwrite and delete.

## Private endpoint exists but access fails
**Check:** endpoint approval, private DNS zone, VNET link, DNS record, routing, NSG and local DNS forwarding. Resolve the normal Blob FQDN from the intended subnet.  
**Remediate:** correct the private DNS zone group/link or routing. Retest DNS and authenticated data access. Do not assume endpoint creation disables the public endpoint.

## Lifecycle rule archives unintended data
**Check:** rule enabled state, backups/ prefix, blockBlob filter, baseBlob action and age condition.  
**Remediate:** narrow filters and remove unintended actions. Test with disposable objects.

## Audit immutability does not behave as expected
**Check:** correct container scope, 3,650-day duration, policy mode and lock state, and whether the test blob is within the policy scope.  
**Remediate:** correct policy before locking where possible. Obtain approval before locking. Use disposable test objects for denial tests.

## Object replication does not occur
**Check:** versioning enabled on both accounts, Change Feed enabled on source, correct account/container mapping, destination container, account compatibility and replication status.  
**Remediate:** enable missing prerequisites and correct the policy. Validate with a new harmless test blob; allow for asynchronous replication.

## IP allow-list does not permit access
**Check:** actual client egress IP, exact /32 rule, account firewall, endpoint path, bypass settings and separate data-plane permissions.  
**Remediate:** correct only the verified rule; do not broaden to a large CIDR to bypass troubleshooting. Test an allowed and disallowed source.

## Change discipline
Inspect before modifying. Change only the affected control. Avoid broad role grants, broad network exceptions or disabling security features as shortcuts. Record before/after state and retest result.
