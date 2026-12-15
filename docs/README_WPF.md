# Firmware Upgrade Orchestrator

An automated, self-contained solution for bootstrapping and upgrading Cisco IOS XE devices in a lab environment.

## Features
- **Zero-Touch Provisioning (ZTP)**: Built-in DHCP and TFTP servers provide IP leases and ZTP Python scripts to factory-reset switches.
- **SSH Automation**: Orchestrates `show version`, `dir flash:`, file transfers via TFTP, MD5 verification, and `install add` without manual intervention.
- **Templating**: Scriban-based template engine maps device serial numbers to specific configurations, injecting DPAPI-encrypted secrets securely.
- **Diagnostics**: Health preflight checks ensure your lab NIC and firewall are correctly configured.

## Setup
1. **Network Configuration**: Your lab laptop must have a static IP assigned (default: `192.168.1.10`) on the NIC connected to the switches.
2. **Firewall Rules**: Run `setup_firewall.ps1` as Administrator to open ports 67 (DHCP), 69 (TFTP), and 8080/5000 (HTTP).
3. **Execution**: Run `Orchestrator.App.exe` as Administrator (required to bind to ports 67/69).

## Lab Switch Config Reference
Refer to `docs/lab-setup.md` for specific physical cabling and the boot requirements (device must be factory reset and have no `startup-config`).

## Troubleshooting
- **Ports blocked**: Ensure no other TFTP/DHCP server (like TFTPd64) is running.
- **TFTP Timeouts**: Check firewall rules for UDP 69 and ensure the switch has IP reachability to the laptop.
- **Device stuck in Rebooting**: If the device takes longer than 15 minutes, it will be marked as "Needs console". You can click "Retry" in the UI once it returns.
- **Diagnostics Bundle**: Use the Export Diagnostics button to generate a zip file of sanitized logs and state to share with support.

## Known Limitations
- Does not automate BUNDLE to INSTALL mode conversion; devices in BUNDLE mode are flagged and skipped.
- Windows only (due to DPAPI, NDIS/Socket requirements for DHCP, and WPF UI).
