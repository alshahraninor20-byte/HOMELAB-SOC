# HOMELAB-SOC

A hands-on Security Operations Center (SOC) home lab combining Blue Team monitoring and authorized Red Team testing across Windows and Linux virtual machines.

## Repository Structure

```text
HOMELAB-SOC/
├── README.md
├── Daily-Logs/
│   ├── Day-01/
│   │   ├── README.md
│   │   └── Screenshots/
│   ├── Day-02/
│   │   ├── README.md
│   │   └── Screenshots/
│   └── Day-03/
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
│   ├── Sysmon/
│   ├── Splunk/
│   └── Windows/
└── Reports/
    ├── Incident-Investigations/
    ├── Security-Analysis/
    └── Findings/
```

## Daily Logs

Each daily log records what was done, the tools actually used, and screenshots that provide evidence.

- [Day 01 – Lab Environment Preparation](Daily-Logs/Day-01/README.md)
- [Day 02 – Sysmon Installation and Configuration](Daily-Logs/Day-02/README.md)
- [Day 03 – Daily Lab Log](Daily-Logs/Day-03/README.md)

## Tools

The `Tools/` directory contains separate documentation for Sysmon, Splunk, Windows, Ubuntu, Kali Linux, and VirtualBox.

## Configurations

The `Configurations/` directory stores reusable configuration files by platform or service. The Sysmon XML configuration is kept separately from daily logs and tool notes.

## Reports

- `Incident-Investigations/`: investigation reports based on collected evidence.
- `Security-Analysis/`: analysis of security events, logs, and behaviors.
- `Findings/`: documented findings and recommendations.

## Lab Status

| Component | Purpose | Status |
|---|---|---|
| Windows VM | Monitored endpoint | In use |
| Sysmon | Windows endpoint telemetry | Installed; event collection validation pending |
| Olaf Hartong Sysmon Modular | Sysmon XML configuration | Stored; application/validation to be confirmed |
| Ubuntu VM | Linux administration and log-analysis practice | Setup in progress |
| Kali Linux VM | Authorized Red Team testing | Setup in progress |
| Splunk Enterprise | SIEM and log investigation | Planned; installation and ingestion not confirmed |
| VirtualBox | Virtualization platform | In use |

## Planned Workflow

1. Generate endpoint activity in the isolated lab.
2. Collect Windows telemetry using Sysmon.
3. Review events in Windows Event Viewer.
4. Configure Splunk to receive selected logs.
5. Investigate controlled test activity from the Blue Team perspective.
6. Document findings and response steps.

## Safety

All testing must remain within systems owned by the lab operator or explicitly authorized for testing. Sanitize screenshots, logs, and configuration files before publishing them.
