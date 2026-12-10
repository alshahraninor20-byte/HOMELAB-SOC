# Ubuntu & Linux Lab Setup

## Objective

Prepare an Ubuntu virtual machine as the Linux environment in the SOC home lab. Use it to practice Linux administration, shell commands, service inspection, and log exploration.

## Environment

- Hypervisor: Oracle VirtualBox
- Guest operating system: Ubuntu (record the exact release after checking it)
- Shell: Bash

## Planned Activities

- Complete Ubuntu installation and initial setup.
- Verify keyboard, mouse, clipboard, and terminal usability.
- Learn basic Linux navigation and file operations.
- Inspect running processes and services.
- Explore authentication and system logs.
- Record commands, expected output, and troubleshooting notes.
- Prepare the environment for future log collection and Splunk integration.

## Useful Verification Commands

Run these inside Ubuntu and record the output:

```bash
cat /etc/os-release
uname -a
whoami
hostname
ip addr
systemctl --type=service --state=running
```

For log exploration:

```bash
sudo journalctl -n 50
sudo tail -n 50 /var/log/auth.log
```

Note: The availability and exact location of authentication logs depend on the Ubuntu release and logging configuration.

## Evidence

Save sanitized screenshots in `Screenshots/Ubuntu/` showing:

- Ubuntu desktop or terminal.
- OS version verification.
- Example process/service inspection.
- Example log review.

## Progress Checklist

- [ ] Ubuntu VM installation completed.
- [ ] Terminal and keyboard input verified.
- [ ] Network connectivity verified.
- [ ] Basic Linux commands practiced.
- [ ] System and authentication logs explored.
- [ ] Splunk log forwarding tested.

## Notes

Only mark tasks complete after verifying them in the VM. Do not publish passwords, tokens, private keys, or sensitive machine information.
