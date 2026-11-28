# Troubleshooting and Remediation

## Log Analytics workspace

### Workspace is not available as a destination
- Confirm the workspace deployment succeeded.
- Confirm subscription and region compatibility.
- Confirm the operator has sufficient permissions to configure the destination.

### Retention does not appear to be 60 days
- Re-open workspace data retention settings.
- Check table-level retention overrides.
- Verify the effective retention for the specific tables used by the lab.

### Daily cap setting does not match requirement
- Re-open Usage and estimated costs → Daily cap.
- Confirm the cap is enabled, not merely that a number is entered.
- Record the configured unit and value.

### Examiner cannot read logs
- Verify the group exists and the correct group was selected.
- Verify Log Analytics Reader is assigned at the workspace scope.
- Check inherited deny assignments or access restrictions.
- Allow for RBAC propagation and reauthenticate before retesting.

## Application Insights and App Service

### No Application Insights telemetry
- Verify Application Insights is enabled and workspace-based.
- Confirm the selected workspace is LogAnalytics1.
- Check application instrumentation / supported runtime configuration.
- Generate a request and allow for ingestion delay.
- Inspect AppRequests and AppExceptions.

### Snapshot Debugger setting is unclear
- Inspect the exact .NET Snapshot Debugger control for the app/runtime.
- Do not disable Application Insights as a workaround.
- Capture the setting after the change.

### No App Service HTTP logs
- Verify the HTTP diagnostic category is selected.
- Verify the destination workspace is LogAnalytics1.
- Generate HTTP requests.
- Check AppServiceHTTPLogs and the App Service diagnostic setting status.

## Azure Monitor Agent and DCR

### AMA extension fails or is not healthy
- Check VM power state and guest OS support.
- Inspect extension provisioning status and error details.
- Verify outbound connectivity to required Azure Monitor endpoints.
- Check proxy, firewall and DNS configuration.
- Confirm the agent is Azure Monitor Agent, not the legacy MMA.

### DCR exists but no records arrive
- Confirm VM1 is associated with the DCR.
- Confirm the DCR provisioning state.
- Verify the destination is LogAnalytics1.
- Check DCR data source, stream and data flow mapping.
- Check AMA health and Heartbeat.
- Allow for collection and ingestion delay.

### Windows events are missing
- Confirm channel spelling: Security, System and Application.
- Confirm XPath is valid and accepted by the DCR editor.
- Check that the relevant event types are actually generated.
- Avoid selecting every event level if the requirement is limited to Audit Failure or Critical/Error.
- Review Event table records and filter by channel and level.

### IIS records are missing
- Confirm IIS is installed and serving requests.
- Confirm W3C logging is enabled.
- Confirm log files exist and match the configured path/pattern.
- Confirm the DCR includes IIS Logs and sends the appropriate stream to LogAnalytics1.

## VM Insights

- Confirm VM Insights was explicitly enabled.
- Confirm its workspace configuration.
- Confirm AMA is healthy.
- Check the VM Insights monitoring status and required performance data.
- Do not infer VM Insights is enabled solely because a custom DCR exists.

## Availability / connectivity monitor

- Confirm Linux-VM is running and selected as source.
- Confirm the VM1 destination is correct.
- Confirm the selected test protocol actually meets the HTTP application availability requirement.
- Verify destination port, listener, NSG, host firewall, route and application response.
- Confirm the monitor supports Log Analytics workspace output and the correct workspace is selected.
- Do not report a successful HTTP check if the test only verifies TCP connection establishment or ICMP reachability.

## Action group and CPU alert

### Email notification not delivered
- Verify AG1 contains the intended receiver in the assessment environment.
- Complete any receiver verification required by Azure.
- Check alert processing rules and action group enablement.
- Use an approved test notification if available.

### CPU alert does not fire
- Verify scope is Linux-VM.
- Verify metric is Percentage CPU.
- Verify aggregation is Average.
- Verify operator is Greater than.
- Verify threshold is 80.
- Check evaluation frequency, lookback period and alert state.
- Confirm the VM is generating metric data.

### Alert fires but email is not received
- Verify AG1 is associated with the alert.
- Check action group notification status and receiver configuration.
- Check mailbox filtering and alert processing rules.
- Review Azure Monitor alert history.

## General remediation discipline

Make the smallest change that addresses the identified failure. Re-test the affected acceptance criterion and record the result. Avoid deleting/recreating resources as a first response, particularly where doing so could destroy telemetry or evidence.
