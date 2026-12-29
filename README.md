# Lab 1 — Wazuh SIEM Deployment and Windows Endpoint Monitoring

I built a two-VM home lab to answer a practical SOC question. If someone runs a PowerShell script on a Windows endpoint, can I find the script text on the monitoring server?

**Result:** I ran a test script on Windows 10 and verified that Wazuh received PowerShell Event ID 4104 with the script text in the `scriptBlockText` field. I also confirmed that Windows Security and Sysmon events reached the server.

## Lab architecture

![Windows 10 forwards events to Wazuh on Ubuntu. The Windows 11 host accesses the dashboard and SSH over the VirtualBox host-only network.](docs/wazuh-architecture.png)

I ran both virtual machines in VirtualBox on a Windows 11 host with 16 GB of RAM. The host-only network carried monitoring traffic. A separate NAT adapter provided internet access.

| Component | Environment | Role |
| --- | --- | --- |
| Monitored endpoint | Windows 10 22H2 | Generated Security, Sysmon and PowerShell events |
| Endpoint agent | Wazuh 4.14.11 | Forwarded selected Windows event channels to the manager |
| Monitoring server | Ubuntu Server 24.04 LTS | Hosted the Wazuh 4.14.11 manager, indexer and dashboard |
| Analyst workstation | Windows 11 host | Accessed the dashboard and connected to Ubuntu over SSH |

## How I verified collection

1. **Connected the endpoint.** I enrolled the Windows agent and confirmed that Wazuh reported it as active.
2. **Enabled Windows logging.** I configured successful and failed logon auditing, installed Sysmon and enabled PowerShell Script Block Logging.
3. **Generated a known event.** I ran a test script and checked the PowerShell Operational log for Event ID 4104.
4. **Checked the server copy.** I enabled JSON event archiving on the manager and inspected `/var/ossec/logs/archives/archives.json` for the corresponding event and script text.

## What each check established

| Observation | What it confirmed |
| --- | --- |
| Wazuh agent reported as active | The endpoint could communicate with the manager. |
| Windows Security and Sysmon records appeared in Wazuh | The manager was receiving events from both sources. |
| The archived 4104 record contained the test script text | The script content survived collection and forwarding, making it available for investigation. |

## Troubleshooting dashboard access

I could reach the dashboard from the Windows host after allowing inbound HTTPS on TCP port 443 from the host-only subnet through Ubuntu's firewall. I kept the rule scoped to the lab network.

## Technical evidence

### 1. Wazuh Dashboard

The dashboard showed one active endpoint and 110 alerts
during the observed 24-hour period, including 47 medium
and 63 low-severity alerts.

![Wazuh Dashboard](screenshots/01-wazuh-dashboard.png)

### 2. Windows Endpoint Integration

I verified that the Windows 10 endpoint was successfully
enrolled in the Wazuh manager and appeared as active
in Wazuh with agent version 4.14.11.

![Active Windows Agent](screenshots/02-active-agent.png)

### 3. Sysmon Event Collection

I launched Notepad through PowerShell using a unique
validation filename to generate a controlled process
creation event.

I correlated the original Sysmon event with the record
received by the Wazuh manager using the following fields:

- Event ID: 1 (Process Creation)
- Event Record ID: `84802`
- Parent process: `powershell.exe`
- Child process: `notepad.exe`
- Validation marker: `Lab1-Sysmon-Validation.txt`

The event was present in `archives.json` despite returning
no matching results in the alert dashboard.

This demonstrated the distinction between successful
telemetry collection and rule-based alert generation.

![Sysmon Event Collection](screenshots/03-sysmon-events.png)

### 4. PowerShell Script Block Logging

I executed a controlled PowerShell script containing
the marker `Lab1-PowerShell-Validation` to verify Script Block Logging
and centralized event collection.

I matched both PowerShell events from this test to records in the Wazuh archive.

| Property | Result |
|---|---|
| Event ID | 4104 |
| Event Record IDs | 3725 and 3726 |
| ScriptBlock IDs | Both matched |
| Script content | Verified |
| Event ingestion | Successful |

The matching ScriptBlock IDs and validation marker
confirmed that the Wazuh manager received the script
contents recorded on the Windows endpoint.

![PowerShell Script Block Logging](screenshots/04-powershell-logging.png)

## What I learned

An active agent was my first checkpoint. To verify that an analyst could actually investigate a script, I had to find the event on the manager and inspect its contents. Checking the event archive also let me verify collection independently of whether a detection rule generated an alert.

That distinction guided my next project, where I tested Wazuh detection rules against events from this endpoint.

When an event was missing from the dashboard, I learned to check the Windows log first, then the manager’s archive, and finally the alert search. This helped me narrow down where to investigate.

## Project continuation

This project is the first stage of a larger SOC home lab
environment. All three labs share the same infrastructure
and progressively build upon each other.

- **Lab 1 — SIEM Deployment and Endpoint Monitoring**. I established the monitoring infrastructure and validated
  log collection.

- **[Lab 2 — Detection Engineering](https://github.com/Ymenseus/soc-lab-02-detection-engineering)**. I developed custom Wazuh detection rules, tested event
  correlation, and refined detection logic.

- **[Lab 3 — Incident Investigation and Threat Hunting](https://github.com/Ymenseus/soc-lab-03-incident-investigation)**. I investigated alerts, reconstructed event timelines,
  analyzed process relationships, and tuned rules to reduce false positives.
