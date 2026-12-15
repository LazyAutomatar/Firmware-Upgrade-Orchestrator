# Changelog

Changes for Firmware Upgrade Orchestrator are tracked independently from the other network applications.

## [3.1.0] - 2026-12-10

### Added
- Native Windows desktop application with the Fluent design shared by Bulk Switch Backup Pro and Network Health Reporter: compact navigation, a custom title bar, Dark (default), Light and System themes, UI scale presets, and Ctrl +, Ctrl - and Ctrl 0 zoom.
- **Upgrade & Provisioning** page with target, credential, maintenance interface, reachability and ZTP sections, live device status, a status banner, plan review, evidence and an event log.
- Optional encrypted **Saved Credentials** vault (AES-256-GCM, PBKDF2-SHA256 with 600,000 iterations) with one-click presets and automatic failover to saved credentials when the primary login is rejected.
- CIDR blocks, IP ranges and text or CSV import for target lists, plus CDP and LLDP neighbor discovery from seed switches.
- **About & System** page with the installed release history, developer details, project links, and an in-app updater.
- Automatic background update check at startup with a title-bar update pill. Updates are downloaded only from this project's GitHub Releases, verified with SHA-256, and installed silently with automatic relaunch.
- Per-user Windows installer that needs no administrator rights.

### Changed
- Every SSH connection still starts with the reachability guard (`pnpa service discovery stop`, or your explicit management route) before any other command.
- SSH login now supports keyboard-interactive prompts in addition to password authentication.
- Captured device evidence and the copied event log are redacted for passwords, secrets, keys and SNMP communities.

### Fixed
- Factory ZTP generates RSA keys in global configuration mode only when they are missing, and keeps the Vlan1 DHCP address and `no boot network` setting after reload.
- Removed the `/32` host-route blackhole that blocked TFTP and HTTP delivery when the DHCP gateway differs from the laptop address.
- DHCP always sends a DNS server so Guest Shell can initialize name resolution.

## [3.0.0] - 2026-07-28

### Added
- First packaged release of the orchestrator for Cisco IOS XE switches, with a browser-style interface, factory Zero-Touch Provisioning over DHCP, HTTP and TFTP, and SSH-driven image transfer and install.
