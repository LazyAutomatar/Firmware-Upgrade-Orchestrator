================================================================================
  NETWORK SETUP REQUIREMENTS — IOS Firmware Upgrade Orchestrator (ZTP Lab)
================================================================================

  Document Purpose:
    This is the authoritative setup guide for the lab environment used to
    commission new Cisco Catalyst switches (IOS XE) in bulk using Zero-Touch
    Provisioning (ZTP). Follow every step in order. No steps are optional.

  Lab Context:
    - This is a TEMPORARY, ISOLATED lab setup — not connected to production.
    - The L2 distribution switch used here starts as a BLANK/DEFAULT device.
    - You will configure it from scratch using the commands in this document.
    - Once all switches are commissioned, this lab can be torn down.

================================================================================
  SECTION 1: WHAT THIS SETUP DOES
================================================================================

  The goal is to upgrade the IOS XE firmware on a batch of brand-new Cisco
  Catalyst 9000 switches that have NO configuration at all — no SSH, no
  Telnet, no username, nothing.

  The laptop acts as THREE servers simultaneously:

    ┌─────────────────────────────────────────────────────────────────┐
    │  SERVER           PORT    PROTOCOL  PURPOSE                     │
    ├─────────────────────────────────────────────────────────────────┤
    │  DHCP Server      67      UDP       Assigns IPs to new switches │
    │                                     + injects ZTP script URL    │
    │  TFTP Server      69      UDP       Serves the IOS .bin image   │
    │  HTTP Server      8080    TCP       Serves the ZTP Python script │
    │  Web GUI          5000    TCP       Dashboard (your browser)    │
    └─────────────────────────────────────────────────────────────────┘

  When a new switch powers on with no config, it automatically:
    1. Sends a DHCP Discover broadcast
    2. Receives an IP + the URL of our ZTP script (DHCP Option 67)
    3. Downloads and runs the ZTP Python script via its built-in Guest Shell
    4. The script copies the IOS image from our TFTP server to its flash
    5. The script runs: install add file flash:<image>.bin activate commit
    6. The switch reboots into the new IOS automatically
    7. The ZTP script runs again after reboot → applies SSH base config
    8. Our app connects via SSH and verifies the upgrade

================================================================================
  SECTION 2: PHYSICAL TOPOLOGY (LAB)
================================================================================

  PHYSICAL CONNECTIONS:
  ─────────────────────────────────────────────────────────────────────────────

         ┌──────────────────────────────────────────┐
         │           YOUR LAPTOP                    │
         │  NIC IP : 192.168.200.1 / 24             │
         │  App    : main.py (run as Administrator) │
         │  Role   : DHCP + TFTP + HTTP server      │
         └──────────────────┬───────────────────────┘
                            │
                     Ethernet Cable
                            │
                     Gi1/0/1 (Laptop Port)
                            │
         ┌──────────────────▼───────────────────────┐
         │    L2 DISTRIBUTION SWITCH (BLANK/NEW)    │
         │    e.g. Cisco Catalyst 2960X / 3850 /    │
         │         9200 / 9300 (any L2 Catalyst)    │
         │                                          │
         │  Gi1/0/1   ← Laptop Port                 │
         │  Gi1/0/2   ← New Switch Slot #1          │
         │  Gi1/0/3   ← New Switch Slot #2          │
         │  Gi1/0/4   ← New Switch Slot #3          │
         │  ...        (up to 24 or 48 ports)       │
         └──┬──────┬────────┬────────┬──────────────┘
            │      │        │        │
           SW1    SW2      SW3      SW4
        (No cfg)(No cfg)(No cfg)(No cfg)
           │
           └─ Powers on → Gets DHCP IP + ZTP URL →
              Downloads ZTP script → Copies IOS →
              Installs + Reboots → SSH configured →
              App verifies upgrade ✓

  IP ADDRESSING PLAN:
  ─────────────────────────────────────────────────────────────────────────────
    Subnet        : 192.168.200.0 / 24
    Laptop (server): 192.168.200.1
    L2 Switch SVI : 192.168.200.254  (management access to the lab switch)
    DHCP Pool     : 192.168.200.100 → 192.168.200.200  (new switches get IPs here)

  VLAN PLAN:
  ─────────────────────────────────────────────────────────────────────────────
    VLAN 200 — ZTP-Onboarding
      All ports (laptop + new switch slots) are in VLAN 200.
      This is a self-contained, isolated lab VLAN.
      VLAN 1 is intentionally NOT used — default VLAN 1 behaviour on blank
      switches can be unpredictable. VLAN 200 gives us clean control.

================================================================================
  SECTION 3: CONFIGURING THE L2 DISTRIBUTION SWITCH (START FROM BLANK)
================================================================================

  The distribution switch is factory default / erased. You will connect to it
  via CONSOLE CABLE first to apply this config before anything else.

  ── CONNECT VIA CONSOLE ──────────────────────────────────────────────────────

    Required: USB-to-RJ45 console cable
    Terminal: PuTTY or Tera Term
    Settings: 9600 baud / 8 data bits / No parity / 1 stop bit / No flow control

    When prompted "Would you like to enter the initial configuration dialog?"
    Type: no  (then press Enter)
    This drops you to the Switch> prompt.

  ── ENTER ENABLE + CONFIG MODE ───────────────────────────────────────────────

    Switch> enable
    Switch# configure terminal

  ── PASTE THE COMPLETE LAB CONFIGURATION BELOW ──────────────────────────────

    Copy and paste this ENTIRE BLOCK into the console (one shot):

    ════════════════════════════════════════════════════════════════════════════
    PASTE START ▼
    ════════════════════════════════════════════════════════════════════════════

    ! ── Hostname ─────────────────────────────────────────────────────────────
    hostname ZTP-LAB-DIST

    ! ── Disable DNS lookup (avoids hanging on mistyped commands) ─────────────
    no ip domain-lookup

    ! ── Create the Onboarding VLAN ───────────────────────────────────────────
    vlan 200
     name ZTP-Onboarding

    ! ── LAPTOP PORT (Gi1/0/1) ────────────────────────────────────────────────
    !    This is the port your laptop plugs into.
    !    DHCP snooping trust is MANDATORY here — without it, the switch will
    !    silently discard all DHCP responses from the laptop and no new switch
    !    will ever get an IP address or a ZTP script URL.
    !
    interface GigabitEthernet1/0/1
     description ZTP-Orchestrator-Laptop
     switchport mode access
     switchport access vlan 200
     spanning-tree portfast
     ip dhcp snooping trust
     ip arp inspection trust
     no shutdown

    ! ── ONBOARDING PORTS (Gi1/0/2 through Gi1/0/24) ─────────────────────────
    !    All ports where new switches will be plugged in.
    !
    !    spanning-tree portfast:
    !      A new switch port normally waits 30 seconds in STP before it starts
    !      forwarding traffic (15s Listening + 15s Learning). During this wait,
    !      the DHCP Discover broadcast from the new switch times out and ZTP
    !      never starts. PortFast skips this delay and makes the port forward
    !      immediately — essential for ZTP reliability.
    !
    !    spanning-tree bpduguard enable:
    !      If a new switch accidentally sends STP BPDUs (which it might if it
    !      partially initialised before being erased), BPDUGuard puts the port
    !      into err-disabled state instead of allowing a loop. The port can be
    !      recovered with: shutdown / no shutdown
    !
    interface range GigabitEthernet1/0/2 - 24
     description ZTP-Onboarding-Port
     switchport mode access
     switchport access vlan 200
     spanning-tree portfast
     spanning-tree bpduguard enable
     no shutdown

    ! ── VLAN 200 SVI — Management access to this lab switch ──────────────────
    !    This gives the lab switch an IP so you can SSH into it if needed.
    !    It is also used as the default gateway for the onboarding VLAN.
    !
    interface Vlan200
     description ZTP-Lab-Management
     ip address 192.168.200.254 255.255.255.0
     no ip helper-address
     no shutdown

    ! ── DHCP Snooping ─────────────────────────────────────────────────────────
    !    Enable DHCP snooping on VLAN 200.
    !    By default ALL ports are "untrusted", meaning DHCP Offers/Acks from
    !    those ports are dropped. This protects against rogue DHCP servers.
    !    We then explicitly trust the LAPTOP PORT ONLY (done above in Gi1/0/1).
    !    New switch ports remain untrusted — they are DHCP clients, not servers.
    !
    !    no ip dhcp snooping information option:
    !      Disables Option 82 insertion. On some platforms, Option 82 causes
    !      the DHCP request to be modified in transit, and our Python DHCP
    !      server may not handle it correctly. This keeps DHCP packets clean.
    !
    ip dhcp snooping
    ip dhcp snooping vlan 200
    no ip dhcp snooping information option

    ! ── Spanning Tree — Global Settings ──────────────────────────────────────
    spanning-tree mode rapid-pvst
    spanning-tree extend system-id

    ! ── SSH Access to the Lab Switch (Optional but Recommended) ──────────────
    !    Lets you SSH into the distribution switch from your laptop for
    !    monitoring without needing a console cable.
    !
    ip domain-name lab.local
    crypto key generate rsa modulus 2048
    ip ssh version 2
    username labadmin privilege 15 secret Lab@Admin123
    line vty 0 15
     transport input ssh
     login local

    ! ── Save Configuration ────────────────────────────────────────────────────
    end
    write memory

    ════════════════════════════════════════════════════════════════════════════
    PASTE END ▲
    ════════════════════════════════════════════════════════════════════════════

  NOTE ON "crypto key generate rsa":
    When you paste the config, the switch will pause at this line and ask:
      "How many bits in the modulus [512]?"
    Type: 2048  and press Enter.
    Then the rest of the config will continue.

================================================================================
  SECTION 4: CONFIGURING THE LAPTOP
================================================================================

  STEP A — Set a Static IP on the Laptop NIC
  ─────────────────────────────────────────────────────────────────────────────
    The laptop NIC connected to the distribution switch MUST have a static IP.
    Do NOT use DHCP for the laptop NIC — the laptop IS the DHCP server here.

    Option 1 — Windows GUI:
      Network Settings → Change adapter options → Right-click your LAN adapter
      → Properties → IPv4 → Use the following IP address:
        IP Address  : 192.168.200.1
        Subnet Mask : 255.255.255.0
        Gateway     : (leave empty)
        DNS         : (leave empty)

    Option 2 — PowerShell (run as Administrator):
      Find your adapter name first:
        Get-NetAdapter

      Then set the IP (replace "Ethernet" with your actual adapter name):
        New-NetIPAddress -InterfaceAlias "Ethernet" `
                         -IPAddress 192.168.200.1 `
                         -PrefixLength 24

  STEP B — Install Npcap
  ─────────────────────────────────────────────────────────────────────────────
    Npcap is a packet capture driver required by Scapy (our DHCP server).
    Without it, the DHCP server cannot send or receive raw UDP packets and
    will fail silently — new switches will never receive their IP addresses.

    Download : https://npcap.com/#download
    Install  : Run installer with DEFAULT options (WinPcap compatible mode: YES)
    Reboot   : Reboot the laptop after installation.

  STEP C — Open Windows Firewall Ports
  ─────────────────────────────────────────────────────────────────────────────
    Run these commands in Administrator PowerShell:

      netsh advfirewall firewall add rule name="ZTP-DHCP" protocol=UDP dir=in localport=67 action=allow
      netsh advfirewall firewall add rule name="ZTP-TFTP" protocol=UDP dir=in localport=69 action=allow
      netsh advfirewall firewall add rule name="ZTP-HTTP" protocol=TCP dir=in localport=8080 action=allow
      netsh advfirewall firewall add rule name="ZTP-GUI"  protocol=TCP dir=in localport=5000 action=allow

    Why each port is needed:
      UDP 67   → DHCP server (receives Discover, sends Offer/Ack)
      UDP 69   → TFTP server (switches pull the IOS .bin image)
      TCP 8080 → HTTP server (switches download the ZTP Python script)
      TCP 5000 → Web GUI (your browser accesses the dashboard)

  STEP D — Place the IOS Image
  ─────────────────────────────────────────────────────────────────────────────
    Copy your Cisco IOS XE .bin firmware file into:

      Firmware Upgrade Orchestrator\images\

    Example:
      Firmware Upgrade Orchestrator\images\cat9k_lite_iosxe.17.15.05.SPA.bin

    The TFTP server will serve files from this exact directory.
    The HTTP server uses it as a fallback if TFTP is slow.

  STEP E — Update config.yaml
  ─────────────────────────────────────────────────────────────────────────────
    Open config.yaml and update these fields to match your environment:

      server:
        host_ip: "192.168.200.1"      # Your laptop's static IP

      dhcp:
        subnet:     "192.168.200.0"
        netmask:    "255.255.255.0"
        gateway:    "192.168.200.1"
        pool_start: "192.168.200.100"
        pool_end:   "192.168.200.200"

      upgrade:
        target_version: "17.15.05"                        # Version you're upgrading TO
        image_filename: "cat9k_lite_iosxe.17.15.05.SPA.bin"  # Exact filename of the .bin

      base_config:
        hostname_prefix: "SW"          # New switches get hostname SW-<last4ofSerial>
        domain_name:     "corp.local"
        ssh_username:    "admin"
        ssh_password:    "Cisco@123"   # CHANGE THIS to your desired credential

================================================================================
  SECTION 5: VERIFICATION — BEFORE POWERING ON ANY NEW SWITCH
================================================================================

  Run these checks IN ORDER. Fix any failures before proceeding.

  ON THE DISTRIBUTION SWITCH (via console or SSH to 192.168.200.254):
  ─────────────────────────────────────────────────────────────────────────────

  CHECK 1 — VLAN 200 exists and is active
    Command : show vlan brief
    Expected: "200  ZTP-Onboarding  active"
    If missing: re-enter the VLAN config block

  CHECK 2 — Laptop port is access VLAN 200
    Command : show interfaces GigabitEthernet1/0/1 switchport
    Expected: "Access Mode VLAN: 200" and "Administrative Mode: static access"
    If wrong : re-apply the Gi1/0/1 interface config

  CHECK 3 — DHCP Snooping is enabled and Gi1/0/1 is TRUSTED
    Command : show ip dhcp snooping
    Expected: "DHCP snooping is enabled" and "vlan 200"
    Command : show ip dhcp snooping interface GigabitEthernet1/0/1
    Expected: Trust State = "Trusted"
    If untrusted: add "ip dhcp snooping trust" under Gi1/0/1

  CHECK 4 — No ip helper-address on VLAN 200 SVI
    Command : show run interface vlan200
    Expected: No line containing "helper-address"
    If present: remove it with "no ip helper-address x.x.x.x" under Vlan200

  CHECK 5 — PortFast is active on an onboarding port
    Command : show spanning-tree interface GigabitEthernet1/0/2 portfast
    Expected: "BPDU Fast: enabled" or "portfast enabled"
    If not: add "spanning-tree portfast" under the interface

  CHECK 6 — No port-security on onboarding ports
    Command : show port-security interface GigabitEthernet1/0/2
    Expected: "Port Security: Disabled"
    If enabled: run "no switchport port-security" on those interfaces

  ON THE LAPTOP:
  ─────────────────────────────────────────────────────────────────────────────

  CHECK 7 — Laptop NIC has static IP 192.168.200.1
    Command : ipconfig
    Expected: The adapter connected to the switch shows 192.168.200.1

  CHECK 8 — Laptop can ping the distribution switch SVI
    Command : ping 192.168.200.254
    Expected: Replies from 192.168.200.254
    If no reply: check VLAN 200 SVI is up on the switch, check NIC IP

  CHECK 9 — Npcap is installed
    Check: Windows Settings → Apps → search "Npcap"
    If missing: install from https://npcap.com before running main.py

  CHECK 10 — IOS image exists in images/ folder
    Command : dir "Firmware Upgrade Orchestrator\images\"
    Expected: Your .bin file is listed

================================================================================
  SECTION 6: RUNNING THE ORCHESTRATOR
================================================================================

  1. Open PowerShell AS ADMINISTRATOR
       Right-click PowerShell → "Run as administrator"

  2. Navigate to project folder:
       cd "c:\Users\Yash Nalawde\...\Firmware Upgrade Orchestrator"

  3. Start the application:
       python main.py

  4. The web browser will open automatically at:
       http://127.0.0.1:5000

  5. In the browser dashboard:
       - Verify the Server IP shows 192.168.200.1
       - Verify the Image Filename matches your .bin file
       - Click "▶ Start Orchestrator"
       - Confirm the DHCP / TFTP / HTTP status pills turn green

  6. Power on the new switches:
       Plug each new switch into Gi1/0/2 through Gi1/0/24 of the lab switch.
       Power them on one at a time or all at once — the app handles all of
       them simultaneously in parallel.

  7. Watch the dashboard:
       Each switch appears in the device table as it gets a DHCP lease.
       Status progresses: Waiting → Rebooting → SSH Ready → Done ✓

  8. When all switches show "Done":
       The upgrade is complete.
       Click "↓ Export Report" to save a CSV with all device details.

================================================================================
  SECTION 7: UNDERSTANDING THE SEQUENCE (WHAT HAPPENS AUTOMATICALLY)
================================================================================

  When a new switch powers on, the following happens with ZERO manual input:

  T+0s    Switch boots → no startup-config found → enters ZTP mode
  T+5s    Switch sends DHCP Discover broadcast on all ports
  T+6s    Our DHCP server responds with:
            - IP: 192.168.200.100 (or next available)
            - Option 67: http://192.168.200.1:8080/ztp.py
  T+8s    Switch Guest Shell downloads ztp.py via HTTP
  T+10s   ztp.py starts executing on the switch
  T+12s   ztp.py checks "show version" — not on target → upgrade needed
  T+15s   ztp.py runs: copy tftp://192.168.200.1/<image>.bin flash:
  T+?m    Image transfer completes (3-15 min depending on network speed)
  T+?m    ztp.py runs: install add file flash:<image>.bin activate commit
  T+?m    Switch automatically reboots (this is expected/normal)
  T+?m+5  Switch boots into new IOS
  T+?m+6  Guest Shell re-activates → ztp.py runs again
  T+?m+7  ztp.py checks "show version" — now on target version ✓
  T+?m+8  ztp.py applies base config (hostname, SSH, credentials)
  T+?m+9  ztp.py saves: write memory
  T+?m+10 Our monitor.py detects SSH port 22 is open
  T+?m+11 post_check.py SSHs in → verifies version → cleans up packages
  T+?m+12 Dashboard shows: ✓ DONE (green)

================================================================================
  SECTION 8: COMMON FAILURE SCENARIOS & FIXES
================================================================================

  PROBLEM : New switch powers on but never appears in the dashboard
  LIKELY  : DHCP snooping is blocking the DHCP response from our laptop
  FIX     : Confirm "ip dhcp snooping trust" on Gi1/0/1 of lab switch
  VERIFY  : show ip dhcp snooping interface GigabitEthernet1/0/1 → "Trusted"

  PROBLEM : Switch gets an IP but ZTP never runs
  LIKELY  : The switch got an IP from a DIFFERENT DHCP server (no Option 67)
  FIX     : Ensure NO other DHCP server exists on VLAN 200 subnet
            Remove any ip helper-address from Vlan200 SVI
  VERIFY  : show run interface vlan200 | include helper  → should be empty

  PROBLEM : ZTP starts but image download is very slow or fails
  LIKELY  : TFTP is unreliable for large files — automatic HTTP fallback kicks in
  NOTE    : Our ztp.py tries TFTP first, then falls back to HTTP automatically
  FIX     : Ensure TCP 8080 firewall rule exists on laptop (Section 4, Step C)

  PROBLEM : Switch gets stuck on "Rebooting" state for over 10 minutes
  LIKELY  : The install command failed silently on the switch
  FIX     : Connect console cable to the switch and check the console output
            Look for: "install" errors or flash space issues
  COMMAND : dir flash:  (check if image is there)
            show install summary  (check install state)

  PROBLEM : SSH post-check fails even after upgrade
  LIKELY  : ztp.py did not apply the base config (SSH not configured)
  FIX     : Connect console → check if "ip ssh version 2" exists in config
            If not: apply base config manually and re-run SSH check

  PROBLEM : App crashes with "Permission denied binding port 67"
  LIKELY  : Not running as Administrator
  FIX     : Close and reopen PowerShell as Administrator, then run main.py

  PROBLEM : App crashes with "no module named scapy" or Npcap error
  FIX     : Install Npcap from https://npcap.com, reboot, then run again

  PROBLEM : BPDUGuard err-disables a new switch port
  LIKELY  : The new switch sent STP BPDUs before it was fully erased
  FIX     : On lab switch: interface Gi1/0/X → shutdown → no shutdown
            This re-enables the port. The new switch will retry ZTP.

================================================================================
  SECTION 9: FULL DISTRIBUTION SWITCH CONFIG (CLEAN COPY FOR PASTING)
================================================================================

  This is the complete, clean config for the lab distribution switch.
  Paste this into the console AFTER "configure terminal".

─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ CUT HERE ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

hostname ZTP-LAB-DIST
no ip domain-lookup
!
vlan 200
 name ZTP-Onboarding
!
interface GigabitEthernet1/0/1
 description ZTP-Orchestrator-Laptop
 switchport mode access
 switchport access vlan 200
 spanning-tree portfast
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
!
interface range GigabitEthernet1/0/2 - 24
 description ZTP-Onboarding-Port
 switchport mode access
 switchport access vlan 200
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
!
interface Vlan200
 description ZTP-Lab-Management
 ip address 192.168.200.254 255.255.255.0
 no ip helper-address
 no shutdown
!
ip dhcp snooping
ip dhcp snooping vlan 200
no ip dhcp snooping information option
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
ip domain-name lab.local
ip ssh version 2
username labadmin privilege 15 secret Lab@Admin123
!
line vty 0 15
 transport input ssh
 login local
!
end
write memory

─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ CUT HERE ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

  IMPORTANT: When prompted "How many bits in the modulus?" during RSA key
  generation — type: 2048  and press Enter.

================================================================================
  SECTION 10: QUICK REFERENCE CARD (POST ON WALL DURING LAB)
================================================================================

  LAB SWITCH CONSOLE LOGIN:  labadmin / Lab@Admin123
  LAB SWITCH SSH LOGIN:       ssh labadmin@192.168.200.254
  LAPTOP IP:                  192.168.200.1
  DHCP POOL:                  .100 to .200 (VLAN 200)
  WEB DASHBOARD:              http://127.0.0.1:5000

  RECOVER err-disabled port (after BPDUGuard):
    int Gi1/0/X → shutdown → no shutdown → end

  RESTART ZTP if a switch gets stuck:
    Power-cycle the new switch
    (It will retry DHCP Discover and restart ZTP from scratch)

  CHECK WHICH SWITCHES GOT LEASES:
    On lab switch: show ip dhcp snooping binding

  CHECK ZTP LOG ON SWITCH CONSOLE:
    (Connect console cable — you will see ZTP output in real time)

================================================================================
  END OF DOCUMENT
================================================================================
