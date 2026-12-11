# Monitoring and Detection Setup

## Azure Monitor Agent (AMA) and Data Collection Rule (DCR)
The Windows Security Events via AMA data connector was configured through Microsoft Sentinel.

During the setup, the Windows VM (`VMSOCWindows`) was selected as the target machine and a Data Collection Rule named `DCR-Windows-Security` was created.

This configuration deployed the Azure Monitor Agent (AMA) extension to the VM and associated the DCR with it.

The Azure Monitor Agent collects the selected Windows Security events, while the DCR defines which events are collected and where the telemetry is sent.

### Steps taken to configure the AMA and DCR
1. Open Microsoft Sentinel
2. Go to **Content Hub**
3. Search and Install `Windows Security Events by AMA`
4. Select it and click on `Open connector page`
5. Create `Data collection Rule`
6. Select the VM for our project
7. Selected Common event collection level
8. Complete

Following these steps, Azure will handle the deployment automatically. A DCR will be created and associated with the selected VM. An AMA will automatically be created with the selected VM

### Extension Overview
![Azure Resource Group](../Screenshots/DataCollectionRule.png)
![Azure Resource Group](../Screenshots/AzureMonitorWindowsAgent.png)

## Telemetry Collection 
After configuring the Windows Security Events via AMA connector and the associated Data Collection Rule, Windows Security events from the VM were forwarded to the Log Analytics workspace.

The SecurityEvent table was queried using Kusto Query Language (KQL) to verify the collected events and inspect the available Windows security activity.

This provided an overview of the different types of Windows events collected by the workspace

![Azure Resource Group](../Screenshots/TelemetryOverview.png)

To verify that the monitoring setup was working, I performed a controlled failed login attempt I performed a controlled failed login attempt on the Windows virtual machine. The resulting Windows Security event (Event ID 4625) was collected and made available in the Log Analytics workspace.

A KQL query within the Microsoft Sentinel Logs was run to investigate the event and including relevant information about the event.

![Azure Resource Group](../Screenshots/FailedLogonInvestigation.png)

## KQL Queries

## Analytics Rule
