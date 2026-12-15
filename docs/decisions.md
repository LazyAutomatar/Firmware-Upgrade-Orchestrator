# Architectural Decisions

This document tracks major technical and design decisions made throughout the project lifecycle.

## 1. Shift of Orchestration from Guest Shell to C# Backend (Phase 2)
- **Context**: The legacy Python application relied on `ztp.py` executing inside the IOS XE Guest Shell to manage the entire file transfer and installation process via EEM applets. This provided zero visibility or progress reporting back to the orchestrator.
- **Decision**: The C# orchestrator will take over the entire upgrade lifecycle via SSH. The `ztp.py` payload downloaded during boot will be reduced to a lightweight bootstrap script.
- **Consequence**: `ztp.py` now only applies base connectivity configuration, enables SSH, and POSTs the switch's identity (Serial, PID, Version) to the orchestrator. The C# backend will actively connect over SSH to handle image transfers, MD5 checks, installation commands, and reboot tracking.

## 2. Elimination of Npcap/Scapy Dependency (Phase 2)
- **Context**: The legacy DHCP server used Python's `scapy`, which required Npcap to sniff raw packets. This was fragile and prone to driver binding issues on Windows.
- **Decision**: The new DHCP server will be written using standard .NET UDP sockets bound exclusively to port 67 on the specific lab Network Interface Card (NIC).
- **Consequence**: Removes third-party driver dependencies. Requires the orchestrator to be run as an Administrator (which is already a requirement) and Windows Firewall to permit UDP 67.

## 3. Persistent State Machine (Phase 2)
- **Context**: The Python orchestrator stored device states in a memory dictionary (`_devices`), losing all tracking if the process was restarted.
- **Decision**: Implement local storage persistence (e.g., SQLite or JSON) for the device state machine.
- **Consequence**: In-progress switch upgrades can be correctly recovered and resumed if the C# orchestrator crashes or is restarted.

## 4. Security & Secrets Management via DPAPI (Phase 2)
- **Context**: Configuration secrets and device SSH passwords were stored in plaintext in `config.yaml` and rendered directly into the `ztp.py` files on disk.
- **Decision**: Use the Windows Data Protection API (DPAPI) to encrypt secrets at rest.
- **Consequence**: Passwords are never written to disk in plaintext. The `ztp.py` file is rendered dynamically in memory and served directly by the HTTP server, avoiding plaintext artifacts in the file system.

## 5. Template-by-Serial Design (Phase 2)
- **Context**: Configuration generation needs to support distinct topologies or roles for different switches.
- **Decision**: Final configurations will be resolved using a template-by-serial-number mapping approach during a dedicated `Templating` state at the end of the onboarding lifecycle.
