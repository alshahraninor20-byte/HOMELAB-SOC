# Sysmon

## Purpose
Microsoft Sysinternals Sysmon is a Windows system service and driver that records detailed system activity in the Windows Event Log.

## Role in This SOC Lab
Sysmon provides endpoint telemetry that can later be reviewed locally and forwarded to Splunk for investigation.

## Configuration
The lab uses an Olaf Hartong Sysmon Modular XML configuration. The XML file is stored separately under `Configurations/Sysmon/`.

## Validation
- Check that the Sysmon service is installed and running.
- Open the `Microsoft-Windows-Sysmon/Operational` event log.
- Confirm that new events are being recorded.
- Confirm which configuration is applied.

Do not describe Sysmon collection as fully operational until these checks pass.

## Official Resource
https://learn.microsoft.com/sysinternals/downloads/sysmon
