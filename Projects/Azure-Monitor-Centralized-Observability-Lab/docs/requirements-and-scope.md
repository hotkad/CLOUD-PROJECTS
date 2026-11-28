# Requirements, Scope and Acceptance Criteria

## Business context

The lab requires centralized monitoring for an Azure environment with an App Service and virtual machines. The goal is to collect relevant application, guest OS and network telemetry, retain it in a designated workspace, and notify an operator when Linux VM CPU utilization crosses a defined threshold.

## In scope

### Workspace and access
- Create a Log Analytics workspace named `LogAnalytics1` in resource group `RG1`.
- Configure 60-day retention.
- Enable a 200-GB daily cap.
- Assign the `Log Analytics Reader` role to the designated log-examiner group at workspace scope.

### App Service
- Monitor the existing .NET App Service using Application Insights.
- Use LogAnalytics1 as the Application Insights workspace.
- Disable .NET Core Snapshot Debugger logging.
- Route App Service HTTP diagnostic logs to LogAnalytics1.

### Windows VM
- Collect guest telemetry from VM1 with Azure Monitor Agent.
- Create and associate a DCR.
- Collect IIS logs.
- Collect Security audit failure events.
- Collect Critical and Error events from System and Application logs.
- Enable VM Insights.

### Availability monitoring
- Use Linux-VM as the monitoring source.
- Monitor the VM1 public endpoint.
- Store supported monitoring data in LogAnalytics1.
- Confirm the selected monitor type and protocol satisfy the assessment's HTTP availability requirement.

### Alerting
- Create action group AG1.
- Configure an email receiver.
- Create a metric alert scoped to Linux-VM for Percentage CPU, Average, Greater than 80.
- Associate AG1 with the alert.

## Out of scope

- Building new virtual machines or networks unless the assessment environment is missing a required resource and explicitly directs creation.
- Deploying Azure Sentinel / Microsoft Sentinel.
- Creating additional Log Analytics workspaces.
- Replacing existing application or network architecture.
- Publishing real public IP addresses, tenant identifiers, credentials, or customer-specific values.
- Claiming production-grade monitoring coverage beyond the configured lab requirements.

## Acceptance criteria

| ID | Acceptance criterion |
|---|---|
| AM-01 | LogAnalytics1 exists in RG1. |
| AM-02 | Workspace retention is configured to 60 days. |
| AM-03 | Daily cap is enabled and set to 200 GB. |
| AM-04 | Log Analytics Reader is assigned to the log-examiner group at workspace scope. |
| AM-05 | Application Insights is enabled for AzureWebApp1 and linked to LogAnalytics1. |
| AM-06 | .NET Core Snapshot Debugger logging is disabled. |
| AM-07 | App Service HTTP logs are routed to LogAnalytics1. |
| AM-08 | AMA is installed and healthy on VM1. |
| AM-09 | DCR-VM1 is associated with VM1 and routes required data to LogAnalytics1. |
| AM-10 | IIS logs are selected for collection. |
| AM-11 | Security audit failure events are selected. |
| AM-12 | System Critical/Error events are selected. |
| AM-13 | Application Critical/Error events are selected. |
| AM-14 | VM Insights is enabled for VM1. |
| AM-15 | Availability/connectivity monitoring uses Linux-VM as source and VM1 public endpoint as destination. |
| AM-16 | The monitor writes supported telemetry to LogAnalytics1. |
| AM-17 | AG1 exists and has an email receiver. |
| AM-18 | Linux-VM CPU alert uses Percentage CPU / Average / Greater than / 80. |
| AM-19 | The CPU alert invokes AG1. |

## Constraints and assumptions

- Existing resources are to be reused.
- All created Azure objects belong in RG1 unless a service-specific regional requirement dictates otherwise.
- Use defaults unless a different value is necessary to satisfy an acceptance criterion.
- The exact public IP addresses are intentionally excluded from this repository.
- The assessment's email address and environment-specific identifiers are not reproduced in the public portfolio copy.
- Resource presence and successful data ingestion must be validated separately.
