# HOMELAB-SOC

A hands-on Security Operations Center (SOC) home lab combining Blue Team monitoring and authorized Red Team testing across Windows and Linux virtual machines.

The lab is designed to collect endpoint telemetry, centralize logs in Splunk, investigate suspicious activity, and document detection and response workflows.

## Lab Architecture

| System / Tool | Planned role | Progress |
|---|---|---|
| Windows VM | Windows endpoint for security monitoring | In progress |
| Sysmon | Windows process and system telemetry | Installation/configuration work documented; validation pending |
| Ubuntu VM | Linux environment for administration, command-line practice, and log exploration | Setup in progress |
| Kali Linux VM | Authorized Red Team testing and security assessment | Planned / setup in progress |
| Splunk Enterprise | Central SIEM for searching, monitoring, and investigating collected logs | Planned |
| Windows Event Viewer | Local review of Windows and Sysmon events | Next validation step |
| VirtualBox | Host virtualization platform | In use |
| PowerShell | Windows administration and tool execution | In use |
| Linux shell | Linux administration and investigation commands | To be documented |

## Project Goals

- Build an isolated multi-OS cybersecurity lab.
- Monitor Windows and Linux endpoint activity.
- Collect and centralize logs in Splunk.
- Explore detection engineering and security event analysis.
- Practice incident investigation and response.
- Conduct controlled Red Team exercises only against authorized lab systems.
- Document implementation, troubleshooting, evidence, and lessons learned.

## Progress

| Stage | Work | Status |
|---|---|---|
| Day 1 | Windows virtual machine and lab preparation | Documented |
| Day 2 | Sysmon download, installation, and configuration work | Documented; validation pending |
| Linux Lab | Ubuntu and Linux environment preparation | In progress |
| Red Team Lab | Kali Linux virtual machine preparation | Planned / in progress |
| SIEM Lab | Splunk installation and initial configuration | Planned |
| Integration | Forward Windows and Linux logs to Splunk | Planned |
| Detection | Search, alert, investigate, and document test events | Planned |

## Repository Structure

```text
HOMELAB-SOC/
├── README.md
├── Documentation/
│   ├── Day-01-Lab-Setup.md
│   ├── Day-02-Sysmon-Installation.md
│   ├── Linux/
│   │   └── Ubuntu-Linux-Setup.md
│   ├── SIEM/
│   │   └── Splunk-Setup.md
│   └── Red-Team/
│       └── Kali-Lab-Setup.md
├── Screenshots/
│   ├── Day-01/
│   ├── Day-02/
│   ├── Ubuntu/
│   ├── Kali/
│   └── Splunk/
├── Configurations/
└── Reports/
    └── Incident-Investigations/
```

## Documentation

- [Day 1 – Lab Setup](Documentation/Day-01-Lab-Setup.md)
- [Day 2 – Sysmon Installation](Documentation/Day-02-Sysmon-Installation.md)
- [Ubuntu & Linux Setup](Documentation/Linux/Ubuntu-Linux-Setup.md)
- [Splunk SIEM Setup](Documentation/SIEM/Splunk-Setup.md)
- [Kali Linux Lab Setup](Documentation/Red-Team/Kali-Lab-Setup.md)

## Planned Log Flow

1. Windows VM generates endpoint events.
2. Sysmon records detailed Windows telemetry.
3. Ubuntu provides a Linux environment for command-line and log analysis practice.
4. Splunk will act as the central SIEM for receiving and searching supported Windows and Linux logs.
5. Kali Linux will be used for controlled testing, with resulting activity investigated from the Blue Team perspective.

## Evidence and Safety

Add screenshots and sanitized configuration examples as the lab progresses. Review all screenshots and logs before publishing; remove usernames, machine identifiers, public IP addresses, tokens, passwords, and other sensitive information.

All Red Team testing must remain within systems owned by the lab operator or explicitly authorized for testing.

## Current Focus

Validate Sysmon event collection, document the Ubuntu/Linux environment, and then set up Splunk before attempting log forwarding and cross-platform investigations.
