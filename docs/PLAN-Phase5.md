# Phase 5 Implementation Plan (SSH-Driven Upgrade Flow)

## 1. Upgrade Orchestration Engine (`Orchestrator.Ssh`)
Introduce an `UpgradeJobManager` that watches the state machine for devices in `UpgradeQueued`. It will process them using a configurable `SemaphoreSlim` (default concurrency of 4) to ensure we don't overwhelm the network or CPU. 

## 2. SSH Upgrade Workflow Steps
The `SshService` will be expanded to execute the upgrade sequence step-by-step:

*   **Step 1: Pre-checks (`UpgradeQueued`)**
    *   Check current version vs target version; if equal, skip to `Done`.
    *   Run `show version` and parse for `INSTALL` vs `BUNDLE` mode. If `BUNDLE`, transition to `Failed` with a clear message (unless a global auto-convert setting is added).
    *   Run `dir flash:` to check free space against the target image size.
    *   Verify the switch PID matches the provided image name pattern to block wrong images.
*   **Step 2: Transfer (`Transferring`)**
    *   Trigger `copy tftp://<serverIP>/<image> flash:<image>`.
    *   Parse the real-time stream of `!` to update UI progress percentages.
    *   Implement fallback to `copy http://...` if TFTP times out.
    *   Handle timeouts and append `/resume` if the transfer drops.
*   **Step 3: Integrity Check (`Verifying`)**
    *   Execute `verify /md5 flash:<image>`.
    *   Parse the output and compare against the user-provided MD5 hash. Fail the workflow if it doesn't match.
*   **Step 4: Installation (`Installing`)**
    *   Execute `install add file flash:<image> activate commit`.
    *   Handle specific interactive prompts (e.g., `[y/n]`).
    *   Catch the expected `SshConnectionException` when the switch reloads.
*   **Step 5: Reboot & Post-Check (`Rebooting` -> `PostCheck`)**
    *   Poll the device until SSH reconnects (or timeout and flag "Needs console").
    *   Verify `show version` matches the target.
    *   Verify `show install summary` reflects the committed state.
    *   Run `install remove inactive` to clean up old images and reclaim flash space.

## 3. Failure Handling & Persistence
*   If any step fails, the device transitions to `Failed` with a specific `FailureReason` (e.g., "MD5 Mismatch", "Insufficient Flash").
*   The system never leaves a device in an unknown state.
*   Because `DeviceStateManager` persists to disk, if the WPF app restarts during an upgrade, it will reload the states. Devices in `Rebooting` will immediately resume polling for SSH.

## 4. WPF UI Updates (`Orchestrator.App`)
*   Add configuration inputs for the **Target Image Name** and **Target Image Hash**.
*   Add a **Max Concurrency** setting (default 4).
*   Add an **Upgrade Progress** column (Stage / Percentage / Elapsed Time).
*   Add per-device Action buttons: **Retry** (moves `Failed` back to `UpgradeQueued`) and **Skip**.

## 5. Testing Strategy (`Orchestrator.Tests`)
*   Save sample CLI outputs to `csharp-app/tests/samples/` for `show version` (Install vs Bundle), `dir flash:`, and `show install summary`.
*   Write pure unit tests for the Regex parsing logic using the samples.
*   Create an `ISshClientWrapper` interface to mock SSH.NET for testing.
*   Write flow tests simulating the interactive prompts, transfer `!` progress, and reboot disconnects.

## 6. Handoff (`docs/handoff/phase-5.md`)
*   Document what was built and update decisions.
*   Include a concrete **Manual Lab Test Checklist** for running the orchestrator against one real switch.
