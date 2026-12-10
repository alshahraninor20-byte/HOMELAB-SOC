# Splunk SIEM Setup

## Objective

Deploy Splunk as the central SIEM component of the SOC home lab to search, monitor, and investigate events collected from Windows and Linux systems.

## Planned Data Sources

- Windows event logs.
- Sysmon Operational events from the Windows VM.
- Linux system and authentication logs from Ubuntu.

## Planned Activities

1. Confirm the lab VM resources and network connectivity.
2. Install a suitable Splunk Enterprise version for the lab.
3. Complete initial setup and secure administrative access.
4. Identify the supported method for ingesting Windows and Sysmon events.
5. Configure Linux log collection from Ubuntu.
6. Verify incoming events and timestamps.
7. Build searches for process activity, authentication activity, and suspicious behavior.
8. Document searches, observations, and investigation results.

## Initial Validation

After installation, verify:

- Splunk web interface is reachable from the intended lab network.
- The expected inputs or forwarders are configured.
- Events are arriving from the correct source hosts.
- Event timestamps and host fields are sensible.
- Searches return the expected test events.

## Planned Investigation Exercises

- Review Windows process creation telemetry.
- Investigate repeated failed authentication attempts.
- Compare endpoint activity across Windows and Linux.
- Document an alert triage and incident investigation workflow.

## Evidence

Save sanitized screenshots in `Screenshots/Splunk/` showing the setup, data inputs, event search results, and dashboards.

## Progress Checklist

- [ ] Splunk installed.
- [ ] Initial configuration completed.
- [ ] Windows event ingestion verified.
- [ ] Sysmon event ingestion verified.
- [ ] Ubuntu/Linux log ingestion verified.
- [ ] Initial searches documented.
- [ ] Investigation report created.

## Security Notes

Use strong unique credentials, keep the SIEM interface restricted to the lab network, and never publish passwords, tokens, or sensitive event data.
