# HOMELAB-SOC

A hands-on Security Operations Center (SOC) home lab combining Blue Team monitoring and authorized Red Team testing across Windows and Linux virtual machines.

The repository is organized into three main work areas: daily activity logs, tool documentation, and configurations, with investigation reports kept separately.

## Lab Architecture

| System / Tool | Role | Progress |
|---|---|---|
| Windows VM | Monitored endpoint | In progress |
| Sysmon | Windows endpoint telemetry | Installed; event collection validation is pending |
| Olaf Hartong Sysmon Modular | Sysmon XML configuration | Configuration file stored; application/validation must be confirmed |
| Ubuntu VM | Linux administration and log-analysis practice | Setup in progress |
| Kali Linux VM | Authorized Red Team testing | Setup in progress |
| Splunk Enterprise | SIEM for searching and investigating logs | Planned; installation/ingestion not yet confirmed |
| VirtualBox | Hypervisor | In use |
| PowerShell / Linux shell | System administration and lab commands | In use |

## Repository Structure

```text
HOMELAB-SOC/
├── README.md
├── Daily-Logs/
│   ├── Day-01/
│   │   ├── README.md
│   │   └── Screenshots/
│   └── Day-02/
│       ├── README.md
│       └── Screenshots/
├── Tools/
│   ├── Sysmon/
│   ├── Splunk/
│   ├── Windows/
│   ├── Ubuntu/
│   ├── Kali-Linux/
│   └── VirtualBox/
├── Configurations/
│   └── Sysmon/
└── Reports/
    └── Incident-Investigations/
```

## 1. Daily Logs

Each day has its own record containing:
- **What I Did:** tasks completed during that lab session.
- **Tools Used:** tools actually used that day.
- **Screenshots:** evidence supporting the documented work.

- [Day 01 – Lab Environment Preparation](Documentation/Daily-Logs/Day-01/README.md)
- [Day 02 – Sysmon Installation and Configuration](Documentation/Daily-Logs/Day-02/README.md)

Screenshots currently remain in the existing `Screenshots/` directory and are linked from the relevant daily log. They will only be moved after their contents and destination are verified.

## 2. Tools

The `Tools/` directory contains separate reference notes for each platform or utility: its purpose, role in this SOC lab, setup notes, and validation steps.

## 3. Configurations

The `Configurations/` directory stores reusable configuration files. The Sysmon XML file is maintained separately from the daily activity logs and tool descriptions.

## 4. Reports

The `Reports/Incident-Investigations/` directory is reserved for investigation write-ups. Example scenarios include:
- Brute Force / repeated failed logon investigation
- Successful logon following repeated failures
- Suspicious PowerShell activity

A scenario template is not evidence that an incident occurred. Actual findings should only be added after collecting and reviewing lab events.

## Planned Log Flow

1. Windows generates endpoint activity.
2. Sysmon records supported Windows telemetry.
3. Logs are reviewed locally in Windows Event Viewer.
4. Splunk will be configured to receive and search the selected logs.
5. Authorized test activity from the lab may be investigated from the Blue Team perspective.

## Safety and Evidence

Use this lab only on systems you own or are explicitly authorized to test. Before publishing screenshots, logs, or configurations, remove passwords, tokens, personal usernames, public IP addresses, and other sensitive details.

## Current Focus

Validate the Sysmon service and event collection, continue preparing the Linux environments, and then configure Splunk log ingestion.
