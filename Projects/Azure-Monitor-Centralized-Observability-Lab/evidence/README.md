# Evidence Register

## Evidence handling

Only genuine evidence from the assessment environment should be added. Sanitize all screenshots before committing.

Remove or obscure:
- Public and private IP addresses.
- Tenant IDs, subscription IDs and directory identifiers.
- User principal names and personal information.
- Temporary access passes, passwords, access tokens, keys and connection strings.
- Customer names or identifiers not approved for publication.
- Browser profile details and unrelated tabs where practical.

Keep enough context to identify the Azure feature and the configured value. Do not alter evidence in a way that changes the meaning of the configuration.

## Evidence currently available

### DCR — Collect and deliver (intermediate)

The supplied screenshot shows the Azure portal's **Create Data Collection Rule → Collect and deliver** page. The visible entries are:
- IIS Logs — destination type: Log Analytics Workspaces — destination: LogAnalytics1.
- Windows Event Logs — destination type: Log Analytics Workspaces — destination: LogAnalytics1.

**What this proves:** both data source types have been added to the DCR wizard and the displayed destination is the intended workspace.

**What it does not prove:** detailed Windows event filters, DCR creation, VM association, AMA health, successful ingestion or any other task completion.

The original screenshot is not embedded in this repository copy. Add a sanitized image under this directory after reviewing it for IP addresses, credentials, tenant identifiers and other sensitive information.

## Evidence still required

| Evidence ID | Screenshot / output | Purpose | Status |
|---|---|---|---|
| EV-001 | Log Analytics workspace overview | Workspace name, resource group and region | Pending |
| EV-002 | Workspace retention setting | 60-day retention | Pending |
| EV-003 | Daily cap configuration | Enabled, 200 GB/day | Pending |
| EV-004 | Workspace IAM role assignment | Log Analytics Reader and group scope | Pending |
| EV-005 | Application Insights configuration | Workspace-based association to LogAnalytics1 | Pending |
| EV-006 | Snapshot Debugger setting | Disabled state | Pending |
| EV-007 | App Service diagnostic setting | HTTP logs destination | Pending |
| EV-008 | AMA extension status | Agent provisioning | Pending |
| EV-009 | DCR data sources and XPath | IIS, Security Audit Failure, System Critical/Error, Application Critical/Error | Pending |
| EV-010 | DCR resource association and destination | VM1 and LogAnalytics1 | Pending |
| EV-011 | VM Insights status | Enabled state | Pending |
| EV-012 | Availability monitor configuration | Linux source, VM1 destination, correct HTTP protocol | Pending |
| EV-013 | Availability monitor result | Successful/failed test state and workspace routing | Pending |
| EV-014 | AG1 notification configuration | Email receiver configured | Pending |
| EV-015 | CPU alert configuration | Linux-VM, Percentage CPU, Average, >80, AG1 | Pending |
| EV-016 | Log Analytics query results | Actual data ingestion | Pending |

## Naming convention

Use descriptive, ordered filenames, for example:
- `01-log-analytics-workspace.png`
- `02-workspace-retention-and-cap.png`
- `03-workspace-rbac.png`
- `04-app-insights-workspace-association.png`
- `05-app-service-http-diagnostic-setting.png`
- `06-ama-extension-status.png`
- `07-dcr-data-sources-and-filters.png`
- `08-vm-insights-status.png`
- `09-availability-monitor.png`
- `10-action-group-and-cpu-alert.png`
- `11-log-analytics-ingestion-validation.png`

Do not add fabricated screenshots or mark pending tests as passed.
