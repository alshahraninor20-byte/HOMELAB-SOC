# HOMELAB-SOC

A hands-on cybersecurity home lab combining Blue Team and Red Team activities. The project documents the setup of a virtual lab, endpoint monitoring, security event analysis, detection exercises, and controlled security testing.

## Project Goals

- Build and document an isolated cybersecurity lab.
- Collect and review Windows endpoint telemetry.
- Understand process and security event monitoring.
- Practice threat detection and incident investigation.
- Explore Red Team techniques only in authorized lab systems.
- Document findings, troubleshooting, and evidence.

## Lab Environment

| Component | Details |
|---|---|
| Virtualization | Oracle VirtualBox |
| Endpoint | Windows virtual machine |
| Command-line | Windows PowerShell |
| Endpoint monitoring | Microsoft Sysinternals Sysmon |
| Event review | Windows Event Viewer |
| Sysmon configuration | Olaf Hartong Sysmon configuration |

## Progress

| Stage | Work | Status |
|---|---|---|
| Day 1 | Virtual machine and lab environment preparation | Documented |
| Day 2 | Sysmon download, installation, and configuration work | Documented |
| Day 3 | Review and validate Sysmon events in Event Viewer | Planned |
| Day 4 | Controlled detection and investigation exercises | Planned |

## Repository Structure

```text
HOMELAB-SOC/
├── README.md
├── Documentation/
│   ├── Day-01-Lab-Setup.md
│   └── Day-02-Sysmon-Installation.md
├── Screenshots/
│   ├── Day-01/
│   └── Day-02/
├── Configurations/
└── Reports/
```

## Documentation

- [Day 1 – Lab Setup](Documentation/Day-01-Lab-Setup.md)
- [Day 2 – Sysmon Installation](Documentation/Day-02-Sysmon-Installation.md)

## Evidence and Safety

Screenshots and configuration files will be added as the lab progresses. Before publishing, review screenshots and logs for usernames, machine identifiers, IP addresses, tokens, and other sensitive information.

All testing is intended for systems owned by the lab operator or explicitly authorized for testing.

## Current Focus

The current focus is validating Sysmon event collection and learning how to interpret endpoint telemetry before moving into detection and incident investigation.
