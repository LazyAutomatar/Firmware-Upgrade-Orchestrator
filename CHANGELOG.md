# Changelog

Changes for Firmware Upgrade Orchestrator are tracked independently from the other network applications.

## [Unreleased]

## [3.1.1] - 2026-12-15

### Fixed
- Factory ZTP script: the expected MD5 value was never filled in, so the script stopped with an error on every switch. Rendering now fails on the laptop if any template value is missing.
- DHCP always gives the laptop as the switch's gateway. A different gateway made the switch route traffic for the laptop through a host that could not forward it (for example an L2 switch in between), so the ZTP script never downloaded. The Gateway field is removed.
- ZTP finds the interface that holds the DHCP address, including GigabitEthernet0/0 in Mgmt-vrf, instead of assuming Vlan1.
- ZTP saves the configuration only after the image passes MD5, so a switch that fails earlier runs ZTP again on its next boot.
- After ZTP, the app keeps checking a switch until it reports the target version instead of stopping at the first login on the old version.

### Added
- DHCP replies go to 255.255.255.255 on the selected network adapter as well as the subnet broadcast.
- Option to answer only Cisco ZTP clients (DHCP option 60), on by default.
- A warning when no DHCP request arrives within 2 minutes, pointing at DHCP snooping, cabling and VLAN.
- ZTP stops with a clear message on releases without install commands, and checks for extra flash space when converting from bundle mode.
- After a switch reaches the target version, the app removes the temporary install applet and laptop host route and saves.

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
