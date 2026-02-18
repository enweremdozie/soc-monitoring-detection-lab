SOC Monitoring & Threat Detection Lab (Splunk SIEM)
Project Overview

This project simulates a Security Operations Center (SOC) environment using Splunk Enterprise to monitor Windows authentication activity and detect suspicious login behavior.

The lab focuses on detecting and investigating common real-world attacks such as brute-force attempts and password spraying through log analysis and correlation.



Objectives

Ingest Windows Security logs into Splunk SIEM

Monitor authentication events in real time

Develop detection logic for suspicious login activity

Perform incident investigation using event correlation

Build SOC-style dashboards for monitoring and triage



Lab Architecture

Environment Components:

Windows VM (log source)

Splunk Enterprise (SIEM platform)

Splunk Universal Forwarder (log ingestion)

VirtualBox isolated lab network

Data Source:

Windows Security Event Logs

Key Events Monitored:

4624 — Successful Login

4625 — Failed Login

4634 — Logoff

4672 — Special Privileges Assigned



Detection Use Cases Implemented
Failed Login Monitoring:

Identifies spikes in authentication failures indicating possible attack activity.

Brute Force Detection:

Detects multiple failed logins followed by successful authentication for the same account.

Password Spraying Detection:

Identifies a single source attempting authentication across multiple user accounts.

Suspicious Login Investigation:

Correlates login events to reconstruct authentication timelines and identify login sources.



SOC Dashboard Panels

The monitoring dashboard includes:

Failed Logins Over Time

Top Targeted Accounts

Successful Logins by Type

Brute Force Success Detection

Password Spraying Detection

Dashboards operate in near real-time to simulate SOC monitoring workflows.



Investigation Workflow

Alerts are investigated using pivot searches to:

Reconstruct authentication timelines

Identify login sources (IP / workstation)

Analyze logon methods (interactive, network, RDP)

Review post-login activity and privilege assignment



Incident Response Playbook

A structured analyst playbook was created to standardize investigation steps:

Validate alert conditions

Identify login method and source

Analyze user activity timeline

Determine scope and impact

Escalate or close incident



Skills Demonstrated

SIEM Operations (Splunk)

Security Log Analysis

Detection Engineering Fundamentals

Incident Investigation & Triage

Threat Behavior Analysis

SOC Workflow Simulation



Future Improvements

Add Sysmon telemetry

Implement automated alert actions

Integrate MITRE ATT&CK mapping

Simulate lateral movement scenarios