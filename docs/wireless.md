# Wi-Fi and Bluetooth on porg

Status, 5 December 2026: **three chips are verified.** The Intel 8265 below;
the **Realtek RTL8822CE** — in two different modules, Realtek's own and
AzureWave's — which joins a WPA2 network on 5 GHz at 867 Mbit/s, downloads at
about 510-580 Mbit/s, survives Wi-Fi being turned off and on, and pairs a
SHIELD remote over BLE, after three more defects were fixed
([RTL8822CE](#rtl8822ce-5-december)); and **Qualcomm's QCA6174A in a Killer
1535**, which joins the same network at 867 Mbit/s with PMF on, downloads at
about 510-540 Mbit/s and brings Bluetooth up, after four changes that run from turning
its driver on to giving it firmware that can do PMF
([Killer 1535](#killer-1535-qca6174a-5-december)).

Status, 8 October 2026: **Wi-Fi and Bluetooth both work on an Intel
Wireless-AC 8265**, from a cold boot, with no hand-holding, and a BLE
controller pairs and drives the UI. Android enumerates the card, loads the
firmware, brings up `wlan0`, and scans both bands; the picker in Settings
lists real access points. The 8265 has never associated or been measured;
the first association and the throughput figures are the RTL8822CE's, below.

That took a kernel change, a firmware drop, and **five separate defects** in
NVIDIA's wireless bring-up, every one of which had been sitting in the tree
unexercised. They are listed below because each of them would bite anyone
fitting any card, not only an Intel one.

## The card

**Intel Dual Band Wireless-AC 8265** (8265NGW, `8086:24fd`, M.2 2230 Key E),
`REV=0x230`. Wi-Fi 5, 2x2, with Bluetooth 4.2 on the USB half.

It is the first **SoftMAC** radio this tree has ever had. Every other radio it
knows about — Broadcom, Cypress, Realtek — is FullMAC, which is why
`CONFIG_MAC80211` was not set in any tegra defconfig and no SoftMAC driver
could be built at all.

Previous notes in this repo said the AC8265 was unsupported. That was wrong,
and it was wrong in a specific way worth keeping: `iwlwifi` was already in the
kernel *source*, naming the 8265 explicitly. What was missing was the config,
the firmware, and a loader that ran.

## What had to change

### 1. The kernel had no SoftMAC stack

`kernel/nvidia/kernel-4.9`, `arch/arm64/configs/tegra_android_defconfig`:
`CONFIG_MAC80211=m`, `CONFIG_MAC80211_RC_MINSTREL_VHT=y`, `CONFIG_IWLWIFI=m`,
`CONFIG_IWLMVM=m`. `mac80211` is a module to match `cfg80211`, which has to
stay modular because Cypress's fork of it is loaded at boot by another path
(see defect 3).

### 2. No firmware shipped

`scripts/in-container/prebuilt_firmware.py` fetches the pinned files listed in
`Firmware/firmware.json` into `/dlcache`, checks their sha256, and stages them
under `vendor/jetson-tv/Firmware` with a generated `firmware.mk` that installs
them to `/vendor/firmware`. Same arrangement as `PrebuiltApps`: **nothing
binary is committed to this repo**, and a cache hit needs no network.

Pinned to a linux-firmware **tag**, not `main`. This kernel's `iwlwifi`
accepts 8265 ucode API 22 to 26 and asks for those filenames exactly;
`main` carries only 34 and 36, which this driver would never request. Before
touching the pins, read `IWL8265_UCODE_API_MIN/MAX` in
`drivers/net/wireless/intel/iwlwifi/iwl-8000.c`.

The driver counts down from the newest API it knows, so the boot log shows
several failures before the hit. That is normal:

    iwlwifi: Direct firmware load for iwlwifi-8265-26.ucode failed, error -2
    ...
    iwlwifi: loaded firmware version 22.391740.0 op_mode iwlmvm
    iwlwifi: Detected Intel(R) Dual Band Wireless AC 8265, REV=0x230

The kernel's direct load is denied by SELinux (the files are `vendor_file`)
and falls back to the userspace helper, which succeeds. The existing Broadcom
firmware behaves identically, so this is the tree's normal path, not a fault.

### 3. The wifi loader never ran its own code

`device/nvidia/tegra-common/initfiles/wifi_loader.sh` defines
`perform_enumeration()` and `load_modules()` **and calls neither** — upstream
included. The script only logged `WiFi auto card detection fail` and went on
to the symlinks. Every board, every card.

Calling them exposed the rest of this list in a single boot, which is the
clearest evidence that nothing had ever executed that path.

### 4. The Cypress stack squats on cfg80211

`device/nvidia/foster/initfiles/lkm_loader_target.sh` loads Cypress's
Broadcom stack on every boot, keyed on **the device tree saying the Broadcom
slot exists** — not on a Broadcom card being in it:

    if [ "`cat /proc/device-tree/brcmfmac_pcie_wlan/status`" = "okay" ]; then
        insmod compat.ko ; insmod cy_cfg80211.ko
        insmod brcmutil.ko ; insmod brcmfmac.ko

`cy_cfg80211` is a fork of `cfg80211` that exports the same symbols, so the
kernel's own `cfg80211` is then refused:

    cfg80211: exports duplicate symbol __cfg80211_alloc_event_skb
              (owned by cy_cfg80211)

and **no SoftMAC driver can load on this board at all**, whatever is fitted.

The fix is in `wifi_loader.sh`, which runs afterwards: its Intel branch
unloads `brcmfmac`, `brcmutil`, `cy_cfg80211`, `compat` before inserting the
real stack. Safe because `brcmfmac` sits at refcount 0 with no Broadcom card
bound to it — and if one were fitted, the Intel branch would not be running.

That is the workaround, not the cure. The cure is to gate the Broadcom branch
in `lkm_loader_target.sh` on a Broadcom card actually being on the bus, and
that file lives in `device/nvidia/foster`, which is not one of our forks. See
`docs/open-items.md`.

### 5. sepolicy: the loader could not list, and could not load

Both in `device/nvidia/porg/sepolicy/vendor/wifi_loader.te`:

- `perform_enumeration()` globs `/sys/bus/pci/devices/*` and
  `/sys/bus/sdio/devices/*`. Those two directories are plain `sysfs`, and the
  domain had no `read` on `sysfs:dir` — so the glob never expanded and
  `$vendor` stayed empty. (The `vendor` and `device` nodes *inside* them are
  labelled `sysfs_pci_device` and were already readable. Only the listing was
  missing.)
- `module_load` was granted on `system_file` only, while every module the
  script inserts lives in `/vendor/lib/modules`, which is `vendor_file`. So
  every `insmod` in `load_modules()` was denied.

Plus `proc_modules:file r_file_perms`, for the `lsmod` the Intel branch uses
to decide whether the Cypress stack is still holding cfg80211's symbols.

The policy lives in porg rather than `device/nvidia/sepolicy` because that
repository is LineageOS's; same reasoning as the AirPlay domain.

## Verifying it

A clean boot should produce this, and nothing else is needed:

    $ adb logcat -d -s wifiloader
    wifiloader: WiFi PCIE VendorID: 0x8086, DeviceID: 0x24fd
    wifiloader: unload brcmfmac (Cypress stack, no Broadcom card)
    ... brcmutil, cy_cfg80211, compat ...
    wifiloader: load cfg80211 module
    wifiloader: load mac80211 module
    wifiloader: load iwlwifi module
    wifiloader: load iwlmvm module

    $ adb shell lsmod | grep 80211
    mac80211   843776  1 iwlmvm
    cfg80211   741376  3 iwlmvm,iwlwifi,mac80211

    $ adb shell cmd wifi start-scan && sleep 10 && adb shell cmd wifi list-scan-results

The scan is the test that matters: it exercises the driver, the firmware, the
HAL, `wificond` and `wpa_supplicant` together. Results carry both bands and
parse WPA3/SAE and MFPC flags correctly.

Two things mislead while debugging this:

- **`iw dev wlan0 scan` working proves only the driver.** It bypasses
  everything above `cfg80211`. A card can scan there and still be invisible to
  Android, which is exactly what happened when the modules were hand-loaded
  after the framework had already started. Judge by `cmd wifi`.
- **TvSettings hides the access point list while Ethernet is plugged in**
  ("Unplug Ethernet to use Wi-Fi"). The radio is fine; the UI is deliberate.
  `ip link set eth0 down` brings the list back. adb here is over USB, so that
  does not cut the session.

## Bluetooth

**Works, as of 4 October.** The adapter reaches state `ON` at boot, named
JetsonTV, and `com.android.bluetooth` no longer crash-loops — the aborts that
cost ~660 KB of tombstone per boot (`docs/emmc-writes.md`) were the HAL
failing to start, not the missing radio.

The 8265's Bluetooth half is a USB device: `btusb` binds it and `btintel`
loads `ibt-12-16.sfi` and `.ddc`, both shipped by the same firmware fetcher.

    Bluetooth: hci0: Firmware revision 0.1 build 19 week 44 2021

One sepolicy line stood in the way, and it is an upstream bug worth knowing
about on any pre-4.13 kernel. porg selects the AIDL **default** HAL
(`TARGET_TEGRA_BT := btlinux`), which opens
`socket(PF_BLUETOOTH, SOCK_RAW, BTPROTO_HCI)`. AOSP grants that as
`self:bluetooth_socket` — a class that only exists from **Linux 4.13**, where
`da69a5306ab9` gave every address family its own security class. This kernel
is 4.9, its classmap has no AF_BLUETOOTH entry, so the access arrives as the
generic `self:socket`:

    avc: denied { create } for comm="android.hardwar" tclass=socket
         scontext=u:r:hal_bluetooth_default:s0

The rule upstream wrote is simply never consulted. `hal_bluetooth_btlinux`,
which uses the same transport, carries **both** lines for exactly this reason;
`hal_bluetooth_default` was only ever given the new one. Ours is in
`device/nvidia/porg/sepolicy/vendor/hal_bluetooth_default.te` and belongs
upstream in `system/sepolicy/vendor/`.

Two things to know:

- **`/dev/rfkill` is still denied**, and that is fine. The HAL logs
  `unable to open /dev/rfkill` and carries on — its return value is ignored —
  because the file is labelled plain `device` and AOSP grants nothing for it.
  It only costs the chip power-cycle on enable/disable.
- **There are two Bluetooth rfkill nodes** and the useful one is `rfkill0`
  (`name=hci0`, unblocked). `rfkill1` is `bluedroid_pm`, Tegra's on-board BT
  power control, and is soft-blocked — irrelevant with a USB radio, but it
  looks alarming if you read it first.

**Pairing works, over BLE.** An Xbox Wireless Controller (Series X|S,
`045E:0B13`) bonded on 8 October and produced a working Android input device.
This is the answer to the question that had been open since this project
started — whether BLE works on ARM64 Tegra — and it is yes:

    BluetoothBondStateMachine: BOND_BONDING => BOND_BONDED
    btif_hh_transport_select: [BT_TRANSPORT_LE], bredr_acl:false,
        le_acl:true, hogp_available:true, le_preferred:true
    HidHostService: broadcastConnectionState: ... newState=2
    input: Xbox Wireless Controller as
        /devices/virtual/misc/uhid/0005:045E:0B13.0003/input/input5

Note `bredr_acl:false` and `hogp_available:true`: this is **HID over GATT**,
the Bluetooth Low Energy path, not classic HID. The bond is listed `[ LE ]`.
Android classifies the result `KEYBOARD | GAMEPAD | JOYSTICK | LIGHT |
EXTERNAL` as controller 1 on `/dev/input/event5`, and it drives the launcher
and opens apps.

Everything the BLE HID path needs was already in place and is worth checking
first if it ever stops working: `/dev/uhid` exists and is labelled
`uhid_device`, and the **running** kernel (not just the defconfig — read
`/proc/config.gz`) has `CONFIG_UHID=y`, `CONFIG_BT_HIDP=y` and
`CONFIG_BT_LE=y`. That last one is our kernel fork's commit, so this also
confirms it booted.

Every control reported, captured with `getevent -lt`:

| | |
| --- | --- |
| face | `BTN_GAMEPAD` (A), `BTN_EAST` (B), `BTN_WEST` (X), `BTN_NORTH` (Y) |
| shoulders | `BTN_TL`, `BTN_TR` |
| system | `BTN_SELECT`, `BTN_START`, `BTN_MODE` (Xbox), `KEY_RECORD` (Share) |
| sticks | `ABS_X`/`ABS_Y`, `ABS_Z`/`ABS_RZ` |
| triggers | `ABS_GAS`/`ABS_BRAKE` |
| d-pad | `ABS_HAT0X`/`ABS_HAT0Y` |

No key layout of ours is needed: the image already ships
`/vendor/usr/keylayout/Vendor_045e_Product_0b13.kl`, which maps `316` to
`BUTTON_MODE` — the same keycode our `GamepadKeyHandler` intercepts for the
8BitDo, so the Settings toggle for "gamepad button acts as Home" should apply
to this pad too. **Not yet confirmed by a deliberate single press.**

**A SHIELD remote pairs too, and NVIDIA's own driver binds to it.** The 2019
remote (`0955:7217`) bonded over BLE on 8 October and `hid-jarvis-remote`
claimed it — the first time that driver has had real hardware on this build:

    Jarvis 0005: 0955:7217.0004: input,hidraw2:
        BLUETOOTH HID v1.11 Gamepad [NVIDIA SHIELD Remote] on c8:09:a8:xx:xx:xx

Android classifies it `KEYBOARD | DPAD | MIC | LIGHT | EXTERNAL` and uses the
bespoke `/vendor/usr/keylayout/Vendor_0955_Product_7217.kl`. **All sixteen
keys in that layout fire**, captured with `getevent -lt`:

| key | evdev | Android keycode |
| --- | --- | --- |
| d-pad, select | `KEY_UP/DOWN/LEFT/RIGHT`, `KEY_SELECT` | `DPAD_*`, `DPAD_CENTER` (WAKE) |
| back, home | `KEY_BACK`, `KEY_HOMEPAGE` | `BACK`, `HOME` |
| gear | `KEY_MENU` (139) | `SETTINGS` |
| microphone | `KEY_SEARCH` (217) | `ASSIST` (WAKE) |
| Netflix | `KEY_VIDEO` (393) | `BUTTON_4` (WAKE) |
| transport | `KEY_PLAYPAUSE`, `KEY_FASTFORWARD`, `KEY_REWIND` | `MEDIA_*` |
| volume, power | `KEY_VOLUMEUP/DOWN`, `KEY_POWER` | `VOLUME_*`, `POWER` |

Two of those were predicted and are now confirmed: the gear key is `SETTINGS`
(so it opens Settings, not the launcher), and the Netflix key is `BUTTON_4`,
which arrives at the kernel and which **nothing in this build handles**.

**The microphone is not an ALSA capture device.** Earlier notes said
`hid-atv-jarvis` exposes it as a capture card; it does not, at least here.
`/proc/asound/cards` still lists only `tegrahda` and `APE` after pressing and
holding the mic button, even though Android gives the device a `MIC` class and
the button itself reports as `ASSIST`. The keypress works; the audio path is
not exposed through ALSA. Treat voice search as unproven.

**Pairing a remote has one trap worth knowing.** The first attempt failed:

    OnLeConnectFail: Connection failed le remote:...07:5b
    acl_ble_connection_fail: ... hci_status:HCI_ERR_HOST_TIMEOUT
    BOND_BONDING => BOND_NONE

The remote was **discoverable but not connectable** — it had advertised once
and gone back to sleep, so it still appeared in the list while refusing the
connection. `AddAccessoryActivity` also waits five seconds between logging
`Starting pairing on <addr>` and actually calling `createBond`, which is
enough for a sleepy remote to miss the window. Hold Back + Home until the
light flashes and bond immediately. A sign you are hitting this: the entry
loses its *name* in the list and shows only a bare address, because the
cached name is discarded after the failed bond.

**Discovery works** too, and found a TCL TV, a Samsung QLED and an NVIDIA
device (OUI `00:04:4B`) advertising with a gamepad class. The adapter survived
the bench USB hub being unplugged for 35 minutes without a reboot: the gadget
dropped, the radio did not.

Worth knowing from that screen: launched directly it says **"Press Back to
skip this step"**. The captive version that blocks the setup wizard is captive
only because the wizard passes `no_input_mode=true` — see the setup-wizard
notes in `CLAUDE.md`. Now that a BLE controller pairs, that step should be
completable for real rather than bypassed.

Two loose ends from the pairing session:

- **`uhid_read_inbound_event: Invalid event from internal uhid-dev: 115`**,
  repeatedly, from `bta_hh_co`. Android's uhid reader does not recognise that
  event type. Most likely an output report — LED or rumble — so **force
  feedback over BLE is unproven**. Chase this only if rumble turns out dead.
- **`btm_sec_rmt_name_request_complete ... HCI_ERR_PAGE_TIMEOUT`** on a
  *different* address, every ~20 s during discovery. The stack found something
  over LE and then tried to read its name over BR/EDR, which an LE-only device
  will never answer. Noise, but it makes the log look broken when it is not.

## RTL8822CE (5 December)

**Works, Wi-Fi and Bluetooth, from a cold boot with nothing done by hand.**
Fitted to the developer kit on 5 December and tested the same day: four cold
boots with the Wi-Fi fix and two with the Bluetooth one, all identical.

The card is two devices. Wi-Fi is PCIe, `10ec:c822` (subsystem `10ec:c822`),
on `01:00.0` — the M.2 slot; the Nano's own Ethernet is the other Realtek on
the bus, `10ec:8168` at `02:00.0`. Bluetooth is USB, `0bda:c822`, "Bluetooth
Radio", at full speed. The driver reports `CHIP_8822C_U4_2T2R`, and its efuse
says `BT-coex, ant_num=1`: Bluetooth shares an antenna with Wi-Fi.

**A second module, AzureWave's, was fitted the same afternoon** — the same
chip behind different IDs: Wi-Fi `10ec:c822` with subsystem `1a3b:3751`,
Bluetooth `13d3:3549` (the other entry in `btusb`'s ignore list, see 3). With
the fixes below already in place it came up on its first boot with nothing
done by hand, Bluetooth included, and joined the saved network on its own. It
is also the card that exposed fix 5. Its numbers are within a few per cent of
the first module's: -40 dBm, TX 867 Mbit/s, 512-575 Mbit/s down, 72-120 up.

As fitted, the first card enumerated on both buses and did nothing else: no
`wlan0`, no driver bound to `01:00.0`, nothing bound to the Bluetooth
interfaces, and Android's Bluetooth stack restarting every ~5 s looking for an
`hci0`. Five things, in the order they surfaced.

### 1. The Realtek branch never cleared the Cypress stack

Defect 4 above, again. `wifi_loader.sh`'s Realtek branch inserted
`cfg80211.ko` and `rtl8822ce.ko` without first unloading `cy_cfg80211`, on the
stated assumption that nothing loads a cfg80211 when no Broadcom card is
fitted — which is exactly what `lkm_loader_target.sh` does on every board:

    cfg80211: exports duplicate symbol __cfg80211_alloc_event_net_skb (owned by cy_cfg80211)
    rtl8822ce: disagrees about version of symbol wiphy_register
    rtl8822ce: Unknown symbol wiphy_register (err -22)

The unload is now a function, `unload_cypress_stack()`, called by the Intel,
Realtek and Qualcomm branches. The Intel branch's behaviour is unchanged — the
same four `rmmod`s, moved — but it has not been re-run on an 8265 since.

### 2. The driver will not probe without a channel-plan file

NVIDIA build Realtek's driver (`rtl88x2ce v5.9.0.3d_nv`) with
`CONFIG_HEXFILE_CHANNEL_PLAN`, and with it `hal_com_config_channel_plan()`
returns -1 if it cannot read `/vendor/firmware/rtl8822_setting.bin` — channel
plan and power limits, 2000 bytes. The probe then fails **silently**: the
driver's log level defaults to 0. It only shows with
`insmod rtl8822ce.ko rtw_drv_log_level=4`:

    RTW: retriveFromFile openFile path:/vendor/firmware/rtl8822_setting.bin Fail, ret:-2
    RTW: WARN load channel plan file
    RTW: rtw_pci_primary_adapter_init Failed!

The file was already on disk. `extract` unpacks L4T's Realtek bundle into
`vendor/nvidia/common/r32/realtek/rtl8822cu/` — the setting file plus the
Bluetooth half's firmware — and tegra-common even has
`vendor/r32/realtek/rtl8822ce.mk` to install all three. Nothing in the
foster/porg chain included it, because SHIELD only ever shipped Broadcom.
porg's `device.mk` now does. The r32 copy is the right one: it is byte for
byte the file in the Nano's own L4T 32.7.6 rootfs (r35 and r36 differ).

The Wi-Fi firmware itself is compiled into the module (`NIC FW Version:9
SubVersion:7`), so nothing goes in `firmware.json`.

No SELinux change was needed, contrary to the first guess: the driver reads
the file from the `insmod` caller's context, `wifi_loader`, and every vendor
domain may read `vendor_file_type`, which `vendor_firmware_wifi_file` is part
of. The only new denials at boot are seven `search`es on tracefs `events`
from `insmod`, when the modules register trace events. Cosmetic.

### 3. Bluetooth belongs to `rtk_btusb`, which nothing loaded

This kernel's `btusb` ignores the card on purpose —
`{ USB_DEVICE(0x0bda, 0xc822), .driver_info = BTUSB_IGNORE }`, from the
kernel's "arm64: configs: Enable RTL8822CE BT driver" — and leaves it to
Realtek's own `rtk_btusb` (v3.1), which the image already ships. On porg,
`lkm_loader_target.sh` only modprobes `btusb`. The Realtek branch now loads
`rtk_btusb` as well, and it patches the controller from `rtl8822cu_fw` and
`rtl8822cu_config` in `/vendor/firmware` — NVIDIA's names, not
linux-firmware's `rtl_bt/*.bin`:

    rtk_btusb: lmp_version is 8822, project_id is 8822, match!
    rtk_btusb: fw_version = 0x98a42f7
    rtk_btusb: download_data done
    rtk_btusb: read_ver_rsp->lmp_subver = 0x42f7      (the patch, now running)

Android's adapter then comes up `ON` with the card's own address. **The
bench's SHIELD remote, bonded over BLE to the Intel card in October,
reconnected through the Realtek radio with no re-pairing** — HID over GATT,
NVIDIA's `hid-jarvis-remote` bound on the new controller's address, and its
D-pad drives the UI:

    Jarvis 0005: 0955:7217.0003: input,hidraw2: BLUETOOTH HID v1.11 Gamepad
        [NVIDIA SHIELD Remote] on 6c:d5:52:xx:xx:xx

An LE bond survives a card swap because the keys belong to the host, not the
radio: Android keeps its identity key in `/data` and resolves to the same
host whatever controller is fitted.

**A fresh pairing works too.** The remote was forgotten in Settings, put in
pairing mode (Back + Home until the light flashes), and paired from Pair
accessory — the same `AddAccessoryActivity` the setup wizard uses, launched
from Settings rather than the wizard:

    15:58:46.8  AddAccessoryActivity: Starting pairing
    15:58:51.8  createBond                          (the activity's own 5 s wait)
    15:58:51.8  BOND_NONE => BOND_BONDING           (LE)
    15:58:54.7  BOND_BONDING => BOND_BONDED         (2.8 s of SMP on the Realtek)
    15:58:55.3  HID host connected, BT_TRANSPORT_LE, bredr_acl:false
    15:58:56.1  Jarvis 0005: 0955:7217.0004 ... [NVIDIA SHIELD Remote]

The remote's D-pad drove the UI straight afterwards. Discovery also lists a
second NVIDIA device advertising as "SHIELD" (OUI `00:04:4B`); the remote is
the one named "NVIDIA SHIELD Remote".

### 4. Every scan stalled the connection for four seconds

Not a bring-up defect, but the one that would show on a TV. While
associated, the driver leaves its channel for the **whole** scan — 3.6 to
3.9 s here — announcing power save so the AP buffers meanwhile. Nothing is
lost and nothing moves. Realtek's station default has back-to-channel
switched off: `/*SS_BACKOP_EN|*/` in `init_mlme_ext_priv()`, while AP mode has
it on. Measured with pings to a wired host every 100 ms across one scan:

| | stock (`0x30`) | back-op (`0x31`) |
| --- | --- | --- |
| worst reply | 3826 ms | 365 ms |
| replies over 500 ms | 35 of 120 | 0 of 140 |

The setting is exposed at runtime as
`/proc/net/rtl88x2ce/wlan0/backop_flags_sta`, survives Wi-Fi off/on, and is
now written by `init.comms.rc` once the loader finishes — init, because it may
write `proc_net` and `wifi_loader` may not. The residual ~300 ms gaps are the
driver's `scan_cnt_max` of 3 channels per excursion at 100 ms each.

TvSettings scans every 10 s while its Wi-Fi page is open, so without this
the network list itself made the connection unusable.

### 5. Turning Wi-Fi off and on stopped it transmitting

Found on the AzureWave module, and almost certainly true of the first one: the
off/on check there looked only at "Wifi is connected", never at traffic.
After Wi-Fi is turned off and on in Settings the card associates and completes
the key handshake (`PTK=CCMP GTK=CCMP`), and then nothing it sends arrives.
DHCP stalls or the gateway's ARP entry dies (`NUD_FAILED`, `LOST_PROVISIONING`),
Android drops the link and tries again, Settings says "No Internet", and it
never recovered in the minutes it was watched. Two seconds after the new
association the memory controller logs an IOMMU fault on a PCIe read:

    mc-err: (0) csr_afir: EMEM decode error on PDE or PTE entry
    mc-err:   status = 0x6000000e; addr = 0xffd4e000
    mc-err:   secure: no, access-type: read, SMMU fault: nr-nw-s
    RTW: xmit_status_check REG_TXDMA_STATUS:0x0000cc00      (every 2 s from then on)

The card is fetching transmit buffers whose mappings are gone. The trigger is
the driver's inactive power save (IPS): three seconds after the interface
goes down it powers the chip off through `rtw_ips_dev_unload`, which resets
only the hardware's ring pointers (`InitMAC_TXBD_8822CE`), and when that
happens after the rings have carried traffic the two sides disagree on power-up.
IPS cycles before any association were harmless; the first one after one was
not. Realtek's own `hal_init` names the class of bug — "For FW IPS, only HW
Ring is resetted. It cause Tx DMA errors." — on a different path. On a PC
without an IOMMU this would read stale memory silently; on Tegra the SMMU
stops it.

The fix is to load the driver with `rtw_ips_mode=0`, which `wifi_loader.sh`
now does. With it, three off/on cycles in a row each had an address within
5 s and lost no packets at 20, 35, 50 and 65 s, with no SMMU fault and no TX
DMA error logged; with it off, one cycle broke the link on both attempts. IPS
only saves power while Wi-Fi is off or idle, which is nothing on a
mains-powered box. Scanning, validation, Bluetooth and download (575 Mbit/s)
were unchanged.

### Verifying it

    $ adb logcat -d -s wifiloader
    wifiloader: WiFi PCIE VendorID: 0x10ec, DeviceID: 0xc822
    wifiloader: unload brcmfmac (Cypress stack, no Broadcom card)
    ... brcmutil, cy_cfg80211, compat ...
    wifiloader: load cfg80211 module
    wifiloader: load rtl8822ce module rtw_ips_mode=0
    wifiloader: load rtk_btusb module

    $ adb shell cat /sys/module/rtl8822ce/parameters/rtw_ips_mode
    0

    $ adb shell cat /proc/net/rtl88x2ce/wlan0/backop_flags_sta
    0x31

### What was measured

Against the bench's 802.11ac router, WPA2-PSK, 5 GHz channel 48:

| | |
| --- | --- |
| PCIe | Gen1 x1 (the card's maximum), ASPM L0s+L1, MSI |
| PHY | 2x2, HT40 on both bands, VHT80 with short GI on 5 GHz |
| scan | 47 networks: 2.4 GHz channels 1-11, 5 GHz 36-161 including DFS; WPA2, WPA2/WPA3 and MFPC flags parsed |
| link | -41 dBm, TX 867 Mbit/s, reported as 11ac |
| network | DHCP, DNS, and Android's own probes: `VALIDATED` |
| latency, idle | 3.2 ms mean, 5.5 ms worst over 100 pings, power save on |
| download | 573 and 584 Mbit/s, TCP |
| upload | 64 to 200 Mbit/s, TCP — see below |
| Wi-Fi off/on | rejoins and passes traffic, three cycles in a row — with fix 5; without it, it rejoins and transmits nothing |
| cold boot | rejoins by itself within 6 s of Ethernet going away |
| screen off/on | still scanning and still associated; the SoC never suspended, so real suspend/resume is untested |

**Upload is CPU-bound in the driver.** During an upload one core sits at
100 % system time while the other three idle; the transmit path runs in the
sender's context and copies every frame, with no offloads. Neither power
save, a larger TCP send buffer, nor the TCP small-queue limit moved it, and
latency under load stayed at 3-8 ms, so it is not window-limited. Download is
spread across softirq and reaches three times the rate. For a box that
mostly receives streams this is the right way round, but it is a ceiling.

### Things that mislead with this card

- **"Wifi is connected" proves nothing about traffic.** Association and keys
  succeed while transmit is dead (fix 5). After any change to the link, ping
  the gateway, and keep pinging for a minute: the failure took up to 40 s to
  show as a lost neighbour.
- **Hand-loading the driver after boot tells you nothing about Android.**
  wificond resolves nl80211's family and multicast groups at boot, from
  whichever cfg80211 is loaded then — here `cy_cfg80211`. Swap in the
  kernel's by hand and wificond never hears "scan finished" again: it logs
  `Scan already started`, Android lists nothing, and `iw` scans fine. The
  mechanism behind the 8265 trap above.
- **`cmd wifi start-scan` from a shell can be throttled and not scan at
  all**, and the driver logs nothing at its default level. Prove a scan
  happened with `iw event -t`.
- **Android TV keeps Wi-Fi idle while Ethernet is connected**, saved network
  or not. Take `eth0` down — over USB adb that is safe — and it joins.
- **Cosmetic, from the driver:** `iw` reports `txpower -100.00 dBm`, Android
  reports the RX link speed as -1, and `iw station dump` is empty. The
  Broadcom HAL's vendor commands fail with `result = -3` against this driver;
  tegra-common pairs `rtl8822ce` with the Broadcom userspace deliberately
  ("rtl8822ce driver works with bcm userspace") and nothing above depended on
  them. Settings shows the factory MAC as the device's address.

## Killer 1535 (QCA6174A, 5 December)

**Works, Wi-Fi and Bluetooth, from a cold boot with nothing done by hand.**
Fitted on 5 December; the final build booted twice, once from cold, and came
up the same both times. The third chip, and the first that needed changes to
kernel source, not just its configuration.

The card is two devices. Wi-Fi is PCIe, `168c:003e` with subsystem
`1a56:1535`, on `01:00.0`, and `ath10k_pci` reports
`qca6174 hw3.2 target 0x05030000 chip_id 0x00340aff sub 1a56:1535`.
Bluetooth is USB, `0cf3:e300`, which `btusb` takes as Qualcomm's ROME and
patches (`patch rome 0x302`). `ath10k` is a SoftMAC driver on `mac80211`,
like the 8265's `iwlmvm`, so it rests on the 8265's groundwork: fix 1 above
for `mac80211`, and unloading the Cypress stack first (fix 4).

Four things, in the order they surfaced.

### 1. The kernel had no ath10k, and would not build it

`CONFIG_ATH10K` and `CONFIG_ATH10K_PCI` were off in
`tegra_android_defconfig`; NVIDIA's Linux `tegra_defconfig` has both. With
them on, the kernel stopped building: GCC 9 warns `-Wpacked-not-aligned` on
`struct ath10k_htt_txbuf` in `ath10k/htt.h`, a packed struct that contains
one declared `__aligned(4)`, and `drivers/` builds with warnings as errors.
Marking the outer struct `__aligned(4)` as well changes nothing in its
layout: `__packed` keeps the members' offsets, and they total 40 bytes, so
the stride of the array of them is unchanged. Both are on the kernel fork.
`ATH10K_AHB`, which is for the IPQ4019 SoC, and `ATH10K_DEBUGFS`, which
would select `RELAY` into the built-in kernel, stay off.

### 2. The driver asked for firmware that cannot do PMF

Pinned from linux-firmware in `firmware.json`, at the same tag as the
Intel files: `firmware-6.bin`, `board-2.bin` and `board.bin` in
`ath10k/QCA6174/hw3.0/` (hw3.2 silicon reads the hw3.0 directory), and the
Bluetooth patch and configuration, `qca/rampatch_usb_00000302.bin` and
`qca/nvm_usb_00000302.bin`, with the licence and notice files beside them.
`board-2.bin` carries an entry for this exact card, keyed
`bus=pci,vendor=168c,device=003e,subsystem-vendor=1a56,subsystem-device=1535`,
and the driver logs `board_file api 2` when it uses it.

**`firmware-6.bin` is the one this 4.9 driver did not ask for.** As forked
it requested `firmware-5.bin` down to `firmware-2.bin`, and linux-firmware
has never had a `firmware-5.bin` for this chip, so the first image ran
`firmware-4.bin` — WLAN.RM.2.0-00180, from 2015 — which lacks the MFP
feature: the driver prints `features wowlan,ignore-otp,no-4addr-pad`. The
driver offered BIP, the management-frame cipher, anyway, doing it in
software, and Android's supplicant defaults to `pmf=1`, so it negotiated
protected management frames with any AP that offered them, as the bench
router does. `iw dev wlan0 station dump` showed `MFP: yes`, and the link
carried 68 Mbit/s down and 35 up. With the supplicant's default turned off
by hand as an experiment: `MFP: no`, 364-527 down, 67 up.

`firmware-6.bin` (WLAN.RM.4.4.1-00157) has `mfp`. Its API number looks like
an interface change and is not one: upstream bumped it
(aad1fd7f7677, "ath10k: bump up FW API to 6", v4.12) only to keep WLAN.RM.4.4
firmware away from drivers without "ath10k: ignore configuring the incorrect
board_id", because that firmware reports a board ID from OTP and
uncalibrated modules report 0. This tree has that fix (628aa816ae05), so the
backport is upstream's change — the filename define and a `MODULE_FIRMWARE`
line — plus the request itself, added at the top of 4.9's unrolled order in
`ath10k_core_fetch_firmware_files()`. It was tested first by putting
`firmware-6.bin` where the driver already looked, then built in. With it
the link negotiates PMF and keeps its full speed, so networks that require
PMF — WPA3, OWE, WPA2 with PMF required — should too. None has been tried.
WPA3 could be on the bench: the router's transition mode accepts SAE, so
adding the network as WPA3-Personal would test it. OWE and WPA2 with PMF
required need another access point.

For a few hours the image carried a driver workaround instead: without the
MFP bit, stop offering BIP, so the supplicant drops `pmf=1` wherever PMF is
optional. That restored the speed, but every network that requires PMF would
have been shut out, and so would open networks that Android upgrades to OWE
by default. It never left the bench. If this card ever has to run
`firmware-4.bin` again, that is the trade.

`firmware-6.bin`'s notice also has no eCos entries, and every GPL entry in it
is dual-licensed with BSD chosen. `firmware-4.bin`'s carried two eCos files
whose source must be made available with the binary (RAIL 18e); the image no
longer ships it.

### 3. The loader found the Nano's Ethernet instead

`perform_enumeration()` matched PCI devices on vendor alone. The Nano's own
Ethernet is a Realtek, `10ec:8168` at `02:00.0`, so with a vendor the list
did not know in the M.2 slot, the loop walked past the card and stopped on
the Ethernet:

    wifiloader: WiFi PCIE VendorID: 0x10ec, DeviceID: 0x8168

and loaded nothing. With the RTL8822CE fitted it had looked fine only
because the card, at `01:00.0`, comes first. The loop now skips anything
that is not a network controller (PCI class `0x0280`) before it looks at the
vendor, knows `0x168c`, and clears what it read if nothing matched. A new
branch for `168c:003e` unloads the Cypress stack and loads `cfg80211`,
`mac80211`, `ath`, `ath10k_core` and `ath10k_pci`, in that order, since
`insmod` resolves no dependencies. `load_module()` now logs a refused
`insmod` instead of discarding it: in a chain like that one failure makes
every later module fail on unknown symbols, and the only trace was in
`dmesg`.

### 4. Bluetooth crash-looped on a vendor command

`btusb` already knows `0cf3:e300` and patches it from the two files in 2.
Android's stack then aborted within seconds of every start and never
reached `ON`. At start it sends `LE_ADV_FILTER` (`0xfd57`) with the "read
extended features" sub-command, the patched controller's Command Complete
names opcode `0x0157` — the vendor bits missing — and the stack treats the
mismatch as fatal:

    Waiting for LE_ADV_FILTER(0xfd57), got Unknown OpCode(0x0157)

Linux's BlueZ never sends Android's vendor commands, which is why the same
firmware works there. The fix is
`bluetooth.core.le.vendor_capabilities.enabled=false`: the stack then never
asks for vendor capabilities and never sends any vendor command. What that
costs on this card: plain BLE scans, filtered ones included, still work,
with the filtering done on the host; scans with `setReportDelay()` above
zero, or with first-match and match-lost callbacks, fail with
`SCAN_FAILED_FEATURE_UNSUPPORTED`; only one advertiser runs at a time; and
there is no controller energy or activity information.

**A narrower switch also works, and was not chosen.**
`bluetooth.le.disable_apcf_extended_features=1`, which LineageOS added in
2023 for legacy controllers that crashed the stack and sets on its
ROME-based Xiaomi MSM8996 phones, suppresses only the failing sub-command.
With it and vendor capabilities on, the adapter came up, and an HCI snoop
showed every vendor command the stack sent answered with the right opcode:
the capability query (which reports 16 advertisers and 16 hardware filters),
three APCF "set filtering parameters" commands and three energy-info
requests. Most of what that switch would enable was never sent: APCF's
enable and filter-content sub-commands, multi-advertising, batch scan and
extended scan parameters. A bad reply to any of them would abort the stack
whenever an app used it. The remote is this box's only input, so the image
takes the blunt switch, which cannot abort.

Only init and `vendor_init` may set that property, and the loader is
neither, so it announces the card in a property of our own,
`vendor.jetsontv.wifi.card=qca6174` (porg's sepolicy declares it and lets
the loader set it), and `init.comms.rc` sets the switch on that trigger. It
applies to this card only: the Intel 8265 and the RTL8822CE were verified
with vendor capabilities on, and Broadcom's Bluetooth is untried.

### Verifying it

    $ adb logcat -d -s wifiloader
    wifiloader: WiFi PCIE VendorID: 0x168c, DeviceID: 0x003e
    wifiloader: unload brcmfmac (Cypress stack, no Broadcom card)
    ... brcmutil, cy_cfg80211, compat ...
    wifiloader: load cfg80211 module
    wifiloader: load mac80211 module
    wifiloader: load ath module
    wifiloader: load ath10k_core module
    wifiloader: load ath10k_pci module

    $ adb shell dmesg | grep ath10k_pci
    ... firmware ver WLAN.RM.4.4.1-00157-QCARMSWPZ-1 api 6 features wowlan,ignore-otp,mfp ...
    ... board_file api 2 bmi_id N/A crc32 706c395e

    $ adb shell getprop bluetooth.core.le.vendor_capabilities.enabled
    false

    $ adb shell iw dev wlan0 station dump | grep MFP
    	MFP:		yes

### What was measured

Against the same router as the RTL8822CE, which runs WPA2/WPA3 transition
mode (Android joins it as WPA2-PSK), 5 GHz channel 48:

| | |
| --- | --- |
| PCIe | Gen1 x1 (the card's maximum), ASPM L0s+L1, MSI |
| PHY | 2x2, HT40 on both bands, VHT80 with short GI on 5 GHz |
| scan | 42 networks on both bands, DFS channels included |
| link | -39 dBm, RX 866.7 Mbit/s (VHT-MCS 9, 80 MHz, two streams); the transmit rate is not reported |
| network | DHCP, DNS, and Android's own probes: `VALIDATED`; `MFP: yes` |
| latency, idle | 5.3 ms mean, 11.5 ms worst over 100 pings |
| latency, during a scan | worst 160 and 130 ms across two scans, nothing lost, median 4 ms |
| download | 512, 511 and 506 Mbit/s, TCP; 509-539 on an earlier boot of the same firmware |
| upload | 59 to 64 Mbit/s, TCP, one stream (57-83 on the earlier boot); 136 in total with four streams (101) |
| Wi-Fi off/on | three cycles: down and disassociated while off, associated about 3 s after it is turned back on, and passing traffic for a minute each time, with PMF; no SMMU faults, no firmware errors |
| cold boot | Bluetooth `ON` with no crashes; Wi-Fi joins within 6 s of Ethernet going away |
| screen off/on | still associated and passing traffic after a minute asleep; the SoC never suspended, so real suspend/resume is untested |

All with `firmware-6.bin` and PMF on. The main figures are from the image
as built; those in brackets are from an earlier boot of the same firmware.
The same checks on `firmware-4.bin` with the interim workaround (PMF off)
gave 536-549 down and 66-76 up, the same within the spread.

**Scans do not stall it.** The firmware returns to the operating channel
between scan channels by itself, so the RTL8822CE's four-second stall (its
fix 4) has no counterpart here.

**Upload is about 60 Mbit/s per stream, and not because of the CPU.** No
core passed 30 % during a single-stream upload on the final build (71 % on
one core in a sample on `firmware-4.bin`), so unlike the RTL8822CE this is
not one core running out, and four streams together reach only about
100-136 Mbit/s. The cause is not isolated. Two candidates: this firmware
lacks `peer-flow-ctrl`, so `ath10k` runs without `mac80211`'s per-station
transmit queues (`wake_tx_queue` is cleared in `ath10k_mac_register()`), and
this 4.9 kernel predates the TCP small-queue allowance later kernels give
Wi-Fi drivers so they can build aggregates. For a box that receives streams
it is enough.

### Things that mislead with this card

- **`dmesg` reports failures that are not.** The pre-calibration and
  calibration files are optional and absent, and every file that does load
  first logs a direct-load failure with `-13` before ueventd's fallback
  serves it, as the 8265's ucode does. The line that matters is
  `firmware ver ... api 6 features wowlan,ignore-otp,mfp`; `api 4` means
  the old firmware, and the PMF slowdown in fix 2.
- **Android reports the link speed as 6 Mbps.** This firmware does not
  report a transmit rate, so `iw` shows `tx bitrate: 6.0 MBit/s` while the
  receive rate, `866.7 MBit/s VHT-MCS 9 80MHz short GI VHT-NSS 2`, is real.
- **On `firmware-4.bin`, `MFP: yes` was the only sign of the slowdown.** The
  link associated, validated and looked healthy while downloads ran at an
  eighth of their speed.
  On `firmware-6.bin`, `MFP: yes` is normal; check the firmware line above.
- **The Broadcom private commands fail and the supplicant says the driver
  `HANGED`.** tegra-common's supplicant is built with Broadcom's
  `lib_driver_cmd`, whose `SETSUSPENDMODE`, `BTCOEXMODE` and `RXFILTER`
  commands this driver does not have; after five failures in a row it
  prints `CTRL-EVENT-DRIVER-STATE HANGED`. Nothing acts on it: no
  self-recovery or restart was logged in any of the tests above.

## Other cards

| card | Wi-Fi | Bluetooth |
| --- | --- | --- |
| Intel 8265 (`8086:24fd`) | works | works, BLE pairs |
| RTL8822CE (`10ec:c822`), Realtek and AzureWave modules | works, 5 GHz associated and measured | works via `rtk_btusb`, BLE pairs |
| Killer 1535, QCA6174A (`168c:003e`) | works, 5 GHz associated and measured, PMF on | works via `btusb`, with Android's vendor capabilities off; an existing BLE bond reconnects, fresh pairing untried |
| BCM94356Z (`14e4:43ec`) | firmware in image, untested | firmware in image, untested |

The Intel branch matches on **vendor**, not device: one driver covers the
family, and the 8265 alone answers to several ids. Any Wireless-AC card
`iwlwifi` knows should come up the same way, given its ucode in
`firmware.json`. The Qualcomm branch is the opposite: it matches
`168c:003e` alone, because every other chip `ath10k` drives needs firmware
of its own that the image does not carry. Other QCA6174A cards should work
from the same files — `board.bin` covers those without their own entry in
`board-2.bin` — but only the Killer has been fitted.
