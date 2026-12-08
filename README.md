# JODX52041 — JODU52041 Unlock & Management Removal Firmware

Downgrade and unlock firmware package for the **JODU52041** (`NUQ3002_D374`, Qualcomm `OLYMPIC` platform) Outdoor Unit (ODU). Flashing `52041-downgrade-firmware.img` rolls the unit back to an unlockable software baseline so you can disable `Ji*` remote management services, enable full local Router Mode, and use a standard Physical SIM with any carrier.

> [!WARNING]
> **Flash at your own risk.** Ensure uninterrupted power (PoE) and a wired Ethernet connection throughout the upgrade process. Never power off or unplug the ODU while flashing.

---

## Included Firmware File

| Property | Value |
| :--- | :--- |
| **Filename** | `52041-downgrade-firmware.img` |
| **Target Hardware / SKU** | `JODU52041` / `NUQ3002_D374` (`OLYMPIC`) |
| **Build Release** | `JODU52041_REL_22_32_00_S` (`022.032.000.0.350515.0`) |
| **File Size** | `66,415,357` bytes (~63.3 MB) |
| **SHA-256** | `6423816B9579FBC4027B4D153B2442CEC4F7BDD493AF1FB00BDA824DF7FB9526` |

### Verify Checksum (Windows PowerShell)

```powershell
Get-FileHash .\52041-downgrade-firmware.img -Algorithm SHA256
```

Confirm the hash matches `6423816B9579FBC4027B4D153B2442CEC4F7BDD493AF1FB00BDA824DF7FB9526`.

---

## Step 1: Flash `52041-downgrade-firmware.img` to Unlock

1. Connect your PC directly to the ODU LAN port (via the PoE injector).
2. Open a web browser and go to:
   ```text
   https://192.168.225.1
   ```
   *(If HTTPS shows a self-signed certificate warning, accept/proceed; alternatively try `http://192.168.225.1`.)*
3. Log in with your administrator credentials.
4. Navigate to **Administration → Firmware Upgrade** (or **System → Upgrade**).
5. Select **`52041-downgrade-firmware.img`** and click **Upgrade / Flash**.
6. Wait **3–5 minutes** while the image is verified, written, and rebooted. **Do not disconnect power or Ethernet.**
7. Verify reachability in PowerShell / terminal:
   ```powershell
   ping 192.168.225.1 -t
   ```
8. Once replies stabilize, log back into the Web UI and confirm the firmware version reports `JODU52041_REL_22_32_00_S`.

---

## Step 2: Remove All `Ji*` Management Services

After flashing `52041-downgrade-firmware.img` and gaining shell/Web UI access, stop and disable all `Ji*` remote management daemons, TR-069/ACS telemetry, EoGRE carrier tunneling, and automatic FOTA updates:

### 1. Disable TR-069 / ACS & FOTA Services

Connect via SSH (`root@192.168.225.1`) and run:

```sh
# Stop and disable TR-069 / CWMP management services
systemctl stop wdl-cwmp tr69c 2>/dev/null || true
systemctl disable wdl-cwmp tr69c 2>/dev/null || true

# Disable ACS / TR-069, periodic inform, Auto-FOTA, and EoGRE via RESTful API
/usr/bin/uci_restful -r /restful/tr069/config PUT '{"enable":"0","periodic_inform_enable":"0","acs_url":"http://127.0.0.1:0"}' 2>/dev/null || true
/usr/bin/uci_restful -r /restful/fota/auto_check PUT '{"enable":"0"}' 2>/dev/null || true
/usr/bin/uci_restful -r /restful/eogre/config PUT '{"enable":"0"}' 2>/dev/null || true
```

### 2. Neutralize TR-069 / ACS Endpoints & Port `7547`

Clear cached carrier URLs and connection timestamps, and ensure inbound port `7547` connection requests are dropped:

```sh
# Clear runtime ACS connection logs
: > /tmp/last_acs_conn_time 2>/dev/null || true
: > /tmp/uptime_conn 2>/dev/null || true

# Block inbound TR-069 connection request port (7547)
iptables -C INPUT -p tcp --dport 7547 -j DROP 2>/dev/null || iptables -I INPUT -p tcp --dport 7547 -j DROP
```

### 3. Confirm Router Mode (NAT / Gateway)

In the Web UI, open **Network Settings → Operating Mode** and ensure **Router Mode** is selected so your LAN receives `192.168.225.x` DHCP addresses directly without `Ji*` EoGRE tunneling.

---

## Step 3: Enable Physical SIM & Custom Carrier APN (Optional)

Once unlocked and free of `Ji*` remote management, you can switch from the embedded eSIM to the **Physical SIM** slot and set any carrier APN:

```sh
# Switch MUX and NVRAM to Physical SIM (slot 1)
/usr/bin/infotools -p rtl0300 -T sim-type -d sim
echo sim > /sys/class/sim/sim-switch/sim_type
/usr/bin/uci_restful -r /restful/lte/sim_type_switch PUT '{"slot":"1","type":"sim"}'
/usr/bin/at_cmd "AT@SWITCHSIM=1"
/usr/bin/at_cmd "AT@SIMINCFG=1"

# Example: Configure a custom carrier APN (replace <apn> with your carrier APN, e.g. airtelgprs.com or internet)
/usr/bin/uci_restful -r /restful/lte/profile PUT '{"profile_name":"Custom","dial_num":"","apn_name":"<apn>","apn_user":"","apn_password":"","apn_auth_method":"0","type":"10","is_used":"1"}'
/usr/bin/uci_restful -r /restful/lte/apn PUT '{"profile_name":"Custom","modem_index":"1","is_enable":"1"}'
/usr/bin/at_cmd 'AT+CGDCONT=1,"IPV4V6","<apn>"'

# Reboot to apply AT@SIMINCFG=1
/sbin/reboot
```

---

## Verification Checklist

- **Firmware Version:** Reports `JODU52041_REL_22_32_00_S` after flash.
- **TR-069 / ACS Status:** `wdl-cwmp` inactive, ACS URL points to `127.0.0.1:0`, port `7547` dropped, no scheduled informs to `Ji*` servers.
- **Auto-FOTA:** Disabled (`0`) so `Ji*` OTA updates cannot re-lock the unit.
- **Operating Mode:** Native Router Mode (`192.168.225.1/24` LAN).
- **SIM & Data:** Physical SIM (`+CPIN: READY`) and custom APN active.
