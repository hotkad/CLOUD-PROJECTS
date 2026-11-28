# Implementation Runbook

This runbook records the intended portal workflow. It is not a claim that every step has been completed. Record actual deployment outcomes and timestamps in the evidence register.

## 1. Pre-deployment checks

1. Sign in using the assessment-provided identity and current approved authentication method. Never store a Temporary Access Pass or password in this repository.
2. Confirm the active subscription and resource group are correct.
3. Confirm the existing resources: VNET1, VM1, AzureWebApp1 and Linux-VM.
4. Verify the OS and region of each VM.
5. Confirm VM1 has IIS installed and is generating W3C logs.
6. Confirm Linux-VM and VM1 have the required endpoint connectivity and public endpoint configuration.
7. Record resource names and configuration evidence without copying tenant IDs, public IPs or credentials.

## 2. Create Log Analytics workspace

1. Open **Log Analytics workspaces** in Azure portal.
2. Select **Create**.
3. Select the existing subscription and resource group RG1.
4. Set workspace name to `LogAnalytics1`.
5. Select the required region, preferably consistent with the existing monitoring resources where supported.
6. Review and create.
7. Wait for provisioning to succeed.

### Configure retention

1. Open LogAnalytics1.
2. Open **Usage and estimated costs** / workspace data retention settings.
3. Set the workspace retention target to 60 days.
4. Save and verify the effective setting.

Check table-level retention overrides where relevant; workspace retention alone may not represent every table's effective retention.

### Configure daily cap

1. Open **Usage and estimated costs**.
2. Open **Daily cap**.
3. Enable the cap and set 200 GB/day.
4. Save and verify.

**Operational caveat:** Azure daily cap behavior is not an absolute hard billing ceiling. Data collection may be throttled or stopped after the configured limit and some overage can occur. Treat this as a cost/ingestion safeguard that can affect monitoring continuity.

### Assign workspace read access

1. Open LogAnalytics1 → **Access control (IAM)**.
2. Select **Add role assignment**.
3. Select **Log Analytics Reader**.
4. Select the designated log-examiner security group.
5. Assign at the LogAnalytics1 workspace scope.
6. Verify the principal, role and scope.

Do not use Owner, Contributor or Log Analytics Contributor for a read-only requirement.

## 3. Configure App Service monitoring

### Application Insights

1. Open the existing Azure App Service.
2. Open **Application Insights** under Monitoring.
3. Enable Application Insights or inspect the existing resource.
4. Use a workspace-based Application Insights resource.
5. Select LogAnalytics1 as its Log Analytics workspace.
6. Apply the configuration.
7. Verify the Application Insights resource's workspace association.

Do not create duplicate Application Insights resources if a suitable resource is already linked.

### Snapshot Debugger

1. Inspect the App Service / Application Insights configuration for the .NET Snapshot Debugger setting.
2. Disable the .NET Core Snapshot Debugger logging/instrumentation required by the assessment.
3. Do not disable Application Insights or unrelated telemetry.
4. Capture the resulting setting.

The exact portal location can vary with the App Service runtime and instrumentation configuration. Verify the specific Snapshot Debugger control rather than assuming a generic application logging switch is equivalent.

### HTTP diagnostic logs

1. Open App Service → **Diagnostic settings**.
2. Add a diagnostic setting.
3. Select the HTTP log category exposed by the resource (commonly `AppServiceHTTPLogs`).
4. Select **Send to Log Analytics workspace**.
5. Choose LogAnalytics1.
6. Save.
7. Verify the diagnostic setting and destination.

## 4. Configure VM1 guest monitoring

### Install Azure Monitor Agent

1. Open VM1.
2. Open **Extensions + applications**.
3. Add **Azure Monitor Agent** for Windows if it is not already installed.
4. Wait for provisioning to succeed.
5. Verify the agent extension and status.

Do not install the legacy Microsoft Monitoring Agent (MMA) for this requirement.

### Create the DCR

1. Open **Monitor** → **Data Collection Rules**.
2. Select **Create**.
3. Name the rule `DCR-VM1`.
4. Select RG1 and the supported region.
5. Select Windows as the platform type.
6. On **Resources**, associate VM1.
7. On **Collect and deliver**, add the required data sources.

### IIS logs

1. Add **IIS Logs** as a data source.
2. Confirm the configured file pattern matches the actual IIS W3C log location.
3. Verify IIS is installed and logs are being written.
4. Set the destination to LogAnalytics1.

### Windows event logs

Use Windows Event Logs data source(s). Where the DCR editor accepts custom XPath, the following filters express the requested event selection:

**Security — Audit Failure keyword**
```text
Security!*[System[(band(Keywords,4503599627370496))]]
```

**System — Critical and Error**
```text
System!*[System[(Level=1 or Level=2)]]
```

**Application — Critical and Error**
```text
Application!*[System[(Level=1 or Level=2)]]
```

Event levels: 1 = Critical, 2 = Error, 3 = Warning, 4 = Information, 5 = Verbose.

The Audit Failure keyword mask is intended to select failure-audit events. Validate the filter in the DCR editor and inspect the collected records; do not assume that selecting the Security channel without a filter meets the requirement.

1. Add the Windows Event Logs data source.
2. Enter the required channel and event filters.
3. Ensure all required streams flow to the Log Analytics destination.
4. Confirm the destination is LogAnalytics1.
5. Review and create the DCR.
6. Confirm DCR provisioning succeeded and VM1 is associated.

### Enable VM Insights

1. Open Azure Monitor → **Virtual Machines** / **VM Insights**.
2. Select VM1.
3. Enable Insights using LogAnalytics1 where prompted.
4. Configure the required performance collection.
5. Verify VM Insights reports the VM as monitored.

Installing AMA and associating a custom DCR should not be treated as proof that VM Insights is enabled. Validate its own configuration and monitoring status.

## 5. Configure network availability/connectivity monitoring

1. Confirm Linux-VM exists and is running.
2. Confirm the VM1 public endpoint and intended application listener.
3. Open Network Watcher / the relevant Azure Monitor network monitoring workflow.
4. Create a monitor using Linux-VM as the source and VM1's public endpoint as the destination.
5. Select the test protocol and port that actually satisfy the assessment's HTTP requirement.
6. Select LogAnalytics1 as the destination workspace if the chosen monitor supports workspace routing.
7. Deploy and verify test results.

**Protocol validation is mandatory:** Connection Monitor capabilities depend on the monitor version and selected test configuration. Do not record an HTTP test if the configuration actually performs only TCP or ICMP reachability. If the requirement is application-layer HTTP availability, use a supported HTTP/HTTPS availability test and document its source-location and workspace capabilities. Keep the assessment's source and destination requirements intact.

Check NSGs, routing, host firewall, listener bindings, application response and public endpoint rules. Do not publish the actual IP addresses.

## 6. Configure email action group and CPU alert

### Action group

1. Open Monitor → Alerts → Action groups.
2. Create action group `AG1` in RG1.
3. Add an email notification receiver.
4. Use the approved assessment recipient in the assessment tenant; do not place that address in this public repository.
5. Review and create.
6. Verify the receiver configuration.

### Metric alert

1. Open Monitor → Alerts → Create → Alert rule.
2. Set scope to Linux-VM only.
3. Add the Percentage CPU metric.
4. Set aggregation to Average.
5. Set operator to Greater than.
6. Set threshold to 80.
7. Associate AG1 under Actions.
8. Name the rule `LinuxVM-HighCPU-Alert`.
9. Enable the rule and create it.
10. Verify scope, signal, aggregation, operator, threshold and action group.

Do not deliberately stress the VM merely to prove the alert unless the assessment explicitly requires a live firing test and the environment permits it.

## 7. Post-deployment verification

Run the queries in [validation-and-testing.md](validation-and-testing.md). Allow for agent and ingestion delays. A successful deployment status is not proof that the required telemetry is arriving.

## 8. Cleanup cautions

This is an assessment environment. Do not delete the pre-existing VMs, VNet, App Service or workspace as part of routine cleanup. Remove only resources explicitly created for the lab and only when instructed. Deleting a workspace or changing retention can permanently affect monitoring data.
