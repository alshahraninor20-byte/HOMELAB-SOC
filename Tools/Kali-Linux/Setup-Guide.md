# Kali Linux – Red Team Lab Setup

## Objective

Prepare Kali Linux as the authorized testing machine in the Red Team side of the SOC home lab.

## Role in This Lab

Kali is a dedicated security testing environment. Activities will be limited to the isolated lab network and systems owned by the lab operator or explicitly authorized for testing.

## Planned Activities

- Complete Kali Linux VM setup.
- Verify the VM network mode and confirm isolation from untrusted networks.
- Record the Kali release and VM resources.
- Review basic Linux commands and installed security tools.
- Perform controlled discovery and assessment exercises against designated lab targets only.
- Record test scope, commands, observations, and timestamps.
- Correlate test activity with Windows/Linux telemetry in Splunk.

## Evidence

Save sanitized screenshots in `Screenshots/Kali/` showing the VM, OS verification, and authorized lab exercises.

## Progress Checklist

- [ ] Kali VM setup completed.
- [ ] Network isolation and target scope verified.
- [ ] Basic environment checks completed.
- [ ] First authorized lab exercise documented.
- [ ] Related events investigated from the Blue Team side.

## Safety

Do not scan or test public systems, networks, or devices without explicit authorization. Do not publish credentials, private keys, or sensitive target information.
