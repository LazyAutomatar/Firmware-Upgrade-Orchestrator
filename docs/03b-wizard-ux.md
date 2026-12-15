# Architecture & Implementation Plan: 3-Stage Guided Wizard UX

**Document**: `docs/03b-wizard-ux.md`  
**Target Solution**: `/csharp-app` (`FirmwareOrchestrator.sln`)  
**Scope**: Transition from single-screen UI to a strict 3-Stage Guided Wizard (`Stage 1: Setup`, `Stage 2: Pre-checks`, `Stage 3: Run`), with full Pre-check Engine, Watchdog, Profile Persistence, and Administrator Manifest.

---

## 1. Executive Summary & Gating Philosophy

The Firmware Upgrade Orchestrator transitions from a flat command view to an enterprise-grade **3-Stage Guided Wizard**:
1. **Stage 1: Setup**: Configuration of network interface, IOS-XE image, credentials, ports, and lab switch parameters. Includes proactive helpers (static IP assignment, hash computation, firewall configuration, switch paste-block generator).
2. **Stage 2: Pre-checks**: Automated, dependency-aware verification engine executing 24 distinct diagnostics across 4 domains (Laptop, Files, Server Self-Tests, Lab Switch SSH).
3. **Stage 3: Run**: Live execution dashboard with Start/Stop controls, real-time fleet pipeline table, filter tiles, drill-down diagnostics, and an automated network link watchdog.

### Strict Gating & Invalidation Rules
- **Stage 3 Gating**: Stage 3 is strictly **unreachable** while any Blocker-severity pre-check in Stage 2 is failing or unverified. Warnings permit advancement with a clear visual notice.
- **Stage Invalidation**: Any edit made to Stage 1 settings automatically invalidates Stage 2 (resetting status to `NeedsAttention` / `NotStarted`) and locks Stage 3.
- **Runtime Lock**: When network servers are running in Stage 3, Stage 1 and Stage 2 become strictly **read-only** to prevent live configuration drift.
- **Returning User Fast-Path**: On application launch, the last valid profile is automatically loaded from encrypted disk storage (`last_profile.json`). If all required fields are present, the wizard automatically fast-forwards and runs Stage 2 diagnostics.

---

## 2. Wizard State Machine & Profile Store

### 2.1 Wizard State Model (`Orchestrator.App/Wizard`)

```
   ┌────────────────────────────────────────────────────────┐
   │                    WizardState                         │
   │  CurrentStage: Stage1_Setup | Stage2_Prechecks | Stage3│
   └──────────────────────────┬─────────────────────────────┘
                              │
         Edit in Stage 1      ▼      0 Blockers
      ┌─────────────────► Stage 1 ─────────► Stage 2 ─────────► Stage 3 (Run)
      │   (Invalidates)     ▲                   ▲                    │
      │                     │                   │                    │
      └─────────────────────┴───────────────────┴── Servers Running ─┘
                                                    (Locked Read-Only)
```

- **Stage Statuses**:
  - `NotStarted`: Initial unverified state.
  - `InProgress`: Active execution (running pre-checks or server deployment).
  - `Passed`: Complete with 0 blockers (clean or warnings only).
  - `NeedsAttention`: Blockers present or Stage 1 was modified after verification.

### 2.2 Profile Model & Secure Storage (`Orchestrator.Core/Profiles`)
- **Storage Format**: Stored as JSON (`last_profile.json` and user-exported `.fo-profile` bundles).
- **DPAPI Encryption**: Sensitive properties (`LabSwitchPassword`, `LabSwitchSecret`, `SshPassword`) are encrypted at rest using Windows Data Protection API (`ProtectedData.Protect` under `DataProtectionScope.CurrentUser` / `LocalMachine`) and represented as base64-encoded strings with `[Protected]` prefix.
- **Model Properties**:
  - `Network`: AdapterId, AdapterName, StaticIp (`192.168.1.2`), SubnetMask (`255.255.255.0`), DhcpPoolStart (`192.168.1.100`), DhcpPoolEnd (`192.168.1.200`), DefaultGateway (`192.168.1.1`).
  - `Image`: ImageDirectory, TargetImageName, ExpectedMd5Hash, ExpectedVersion (`17.09.04a`), MinFreeDiskSpaceGb (`10`).
  - `Credentials`: SshUsername, EncryptedSshPassword.
  - `LabSwitch`: SwitchIp (`192.168.1.1`), SwitchPort (`22`), SwitchUsername, EncryptedSwitchPassword, EncryptedEnableSecret, LaptopConnectedPort (`GigabitEthernet1/0/24`), SkipSwitchChecks (`bool`).
  - `Concurrency`: MaxConcurrentUpgrades (`4`).

---

## 3. Stage 1: Setup Architecture

### 3.1 Card Layout & Inline Validation
Stage 1 organizes inputs into 4 distinct modern `ui:Card` components:
1. **Network Adapter & Subnet Card**:
   - Dropdown of all physical network adapters detected via `NetworkInterface.GetAllNetworkInterfaces()`.
   - Real-time IP and subnet mask validation (format, private range, non-overlap with other active NICs).
   - DHCP allocation pool range with collision protection.
2. **IOS-XE Image Card**:
   - File picker for `.bin` files.
   - Target image filename, parsed version indicator, and MD5 hash box with copy/paste detection.
3. **Device & Lab Credentials Card**:
   - SSH default credentials for onboarding and post-upgrade automation.
   - Distribution switch SSH credentials and enable secret.
   - Never logs or exposes passwords in plaintext.
4. **Port Availability & Firewall Card**:
   - UDP 67 (DHCP), UDP 69 (TFTP), TCP 8080 (HTTP ZTP/Image fallback).
   - In-app status badges indicating if ports are currently free or claimed by another PID.

### 3.2 Proactive Setup Helpers
- **Apply Static IP Helper**: Invokes `netsh interface ip set address name="{NIC}" static {IP} {MASK} {GW}` or PowerShell `Set-NetIPAddress` to configure the lab NIC without requiring the user to open Windows Control Panel.
- **Compute Image Hash Helper**: Reads the selected `.bin` file in 4MB chunks via asynchronous stream and populates the `ExpectedMd5Hash` field with live percent progress.
- **Create Firewall Rules Helper**: Auto-executes `netsh advfirewall firewall add rule` commands (or Windows Defender PowerShell cmdlets) for UDP 67, UDP 69, TCP 8080, TCP 5000 with name prefix `FirmwareOrchestrator-`.
- **Generate Lab Switch Paste-Block Helper**: Generates the exact Cisco IOS configuration snippet required for the distribution switch:
  ```cisco
  vlan 200
   name ZTP_UPGRADE_LAB
  !
  interface GigabitEthernet1/0/24
   description FIRMWARE_ORCHESTRATOR_LAPTOP
   switchport mode access
   switchport access vlan 200
   spanning-tree portfast
   ip dhcp snooping trust
   no shutdown
  !
  interface Vlan200
   ip address 192.168.1.1 255.255.255.0
   no ip helper-address
   no shutdown
  ```
  Provides instant **Copy to Clipboard** and **Save to .txt** buttons.

---

## 4. Stage 2: Pre-check Engine (`Orchestrator.Core/Prechecks`)

### 4.1 Interface & Result Contracts

```csharp
public enum PrecheckGroup { Laptop, Files, ServerSelfTest, LabSwitch }
public enum PrecheckSeverity { Blocker, Warn }
public enum PrecheckStatus { Passed, Warning, Failed, Skipped }

public record PrecheckExplanation(string WhatChecked, string WhyItMatters, string HowToFix);

public interface IPrecheck
{
    string Id { get; }
    string Name { get; }
    PrecheckGroup Group { get; }
    PrecheckSeverity Severity { get; }
    IReadOnlyList<string> DependsOn { get; }
    PrecheckExplanation Explanation { get; }
    bool CanFix { get; }
    Task<PrecheckResult> RunAsync(PrecheckContext context, CancellationToken ct);
    Task<PrecheckFixResult> FixAsync(PrecheckContext context, CancellationToken ct);
}
```

### 4.2 Group Sequencing & Dependency-Aware Execution
- **Sequential Groups**: Checks are executed in strict group sequence:
  `Laptop` ➔ `Files` ➔ `ServerSelfTest` ➔ `LabSwitch`.
- **Intra-Group Concurrency**: Within a single group, all independent checks run in parallel (`Task.WhenAll`).
- **Cascade Skipping**: If any check in `DependsOn` fails or is skipped, the dependent check is immediately marked `Skipped` with message `"Skipped: Dependent check '{DependsOnId}' did not pass"`.

### 4.3 Comprehensive Check Catalogue (24 Checks)

| # | Group | ID | Name | Severity | Depends On | Auto-Fixable | Description |
|---|---|---|---|---|---|---|---|
| 1 | Laptop | `laptop-admin` | Admin Privileges | Blocker | - | No | Checks `WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)`. |
| 2 | Laptop | `laptop-nic-link` | NIC Physical Link Up | Blocker | - | No | Checks `OperationalStatus == Up` on selected adapter. |
| 3 | Laptop | `laptop-nic-ip` | NIC Static IP Match | Blocker | `laptop-nic-link` | Yes | Checks active IP equals configured IP. Fix: applies static IP. |
| 4 | Laptop | `laptop-power-sleep` | Sleep & Standby Settings | Warn | - | Yes | Checks active AC power plan / sleep timers. Fix: sets ThreadExecutionState. |
| 5 | Laptop | `laptop-ports-free` | Port Availability & Conflicts | Blocker | - | Yes | Probes UDP 67/69, TCP 8080. Identifies conflicting PID & process name. Fix: stops known conflict services. |
| 6 | Laptop | `laptop-firewall` | Windows Firewall Rules | Blocker | - | Yes | Verifies inbound rules for 67, 69, 8080. Fix: adds rules. |
| 7 | Laptop | `laptop-rogue-dhcp` | Rogue DHCP Server Probe | Warn | `laptop-nic-link` | No | Broadcasts test DHCP Discover on lab NIC; warns if external Offer received. |
| 8 | Laptop | `laptop-windows-dhcp` | Windows DHCP/ICS Service | Blocker | - | Yes | Checks if `SharedAccess` (ICS) or `DHCPServer` is active. Fix: disables them. |
| 9 | Files | `file-folder-writable` | Image Folder Writable | Blocker | - | Yes | Creates and deletes temporary test file in image directory. |
| 10 | Files | `file-image-exists` | IOS-XE Image Exists | Blocker | `file-folder-writable` | No | Confirms `.bin` file is present on disk. |
| 11 | Files | `file-hash-match` | Image MD5 Hash Match | Blocker | `file-image-exists` | No | Computes MD5 checksum and compares against profile hash. |
| 12 | Files | `file-version-match` | Version vs Filename Match | Warn | `file-image-exists` | No | Parses version pattern in `.bin` name and matches expected version. |
| 13 | Files | `file-disk-space` | Free Disk Space Check | Blocker | - | No | Confirms >= 10 GB free space on local volume. |
| 14 | Files | `file-template-syntax` | Template Syntax Validation | Warn | - | No | Validates Scriban/Jinja template syntax for serial-number assignments. |
| 15 | SelfTest | `test-dhcp-offer` | DHCP Self-Test (Option 67) | Blocker | `laptop-ports-free` | No | Binds ephemeral socket, sends local Discover, validates Offer & ZTP URL. |
| 16 | SelfTest | `test-tftp-fetch` | TFTP Self-Test RRQ | Blocker | `laptop-ports-free`, `file-folder-writable` | No | Sends local TFTP Read Request for a test probe file, validates ACK. |
| 17 | SelfTest | `test-http-ztp` | HTTP Self-Test & Range | Blocker | `laptop-ports-free` | No | Performs local HTTP GET `/ztp.py` and Range-request probe on image file. |
| 18 | LabSwitch | `switch-ssh-login` | Switch SSH Reachability | Blocker* | `laptop-nic-ip` | No | SSH handshake and authentication with lab switch. |
| 19 | LabSwitch | `switch-vlan-200` | Lab VLAN 200 Exists | Blocker* | `switch-ssh-login` | No | Runs `show vlan id 200` to confirm lab VLAN creation. |
| 20 | LabSwitch | `switch-laptop-port` | Laptop Port in VLAN 200 | Blocker* | `switch-ssh-login` | No | Runs `show running-config interface {Port}` to confirm access VLAN 200. |
| 21 | LabSwitch | `switch-snooping-trust`| DHCP Snooping Trust | Blocker* | `switch-ssh-login` | No | Checks `ip dhcp snooping trust` configured on the laptop switchport. |
| 22 | LabSwitch | `switch-no-helper` | No Rogue IP Helper | Blocker* | `switch-ssh-login` | No | Confirms no `ip helper-address` is active on VLAN 200 SVI. |
| 23 | LabSwitch | `switch-portfast` | Spanning-Tree PortFast | Warn* | `switch-ssh-login` | No | Checks `spanning-tree portfast` enabled on laptop port to prevent TCN delay. |
| 24 | LabSwitch | `switch-port-security` | No Port-Security Violation | Blocker* | `switch-ssh-login` | No | Confirms port security is disabled or configured for dynamic switch MACs. |

*\*Note on Lab Switch Checks*: All switch checks are bypassable via the **"Skip switch checks"** setting. When enabled, a confirmation dialog is required, and the bypass is recorded in the exported precheck report.

### 4.4 Stage 2 UX Components
- **Grouped Table**: Group headers (`Laptop Environment`, `Files & Media`, `Server Protocol Self-Tests`, `Lab Switch Infrastructure`) with individual check rows.
- **Row Interaction**:
  - Status indicator (Green Check, Yellow Warning, Red Cross, Gray Skipped arrow).
  - Check Name & concise status message.
  - Action buttons: `Fix` (if auto-fixable) and `Re-run` (individual check).
  - Expandable drawer: Displays `What was checked`, `Why it matters`, and `How to resolve manually`.
- **Top Summary Banner**: Visual breakdown: Total (24), Passed (green), Warnings (amber), Blockers (red), Skipped (slate).
- **Dynamic Primary Button**:
  - If auto-fixable errors exist: `"Fix All Auto-Fixable (N)"`
  - If unfixable errors remain: `"Re-run Failed Checks"`
  - When 0 blockers: `"Continue to Run Stage →"`
- **Diagnostic Export**: Export precheck results to formatted Markdown or JSON report for lab audit records.

---

## 5. Stage 3: Run & Background Watchdog

### 5.1 Run Command Center Layout
- **Header Strip**:
  - `Start All Servers` / `Stop Servers` buttons.
  - Server status pills (`DHCP [UDP 67]`, `TFTP [UDP 69]`, `HTTP [TCP 8080]`).
  - Active profile badge and target version indicator.
  - Safe link: `← Return to Pre-checks` (prompts for confirmation if servers are running).
- **Start Confirmation Summary**:
  - Modal prompt before binding ports, summarizing: Target Image, Verified Hash, Server Static IP, DHCP Pool Range, and Max Concurrency limit.
- **Run Options (Locked during execution)**:
  - Max concurrency slider, auto-retry toggle, template assignment mode.
- **Filter Tiles (KPIs)**:
  - Clickable status cards (`Total`, `Discovered`, `Transferring`, `Installing`, `Rebooting`, `Templating`, `Done`, `Failed`). Clicking a tile instantly filters the device table.
- **Device Pipeline Table**:
  - High-contrast enterprise DataGrid displaying IP, Serial, Model, Current Version, State badge, Active Progress/Task, Last Update.
  - Detail Drawer: Selected switch logs, transfer speed, and failure reason.
- **Collapsible Log Console**:
  - Embedded live terminal output (`Consolas`, dark slate) streaming Serilog output.

### 5.2 Background Watchdog Service (`Orchestrator.Core/Watchdog`)
- **Execution Interval**: Runs every 10 seconds in the background while Stage 3 is active.
- **Monitored Metrics**:
  - Physical Ethernet link status on the lab NIC (`OperationalStatus == Up`).
  - Active IP address on the adapter matches the configured static IP.
  - Bound network ports (UDP 67/69, TCP 8080) remain held.
- **Automated Protective Actions**:
  - **Link/IP Loss Detected**: Instantly sets `DhcpServer.IsPaused = true` to halt new lease issuance and prevent rogue half-configured devices.
  - **Visual Alert**: Prominently flashes an amber warning banner across Stage 3: `"NETWORK LINK LOST - DHCP PAUSED. Reconnect cable to resume."`
  - **Auto-Recovery**: When physical link and static IP are restored, the watchdog automatically clears the pause state (`DhcpServer.IsPaused = false`), records the event in logs, and resumes orchestrating without requiring an app restart.

---

## 6. Manifest & Privileges Configuration

- **Application Manifest**: Create `Orchestrator.App/app.manifest` configuring:
  ```xml
  <requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
  ```
- **Project Configuration**: Update `Orchestrator.App.csproj` with:
  ```xml
  <ApplicationManifest>app.manifest</ApplicationManifest>
  ```
- Guarantees Windows automatically prompts for UAC elevation upon launching the executable or shortcut.

---

## 7. Unit Testing Strategy (`Orchestrator.Tests`)

1. **`PrecheckDependencyTests`**:
   - Verifies topological execution order across groups.
   - Tests cascade skipping: when a prerequisite check fails, all dependent checks report `Skipped`.
2. **`GatingRuleTests`**:
   - Verifies Stage 3 transition is blocked when any check with `Severity == Blocker` is in `Failed` or `NotStarted` state.
   - Verifies Stage 3 transition succeeds when only `Severity == Warn` issues exist.
3. **`ProfileStoreTests`**:
   - Tests JSON serialization and DPAPI encryption/decryption round-trip.
   - Verifies that modifying a profile property invalidates Stage 2 precheck state.
4. **`PrecheckFakesTests`**:
   - Mocked implementations of `INetworkAdapterService`, `IFirewallService`, and `IPortInspectionService`.
   - Tests port collision detection (PID identification), static IP application, and rogue DHCP probe timeouts.
5. **`ImageHashTests`**:
   - Verifies streaming MD5 hash calculation against known test byte arrays.

---

## 8. Implementation Steps Sequence

1. **Step 1: Core Pre-check Engine & Models**
   - Create `IPrecheck`, `PrecheckResult`, `PrecheckContext`, `PrecheckEngine` in `Orchestrator.Core/Prechecks`.
   - Implement Laptop, File, Server Self-Test, and Lab Switch checks.
2. **Step 2: Profile Store & Watchdog Service**
   - Implement `ProfileModel`, `ProfileStore` with DPAPI encryption in `Orchestrator.Core/Profiles`.
   - Implement `WatchdogService` and hook `IsPaused` into `DhcpServer`.
3. **Step 3: Wizard State & ViewModels**
   - Create `WizardState` and `WizardViewModel` in `Orchestrator.App/Wizard`.
   - Create `Stage1SetupViewModel`, `Stage2PrechecksViewModel`, `Stage3RunViewModel`.
4. **Step 4: UI Views & Modern Fluent Styling**
   - Implement `Stage1SetupView.xaml` with card layout and setup helpers.
   - Implement `Stage2PrechecksView.xaml` with grouped expandable rows and dynamic action button.
   - Implement `Stage3RunView.xaml` with filter tiles, table, watchdog banner, and console.
   - Update `MainWindow.xaml` to host the stepper bar and active stage view.
5. **Step 5: Manifest & Administrator Elevation**
   - Add `app.manifest` with `requireAdministrator`.
6. **Step 6: Unit Tests & Verification**
   - Add comprehensive tests in `Orchestrator.Tests`. Run `dotnet test`.
7. **Step 7: Single-File Publish & Handoff**
   - Publish to `/publish` and author `docs/handoff/phase-3b.md`.
