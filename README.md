# JODX52041

Unlock firmware and Physical SIM setup guide for the **JODU52041** (`NUQ3002_D374`) Outdoor Unit.

Flashing the included firmware unlocks the `JODU52041`, removes all `Ji*` management services, and enables root SSH access.

> [!WARNING]
> **Flash at your own risk.** Keep uninterrupted PoE power and a direct Ethernet connection throughout the upgrade. Do not power off or disconnect the unit while flashing.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`firmware/`](firmware/) | Unlock firmware image (`52041-downgrade-firmware.img`) |
| [`psim/`](psim/) | Step-by-step Physical SIM (`pSIM`) configuration guide |
| [`LICENSE`](LICENSE) | MIT License |

---

## Quick Start

### 1. Verify Firmware Checksum

Before flashing, verify the SHA-256 hash of `firmware/52041-downgrade-firmware.img`:

```powershell
Get-FileHash .\firmware\52041-downgrade-firmware.img -Algorithm SHA256
```

| Field | Value |
| :--- | :--- |
| **File** | `firmware/52041-downgrade-firmware.img` |
| **Release** | `JODU52041_REL_22_32_00_S` (`022.032.000.0.350515.0`) |
| **Target SKU** | `JODU52041` / `NUQ3002_D374` (`OLYMPIC`) |
| **Size** | `66,415,357` bytes (~63.3 MB) |
| **SHA-256** | `6423816B9579FBC4027B4D153B2442CEC4F7BDD493AF1FB00BDA824DF7FB9526` |

### 2. Flash Firmware to Unlock

1. Connect your PC directly to the ODU LAN port via the PoE injector.
2. Open **`https://192.168.225.1`** in your browser *(or `http://192.168.225.1`)* and sign in.
3. Go to **Administration → Firmware Upgrade**.
4. Upload **`firmware/52041-downgrade-firmware.img`** and wait **3–5 minutes** for the unit to flash and reboot.
5. Confirm connectivity after reboot:
   ```powershell
   ping 192.168.225.1 -t
   ```

### 3. Access via SSH & Configure Physical SIM

Once unlocked, connect over SSH:

```sh
ssh root@192.168.225.1
```

> **Contact me for the SSH password.**

To configure all hardware, NVRAM, and baseband parameters for a **Physical SIM**, follow [`psim/README.md`](psim/README.md).

---

## License

Documentation and repository structure are licensed under the [MIT License](LICENSE).
