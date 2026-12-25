<img src="Logo.png" alt="Firmware Upgrade Orchestrator" width="80">

# Firmware Upgrade Orchestrator

[![Release Version](https://img.shields.io/badge/version-3.2.0-blue.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20|%20Linux-lightgrey.svg)](#downloads)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-green.svg)](EULA.txt)
[![Author](https://img.shields.io/badge/developer-Yash%20Nalawde-orange.svg)](#author)

---

Upgrade a fleet of Cisco IOS XE switches, or bring factory-new switches online, from one laptop. Point the app at an image, its vendor checksum and the exact target version. It inspects each switch, builds a plan you review, and only then copies, verifies, installs and reboots, writing a **recovery journal before every change** and checking the **exact version and network state after the reboot**. For factory-default switches, the built-in DHCP, HTTP and TFTP services run **Zero-Touch Provisioning** from the same window.

[Downloads](#downloads) · [First upgrade](#quick-start) · [Feature guide](#feature-guide) · [Zero-Touch Provisioning](#ztp) · [Credentials](#security) · [Results](#results) · [Support](#support)

![Upgrade & Provisioning in Dark mode with image, targets and credentials on the left and five example switches on the right](assets/screenshots/main-dark.png)

*Upgrade & Provisioning in v3.2.0, with synthetic device rows. Two switches are at the target version, two are mid-upgrade, and one is blocked by the reachability guard. Read the Stage and Detail columns before you close a maintenance window.*

> [!NOTE]
> **What's New in v3.2.0** (25 December 2026)
> - **First Linux version**: earlier releases were for Windows only. The Linux package installs for your own user without root. See [Install on Linux](#linux) for what it needs before it can serve images.
> - **Saved credentials are kept again**: versions 3.1.0 to 3.1.2 wrote an empty vault file, so saved logins were lost after locking or closing the app. They have to be entered again once; see [Credentials](#security).
> - **More room for the pages**: the menu button is now in the title bar, and the empty strip above the menu is gone.
> - The upgrade steps, the reachability guard, the checksum checks and the SSH host key check are the same as in v3.1.2.
>
> See the full [Changelog](CHANGELOG.md) for complete release details.

## Feature guide

| If you want to… | Open this part of the app | What to look for |
| --- | --- | --- |
| Check which switches need the new release | **Upgrade & Provisioning → Inspect Devices** | [Observed version and captured evidence](#results) |
| Upgrade a list or subnet of reachable switches | **Upgrade & Provisioning → Prepare Plan → Apply Reviewed Plan** | [The guarded upgrade sequence](#quick-start) |
| Find more switches behind a seed | **Upgrade & Provisioning → Discover Neighbor Switches** | [Target formats and discovery](#target-formats) |
| Onboard factory-new switches | **Upgrade & Provisioning → Factory ZTP** | [Zero-Touch Provisioning](#ztp) |
| Work around a switch that rejects PnP stop | **Upgrade & Provisioning → Reachability Prerequisite** | [Management route option](#reachability) |
| Reuse logins across maintenance windows | **Saved Credentials** | [Vault setup and credential failover](#security) |
| Save the image, version and pool for next time | **Settings → Orchestration Settings** | [Settings files and journals](#settings) |
| Recover from an interrupted upgrade | **Settings → Recovery Journals** | [What a journal keeps](#journals) |
| Check what an app update changes | **About & System** | [Installed changelog and incoming release notes](#updates) |

<a id="downloads"></a>

## Download and install

Install the app on the Windows or Linux laptop you connect to the switches. Everything needed to run it is included; no separate .NET runtime is required.

| Package | Download from the v3.2.0 release | How to start |
| --- | --- | --- |
| Windows x64 installer | [Setup wizard](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/download/v3.2.0/FirmwareUpgradeOrchestrator_Setup.exe) | Run the installer, then open **Firmware Upgrade Orchestrator** from Start. No administrator rights are needed to install. |
| Windows x64, portable | [Portable ZIP](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/download/v3.2.0/FirmwareUpgradeOrchestrator-win-x64.zip) | Extract the ZIP and run `FirmwareUpgradeOrchestrator.exe`. |
| Linux x64 | [tar.gz](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/download/v3.2.0/FirmwareUpgradeOrchestrator-linux-x64.tar.gz) | Extract and run `./install.sh`. See [Install on Linux](#linux). |
| Linux ARM64 | [tar.gz](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/download/v3.2.0/FirmwareUpgradeOrchestrator-linux-arm64.tar.gz) | As above. This package has not been tried on an ARM64 computer yet. |

### System requirements

| Requirement | Details |
| --- | --- |
| Operating system | Windows 10 or Windows 11, 64-bit, or a 64-bit Linux desktop |
| Display | 1280 × 720 or larger. Use **Settings → Display Density** or Ctrl +, Ctrl - and Ctrl 0 on small or high-DPI screens. |
| Switches | Cisco switches running IOS XE that support `install add file … activate commit`. Factory ZTP also needs Guest Shell support on the switch. |
| Network access | SSH (TCP 22) from the laptop to every managed switch. ZTP and image services listen on UDP 67 (DHCP), UDP 69 (TFTP) and TCP 8080 (HTTP, configurable). Allow these in the laptop's firewall on the maintenance interface. |
| Storage | Free space for the image on the laptop, and free switch flash of about twice the image size (at least 700 MB), because install mode keeps the image and unpacks its packages beside it. The app never deletes old images or packages to make room. |

<details>
<summary>Verify the download</summary>

Compare the installer hash with the `sha256` field in the [v3.2.0 update manifest](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/download/v3.2.0/update_manifest.json):

```powershell
Get-FileHash .\FirmwareUpgradeOrchestrator_Setup.exe -Algorithm SHA256
```

The v3.2.0 installer is not code-signed, so Windows may warn about an unknown publisher. If the hash is different, delete the file and download it again. The SHA-256 of every file, including the Linux packages, is listed in the [release notes](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases/tag/v3.2.0). On Linux, compare it with `sha256sum <file>`.

</details>

<a id="linux"></a>

### Install on Linux

The Linux version is new in v3.2.0. Installing, starting, updating and removing it have been tested on x64. It has not been used on real switches yet, so try it in a lab first.

1. Download `FirmwareUpgradeOrchestrator-linux-x64.tar.gz` (or `-linux-arm64.tar.gz`) from the table above.
2. Extract it and run the installer. It needs no `sudo`:
   ```bash
   tar -xzf FirmwareUpgradeOrchestrator-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
   The ARM64 archive extracts to `linux-arm64`.
3. Start **Firmware Upgrade Orchestrator** from the applications menu, or run `firmwareupgradeorchestrator`. If that command is not found, use `~/.local/bin/firmwareupgradeorchestrator`.

**Before you serve images or run ZTP**, allow normal users to open the ports for TFTP (69) and DHCP (67). Linux reserves them for root, and **Image Services** and **Factory ZTP** do not start without them. Inspecting switches works without this step.

```bash
sudo sysctl net.ipv4.ip_unprivileged_port_start=67
```

This applies to every program on the laptop and lasts until the next restart. To undo it earlier, run the same command with `1024`.

**To update**, download and extract the newer archive and run its `./install.sh`. The app tells you about a new version, but on Linux it does not install it for you. **To remove the app**, run `~/.local/share/firmware-upgrade-orchestrator/uninstall.sh`. Both keep your settings, saved credentials, journals, known host keys and logs.

<a id="quick-start"></a>

## Run your first upgrade

```text
┌──────────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
│ 1. Inspect           │──► │ 2. Prepare Plan      │──► │ 3. Confirm & Apply   │──► │ 4. Verify            │
│ Reachability guard,  │    │ Image MD5 / SHA-256, │    │ Journal, copy, MD5,  │    │ Reconnect, exact     │
│ version, boot, state │    │ targets, no changes  │    │ install, reboot      │    │ version, state diff  │
└──────────────────────┘    └──────────────────────┘    └──────────────────────┘    └──────────────────────┘
```

The example upgrades two access switches at **192.0.2.11** and **192.0.2.12**, documentation addresses. Substitute the management addresses of switches you administer, and schedule the work inside a maintenance window with console access available.

1. Open **Upgrade & Provisioning**. Under **Image & Target Release**, choose the `.bin` image, enter the **exact target version** (for example `17.12.04`) and paste the **vendor MD5** from the software download page. Add the SHA-256 if you have it.
2. Under **Target Switches**, enter both addresses, one per line. Under **SSH Credentials**, enter a username and password with privilege 15, plus the enable secret if the switches need one.
3. Under **Maintenance Interface & Tuning**, pick the laptop address the switches can reach. Click **Image Services** to serve the image to the listed switches only.
4. Click **Inspect Devices**. Each row shows the observed version and whether the switch is already at the target. Open **Evidence & Recovery** to read the captured `show version`, boot variables and interface state.
5. Click **Prepare Plan** and read **Plan Review**. Nothing has been sent to the switches yet.
6. Click **Apply Reviewed Plan...** and confirm. Each switch moves through *Preflight captured → Transfer attempted → Verifying transferred image → Install attempted → Waiting for reboot → Target verified*.
7. When the batch finishes, click **Stop Services**. A row that ends in *Target verified — state changes require review* lists which network evidence changed after the reboot.

Changing the image, version, targets, route or timing after you prepare a plan discards it. Prepare and review a new plan before applying.

<a id="target-formats"></a>

### Target formats and discovery

| Format | Example | Expands to |
| --- | --- | --- |
| Single address | `192.0.2.11` | One switch |
| CIDR block (/20 to /32) | `192.0.2.8/30` | Usable host addresses in the block |
| Range | `192.0.2.20-25` or `192.0.2.20-192.0.2.25` | Every address in the range |
| File import | **Import List...** | Addresses, blocks and ranges from a `.txt` or `.csv` file. Header and hostname cells are skipped and counted in the status line. |

Entries can be separated by new lines, commas, semicolons, spaces or tabs. Write octets without leading zeros: `010.10.10.1` is rejected rather than read as another address. The counter above the list shows valid addresses and how many entries are invalid. **Expand** rewrites the list as individual addresses so you can review it, and names any entry it cannot read. **Discover Neighbor Switches** logs in to the listed seed switches, reads CDP and LLDP neighbors, and adds the switches it finds. IP phones, access points and endpoints are skipped. Use the optional subnet filter, such as `10.20.0.0/16`, to keep discovery inside the management range.

<a id="reachability"></a>

### Reachability guard

Every SSH session first runs `pnpa service discovery stop`, so the Plug and Play agent cannot change the management path in the middle of an upgrade. If a switch rejects that command, work on that switch stops and the row shows *Blocked: reachability guard*. To continue, open **Reachability Prerequisite** and enter an explicit, non-default management route that covers the laptop address, with a next hop or egress interface and an optional VRF. The app never guesses a gateway or adds a default route.

<a id="ztp"></a>

## Onboard factory-new switches with Zero-Touch Provisioning

Factory ZTP gives factory-default switches an address, a bootstrap login and the reviewed image, then lets them install and reboot on their own.

1. Connect the laptop to an isolated provisioning VLAN or switch with a static address, for example `10.20.30.2/24`.
2. In **Factory ZTP Network**, enter a DHCP pool on the same subnet that excludes the laptop (up to 1,024 addresses), the subnet mask, and optionally a DNS server, bootstrap domain and hostname prefix. The laptop is always handed out as the gateway, so an unmanaged or L2 switch between the laptop and the new switches is fine. By default only Cisco ZTP clients (DHCP option 60) get a lease.
3. Enter the bootstrap **Username** and **Password** under **SSH Credentials**. ZTP configures this local login on each switch so the app can check it after reboot.
4. Click **Factory ZTP...**, read the summary of interface, pool, image and target, and confirm.
5. Power on the switches. Each lease appears as a row with its MAC address. On the switch, Guest Shell finds the interface that got the DHCP address (Vlan1, or GigabitEthernet0/0 in Mgmt-vrf), stops PnP discovery, enables SSH, adds a direct route back to the laptop, downloads and verifies the image, saves, then installs and reboots. If anything fails before the image is verified, nothing is saved and the switch runs ZTP again on its next boot.
6. The app keeps checking each switch until it reports the target version, then removes the temporary install applet and laptop route and saves. Click **Stop Services** when every switch has reported.

> [!WARNING]
> ZTP answers DHCP requests on the selected interface. Never start it on a production user or management VLAN. The bootstrap script that switches download contains the bootstrap login you entered.

<a id="security"></a>

## Connect with session or saved credentials

For one maintenance window, type the username, password and optional enable secret under **SSH Credentials**. Session credentials are never written to settings files. To reuse logins, open **Saved Credentials**. The vault starts locked, a new master password needs at least 12 characters, and there is no recovery mechanism.

| Vault control | When to use it |
| --- | --- |
| **Create / Unlock Vault → Save Credential** | Give a login a recognizable label, such as *Branch switches*, and save the username, password and optional enable secret. |
| **Apply** or **Quick Preset (Unlocked Vault)** | Fill the session fields with one saved login. |
| **Failover to saved credentials if needed** | Let inspections and upgrades try the other unlocked logins, in order, when a switch rejects the primary login. Clear it when only the selected account should be tried. |
| **Lock Vault** or **Delete** | Locking clears key material from memory. Delete removes the selected preset. |
| **Forgot Password? Erase & Reset Vault** | Erases a vault you can no longer unlock and starts a new one. |

The vault is a single file encrypted with AES-256-GCM, with a key derived from your master password using PBKDF2-SHA256 and 600,000 iterations. It is stored at `%APPDATA%\FirmwareUpgradeOrchestrator\Credentials\vault.json` on Windows and `~/.config/FirmwareUpgradeOrchestrator/Credentials/vault.json` on Linux. Copy that file to another computer and unlock it with the same master password to move your saved logins.

If you saved logins with version 3.1.0, 3.1.1 or 3.1.2, the vault file is empty and the app says so when you unlock it. Choose **Forgot Password? Erase & Reset Vault**, create a new vault and enter the logins again.

SSH login accepts both password and keyboard-interactive prompts. If no login gets privileged EXEC access, the switch is not touched.

The first SSH host key seen for each address is remembered in `%LOCALAPPDATA%\FirmwareUpgrade\known_hosts.json` on Windows and `~/.local/share/FirmwareUpgrade/known_hosts.json` on Linux. If a switch later presents a different key, the connection is refused before any credential is sent, and the row names the file. After replacing a switch or regenerating its keys, remove its address from that file and retry. ZTP remembers keys only while its services run, because pool addresses are reused by different factory switches.

<a id="results"></a>

## Read a result

| Column | Meaning |
| --- | --- |
| **IP Address / Hostname** | The switch and the hostname read after login |
| **Version** | The version from the last `show version`: before the upgrade, or after the reboot |
| **Stage** | Where the switch is in the sequence. A green check means at target, a spinner means in progress, a red cross means the switch needs review. |
| **Detail** | What happened last, or why the switch stopped |

The counters above the table total the rows that are at target, in progress and in need of review. **Event Log** has a timestamped line for every step; **Copy** puts a redacted version on the clipboard.

| Stage | What to do |
| --- | --- |
| *Target verified* / *Already at target* | Nothing. The exact version is running. |
| *Target verified — state changes require review* | Compare the listed evidence (interfaces, neighbors, routes) with the journal before closing the window. |
| *Blocked: reachability guard* | Configure the [management route](#reachability), then inspect again. No other command was sent. |
| *Incomplete — review required* | Read Detail. Typical causes are insufficient flash, an MD5 mismatch, or a timeout. Check the console before retrying. |
| *Canceled — verify device* | A transfer or install may still be running on the switch. Check its console before retrying. |

<a id="settings"></a>

## Settings, settings files and journals

![Settings in Light mode with theme, UI scaling, settings files and recovery journals](assets/screenshots/settings-light.png)

**Settings** holds the theme (**Dark** by default, **Light**, or **Follow system**) and the display scale (Auto, or a fixed 75–125%). **Orchestration Settings → Save Settings...** writes the image path, target version, checksums, timing, reachability route and ZTP pool to a JSON file; **Load Settings...** restores it for the next window. Credentials are never saved in this file.

<a id="journals"></a>

A recovery journal is written to the **Journal directory** before every device change. It keeps the original boot variables, version and network evidence for each switch. Open one with **Open Recovery Journal...** to restore the row and its evidence after an interruption. Passwords, secrets, keys and SNMP communities in captured evidence are replaced with `[REDACTED-…]` tokens.

<a id="updates"></a>

## Updates and release history

![About & System in Dark mode with version, update check and developer details](assets/screenshots/about-dark.png)

The app checks for a newer release a few seconds after it starts. When one is available, an **Update** pill appears in the title bar; click it to open **About & System**. Open **Release Changelog & History** to read installed release notes offline, or click **Check for Updates** at any time. On Windows, **Review Update** shows the incoming notes, and **Download & Install** downloads the installer only from this project's GitHub Releases, verifies its SHA-256, closes the app, installs silently and reopens it. On Linux, **Open Release Downloads** opens the page with the new package. Stop provisioning services and let running upgrades finish first.

<details>
<summary>More screenshots</summary>

| Page | Dark | Light |
| --- | --- | --- |
| Upgrade & Provisioning | ![Upgrade page, dark](assets/screenshots/main-dark.png) | ![Upgrade page, light](assets/screenshots/main-light.png) |
| Settings | ![Settings, dark](assets/screenshots/settings-dark.png) | ![Settings, light](assets/screenshots/settings-light.png) |
| About & System | ![About, dark](assets/screenshots/about-dark.png) | ![About, light](assets/screenshots/about-light.png) |

</details>

<a id="support"></a>

## Get help

For a bug report, include the app version, the switch model and current and target IOS XE versions, the Stage and Detail text, and the redacted event log lines around the failure. **About & System → Open Application Logs Folder** opens the local logs. Review logs and journals for internal addresses and hostnames before posting. [Public issue tracker](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/issues)

<a id="author"></a>

## Author, contributing, and license

Designed and engineered by **Yash Nalawde**, independent developer. Firmware Upgrade Orchestrator is distributed as closed-source freeware for personal and commercial use under its [EULA](EULA.txt) and [license terms](LICENSE.md). Redistribution of unmodified binary packages requires the accompanying EULA and attribution.

> [!TIP]
> **Want to contribute or access the source code?** Connect with Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) or through [GitHub](https://github.com/LazyAutomatar) to request access.
>
> **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

[License agreement](EULA.txt) · [Releases](https://github.com/LazyAutomatar/Firmware-Upgrade-Orchestrator/releases) · [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

Cisco and IOS XE are trademarks of Cisco Systems, Inc. This independent project has no affiliation with Cisco. Firmware upgrades and provisioning change and reboot network devices; test every image and procedure in a lab, follow your change-control process, and keep console access available.
