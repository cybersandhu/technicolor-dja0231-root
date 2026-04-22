# Rooting the Telstra Smart Modem Gen 2 (Technicolor DJA0231)

A complete guide covering all three firmware types. Written from personal experience building a home cybersecurity lab.

> **Legal note:** This is for your own hardware only. Don't do this to equipment you don't own.

---

## Background

The DJA0231 is a Technicolor gateway running a locked down fork of OpenWrt underneath. Telstra ships it with remote management (CWMP/TR-069) enabled, meaning Telstra can push firmware updates and configuration changes to your device at any time.

By rooting it you gain full root SSH access, unlock the hidden GUI, remove Telstra's remote management, and turn it into a proper customisable router.

There are three firmware types depending on what version your device is running:

| Type | Firmware Version | Difficulty |
|------|-----------------|------------|
| Type 2 | 0389 or older | Easy — direct exploit |
| Type 3 | 0432 to 0501 | Medium — BOOTP downgrade needed |
| Patched | 0501+ (latest) | Hard — requires UART or potentiometer |

---

## Before You Start

**What you need:**
- DJA0231 router
- A Linux machine (I used Kali on a ThinkPad T14s)
- USB to RJ45 adapter or ethernet port
- Ethernet cable
- Node.js installed (`node --version` to check)

**Check your firmware version first:**

Power on the router, connect to it via WiFi or LAN ethernet, open a browser and go to `192.168.0.1`. Find the firmware version in the status page.

- `20.3.c.0389` or older = Type 2, follow Path A
- `20.3.c.0432` to `20.3.c.0501` = Type 3, follow Path B
- Newer than `0501` = follow Path C

---

## Step 0 — Download tch-exploit (All Types)

On your Linux machine:

```bash
git clone https://github.com/BoLaMN/tch-exploit
cd tch-exploit
npm install tftp
npm install
```

---

## Path A — Type 2 Firmware (0389 or older)

This is the easy path. The exploit works directly.

### Step 1 — Factory Reset the Router

Hold the pinhole reset button on the back for 7 seconds. Wait about 3 minutes for it to fully boot back up.

### Step 2 — Connect Ethernet to the Red WAN Port

Plug your ethernet cable from your Linux machine directly into the **red WAN port** on the back of the router. Do NOT use the yellow LAN ports.

Keep WiFi connected on your machine so you don't lose internet.

### Step 3 — Assign a Static IP to Your Ethernet Interface

First find your ethernet interface name:

```bash
ip link show
```

Look for something like `eth0`, `eth1`, `enp3s0` — anything that's not `wlan0` or `lo`. Then assign the static IP:

```bash
sudo ip addr add 58.162.0.1/24 dev eth1
sudo ip link set eth1 up
```

Replace `eth1` with your actual interface name.

### Step 4 — Run the Exploit

```bash
cd tch-exploit
sudo node dist/index.js
```

When prompted to select a network interface, type your interface name (e.g. `eth1`) and hit enter.

You will see DHCP messages appearing as the router phones home. Wait — this can take 1 to 3 minutes. Do not touch anything.

### Step 5 — Press the WPS/PAIR Button

When the script prompts you, press and hold the **PAIR button** (two arrows symbol) on the router for about 3 seconds then release. The light will start blinking.

Wait for the script to show:

```
>> WPS CALLBACK
All done
```

### Step 6 — Move Cable to LAN Port and SSH In

Move the ethernet cable from the red WAN port to any yellow LAN port. Get an IP via DHCP:

```bash
sudo dhcpcd -4 eth1
```

Then SSH in:

```bash
ssh root@192.168.0.1
```

Password: `root`

You are in.

---

## Path B — Type 3 Firmware (0432 to 0501)

The vulnerability used by tch-exploit has been patched in these versions. You need to downgrade to an exploitable firmware first using BOOTP flashing, then follow Path A.

### Step 1 — Put the Router into BOOTP Mode

BOOTP mode is triggered by a specific button sequence during boot. For the DJA0231:

1. Power off the router
2. Set up a TFTP server on your machine (instructions below)
3. Power the router on and immediately hold the reset button for 10 seconds, release, wait for LED to change, repeat this 3 times in a row
4. The front LED will start flashing — the router is now sending BOOTP requests

### Step 2 — Set Up TFTP Server

Download the exploitable firmware `20.3.c.0389-MR20-RA` from the hack-technicolor firmware repository:

```
https://hack-technicolor.readthedocs.io/en/stable/Repository/
```

Assign a static IP on your ethernet interface:

```bash
sudo ip addr add 58.162.0.1/24 dev eth1
```

Use tch-exploit's built in TFTP server to serve the firmware:

```bash
sudo node dist/index.js --tftp='/path/to/firmware.rbi'
```

The router will download the firmware, flash it, and reboot.

### Step 3 — Follow Path A

Once the router comes back up on firmware `0389`, follow Path A from Step 1 to get root access.

---

## Path C — Patched Firmware (0501+)

If you are on firmware newer than `0501` the software exploit is fully patched. Your options are:

**Option 1 — Potentiometer method (~$15)**
Manipulate the router's voltage rail during boot using a potentiometer to force a bank switch to an older firmware. Documented in detail on the Whirlpool forums thread.

**Option 2 — UART serial console (~$10)**
Open the router, solder leads to the UART test points on the board, connect via a USB serial adapter, and interact with the bootloader directly.

Both methods are documented at hack-technicolor.readthedocs.io. The potentiometer method has been reported as more reliable than the timed button press approach.

If you have a second DJA0231 on older firmware, just use that one instead. Way less hassle.

---

## After Rooting — Install tch-gui-unhide

Once you have root SSH access regardless of which path you took:

```bash
curl -k https://raw.githubusercontent.com/seud0nym/tch-gui-unhide/master/tch-gui-unhide -o tch-gui-unhide
chmod +x tch-gui-unhide
./tch-gui-unhide
```

Type `y` when prompted. This takes about 3 to 4 minutes. It unlocks:

- VLANs
- Firewall rules
- WireGuard VPN
- Traffic monitoring
- Package management
- SSH management
- AdGuard Home support
- And a lot more

---

## Strip Out Telstra Bloatware

```bash
./de-telstra
```

This disables and removes:
- CWMP remote management (Telstra can no longer push changes to your router)
- Bulkdata telemetry
- Auto firmware updates
- Telstra Air hotspot
- Various tracking services

---

## Set the Optimal Bank Plan

This ensures root access survives reboots by making sure both firmware banks have the same rooted firmware:

```bash
./set-optimal-bank-plan
```

Type `y` when prompted. The router will reboot once or twice. This is normal.

Verify it worked:

```bash
./show-bank-plan
```

You want to see `Bank Plan is OPTIMAL`.

---

## Optional — Change the LAN IP

If your home router is also on `192.168.0.1` (most are), change the DJA0231's LAN IP to avoid conflicts. Go to `192.168.0.1` in a browser while connected via LAN ethernet, navigate to **Local Network** and change:

- Local Device IP: `192.168.10.1`
- DHCP Start: `192.168.10.100`
- DHCP End: `192.168.10.200`

Save and reconnect at `192.168.10.1`.

---

## Resources

- tch-exploit: https://github.com/BoLaMN/tch-exploit
- tch-gui-unhide: https://github.com/seud0nym/tch-gui-unhide
- Full documentation: https://hack-technicolor.readthedocs.io
- Whirlpool community thread: https://forums.whirlpool.net.au/thread/9vxxl849

---

*Written by Lovepreet Singh Sandhu — github.com/cybersandhu*
