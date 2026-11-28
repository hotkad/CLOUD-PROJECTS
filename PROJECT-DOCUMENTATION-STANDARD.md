# Cloud Security Project Documentation Standard

## Purpose

This standard defines the minimum documentation and evidence expected for every project in this repository. The objective is to make each project independently understandable, technically reviewable, reproducible where practical, and credible to cloud security engineering and security architecture reviewers.

A project must demonstrate more than that a service was configured. It should explain the business problem, show the architecture and trust boundaries, justify security decisions, document implementation, prove what was tested, and disclose what remains incomplete.

This standard applies to standalone lab projects, infrastructure deployments, security operations exercises, and proof-of-concept implementations. Where a section is not applicable, explain why rather than silently omitting it.

## 1. Problem statement and business requirements

Document the problem before describing the technology.

Include:

- **Business context:** the organisation, workload, users, data, or operational process being protected. Use fictional or sanitised names.
- **Problem statement:** the security or operational weakness, risk, or capability gap being addressed.
- **Objectives:** measurable outcomes the project is intended to achieve.
- **Functional requirements:** what the solution must do.
- **Security requirements:** identity, access, confidentiality, integrity, availability, auditability, segmentation, recovery, and compliance needs as applicable.
- **Constraints and assumptions:** licensing, region, subscription, lab policy, budget, connectivity, permissions, and time limitations.
- **Out-of-scope items:** what the project deliberately does not attempt to solve.
- **Success criteria:** observable conditions that determine whether each requirement has been met.

Use a requirements table where possible:

| ID | Requirement | Rationale / risk addressed | Acceptance criteria | Status |
|---|---|---|---|---|
| REQ-001 | State the required capability | Explain why it matters | Define an observable test | Planned / Implemented / Validated / Blocked |

Do not describe an untested objective as an achieved result.

## 2. Architecture diagram

Provide an architecture diagram that reflects the actual or explicitly proposed deployment.

The diagram should show, where relevant:

- Cloud tenants, subscriptions, management groups, accounts, and regions.
- Workloads, compute, storage, databases, and platform services.
- Virtual networks, subnets, routing, firewalls, private endpoints, DNS, and external connectivity.
- Identity providers, principals, managed identities, role assignments, and trust relationships.
- Security services, policy enforcement points, logging pipelines, and monitoring destinations.
- Data flows, authentication flows, management paths, and important trust boundaries.

Diagram requirements:

- Include a title, scope, legend, and date or version.
- Label important protocols, ports, identities, and traffic direction where known.
- Distinguish public endpoints from private paths.
- Distinguish deployed components from proposed or planned components.
- Avoid putting secrets, real customer information, or sensitive identifiers in diagrams.
- Store editable source where practical (for example, Mermaid, draw.io source, or another text-based format) alongside a rendered image.

A diagram must not imply that a planned component has been deployed. Use explicit labels such as **Deployed**, **Planned**, or **Out of scope**.

## 3. Security architecture and design decisions

Explain how the design reduces risk and why the selected controls are appropriate.

Address applicable areas:

- **Identity and access:** authentication, MFA, Conditional Access, workload identity, RBAC, PIM, least privilege, role scope, and separation of duties.
- **Network security:** segmentation, ingress/egress control, private connectivity, DNS, firewall policy, routing, and administrative access.
- **Data protection:** classification, encryption at rest and in transit, key ownership, Key Vault/HSM use, backup, retention, immutability, and data lifecycle.
- **Workload protection:** hardening, endpoint protection, vulnerability management, secure configuration, patching, and runtime controls.
- **Monitoring and response:** diagnostic settings, log sources, retention, alerting, detections, incident workflow, and response ownership.
- **Governance:** policy, tagging, resource standards, regulatory considerations, and configuration drift.
- **Resilience:** availability zones, regional recovery, backup/restore, replication, and recovery objectives where applicable.

Record significant choices as Architecture Decision Records (ADRs). Each ADR should include context and decision drivers, the decision taken, alternatives considered, security and operational consequences, residual risks, and follow-up actions.

Include a threat model proportionate to the project. Identify assets, trust boundaries, threat actors, attack paths, likely impact, mitigations, and residual risk. STRIDE or another recognised method may be used where appropriate.

Do not claim compliance or complete risk elimination merely because a control is enabled. State the scope and evidence for each conclusion.

## 4. Implementation steps and configurations

Provide a runbook that another technically competent person can follow.

Include:

- Prerequisites, permissions, licensing, tools, versions, and cost considerations.
- Resource names, regions, SKUs, tiers, network ranges, and relevant configuration values. Use placeholders for environment-specific identifiers.
- Ordered implementation steps with exact portal navigation or CLI/PowerShell/Terraform commands as appropriate.
- Configuration files, scripts, policy definitions, queries, and deployment templates required to reproduce the work.
- Explanations for non-default settings and security-sensitive choices.
- Expected output or state after important steps.
- Rollback, cleanup, and resource-destruction instructions where relevant.

Implementation guidance:

- Prefer Infrastructure as Code for repeatable infrastructure where practical; explain any manual steps that remain.
- Pin or record tool/provider versions when reproducibility depends on them.
- Never include credentials, tokens, private keys, connection strings, or other secrets.
- Use parameters and clearly marked placeholders rather than embedding tenant-specific values.
- Explain destructive commands and identify their scope before presenting them.
- Separate commands that inspect state from commands that modify state.
- Record whether scripts were actually executed and in which environment.

A runbook is not proof of execution. Mark procedures that are illustrative, planned, or not yet tested.

## 5. Screenshots and deployment evidence

Include genuine evidence from the actual environment. Screenshots should corroborate specific claims, not merely decorate the README.

Useful evidence may include resource deployment and configuration views; identity and role assignment scope; network topology, effective routes, firewall rules, private DNS resolution, or connectivity tests; security policy and posture findings; diagnostic settings, log ingestion, queries, alerts, and incident records; and test execution with observed results.

Evidence handling requirements:

- Capture screenshots from the real deployment or test environment.
- Do not fabricate, recreate, or edit evidence in a way that changes its meaning.
- Redact tenant IDs, subscription IDs, public IPs where sensitive, usernames, email addresses, customer names, resource identifiers, tokens, keys, and personal data as appropriate.
- Preserve enough context to identify the feature and outcome being demonstrated.
- Give each evidence item a unique filename and a short caption explaining the requirement it supports.
- Record the date, environment, test ID, and result in an evidence register.
- Store screenshots in a project-specific `evidence/` directory. Keep large exports and sensitive raw data out of the public repository.

If evidence has not yet been captured, add a clearly labelled placeholder or checklist entry. Never imply that a screenshot exists when it does not.

Suggested evidence register:

| Evidence ID | Requirement / test | Artifact | What it demonstrates | Date | Sanitised |
|---|---|---|---|---|---|
| EVD-001 | REQ-001 / TEST-001 | `evidence/EVD-001-example.png` | Describe the observed result | YYYY-MM-DD | Yes / No |

## 6. Validation and testing results

Define tests that prove the requirements and security controls work as intended.

For each test, document the test ID and linked requirement, objective, preconditions and environment, exact steps or commands, expected result, actual observed result, pass/fail/blocked status, evidence reference, and any defect or follow-up action.

Test categories may include:

- Positive functional tests.
- Negative and unauthorised-access tests.
- Least-privilege and role-scope verification.
- Network reachability and segmentation tests.
- Encryption, key access, retention, and recovery checks.
- Logging, alerting, and detection tests.
- Resilience, replication, backup, and restore tests.
- Misconfiguration and remediation retests.

Distinguish clearly between:

- **Implemented:** configuration was applied.
- **Validated:** a test was executed and the expected outcome was observed.
- **Partially validated:** only part of the requirement was tested.
- **Blocked:** a dependency or environment limitation prevented testing.
- **Planned:** work has not yet been performed.

A configuration screenshot alone may prove that a setting is selected; it does not necessarily prove that the control works end to end. Use functional tests where possible.

## 7. Security misconfigurations, troubleshooting, and remediation

Demonstrate the ability to identify and correct security weaknesses, not just deploy a successful configuration.

For each issue, record the finding ID and affected component, initial insecure or incorrect state, discovery method, security impact and plausible attack path, severity and rationale, root cause, remediation steps, validation after remediation, and residual risk or compensating control.

Use a before-and-after structure:

| Finding | Initial condition | Risk | Remediation | Retest result |
|---|---|---|---|---|
| FIND-001 | Describe observed misconfiguration | Explain impact | Describe corrective action | Pass / Fail / Blocked |

Only label an issue as a deliberate misconfiguration if it was intentionally introduced for the exercise. Otherwise describe it as an observed finding or implementation defect.

Do not introduce dangerous misconfigurations into production or shared environments. Use isolated labs and reversible test conditions.

## 8. Limitations, residual risk, and lessons learned

Provide an honest assessment of what the project does and does not prove.

Include:

- **Technical limitations:** unsupported features, service constraints, incomplete integrations, platform behaviour, or untested scenarios.
- **Environment limitations:** lab restrictions, licensing, permissions, cost, region availability, or unavailable infrastructure.
- **Coverage gaps:** requirements not implemented or not validated.
- **Residual risk:** risks that remain after the implemented controls.
- **Operational considerations:** monitoring ownership, maintenance, key rotation, access reviews, incident response, and lifecycle management.
- **Lessons learned:** what failed, what was misunderstood, what changed, and what would be designed differently.
- **Next steps:** prioritised actions needed to reach the intended target state.

Do not hide blockers or convert planned work into claimed outcomes. A well-documented limitation is more credible than an unsupported claim of completion.

## Recommended project structure

Adapt this structure to the size and nature of each project. Do not create empty folders merely to imitate a template.

```text
Project-Name/
├── README.md
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── security-design.md
│   ├── threat-model.md
│   ├── implementation-runbook.md
│   ├── validation-and-testing.md
│   ├── findings-and-remediation.md
│   └── limitations-and-lessons.md
├── diagrams/
│   ├── architecture.mmd
│   └── architecture.png
├── src/
│   ├── terraform/
│   ├── scripts/
│   └── policies/
└── evidence/
    ├── README.md
    └── evidence-register.md
```

For smaller projects, these sections may be combined into a single detailed README with supporting files. Keep unrelated projects in separate directories.

## Project README minimum layout

Every project landing page should provide:

1. Project title, status, and a concise summary.
2. Problem statement and objectives.
3. Requirements and constraints.
4. Architecture diagram and component overview.
5. Security design and key decisions.
6. Prerequisites and implementation guide.
7. Validation summary with links to test evidence.
8. Findings and remediation.
9. Limitations, residual risk, and lessons learned.
10. Repository contents, cleanup instructions, and references.

## Quality gate before publishing

Use this checklist before treating a project as portfolio-ready:

- [ ] Business problem and acceptance criteria are explicit.
- [ ] Architecture diagram matches the documented deployment state.
- [ ] Security design decisions are explained and justified.
- [ ] Threats, mitigations, and residual risks are documented.
- [ ] Implementation steps and configurations are sufficiently detailed to reproduce.
- [ ] Scripts and infrastructure code have been reviewed and tested, or are labelled untested.
- [ ] Actual deployment evidence is present and sanitised, or missing evidence is explicitly disclosed.
- [ ] Validation tests include expected and observed results.
- [ ] Findings include remediation and retest evidence.
- [ ] Limitations, blockers, and lessons learned are candidly documented.
- [ ] No secrets, personal data, customer data, or sensitive identifiers are committed.
- [ ] Project status is accurate and consistent across the README and evidence register.

## Documentation integrity

The portfolio must distinguish **design**, **implementation**, and **validation**. These are separate stages and must not be conflated.

- A design describes the intended control or architecture.
- An implementation record states what was actually configured.
- Validation evidence demonstrates what was tested and observed.

Where a project is incomplete, say so. Where a result is not independently verified, qualify the claim. The credibility of this repository depends on technical accuracy, traceable evidence, reproducibility, and transparent treatment of limitations.
