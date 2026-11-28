# Azure Monitor — Centralized Observability and Alerting Lab

**Status: In progress — implementation requirements documented; deployment and end-to-end validation are not yet evidenced.**

## 1. Executive summary

This standalone Azure Monitor lab documents the design and configuration of centralized monitoring for an Azure environment containing a Windows virtual machine, an Azure App Service running .NET, and a Linux monitoring source. The intended outcome is a single Log Analytics workspace receiving application telemetry, App Service HTTP logs, guest operating system events and IIS logs, with VM performance visibility, network availability monitoring and CPU email alerting.

The project demonstrates practical cloud operations and security engineering across observability, identity-based access, data collection governance, telemetry routing, alert design and operational validation.

> **Evidence boundary:** The captured portal screenshot shows the DCR creation workflow at **Collect and deliver**, with IIS Logs and Windows Event Logs listed and both destinations set to the Log Analytics workspace. The screenshot does not show the detailed event XPath filters or a completed deployment. Other requirements in this repository are documented as the target design, not claimed as completed controls.

## 2. Business problem and objectives

Without centralized telemetry, infrastructure and application faults can be difficult to correlate. Incomplete collection, excessive event ingestion, weak workspace permissions or missing alerts can reduce operational visibility and delay incident response.

The lab objectives are to:

- Establish a centralized Log Analytics workspace with a defined 60-day retention period.
- Configure a 200-GB daily ingestion cap.
- Grant a designated log-examiner group read-only workspace access.
- Enable workspace-based Application Insights for a .NET App Service.
- Disable .NET Core Snapshot Debugger logging without disabling general application telemetry.
- Route App Service HTTP diagnostic logs to the workspace.
- Deploy Azure Monitor Agent (AMA) and a Data Collection Rule (DCR) for IIS and selected Windows event telemetry.
- Enable VM Insights.
- Configure an availability/connectivity test from a Linux source to the Windows VM public endpoint, with telemetry routed to the workspace.
- Configure an action group and an average CPU metric alert for the Linux VM.

## 3. Scope and sanitized resource inventory

All resource names below are generic lab aliases. Public IP addresses, tenant identifiers, temporary credentials and environment-specific numeric suffixes have deliberately been excluded.

| Component | Sanitized name | Intended role |
|---|---|---|
| Resource group | `RG1` | Lab deployment scope |
| Log Analytics workspace | `LogAnalytics1` | Central telemetry destination |
| Windows VM | `VM1` | AMA, DCR, IIS and Windows event collection |
| Linux VM | `Linux-VM` | Source for availability/connectivity monitoring and CPU alert |
| Azure App Service | `AzureWebApp1` | .NET application telemetry and HTTP diagnostics |
| Entra security group | `AppLogExaminers` | Read-only log access |
| Data collection rule | `DCR-VM1` | Guest data collection configuration |
| Action group | `AG1` | Email notification target |
| Metric alert | `LinuxVM-HighCPU-Alert` | Average CPU threshold alert |
| Connection/availability monitor | `LinuxVM-to-VM1` | Source-to-destination monitoring |

## 4. Target architecture

The target architecture is represented in [architecture.mmd](diagrams/architecture.mmd).

### Telemetry paths

1. **Application telemetry:** Azure App Service → Application Insights (workspace-based) → LogAnalytics1.
2. **App Service diagnostics:** Azure App Service diagnostic setting → LogAnalytics1 (HTTP log category).
3. **Guest telemetry:** VM1 → Azure Monitor Agent → DCR-VM1 → LogAnalytics1.
4. **VM performance:** VM1 → VM Insights / Azure Monitor → LogAnalytics1.
5. **Network availability:** Linux-VM → VM1 public endpoint → monitoring service → LogAnalytics1.
6. **Alerting:** Linux-VM Percentage CPU metric → Azure Monitor metric alert → AG1 → email receiver.

## 5. Required configuration

### Log Analytics

| Setting | Target |
|---|---|
| Workspace | LogAnalytics1 |
| Retention | 60 days |
| Daily cap | Enabled; 200 GB/day |
| Access | Log Analytics Reader for AppLogExaminers at workspace scope |

### Application monitoring

| Setting | Target |
|---|---|
| App Service | AzureWebApp1 |
| Runtime | .NET |
| Application Insights | Enabled; workspace-based |
| Workspace | LogAnalytics1 |
| .NET Core Snapshot Debugger logging | Disabled |
| Diagnostic category | App Service HTTP logs (portal category commonly shown as AppServiceHTTPLogs) |
| Diagnostic destination | LogAnalytics1 |

### VM monitoring

| Data source | Required selection |
|---|---|
| IIS | IIS W3C logs |
| Security | Audit Failure events only |
| System | Critical and Error |
| Application | Critical and Error |
| Agent | Azure Monitor Agent |
| Destination | LogAnalytics1 |
| VM Insights | Enabled on VM1 |

The intended Windows event XPath filters are documented in [implementation-runbook.md](docs/implementation-runbook.md). Confirm the exact accepted filter syntax in the DCR editor before deployment.

### Alerting

| Setting | Target |
|---|---|
| Action group | AG1 |
| Email receiver | Sanitized placeholder: alerts@example.com |
| Alert scope | Linux-VM |
| Metric | Percentage CPU |
| Aggregation | Average |
| Operator | Greater than |
| Threshold | 80 |

The original assessment recipient has been replaced with a non-operational example address in this public portfolio copy.

## 6. Security architecture decisions

- **Centralized workspace:** provides a single query and retention boundary for supported telemetry.
- **Least-privilege workspace access:** Log Analytics Reader is used instead of Contributor or Owner.
- **Workspace-based Application Insights:** keeps application telemetry associated with the designated Log Analytics workspace.
- **AMA and DCR:** define guest telemetry collection centrally rather than relying on the retired legacy Log Analytics agent.
- **Selective event collection:** limits collection to the requested Security audit failures and Critical/Error events in System and Application logs.
- **Explicit daily cap:** provides an ingestion control, while recognizing that Azure daily-cap behavior is not an absolute hard billing cutoff.
- **Separate alert action group:** allows alert routing to be reused and managed independently from the metric condition.

Further rationale and trade-offs are recorded in [security-architecture.md](docs/security-architecture.md).

## 7. Implementation workstreams

1. Create LogAnalytics1 and configure retention, daily cap and workspace RBAC.
2. Configure workspace-based Application Insights for AzureWebApp1.
3. Disable Snapshot Debugger logging and route HTTP diagnostic logs to LogAnalytics1.
4. Install AMA on VM1 and create DCR-VM1.
5. Configure IIS and Windows event data sources and their Log Analytics destination.
6. Enable VM Insights.
7. Configure source-to-destination availability/connectivity monitoring.
8. Create AG1 and the Linux VM CPU metric alert.
9. Validate ingestion, permissions, monitor status and alert configuration.

The detailed procedure is in [implementation-runbook.md](docs/implementation-runbook.md).

## 8. Validation approach

Validation must distinguish **configuration exists** from **telemetry is actually arriving**. The test matrix in [validation-and-testing.md](docs/validation-and-testing.md) includes workspace settings, RBAC, AMA heartbeat, IIS and Windows event ingestion, App Service tables, VM Insights, availability monitor health and alert criteria.

Useful Log Analytics tables may include:

- `Heartbeat`
- `W3CIISLog`
- `Event`
- `AppServiceHTTPLogs`
- `AppRequests`
- `AppExceptions`
- `AppTraces`

Table availability depends on the selected data source, resource diagnostic categories, workspace-based Application Insights configuration and actual telemetry generation.

## 9. Current evidence and status

The supplied screenshot is an intermediate DCR configuration view. It visibly confirms:

- The DCR wizard is on **Collect and deliver**.
- An **IIS Logs** data source is listed.
- A **Windows Event Logs** data source is listed.
- Both displayed destinations are Log Analytics Workspaces.
- Both destination details show the sanitized workspace alias `LogAnalytics1`.

It does **not** independently prove:

- The Windows event XPath filters are correct.
- The DCR was created successfully.
- The DCR is associated with VM1.
- AMA is provisioned and reporting.
- Data has arrived in the workspace.
- VM Insights or the availability monitor is healthy.
- The action group or CPU alert has been deployed or tested.

See [evidence/README.md](evidence/README.md) for the evidence register. No IP addresses, credentials, tenant IDs or original assessment sign-in details are included.

## 10. Operational considerations and limitations

- A daily cap can cause collection to stop or be limited after the cap is reached; it is not a guarantee of a strict maximum billable ingestion amount.
- Retention settings and table-level retention can differ; verify the effective retention configuration for the relevant tables.
- A DCR can exist without successful collection. Verify agent health, association, supported data source configuration and ingestion.
- IIS collection requires IIS and correctly formatted W3C logs on the VM.
- Application Insights being enabled does not by itself prove that requests or exceptions are being emitted by the application.
- VM Insights and a custom DCR are related but distinct configurations.
- A network monitor's supported protocols and endpoint requirements must be checked against the specific monitor type selected in the portal. Do not label a TCP probe as an HTTP application test.
- Public endpoint monitoring requires the target service to listen on the tested port and allow the probe path through NSGs, host firewall and application configuration.
- The example email receiver is intentionally non-operational; configure the actual approved recipient only in the assessment environment.

## 11. Supporting documentation

- [Requirements and acceptance criteria](docs/requirements-and-scope.md)
- [Implementation runbook](docs/implementation-runbook.md)
- [Security architecture and design decisions](docs/security-architecture.md)
- [Architecture diagram](diagrams/architecture.mmd)
- [Validation and test plan](docs/validation-and-testing.md)
- [Troubleshooting and remediation](docs/troubleshooting-and-remediation.md)
- [Evidence register](evidence/README.md)

## 12. Microsoft Learn references

- [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Log Analytics workspace overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [Manage data retention](https://learn.microsoft.com/azure/azure-monitor/logs/data-retention-configure)
- [Azure Monitor daily cap](https://learn.microsoft.com/azure/azure-monitor/logs/daily-cap)
- [Azure Monitor Agent overview](https://learn.microsoft.com/azure/azure-monitor/agents/azure-monitor-agent-overview)
- [Data collection rules](https://learn.microsoft.com/azure/azure-monitor/data-collection/data-collection-rule-overview)
- [Collect Windows events with AMA](https://learn.microsoft.com/azure/azure-monitor/vm/data-collection-windows-events)
- [Collect IIS logs with AMA](https://learn.microsoft.com/azure/azure-monitor/vm/data-collection-iis)
- [VM Insights](https://learn.microsoft.com/azure/azure-monitor/vm/vminsights-overview)
- [Application Insights for Azure App Service](https://learn.microsoft.com/azure/azure-monitor/app/azure-web-apps)
- [Diagnostic settings](https://learn.microsoft.com/azure/azure-monitor/platform/diagnostic-settings)
- [Azure Monitor alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)
- [Action groups](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Network Watcher Connection Monitor](https://learn.microsoft.com/azure/network-watcher/connection-monitor-overview)

---

**Project classification:** Azure monitoring, observability, cloud operations and security telemetry.  
**Repository placement:** Standalone project under `CLOUD-PROJECTS/Projects`; separate from the GSA workstream.
