# Microsoft Sentinel Security Home-Lab
## 1. Project Overview
This project implements a basic Microsoft Sentinel environment which collects security related information from a Windows VM that is non-public.

This is not a Honeypot project, the objective was to understand how Windows security events can be collected, centralised, queried and analysed to identify potentially suspicious authentication activity. 

## 2. Architecture Components
Windows VM - This is the monitored endpoint, it is not a honeypot as the VM was configured to be non-public. It is a A standard internal Windows client or server sending its own logs to Sentinel via the Azure Monitor Agent (AMA).

Azure Monitor Agent (AMA) - Software installed within the Windows VM that collects the telemetry. Such as security events etc. The collected info is sent to the log analytics workspace. This is paired with a Data Collection Rule (DCR), which tells the AMA which which logs to grab and where to send them.

Data Collection Rule (DCR) - Defines which data is collected and its destination.

Log Analytics Workspace - Central Database where all the logs from the Windows VM are stored, indexed, and queried.

Microsoft Sentinel - Cloud Native SIEM and SOAR platform that collects security incidents and alerts from the log analytic workspace.

Kusto Query Language (KQL) - Used to query and analyse security events.

## 3. Telemetry Flow

The lab follows this general sequence:

The Windows virtual machine generates security events during system activity, including unsuccessful authentication attempts.
Azure Monitor Agent collects the selected Windows security events.
The Data Collection Rule determines which events are collected and where they are sent.
The collected telemetry is ingested into the Log Analytics workspace.
Microsoft Sentinel uses the workspace data to perform security monitoring and detection.
Scheduled analytics rules evaluate the events against defined detection conditions.
When a rule matches, Sentinel can generate an alert and create an incident for investigation.

## 4. Environment Limitations

This is an educational lab environment rather than a production SOC deployment.

The environment uses a single Windows virtual machine and controlled authentication tests. It does not represent enterprise-scale monitoring or demonstrate detection of real external attackers.
