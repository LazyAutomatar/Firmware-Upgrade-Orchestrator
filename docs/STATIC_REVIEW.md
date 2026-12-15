# Firmware migration static review

Baseline: `6b6c592dd9be97c6874b42eaa26f57ea77c78fb6`.
Branch: `migration/avalonia/firmware-upgrade-orchestrator`.

## Validation boundary

**CLI validation: SKIPPED — requested exception.** No core tests, CLI application,
harness, headless UI test, service listener, device connection, ZTP script or image
transfer was executed. Only .NET compilation/XAML binding compilation and source
inspection were performed. Three-OS CI compiles only. A successful build is not
runtime, packet, rendering, or reboot validation.

## Reachability requirement

Cisco PnP can drop the rebooted switch's route/reachability to a local laptop.
The native `GuardedSshSessionFactory` is the sole SSH construction path. After
privileged EXEC access, it performs the prerequisite before terminal paging,
version/preflight commands, image transfers or post-check evidence. The same
factory is used for initial, retry, reboot and DHCP-lease monitor connections.

Default: `pnpa service discovery stop`. A rejected/timed-out command blocks work
unless an explicit management route is configured and successfully applied. Route
mode can be preferred directly. Destination and mask must define a nondefault
network covering the configured laptop; next hop/interface and VRF are explicit.
There is no guessed gateway or unrelated default-route modification. Route
configuration errors block progression. Managed connections save an explicitly
configured route before later reboot-sensitive work.

The embedded Cisco Guest Shell template first detects the interface holding the
laptop-subnet DHCP address (and its VRF), then calls its guard before `show version`
and again before install/base-config completion. DHCP always names the laptop as
router (options 3/54/66/150, siaddr), so no DHCP-installed /32 can point elsewhere. A laptop-side reconnect
cannot repair a device that is already unreachable. Factory ZTP saves only on the
target-version exit or after the image MD5 passes; any earlier failure leaves
startup-config empty so ZTP reruns on the next boot. The EEM install applet is
configured after that save, and the host post-check removes the applet and the
laptop /32 route once the target version is observed. `cli` Python
is retained only for this on-device dependency. Reference Python connection,
post-check and ZTP entry points also receive a fail-closed PnP stop prerequisite;
they are not used by the native desktop.

## Native host behavior reviewed

- No startup network actions. Managed image services and factory ZTP have separate
  explicit start actions; ZTP has a device-operation confirmation including pool,
  image and target version. An image is hashed before services/plans start.
- Vendor MD5 required; optional SHA256 checked locally. Transferred images must
  match device MD5 before installation. Empty images and unassessed/insufficient
  flash block work. Existing images/packages are not deleted automatically.
- Managed upgrade targets are explicit IPv4 addresses with bounded workers. A
  reviewed plan becomes invalid on settings/target changes and is consumed once.
  The UI requires its image services to be running before a managed apply.
- Durable journals precede transfer and install attempts. Original boot/version
  and interface/CDP/VLAN/STP evidence are retained. Cancellation cannot undo a
  sent install; journals distinguish incomplete/attempted outcomes.
- Managed reboot verification requires SSH to go down and then a newly guarded
  reconnect. Exact normalized version comparison avoids substring matches.
  Evidence differences are surfaced for human review. Factory-ZTP post-checks
  have no host pre-upgrade baseline; they are inspection evidence, not parity
  certification. No automatic cleanup or automatic rollback follows a mismatch.
- HTTP/TFTP bind the chosen laptop address. Image-only services admit explicitly
  listed target IPs; ZTP admits the configured DHCP pool as well. HTTP serves only
  `/ztp.py` and the selected image, with no directory listing or general path
  access. Request/connection budgets, cancellation and timeouts bound listeners.
- Native TFTP supports read-only octet RRQ, block size/transfer size negotiation,
  per-transfer source ports, ACK matching, retries and 16-bit block rollover.
  Actual Catalyst interoperability and multi-gigabyte performance are unverified.
- Native DHCP replaces the Scapy/Npcap host dependency. It filters received
  packets by the selected IPv4 interface index, handles direct Ethernet clients
  only (no relay), supplies options 66/67, and sends subnet broadcasts. Pool and
  laptop netmasks must match. Existing/default gateways are not guessed. Durable
  lease reservations survive service restarts and prevent reuse within this
  server's lease set. This does not detect other DHCP servers or external leases.
- Lease monitoring uses a bounded queue and the guarded SSH factory. Service
  errors surface in the UI. Stopping/closing cancels listeners and monitors;
  closing waits for the current managed operation's journal finalization.
- Saved native settings and journals contain no SSH credentials. Bootstrap
  credentials are session-only, embedded in a served in-memory ZTP script while
  provisioning is running, and omitted from logs. Do not publish generated
  credential-bearing scripts. Original YAML remains a legacy reference and is
  not automatically imported; fill native settings explicitly.

## Morning lab review before any release

1. Review changes and compile with `pwsh scripts/build.ps1`; inspect the native
   screen in both themes and local packages on intended operating systems.
2. On an isolated maintenance network, assign the explicit laptop NIC/IP/mask,
   image/vendor checksums, pool and management route (if required). Check host
   firewall/privileged UDP port access and absence of competing DHCP services.
3. Inspect console/SSH traces to prove the reachability prerequisite precedes
   all ordinary commands, including failed login/retry and post-reboot sessions.
4. Verify DHCP NIC selection, offer/request/renew/restart behavior, options 66/67,
   HTTP bootstrap/image access, TFTP option negotiation and full image integrity.
5. Verify Guest Shell `cli.configure` result handling, RSA/AAA bootstrap commands,
   temporary factory-copy prompt suppression/restoration, install syntax/confirmation and second-run ZTP behavior on each
   supported Catalyst release. No platform compatibility claim is made yet.
6. With console recovery available, run one switch through preflight, transfer,
   hash mismatch, PnP rejection/route fallback, interruption, reboot and post-check.
   Confirm local laptop reachability survives. Review journal recovery and state
   differences; do not remove old images/packages until separately authorized.
7. Validate bounded multi-device operation and cancellation only after the single
   switch gate. Recovery uses captured boot evidence and the platform's reviewed
   vendor procedure; no speculative generic rollback command is executed.
