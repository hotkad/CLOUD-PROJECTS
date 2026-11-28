# Implementation Runbook and CLI Reference

## Important
The assessment was performed in the Azure environment and completed successfully. The commands below are a repeatable inspection and evidence-collection reference; they are not a claim that the original deployment was executed by CLI. Replace placeholders with verified values. Run read-only inspection first. Do not paste tenant or subscription identifiers into this public repository.

## Prerequisites and context
- Azure CLI or Azure Cloud Shell.
- Signed-in identity with appropriate permissions.
- Correct subscription selected.
- Access to the relevant resource groups and existing Key Vault.

Bash:
    az login
    az account show --output table
    az account set --subscription "<subscription-id>"

## Inventory
    az storage account list --query "[?name=='app1-storage-account' || name=='app2-storage-account' || name=='source-storage-account' || name=='destination-storage-account'].{Name:name,ResourceGroup:resourceGroup,Location:location,SKU:sku.name}" -o table

## Task 1 — Account identity and encryption
Inspect:
    az storage account show -g "<resource-group>" -n app1-storage-account --query "{name:name,sku:sku.name,identity:identity,httpsOnly:enableHttpsTrafficOnly,minimumTlsVersion:minimumTlsVersion}" -o json

Enable system identity if required:
    az storage account update -g "<resource-group>" -n app1-storage-account --assign-identity

Verify:
    az storage account show -g "<resource-group>" -n app1-storage-account --query "identity" -o json

Inspect Key Vault authorisation model and key:
    az keyvault show --name "<key-vault-name>" --query "{id:id,rbac:properties.enableRbacAuthorization}" -o json
    az keyvault key show --vault-name "<key-vault-name>" --name existing-customer-managed-key --query "{kid:key.kid,enabled:attributes.enabled}" -o json

Do not change the Key Vault authorisation model as a workaround. If Azure RBAC is used, grant the narrowest supported cryptographic role to the storage identity. If access policies are used, grant only the required key operations (Get, Wrap Key and Unwrap Key). Confirm the resulting CMK reference in the storage account encryption configuration.

Inspect container and role scope:
    az storage container show --account-name app1-storage-account --name images --auth-mode login --query "{name:name,publicAccess:properties.publicAccess}" -o json
    az role assignment list --scope "<container-resource-id>" --include-inherited --all -o table

Inspect Azure Files share tier:
    az storage share-rm show -g "<resource-group>" --storage-account app1-storage-account --name share1 --query "{name:name,accessTier:accessTier}" -o json

## Task 2 — Lifecycle, immutability and private endpoint
Inspect lifecycle policy:
    az storage account management-policy show -g "<resource-group>" --account-name app2-storage-account -o json

Confirm the rule is enabled, filters blockBlob base blobs under backups/, and tiers to Archive after the required creation-age threshold. Confirm auditlogs is excluded from the lifecycle prefix.

For auditlogs, record policy scope, 3,650-day duration, mode and lock state. Locking is consequential; do not use a mutation command as an exploratory test.

Inspect private endpoints and private DNS:
    az network private-endpoint list -g "<resource-group>" -o table
    az network private-dns zone list -g "<dns-resource-group>" -o table

From a client in private-vnet/private-subnet, resolve the normal storage hostname:
    Resolve-DnsName "<storage-account-name>.blob.core.windows.net"

Confirm that the result resolves through the private-link DNS chain to the endpoint private IP. Then perform an authenticated data-plane test; DNS alone does not prove authorisation.

## Task 3 — Encryption scope, replication and firewall
Inspect encryption scopes:
    az storage account encryption-scope list -g "<resource-group>" --account-name source-storage-account -o table

Inspect Blob service properties on both accounts:
    az storage account blob-service-properties show -g "<source-resource-group>" --account-name source-storage-account --query "{changeFeed:changeFeed,versioning:isVersioningEnabled}" -o json
    az storage account blob-service-properties show -g "<destination-resource-group>" --account-name destination-storage-account --query "{versioning:isVersioningEnabled}" -o json

Inspect replication policy:
    az storage account object-replication list -g "<destination-resource-group>" --account-name destination-storage-account -o json

Check current CLI command syntax before creating or changing object replication policies. Validate with a harmless test blob and inspect destination arrival; replication is asynchronous.

Inspect destination network rules:
    az storage account show -g "<destination-resource-group>" -n destination-storage-account --query "{publicNetworkAccess:publicNetworkAccess,defaultAction:networkRuleSet.defaultAction,ipRules:networkRuleSet.ipRules}" -o json

Confirm default action Deny and the required REDACTED-SOURCE-IP/32 rule. Review bypass settings and all other rules.

## Evidence collection
Capture sanitised configuration and test output under evidence/. Redact tenant/subscription identifiers, resource IDs, principal IDs, customer names, secrets, keys, SAS tokens and connection strings.

## Cleanup
Do not run blanket deletion commands. These resources may be shared or pre-existing. Confirm ownership, dependencies and data retention requirements before removing anything.
