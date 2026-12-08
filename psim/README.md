# Physical SIM (pSIM) Configuration Guide — JODU52041

Complete step-by-step instructions to switch all hardware, NVRAM, RESTful, and modem baseband parameters on the **JODU52041** (`NUQ3002_D374`, Qualcomm `OLYMPIC` platform) to **Physical SIM** mode.

---

## 1. Hardware & Modem Architecture

Both the **Physical SIM slot** and the internal **eSIM (eUICC)** share **Modem Slot 1 (`UIM1` / `ICCID1`)** via a hardware multiplexer:

| Parameter | Physical SIM (`psim`) | Internal eSIM (`esim`) | Notes |
| :--- | :--- | :--- | :--- |
| **NVRAM (`infotools -t sim-type`)** | `sim` | `esim` | Read on boot by `/etc/init.d/platform-init` |
| **Sysfs (`/sys/class/sim/sim-switch/sim_type`)** | `sim` | `esim` | Controls hardware MUX `gpio-915` |
| **Hardware MUX (`gpio-915`, AW95016 `3-0020`)** | `out lo` (`0`) | `out hi` (`1`) | Devicetree defaults to `hi`; `platform-init` sets `lo` for `sim` |
| **RESTful State (`/restful/lte/sim_type_switch`)** | `{"slot":"1","type":"sim"}` | `{"slot":"1","type":"esim"}` | Keeps `xmap_core` Web UI & REST state synced |
| **Modem Active Slot (`AT@SWITCHSIM?`)** | `1` (`ICCID1`) | `1` (`ICCID1`) | Both slots share `UIM1` behind the MUX |
| **Card Detect GPIO (`gpio68` / `UIM1_PRESENT`)** | `func1`, `in high` (`1`) | `func1`, `in high` (`1`) | Config `0x0f144000` (`0x00000004`), IO `0x0f144004` (`0x00000001`) |
| **SIM Detection Polarity (`AT@SIMINCFG?`)** | `ACTIVE_HIGH` (`1`) | `ACTIVE_HIGH` (`1`) | Must match `gpio68` state (`1` = card inserted); reboot required |

> [!IMPORTANT]
> If `AT@SIMINCFG?` is set to `ACTIVE_LOW` (`0`) while `gpio68` reads `HIGH` (`0x00000001`), the modem will report `+CME ERROR: SIM not inserted` and `ICCID1: ABSENT` even when `gpio-915` is `out lo`.

---

## 2. Step-by-Step Physical SIM Setup

### Step 1: Connect via SSH

```sh
ssh root@192.168.225.1
```

*(Contact me for the SSH password psim require hardware modification for more info contact me.)*

### Step 2: Set Persistent NVRAM, Sysfs MUX & RESTful State

```sh
# 1. Persist 'sim' in NVRAM (read by /etc/init.d/platform-init on every boot)
/usr/bin/infotools -p rtl0300 -T sim-type -d sim

# 2. Switch hardware MUX immediately (drives gpio-915 to out lo)
echo sim > /sys/class/sim/sim-switch/sim_type

# 3. Sync RESTful service state
/usr/bin/uci_restful -r /restful/lte/sim_type_switch PUT '{"slot":"1","type":"sim"}'
```

### Step 3: Set Modem Slot & Card-Detect Polarity

```sh
# Lock active modem slot to Slot 1
/usr/bin/at_cmd "AT@SWITCHSIM=1"

# Set SIM card-detect polarity to ACTIVE_HIGH (1)
/usr/bin/at_cmd "AT@SIMINCFG=1"
```

Expected output from `AT@SIMINCFG=1`:
```text
OK, please reboot device to take effect.
```

### Step 4: Ensure Cellular Radio Is Active

Verify radio power (`+CFUN: 1`) and confirm airplane mode is disabled:

```sh
/usr/bin/at_cmd "AT+CFUN?"
/usr/bin/uci_restful -r /restful/lte/airplane_mode GET
```

If airplane mode is enabled or radio is off:
```sh
/usr/bin/uci_restful -r /restful/lte/airplane_mode PUT '{"enable":"0"}'
/usr/bin/at_cmd "AT+CFUN=1"
```

### Step 5: Reboot to Apply Baseband Polarity & Boot Init

```sh
/sbin/reboot
```

Wait **~60 seconds** for the kernel, baseband, and RESTful services to finish booting.

---

## 3. Verification After Reboot

Reconnect over SSH (`ssh root@192.168.225.1`) and verify every layer:

### 3.1 Check NVRAM, Sysfs, Hardware MUX & `gpio68`

```sh
/usr/bin/infotools -t sim-type
cat /sys/class/sim/sim-switch/sim_type
grep 915 /sys/kernel/debug/gpio
/sbin/devmem 0x0f144000
/sbin/devmem 0x0f144004
```

Expected results:
- `infotools -t sim-type` → `sim`
- `/sys/class/sim/sim-switch/sim_type` → `sim`
- `grep 915 /sys/kernel/debug/gpio` → `gpio-915 (                    |switch              ) out lo`
- `devmem 0x0f144000` (`gpio68` config) → `0x00000004` (`func1` input)
- `devmem 0x0f144004` (`gpio68` IO) → `0x00000001` (`HIGH`)

### 3.2 Check Modem Baseband & SIM Detection

```sh
/usr/bin/at_cmd "AT@SIMINCFG?"
/usr/bin/at_cmd "AT@SWITCHSIM?"
/usr/bin/at_cmd "AT+CPIN?"
/usr/bin/at_cmd 'AT$QCSIMSTAT?'
/usr/bin/at_cmd "AT@ICCID"
/usr/bin/at_cmd "AT+CIMI"
```

Expected results:
- `AT@SIMINCFG?` → `@SIMINCFG: ACTIVE_HIGH`
- `AT@SWITCHSIM?` → `Current active slot is 1`
- `AT+CPIN?` → `+CPIN: READY`
- `AT$QCSIMSTAT?` → `$QCSIMSTAT: 0,SIM INIT COMPLETED`
- `AT@ICCID` → `ICCID1: <SIM ICCID>` (`ICCID2: ABSENT`)
- `AT+CIMI` → `<15-digit IMSI>`

### 3.3 Check QMI UIM & RESTful Status

```sh
printf "1\n0\n" | /usr/bin/test_uim | grep -E "card_state|error_code|app_type|app_state|perso_state"
/usr/bin/uci_restful -r /restful/lte/sim_type_switch GET
/usr/bin/uci_restful -r /restful/lte/status_info GET
/usr/bin/uci_restful -r /restful/lte/device_info GET
```

Expected results:
- `test_uim` → `card_state:1,PRESENT`, `app_type:2,USIM`, `app_state:7,READY`, `perso_state:2,READY`
- `/restful/lte/sim_type_switch` → `"Result":{"slot":"1","type":"sim"}`
- `/restful/lte/status_info` → `"sim_status":"1"`

---

## 4. Hot-Swapping Physical SIM (Radio Reset Without Reboot)

If you swap a physical SIM card while the ODU is already in `sim` mode (`AT@SIMINCFG?` = `ACTIVE_HIGH`), re-initialize the SIM bus without rebooting:

```sh
/usr/bin/at_cmd 'AT+CFUN=0' -t 2000
sleep 2
/usr/bin/at_cmd 'AT+CFUN=1' -t 2000
```

---

## 5. Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `+CME ERROR: SIM not inserted` / `ICCID1: ABSENT` | `AT@SIMINCFG` is `ACTIVE_LOW` while `gpio68` is `HIGH`, or `gpio-915` is `out hi` | Run `at_cmd "AT@SIMINCFG=1"`, set `infotools -p rtl0300 -T sim-type -d sim`, then `/sbin/reboot` |
| `gpio-915` reverts to `out hi` after reboot | NVRAM `sim-type` still set to `esim` | Run `/usr/bin/infotools -p rtl0300 -T sim-type -d sim` |
| `uci_restful` returns `Command not support` right after boot | `xmap_core` takes ~45–60s after boot to register handlers | Wait 30–60 seconds and retry |
| Quick polarity test before reboot (temporary) | Testing card response when `ACTIVE_LOW` is loaded | Temporarily pull `gpio68` low: `/sbin/devmem 0x0f144000 32 0x00000200 && /sbin/devmem 0x0f144004 32 0x00000000` (restore with `0x00000004` on `0x0f144000`) |
