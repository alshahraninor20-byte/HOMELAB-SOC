# Sysmon Configuration

## What Is Sysmon?
Sysmon (System Monitor) is a Windows system service and driver from Microsoft Sysinternals. It monitors system activity and records detailed events in the Windows Event Log.

These events can help a security analyst investigate activity such as process creation, network connections, and changes to files or other system activity.

## What Is Olaf Hartong's Sysmon Configuration?
The **Sysmon Modular** configuration by Olaf Hartong is a community-maintained XML configuration for Sysmon.

It defines which event types and activities Sysmon should monitor and how events should be filtered. Its modular structure makes it easier to select and maintain monitoring rules for a lab or environment.

The configuration helps collect useful security events while reducing unnecessary event noise. It does not replace Sysmon; it tells an installed Sysmon service what to monitor.

## File in This Folder
- [sysmonconfig-olaf-hartong.xml](sysmonconfig-olaf-hartong.xml) — Olaf Hartong's Sysmon Modular XML configuration.

## Role in This SOC Lab
Sysmon generates detailed Windows telemetry. These events can later be forwarded to a SIEM such as Splunk for searching, monitoring, and security investigations.

## Current Status
The XML configuration file is stored in this repository. Applying it to Sysmon and verifying the resulting event collection have not yet been documented as completed.

## References
- Microsoft Sysinternals Sysmon: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
- Olaf Hartong's Sysmon Modular: https://github.com/olafhartong/sysmon-modular
