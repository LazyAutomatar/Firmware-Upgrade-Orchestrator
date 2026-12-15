# C# Architecture & Design (.NET 8)

## 1. Overview & Core Decisions
The application is being rewritten in .NET 8 using WPF (MVVM) and modern asynchronous C# patterns. All background operations rely on `async/await` and `CancellationToken` for cooperative cancellation. 
**Key Architectural Shift:** The legacy Python implementation executed the entire IOS upgrade blindly via a ZTP Python script (`ztp.py`). In this redesign, `ztp.py` is reduced to a lightweight bootstrap script that applies the base config, enables SSH, and POSTs basic device identity (serial/PID/version) back to the orchestrator. The orchestrator then takes full control of the upgrade sequence over SSH, providing reliable state tracking, error handling, and progress reporting.

## 2. Solution Structure
- `Orchestrator.Core`: Domain models, central device state machine, configuration interfaces, database/persistence layer, and DI service definitions.
- `Orchestrator.Servers`: Network services handling Day-0 onboarding. Contains the DHCP, TFTP, and HTTP servers using native .NET sockets/APIs.
- `Orchestrator.Ssh`: Device automation layer handling SSH communication (using SSH.NET), executing transfers, firmware verification, installation, and post-checks.
- `Orchestrator.App`: WPF client application following the MVVM pattern, handling UI logic, settings dialogs, and real-time dashboard updates.
- `Orchestrator.Tests`: xUnit tests for core logic, state transitions, and server protocol parsing.

## 3. Network Servers (`Orchestrator.Servers`)
- **DHCP Server**: Built on native UDP sockets bound exclusively to the lab NIC IP (eliminating Npcap/Scapy dependencies). Handles DHCP Discover/Offer/Request/Ack. Supports Option 67 (bootfile/URL), lease persistence (to avoid collisions on app restart), and safely handles duplicate/renew requests.
- **TFTP Server**: Custom UDP implementation handling standard TFTP with crucial extensions: `blksize` negotiation (RFC 2348) and `windowsize` (RFC 7440) for performant file transfers.
- **HTTP Server**: Uses `Kestrel` or `HttpListener` to serve the bootstrap `ztp.py` and act as a fast fallback for IOS image downloads (supporting HTTP range requests). It also provides an endpoint for switches to POST their initial identity.

## 4. State Machine & Persistence (`Orchestrator.Core`)
Device states are persisted to disk (e.g., SQLite or JSON) to ensure in-progress onboarding survives application restarts. 
**Device States:**
- `Discovered`: Initial DHCP lease assigned.
- `ZtpScriptServed`: Device downloaded the bootstrap script.
- `Onboarded`: Device has SSH enabled and POSTed identity to the app.
- `UpgradeQueued`: Awaiting an available SSH worker thread.
- `Transferring`: Transferring IOS image to switch flash.
- `Verifying`: Running MD5 hash verification on the transferred image.
- `Installing`: Executing the IOS install command.
- `Rebooting`: Switch is reloading.
- `PostCheck`: Running post-upgrade verification (interfaces, CDP, package cleanup).
- `Templating`: Rendering and applying final device-specific configuration.
- `Done`: Onboarding completely finished.
- `Failed`: Encountered an error (includes failure reason/context).
- `Retrying`: Recovering from a transient failure.

## 5. Device Automation & Upgrade Flow (`Orchestrator.Ssh`)
Post-onboarding, an asynchronous worker takes over the device. 
1. **Transfer**: Copies the IOS image via SCP or HTTP (initiated via SSH).
2. **Verify**: Runs `verify /md5` to ensure image integrity before installation.
3. **Install**: Executes `install add file flash:... activate commit`.
4. **Reboot Monitoring**: Polls until the SSH connection drops, waits, and polls for device recovery.
5. **Post-Check**: Cleans up inactive packages and logs final device state.

## 6. Template-by-Serial Design
Configuration follows a "template-by-serial" approach. The system maintains a mapping of hardware serial numbers to template presets. During the `Templating` phase, the orchestrator retrieves the correct configuration template for the switch's serial number, injects variables (e.g., hostname, VLANs), validates the rendered config, and applies it over SSH.

## 7. Security Model
Plaintext passwords are strictly forbidden in configuration files. All sensitive credentials (SSH passwords, secrets) are encrypted at rest using Windows DPAPI (Data Protection API). The credentials are decrypted only in-memory when establishing SSH connections or generating the bootstrap `ztp.py` on the fly.

## 8. Health & Preflight Model
A robust health service automates the 10 manual checks defined in the legacy lab setup. 
- **Laptop-side checks**: Verifies Admin privileges, NIC IP, bound UDP/TCP ports, and Windows Firewall rules.
- **Switch-side checks**: Preflight logic SSHs into the lab distribution switch to verify VLAN 200 exists, `ip dhcp snooping trust` is active on the uplink, PortFast is enabled, and no rogue IP helpers are present.
