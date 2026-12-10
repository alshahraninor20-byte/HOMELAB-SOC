# HOMELAB-SOC

A hands-on Security Operations Center (SOC) home lab combining Blue Team monitoring and authorized Red Team testing across Windows and Linux virtual machines.

## Repository Structure

```text
HOMELAB-SOC/
├── README.md
├── Documentation/
│   ├── Day-01/
│   │   ├── README.md
│   │   ├── Lab-Setup-Notes.md
│   │   └── Screenshots/
│   ├── Day-02/
│   │   ├── README.md
│   │   ├── Sysmon-Installation-Notes.md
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
├── Reports/
│   ├── Incident-Investigations/
│   ├── Security-Analysis/
│   └── Findings/
└── Configurations/
    └── Sysmon/
```

## Documentation

Daily documentation is organized by day. Each day contains the work log and its related screenshots.

- [Day 01 – Lab Environment Setup](Documentation/Day-01/README.md)
- [Day 02 – Sysmon Installation](Documentation/Day-02/README.md)
- [Day 03 – Daily Log](Documentation/Day-03/README.md)

## Tools

Separate reference pages for the tools and platforms used in the lab are stored in `Tools/`.

## Reports

Investigation reports, security analysis, and findings are stored in `Reports/`.

## Configurations

Reusable configuration files are stored separately in `Configurations/`, including the Sysmon XML configuration.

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
