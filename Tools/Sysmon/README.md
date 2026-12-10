# Sysmon

## Purpose
Microsoft Sysinternals Sysmon is a Windows system service and driver that records detailed system activity to the Windows Event Log. In this SOC lab, it provides endpoint telemetry for investigation.

## Used with
- Windows VM
- Olaf Hartong Sysmon Modular XML configuration
- Windows Event Viewer
- Splunk (planned log analysis)

## Validation
Check the Sysmon service and the Microsoft-Windows-Sysmon/Operational event log before treating collection as operational.

## Official resource
https://learn.microsoft.com/sysinternals/downloads/sysmon
