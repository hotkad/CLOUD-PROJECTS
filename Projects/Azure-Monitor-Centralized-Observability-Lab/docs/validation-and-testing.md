# Validation and Testing Plan

## Validation principles

A resource being present in Azure does not prove that it is correctly configured or producing data. Record both configuration evidence and runtime evidence. Do not mark a test as passed until the expected result has been observed.

## Test matrix

| Test ID | Area | Validation | Expected result | Evidence status |
|---|---|---|---|---|
| AM-001 | Workspace | Inspect workspace properties | LogAnalytics1 in RG1 | Pending |
| AM-002 | Retention | Inspect workspace/table retention | 60 days as required | Pending |
| AM-003 | Daily cap | Inspect daily cap configuration | Enabled; 200 GB/day | Pending |
| AM-004 | RBAC | Inspect workspace IAM assignments | Log Analytics Reader for approved group at workspace scope | Pending |
| AM-005 | Application Insights | Inspect App Service and AI workspace association | Enabled and linked to LogAnalytics1 | Pending |
| AM-006 | Snapshot Debugger | Inspect specific .NET Snapshot Debugger setting | Disabled | Pending |
| AM-007 | HTTP diagnostics | Inspect App Service diagnostic setting | HTTP category routed to LogAnalytics1 | Pending |
| AM-008 | AMA | Inspect VM1 extension and agent health | Azure Monitor Agent provisioned and healthy | Pending |
| AM-009 | DCR association | Inspect DCR resources | DCR-VM1 associated with VM1 | Pending |
| AM-010 | IIS | Inspect DCR data source and query W3CIISLog | IIS records appear when generated | Pending |
| AM-011 | Security | Inspect Audit Failure filter and query Event | Audit failure records collected when generated | Pending |
| AM-012 | System | Inspect System XPath and query Event | Critical/Error records collected | Pending |
| AM-013 | Application | Inspect Application XPath and query Event | Critical/Error records collected | Pending |
| AM-014 | VM Insights | Inspect Insights configuration and VM monitoring state | VM1 monitored | Pending |
| AM-015 | Availability | Inspect source, destination, protocol and monitor status | Linux-VM monitors VM1 endpoint using required application-layer protocol | Pending |
| AM-016 | Workspace routing | Inspect monitor destination and resulting data | Supported monitor telemetry appears in LogAnalytics1 | Pending |
| AM-017 | Action group | Inspect AG1 notification configuration | Email receiver configured in assessment environment | Pending |
| AM-018 | CPU alert | Inspect alert scope and condition | Linux-VM; Percentage CPU; Average; Greater than 80 | Pending |
| AM-019 | Alert action | Inspect alert actions | AG1 associated | Pending |

## Log Analytics query examples

### VM heartbeat

```kusto
Heartbeat
| where TimeGenerated > ago(24h)
| where Computer contains "VM1"
| project TimeGenerated, Computer, OSType, Category
| order by TimeGenerated desc
```

Expected: recent heartbeat records from VM1. If no results appear, check VM name representation, AMA health, DCR association, workspace destination and ingestion delay.

### IIS logs

```kusto
W3CIISLog
| where TimeGenerated > ago(24h)
| where Computer contains "VM1"
| project TimeGenerated, Computer, sSiteName, csMethod, csUriStem, scStatus
| order by TimeGenerated desc
```

Expected: IIS records after requests have been processed and the agent has collected the log files.

### Windows events

```kusto
Event
| where TimeGenerated > ago(24h)
| where Computer contains "VM1"
| project TimeGenerated, Computer, EventLog, EventLevelName,
          EventID, RenderedDescription
| order by TimeGenerated desc
```

Expected: only the event categories configured in the DCR. The query is a general inspection query; verify the actual channel and event levels rather than treating any returned record as proof of every filter.

### App Service HTTP logs

```kusto
AppServiceHTTPLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated, CsMethod, CsUriStem, ScStatus
| order by TimeGenerated desc
```

Expected: HTTP request diagnostic records if the category is enabled, the app receives traffic and the workspace has ingested the records.

### Application Insights requests

```kusto
AppRequests
| where TimeGenerated > ago(24h)
| project TimeGenerated, Name, Url, ResultCode, Success, DurationMs
| order by TimeGenerated desc
```

### Application Insights exceptions

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, Type, ProblemId, OuterMessage
| order by TimeGenerated desc
```

Table schemas can vary with the telemetry source and workspace configuration. If a table is unavailable, inspect the workspace Tables view and verify that the corresponding diagnostic category or Application Insights instrumentation is enabled.

## Evidence capture requirements

For each test, capture:
- Azure resource name using sanitized aliases.
- Relevant configuration blade and selected values.
- Provisioning or health status.
- Timestamp where useful.
- Query and result for data ingestion tests.
- No credentials, tokens, tenant/subscription identifiers, personal data or IP addresses.

## Current test status

The available DCR screenshot is intermediate evidence only. It shows IIS Logs and Windows Event Logs data source entries and the LogAnalytics1 destination. It does not prove the individual Windows event filters or successful DCR deployment. All test IDs remain pending until corresponding evidence is captured.
