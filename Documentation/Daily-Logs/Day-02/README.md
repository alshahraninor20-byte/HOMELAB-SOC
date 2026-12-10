# Day 02 – Sysmon Installation and Configuration

## Objective
Install Sysmon on the Windows endpoint and apply the selected Olaf Hartong Sysmon configuration.

## Tools used
- Microsoft Sysinternals Sysmon
- Olaf Hartong Sysmon Modular configuration (XML)
- Windows PowerShell
- Windows Event Viewer

## Work log
- Downloaded the Sysmon package and reviewed its 64-bit executables.
- Worked through the PowerShell administrative execution requirement.
- Ran the Sysmon setup/update process.
- Worked with the Olaf Hartong XML configuration.

## Verification status
Do not treat the configuration as fully validated until these checks are completed on the VM:
- [ ] Sysmon service is installed and running.
- [ ] Microsoft-Windows-Sysmon/Operational log is available.
- [ ] New Sysmon events are being recorded.
- [ ] The intended XML configuration is applied.

## Evidence
Add screenshots of the successful command output, service status, and Sysmon Operational log to this folder or link them from the repository Screenshots directory. No Day 02 screenshot has been added yet.

## Next step
Verify event collection in Event Viewer and record the results.
