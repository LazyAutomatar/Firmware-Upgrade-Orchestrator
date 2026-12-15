# Implementation Plan

This document outlines the phased implementation plan for rewriting the Firmware Upgrade Orchestrator in C# (.NET 8 WPF MVVM).

## Phase 1: Technical Analysis (Complete)
- Analyzed the legacy Python backend, identified reliability risks, and mapped out existing behaviors and flaws.

## Phase 2: Architecture & Design (Complete)
- Defined the solution architecture, project structure, network server strategies, state machine, and security model.

## Phase 3: Core Framework & State Machine
- **Scope**: Initialize the .NET 8 solution and projects. Setup Dependency Injection (DI), Serilog file logging, and define the domain models. Implement the core device State Machine and local database persistence (JSON or SQLite) to ensure process restarts do not lose device state.
- **Files**: `FirmwareOrchestrator.sln`, `Orchestrator.Core/*`, `Orchestrator.Tests/StateMachineTests.cs`
- **Acceptance Criteria**: 
  - Solution compiles successfully.
  - State machine correctly transitions between all defined states (`Discovered` through `Done`/`Failed`).
  - Device state is correctly serialized to disk and restored upon application startup.
- **Estimated Size**: Medium (M)

## Phase 4: Network Servers (DHCP, TFTP, HTTP)
- **Scope**: Implement the native Day-0 network onboarding servers without external dependencies (no Npcap).
  - DHCP: Native UDP sockets, stateful lease tracking, Option 67 support.
  - TFTP: Native UDP sockets, support for `blksize` negotiation.
  - HTTP: Serve the bootstrap `ztp.py` and act as fallback for IOS images with range requests.
- **Files**: `Orchestrator.Servers/*`, `Orchestrator.Tests/ServerTests.cs`
- **Acceptance Criteria**:
  - DHCP server correctly handles DORA process, issues leases, handles duplicates, and assigns ZTP boot parameters.
  - TFTP server successfully transfers files with negotiated block sizes.
  - HTTP server dynamically renders `ztp.py` (with in-memory credentials) and supports concurrent file downloads.
- **Estimated Size**: Large (L)

## Phase 5: SSH Orchestration & Upgrade Flow
- **Scope**: Implement the asynchronous device automation layer. Develop the new, lightweight `ztp.py` payload (applies base config and POSTs info to app). Write SSH automation routines to handle the image transfer, MD5 verification, installation, reboot tracking, and post-upgrade cleanup.
- **Files**: `Orchestrator.Ssh/*`, `Orchestrator.Core/ZtpPayloads/ztp.py`, `Orchestrator.Tests/SshFlowTests.cs`
- **Acceptance Criteria**:
  - Orchestrator automatically connects to a device once it hits the `Onboarded` state.
  - Successfully tracks and reports progress during file transfer, MD5 verification, and `install add` execution.
  - Reconnects after switch reload and successfully runs `install remove inactive`.
- **Estimated Size**: Large (L)

## Phase 6: Template-by-Serial & Security Integration
- **Scope**: Implement the DPAPI secrets engine to securely encrypt and decrypt credentials at rest. Build the configuration templating engine that maps switch serial numbers to final configurations. 
- **Files**: `Orchestrator.Core/Security/*`, `Orchestrator.Core/Templating/*`, `Orchestrator.Tests/SecurityTests.cs`
- **Acceptance Criteria**:
  - Credentials are never stored in plaintext on disk. DPAPI correctly encrypts/decrypts the configuration vault.
  - The orchestrator successfully maps a serial number to a configuration preset, injects variables, and deploys it over SSH during the `Templating` state.
- **Estimated Size**: Medium (M)

## Phase 7: WPF UI & Preflight Checks
- **Scope**: Build the `Orchestrator.App` WPF client using the MVVM pattern. Bind the core state machine to a real-time UI dashboard. Implement the Preflight/Health service to automatically run the 10 lab verification checks (local NIC bindings and switch-side port configurations).
- **Files**: `Orchestrator.App/*` (Views, ViewModels), `Orchestrator.Core/Health/*`
- **Acceptance Criteria**:
  - WPF application launches and binds cleanly to backend services.
  - Preflight checks accurately report pass/fail for port availability, Admin privileges, and lab switch configuration.
  - Dashboard correctly reflects the live state, progress, and logs of all devices in the lab.
- **Estimated Size**: Large (L)
