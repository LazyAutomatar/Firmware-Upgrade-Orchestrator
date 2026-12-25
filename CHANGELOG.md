# Changelog

Changes for Firmware Upgrade Orchestrator are tracked independently from the other network applications.

## [Unreleased]

## [3.2.0] - 2026-12-25

### Added
- First Linux version, for x64 and ARM64. `install.sh` installs it for your own user without root, adds it to the applications menu, and updates it when you run it again. `uninstall.sh` removes it. Settings, saved credentials, journals, known host keys and logs are kept in both cases.

### Changed
- New logo in the window, the applications menu, the installer and the packages.
- The menu button moved into the title bar, so the empty strip above the menu is gone and the pages start higher.
- Settings and About no longer mention Windows where the text also applies to Linux.
- Neighbor discovery and the version comparison prepare their search patterns once instead of for every line. What they find is the same.

### Fixed
- **Saved credentials were lost in versions 3.1.0 to 3.1.2.** The downloadable program wrote an empty vault file, so saved logins were gone after locking the vault or closing the app, and unlocking failed with "Unsupported or damaged vault format". The vault is saved correctly again. Logins saved with those versions cannot be recovered: open Saved Credentials, choose "Erase & Reset Vault", create a new vault and enter them again. The app now explains this instead of only reporting a damaged file.
- In a small window the Inspect, Prepare Plan and Apply buttons were squeezed out of view. The buttons now move to a second line.
- The first menu entry and the "Secret Configured" column title are no longer cut off.

The upgrade steps, reachability guard, checksum checks and SSH host key check are unchanged.

## [3.1.2] - 2026-12-15

### Fixed
- Target lists: an address with zero-padded octets, such as `010.10.10.0/30`, was read as octal and expanded into a different subnet (`8.10.10.x`). Such entries are now kept as typed and rejected by validation. Spaces and tabs now separate entries.
- ZTP: monitor logins applied the management route with `write memory` while the switch was still copying the image. If the copy or MD5 check then failed, ZTP did not run again on the next boot. Monitor sessions now apply the route without saving it; it is saved once the target version is observed.
- Upgrades: when one device's recovery journal could not be written (file locked or disk full), the whole batch was canceled, including devices mid-install. That device now stops on its own and the others carry on.
- Updater: a `GITHUB_TOKEN`/`GH_TOKEN` was sent to any custom manifest or download host. It is now sent only to github.com and api.github.com.
- CSV import counted header and hostname cells as targets, so the plan failed on `ip`. Import now keeps only address cells and reports how many cells it skipped.
- Expand reported "Expanded N addresses" even when entries were invalid. It now lists the invalid entries, and the target count shows valid addresses only ("1 IP", "5 IPs · 2 invalid").
- Stop Services is unavailable while a job runs, because stopping the image server mid-batch failed every remaining transfer.
- SSH host keys are pinned on first use (`%LOCALAPPDATA%\FirmwareUpgrade\known_hosts.json`). A changed key is refused before authentication, and no other saved credential is tried. Previously any key was accepted and every vault credential could be sent to an impostor.
- Copy and install prompts are answered once. An echoed prompt could trigger a second Enter or `y`, ending the MD5 check early or turning into an "install rejected".
- Any connection drop after the install command (not just a closed socket) is treated as a possible reload and verified after reboot. SSH keep-alive is on.
- Upgrades copy at most 8 images at once, and extra image requests wait for a free slot instead of being dropped. The ZTP bootstrap script never waits behind image downloads.
- With "Answer only Cisco ZTP clients" on, a switch that already holds a lease is still answered when it renews without option 60 after its reload. A known client that requests a different address gets a DHCP NAK.
- A dropped session or timeout while adding the management route no longer marks a switch as permanently blocked; only a rejected command does.
- The free-flash check asks for about twice the image size, because install mode unpacks packages beside the image.
- Apply is enabled only once image services run, and loading a settings file always clears the reviewed plan.
- Journal writes are flushed to disk and retry a briefly locked rename. The ZTP monitor keeps one journal per switch instead of one per poll.
- The DHCP pool may not contain the management route's next hop. Update downloads require a plain version number in the manifest.

### Changed
- The status banner shows a warning icon after an error instead of a green tick, and uses a quiet border.
- The title bar activity bar is indeterminate instead of a fixed 50%.
- Stat counters use theme colors that keep their contrast in Light mode. Headings use SemiBold instead of Bold.
- The reachability route and ZTP pool fields have labels, so filled-in values stay identifiable. Example placeholders start with "e.g.".
- Settings: plainer theme and scale option names.
- The device table's text lines up with its headers, the event log follows the theme, and spacing sits on a 4px grid.
- One pick-or-type field for the laptop address. Section icons are quiet, and the zoom pill uses icons.
- Pages fit down to 880px wide before scrolling.
- About links to the LazyAutomatar GitHub profile.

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
