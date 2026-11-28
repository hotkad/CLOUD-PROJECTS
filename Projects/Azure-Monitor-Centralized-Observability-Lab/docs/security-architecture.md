# Security Architecture and Design Decisions

## 1. Security objectives

The design aims to provide:
- Centralized, queryable telemetry.
- Least-privilege access to monitoring data.
- Controlled data ingestion and retention.
- Selective guest event collection.
- Application and infrastructure visibility.
- Actionable alerting for a defined performance condition.
- Reduced exposure of assessment and environment identifiers in published artifacts.

## 2. Trust boundaries and data flows

### Identity and management plane

Azure administrators configure workspace settings, diagnostic settings, DCR associations, VM Insights and alert rules through Azure Resource Manager. Access should be limited to the roles required to perform those operations.

The log-examiner group receives Log Analytics Reader at the workspace scope. This is a read-only monitoring role, not a general resource-management role.

### Telemetry plane

- App Service emits application telemetry to workspace-based Application Insights.
- App Service diagnostic settings route HTTP logs to the workspace.
- AMA on VM1 retrieves data according to the associated DCR.
- VM Insights collects performance and operational telemetry.
- The availability/connectivity monitor probes the specified endpoint and sends supported results to the workspace.

### Alerting plane

The Azure Monitor metric alert evaluates Linux-VM's Percentage CPU metric and invokes AG1 when the average exceeds 80. The action group routes the notification to an email receiver.

## 3. Architecture decisions

| Decision | Rationale | Trade-off / risk |
|---|---|---|
| One designated Log Analytics workspace | Centralizes telemetry and query operations | Workspace outage, access misconfiguration or cap exhaustion can affect multiple monitoring paths |
| 60-day retention | Meets the lab retention requirement | Longer retention increases cost; retention is not a substitute for archival/compliance policy |
| 200-GB daily cap | Controls ingestion volume | Cap behavior can interrupt collection; it is not an absolute hard billing limit |
| Log Analytics Reader for examiner group | Read-only access at workspace scope | Workspace readers can inspect a broad set of workspace data; avoid placing sensitive data in logs |
| Workspace-based Application Insights | Consolidates app telemetry with the workspace | Application telemetry volume and sampling must be monitored |
| Disable Snapshot Debugger logging only | Meets the stated requirement while preserving other telemetry | Confirm the precise setting; do not disable general diagnostics |
| AMA with DCR | Central policy-driven guest collection | Agent health, DCR association and data-source compatibility must be monitored |
| Event filtering | Collects only requested event categories | Incorrect XPath can omit important events or collect excessive data |
| VM Insights | Adds VM performance and dependency visibility | Additional telemetry and ingestion cost |
| Metric alert with action group | Separates detection condition from notification destination | Incorrect scope, threshold or receiver can create missed or noisy alerts |

## 4. Threat model

| Threat | Impact | Mitigation / validation |
|---|---|---|
| Excessive workspace permissions | Unauthorized access to operational and application logs | Assign Log Analytics Reader only to the approved group; review inherited role assignments |
| Credentials or tenant identifiers published | Account compromise or environment disclosure | Never commit credentials, TAPs, tenant IDs, subscription IDs or private IP/public IP values |
| Daily cap reached | Monitoring data stops or is limited | Monitor ingestion volume, tune collection and alert on cap usage where supported |
| DCR misconfiguration | Missing or excessive guest telemetry | Review XPath, data source, streams, destination and VM association |
| AMA unhealthy | Guest telemetry gap | Check extension state, agent health and Heartbeat |
| IIS logs absent | Missing web-server telemetry | Verify IIS installation, W3C logging and file paths |
| Snapshot Debugger remains enabled | Collection contrary to lab requirement | Verify the specific App Service/Application Insights setting |
| Public endpoint exposed unnecessarily | Increased attack surface | Restrict inbound sources, expose only required listener and use TLS where applicable |
| Alert mis-scoped | Wrong workload monitored | Confirm alert scope is Linux-VM |
| Email action group invalid | Alert notification not delivered | Validate receiver, complete any required verification and test through approved workflow |
| Workspace destination mismatch | Telemetry split across workspaces | Verify every diagnostic setting, DCR and Application Insights association |

## 5. Least-privilege considerations

- Use Log Analytics Reader for read-only log examination.
- Avoid assigning subscription-wide roles when workspace scope is sufficient.
- Use existing Azure resources rather than creating duplicates.
- Keep the DCR associated only with the VM(s) that require its collection profile.
- Avoid collecting all Security events when the requirement is only Audit Failure.
- Do not log credentials, tokens, personal data or unnecessary request payloads.
- Keep the actual notification recipient and IP addresses in the assessment environment, not in this public repository.

## 6. Residual risk and production recommendations

For production adoption, add:
- Alerting for workspace ingestion anomalies and daily-cap approach.
- Access reviews for workspace roles and diagnostic settings.
- Data classification and redaction controls for application logs.
- DCR change control and versioned configuration.
- Agent health and data freshness alerts.
- A documented network probe source/destination and approved inbound rules.
- TLS validation and certificate-expiry monitoring for HTTP services.
- Alert delivery testing and escalation ownership.
- Cost allocation and ingestion optimization.
- Retention policy review against legal, regulatory and business requirements.
