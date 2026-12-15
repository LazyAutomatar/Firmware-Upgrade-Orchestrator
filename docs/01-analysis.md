# Phase 1: Technical Analysis of Legacy Python Backend

## 1. Module Map
- **`main.py` (`Orchestrator`)**: Central coordinator; manages global state `_devices` dict guarded by `threading.Lock()`. Orchestrates startup/shutdown of DHCP, TFTP, HTTP servers, and `MonitorPool`. Spawns GUI thread and desktop webview.
- **`servers/dhcp_server.py` (`DhcpServer`)**: UDP 67. Scapy-based DHCP server running `sniff()` loop in a daemon thread. Responds to DISCOVER/REQUEST with pool IP, Option 66 (TFTP/host IP), and Option 67 (ZTP script URL). Shared state: `_leases` guarded by `_lock`.
- **`servers/tftp_server.py` (`TftpServer`)**: UDP 69. Wraps `tftpy.TftpServer` running synchronous `listen()` in a background thread. Serves `.bin` images and `ztp.cfg` from `images_dir`.
- **`servers/http_server.py` (`HttpServer`)**: TCP 8080. Standard library `HTTPServer` (single-threaded) in a daemon thread. Serves rendered `ztp.py` (`/ztp.py`) and `.bin` images (`/images/<filename>`).
- **`ztp/ztp.py` & `ztp/ztp.cfg`**: Switch-side artifacts. `ztp.py` runs inside Guest Shell on IOS XE; `ztp.cfg` is classic IOS Auto-Install config served via TFTP.
- **`core/monitor.py` (`DeviceMonitor`, `MonitorPool`)**: Spawns one daemon thread per switch (`max_workers=20`). Polls host reachability via ICMP ping (`subprocess.run`) and TCP 22 port socket connect every 15s. Shared state: `_monitors` dict guarded by `_lock`.
- **`core/post_check.py` (`run_post_check`)**: Runs in dedicated thread per switch (`postcheck-<ip>`). Uses Netmiko SSH (TCP 22) to verify `show version`, collect interface status and CDP neighbors, and execute `install remove inactive`.
- **`gui/app.py` & `templates/index.html`**: TCP 5000. Flask + Flask-SocketIO (threading mode) + PyWebView wrapper. Exposes REST/WebSocket APIs, preflight checks, NIC configuration, and real-time device updates.
- **`core/upgrade.py`, `transfer.py`, `rollback.py`, `state_checks.py`**: Dead/unwired legacy modules containing partial classic IOS bundle-mode CLI functions (`boot system`, `reload`). Never called by `main.py`.

## 2. Device Lifecycle (Implemented vs docs/lab-setup.md Timeline)
1. **Boot (T+0s)**: Switch boots factory-default with no startup-config -> enters ZTP. (Matches doc)
2. **DHCP Discovery (T+5s..6s)**: Switch broadcasts DHCPDISCOVER -> `DhcpServer` sends DHCPOFFER and DHCPACK with Option 67 (`http://<ip>:8080/ztp.py`) and Option 66. (Matches doc)
3. **Script Download (T+8s..10s)**: Switch Guest Shell downloads `ztp.py` over HTTP and executes it. (Matches doc)
4. **Implementation Divergences from Document**:
   - *Premature Base Config & Config Save*: Doc states base config and `write memory` occur *after* reboot (T+?m+8..9). In `ztp.py` (lines 247-258, 152), `apply_base_config()` and `write memory` run *before* the upgrade. Because `write memory` creates `startup-config`, **the switch will not run ZTP on 2nd boot after reboot**.
   - *Transfer Protocol*: Doc specifies TFTP copy as primary; `ztp.py` (line 177) attempts HTTP copy first (`copy http://... flash:...`), using TFTP only as fallback.
   - *EEM Execution*: Doc specifies direct CLI `install add...`; `ztp.py` wraps install in an EEM applet (`AUTO_UPGRADE`) to bypass Guest Shell non-interactive restrictions.
   - *Monitoring & Race Condition*: `MonitorPool` starts at DHCP lease time. `DeviceMonitor` sleeps 120s unconditionally, then polls TCP 22. Upon SSH open, `DeviceMonitor` prematurely sets state to `done` before `post_check.py` thread even finishes.

## 3. Base Config Generation and Delivery
- **Source**: Values loaded from `config.yaml` (`base_config`: `domain_name`, `hostname_prefix`, `ssh_username`, `ssh_password`).
- **Generation**:
  - `servers/http_server.py:render_ztp_script()` performs string substitution on template `ztp/ztp.py` with `config.yaml` values.
  - `main.py:_render_cfg_template()` substitutes placeholders in `ztp/ztp.cfg`.
  - Both rendered files are written to disk in `images/` in cleartext on orchestrator start.
- **Delivery**:
  - *ZTP path*: Switch downloads rendered `ztp.py` via HTTP GET. Inside Guest Shell, script derives hostname `SW-<last4_serial>`, configures AAA, creates privilege 15 user, generates RSA 2048 key, configures SSH v2, and runs `write memory`.
  - *Auto-Install path*: Switch pulls `ztp.cfg` via TFTP when booting in classic auto-install mode.

## 4. Reliability and Stability Risks
1. **High** | `ztp/ztp.py:152,254` | Early `write memory` saves startup-config pre-upgrade; prevents ZTP re-running on post-install reboot. -> *Fix*: Only save config after upgrade verification succeeds.
2. **High** | `servers/http_server.py:93` | Single-threaded `HTTPServer` blocks all requests during multi-minute 1GB+ image HTTP downloads. -> *Fix*: Use asynchronous or multi-threaded HTTP server (`ThreadingHTTPServer` or ASP.NET Core).
3. **High** | `servers/dhcp_server.py:97,171` | Unreserved IP pool allocation during OFFER; concurrent DISCOVERs receive duplicate IP offers. -> *Fix*: Track pending offers with lease reservation timeout before ACK.
4. **High** | `servers/dhcp_server.py:27,242` | Scapy/Npcap driver dependency fails silently on missing driver or unhandled sniff errors. -> *Fix*: Use native .NET raw UDP sockets on port 67 without external driver dependencies.
5. **High** | `servers/dhcp_server.py:75` | In-memory lease state lost on process restart, causing IP collisions and state loss. -> *Fix*: Persist lease state to local database/JSON store.
6. **High** | `config.yaml:5` & `servers/http_server.py:125` | Plaintext credentials in YAML, rendered on disk, and served across HTTP/TFTP. -> *Fix*: Secure secrets using Windows DPAPI; generate dynamic templates in memory.
7. **High** | `servers/tftp_server.py:26` | `tftpy` default 512-byte blocks cause massive timeouts and rollover issues on 1GB+ files. -> *Fix*: Implement RFC 2348 blksize negotiation (1468 bytes) and windowsize, or enforce HTTP transfer.
8. **Med** | `servers/tftp_server.py:28` | TFTP bind errors occur inside thread target, bypassing exception handling in `start()`. -> *Fix*: Bind UDP socket synchronously before starting listener thread.
9. **Med** | `main.py:259` & `core/monitor.py:168` | Monitor pool adds duplicate devices or restarts polling on every DHCP renewal/ACK. -> *Fix*: Deduplicate device monitoring using MAC address state lookup.
10. **Med** | `core/monitor.py:110` | Hardcoded 120s sleep blocks monitor thread; breaks if switch boots earlier or transfer takes >600s timeout. -> *Fix*: Replace sleep with state-machine polling (Wait-Down -> Wait-Ping -> Wait-SSH).
11. **Med** | `core/monitor.py:130` & `main.py:271` | Device state race condition: Monitor marks device `done` immediately upon port 22 open while post-check is running. -> *Fix*: Let post-check execution dictate terminal `done` or `failed` state.
12. **Low** | `core/monitor.py:82` | Continuous `ping.exe` process spawning causes resource waste. -> *Fix*: Use native asynchronous network ping APIs.
13. **Low** | `servers/dhcp_server.py:205` | Callback exceptions in `on_new_device` silently suppressed with warning log only. -> *Fix*: Propagate errors to centralized event bus.

## 5. Features Present vs Missing (Incomplete IOS Upgrade)
- **Status**: The backend IOS upgrade orchestration is **INCOMPLETE**.
- **What Exists**:
  - Automated Day-0 server infrastructure (DHCP Option 67, TFTP server, HTTP server).
  - Client-side script (`ztp.py`) containing Guest Shell commands for flash space verification, image copy (HTTP/TFTP), EEM applet for `install add activate commit`, and post-install cleanup (`install remove inactive`).
  - SSH post-check (`core/post_check.py`) verifying `show version` against target, dumping interfaces/CDP, and triggering cleanup.
  - Unwired legacy scripts (`core/upgrade.py`, `core/transfer.py`) implementing classic IOS bundle mode (`boot system flash:`, `reload`), completely detached from `main.py`.
- **What is Missing**:
  - Central backend-orchestrated upgrade engine: Python backend has zero visibility into download progress, install phases, or reboot triggers; it passively waits for port 22.
  - No pre-install image MD5 hash verification in `ztp.py`.
  - No rollback workflow if install command or boot fails.
  - No handling of Catalyst 9300 bundle vs install mode distinctions or package cleanup verification.
  - No live progress reporting (% transferred, % installed) back to backend.

## 6. Behaviours That MUST Be Preserved in the C# Rewrite
1. **DHCP Option Delivery**: Provide Option 66 (Host IP) and Option 67 (ZTP script HTTP URL / bootfile name) with correct subnet, gateway, and DNS options.
2. **Dual Onboarding Support**: Support both Python-based ZTP (`/ztp.py` via HTTP) and classic Auto-Install (`ztp.cfg` via TFTP) for legacy/alternative boot modes.
3. **EEM Applet Command Wrapping**: Preserve EEM applet wrapping for non-interactive execution of `install add file ... activate commit prompt-level none` on IOS XE.
4. **Dynamic Hostname Generation**: Preserve convention `{HOSTNAME_PREFIX}-{SERIAL[-4:]}` derived from switch serial number.
5. **Base Security Configuration**: Configure AAA new-model, local authentication/authorization, privilege 15 admin user, 2048-bit RSA keys, and SSH v2.
6. **Inactive Package Cleanup**: Execute `install remove inactive` with automatic confirmation handling (`y`).
7. **Operator Visibility & Export**: Provide real-time device lifecycle transitions, live log console, pre-flight environment checks, and CSV report export.
8. **Admin Privilege Enforcement**: Validate elevated Windows Administrator privileges on launch for port 67/69 access.
