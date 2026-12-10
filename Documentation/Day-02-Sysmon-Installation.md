# Day 2 – Sysmon Installation and Configuration

## Objective

Install Microsoft Sysinternals Sysmon on the Windows virtual machine and prepare it to collect endpoint telemetry.

## Tools

- Microsoft Sysinternals Sysmon
- Windows PowerShell
- Olaf Hartong Sysmon configuration

## Work Performed

- Downloaded the Sysmon package.
- Reviewed the package files, including the 64-bit Sysmon executables.
- Used PowerShell to run the installation and setup commands.
- Worked through the administrative execution requirement.
- Applied the Sysmon configuration during setup.

## Troubleshooting

Document the exact command and error for each issue encountered. In particular, record how the PowerShell administrative execution issue was resolved.

## Verification Checklist

- [ ] Confirm the Sysmon service is installed and running.
- [ ] Confirm the Sysmon Operational event log is available.
- [ ] Confirm new events are being recorded.
- [ ] Confirm the intended configuration is applied.

Do not mark a verification item complete until it has been checked on the Windows VM.

## Evidence

Add screenshots to `Screenshots/Day-02/`, such as:

- Sysmon package and executable.
- PowerShell installation command and successful output.
- Sysmon service status.
- Sysmon Operational log in Event Viewer.

## Key Learning Points

- Sysmon provides detailed endpoint telemetry that can support security monitoring and investigations.
- Administrative permissions are required for installation and configuration tasks.
- Successful installation should be validated through service status and event collection, not assumed from the installer message alone.

## Next Steps

Validate event collection in Event Viewer, identify useful event types, and document initial observations.
