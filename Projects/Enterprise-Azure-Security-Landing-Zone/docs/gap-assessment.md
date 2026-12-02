# Gap Assessment and Acceptance Criteria

This document prevents prior lab completion from being confused with landing-zone integration.

## Completion states

- **Prior lab evidence:** the capability was exercised in a separate lab.
- **Integrated design:** the capability is included in the landing-zone architecture and its dependencies are documented.
- **Deployed here:** Terraform applied successfully to the dedicated project environment.
- **Validated here:** independent tests confirm the intended security behaviour.
- **Constrained:** the subscription, licence, quota or permission boundary prevents deployment; the limitation and alternative evidence are documented.

## Initial assessment

| Capability | Prior lab evidence | Landing-zone integration | Acceptance criteria |
|---|---|---|---|
| Entra ID / Conditional Access | Available | Required | Identity and administrative boundaries documented; applicable policy behaviour evidenced |
| Azure RBAC / PIM | Available | Required | Least-privilege role assignments, scope and effective access tested |
| Managed identities | Available | Required | Workload identity obtains only intended access; no embedded credentials |
| Hub-spoke network | Available | Required | Peering, address spaces, subnet boundaries and route paths validated |
| NSGs | Available | Required | Effective rules reviewed; allowed and denied flows tested |
| Azure Firewall | Existing network lab | Required, cost-gated | Firewall policy, route path and traffic test evidenced |
| Private Endpoints / DNS | Available | Required | Public access setting, private IP, DNS resolution and connectivity validated |
| Key Vault | Available | Required | RBAC, network access, diagnostics and secret retrieval tested |
| Defender for Cloud | Available | Required | Plans, recommendations and relevant security findings evidenced |
| Azure Policy | Subscription restrictions observed | Required | Assignment scope and effect tested with compliant/non-compliant resources |
| Log Analytics / Azure Monitor | Available | Required | Diagnostics arrive in workspace; retention and ingestion controls recorded |
| Sentinel | Existing SIEM lab | Required, cost-gated | Data connector, analytics rule and incident workflow validated |

This is an initial gap register, not a claim that every prior lab has been re-audited in this session.

## Project acceptance criteria

The project is portfolio-complete only when:

1. Architecture diagrams identify trust boundaries, data flows and management boundaries.
2. Terraform is split into reusable modules with pinned provider versions and documented inputs/outputs.
3. State is protected and excluded from source control.
4. A reviewed plan is retained as evidence with secrets and identifiers removed.
5. Each deployed component has an independent validation test.
6. Network paths are validated using effective routes, DNS resolution and connectivity tests.
7. Identity tests prove both permitted and denied access.
8. Policy tests demonstrate expected audit/deny behaviour.
9. Security findings are detected, investigated, remediated and retested.
10. Costs, constraints, residual risks and cleanup are documented.
11. The README clearly distinguishes prior lab evidence from new landing-zone deployment evidence.
