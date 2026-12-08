# JODX52041

Firmware and Physical SIM setup repository for **JODU52041** (`NUQ3002_D374`).

Flashing the firmware in [`firmware/`](firmware/) unlocks the `JODU52041` and removes all `Ji*` management services automatically.

> [!WARNING]
> **Flash at your own risk.** Keep uninterrupted PoE power and a wired Ethernet connection throughout flashing. Do not power off or unplug the ODU during the upgrade.

---

## Repository Structure

- [`firmware/`](firmware/) — Contains `52041-downgrade-firmware.img` to unlock the `JODU52041` and remove all `Ji*` management services.
- [`psim/`](psim/) — Complete guide to switch and verify all hardware, modem, and system parameters for **Physical SIM** operation.

---

## Flash Firmware to Unlock

1. Connect your computer to the ODU LAN port (via the PoE injector).
2. Open a web browser and go to:
   ```text
   https://192.168.225.1
   ```
   *(If HTTPS shows a certificate warning, accept and continue, or try `http://192.168.225.1`.)*
3. Log in to the Web UI and navigate to **Administration → Firmware Upgrade**.
4. Verify the firmware file before flashing (Windows PowerShell):
   ```powershell
   Get-FileHash .\firmware\52041-downgrade-firmware.img -Algorithm SHA256
   ```
   Expected SHA-256:
   ```text
   6423816B9579FBC4027B4D153B2442CEC4F7BDD493AF1FB00BDA824DF7FB9526
   ```
5. Select `firmware/52041-downgrade-firmware.img` and start the upgrade.
6. Wait **3–5 minutes** for the ODU to flash and reboot.
7. Verify the device is back online:
   ```powershell
   ping 192.168.225.1 -t
   ```

### Firmware Details

| Property | Value |
| :--- | :--- |
| **File** | `firmware/52041-downgrade-firmware.img` |
| **Build Release** | `JODU52041_REL_22_32_00_S` (`022.032.000.0.350515.0`) |
| **Platform / SKU** | `OLYMPIC` / `NUQ3002_D374` |
| **Size** | `66,415,357` bytes (~63.3 MB) |
| **SHA-256** | `6423816B9579FBC4027B4D153B2442CEC4F7BDD493AF1FB00BDA824DF7FB9526` |

---

## SSH Access

After unlocking, SSH is accessed at:

```sh
ssh root@192.168.225.1
```

**Contact me for the SSH password.**

---

## Physical SIM Setup

Once connected over SSH, follow the complete guide in [`psim/README.md`](psim/README.md) to set all NVRAM, GPIO MUX, baseband, and RESTful parameters to **Physical SIM**.
