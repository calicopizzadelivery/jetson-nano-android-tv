# Open items (RAIL)

The running action item list (RAIL): what is still to test or build, grouped
by what it is waiting on. Each item points at the document with the detail. When one closes,
move its result into that document and strike it here.

Last reviewed 4 October 2026.

## Wi-Fi and Bluetooth

**The goal is three verified cards**, so a user is not forced onto one part
and a shortage of any single module does not block a build. *Met 5
December* by the Killer 1535 (item 34); the BCM4356 would be a fourth:

| card | Wi-Fi | Bluetooth | state |
| --- | --- | --- | --- |
| **Intel 8265** (`8086:24fd`) | works | works, BLE pairs | **verified** 4 and 8 October — the reference |
| **RTL8822CE** (`10ec:c822`) | works: 5 GHz, 867 Mbit/s link, ~510-580 Mbit/s down | works via `rtk_btusb`, BLE pairs | **verified** 5 December in two modules (Realtek, AzureWave), item 3 |
| **Killer 1535** (QCA6174A, `168c:003e`) | works: 5 GHz, 867 Mbit/s link, ~510-540 Mbit/s down, PMF on | works via `btusb`, with Android's vendor capabilities off; an existing BLE bond reconnects | **verified** 5 December, item 34 |
| **BCM4356** (`14e4:43ec`) | untried | firmware ships | **item 1a** — card needed |

The first three rows are observations. The BCM4356 row is still an inference
from what is in the image, and this repo has already shipped one confident
wireless claim that was exactly backwards (RAIL 28) — so do not repeat it as
fact until a card has actually been fitted. The RTL8822CE row was an
inference until 5 December too, and two of its three claims turned out wrong.


An **Intel Wireless-AC 8265** is fitted as of 4 October, and **Wi-Fi works**:
cold boot, firmware loads, `wlan0` scans both bands, and the picker in
Settings lists real access points. Everything about how, and the five defects
in NVIDIA's bring-up that had to be fixed first, is in `docs/wireless.md`.

1. ~~**Wi-Fi.**~~ *Closed 4 October.* Still open underneath it:
   - ~~**Associate and measure.**~~ *Done 5 December, on the RTL8822CE:*
     WPA2 on 5 GHz at 867 Mbit/s, `VALIDATED`, 573-584 Mbit/s down. The
     8265 itself has still never joined a network, and game streaming over
     Wi-Fi (item 20) is untested on any of the three cards.
   - **A Broadcom card has still never been tried.** The Realtek branch has
     now run (item 3); the Broadcom one has not (item 1a).
   - **Fix `lkm_loader_target.sh` properly.** It loads Cypress's stack on
     every boot keyed on the device tree, not on a card being present, and
     `cy_cfg80211` then owns `cfg80211`'s symbols so no driver built against
     the kernel's cfg80211 can load, SoftMAC or not. `wifi_loader.sh` unloads
     it again — now from three branches, Intel, Realtek and Qualcomm,
     through `unload_cypress_stack()` — which works but is backwards.
     The file is in `device/nvidia/foster`, which is **not one of our forks** —
     so this costs a thirteenth fork, or a way to override one file from
     porg. The same file is also why the Realtek card's Bluetooth needed the
     loader: it only ever modprobes `btusb`.
1a. **Verify a BCM4356 end to end.** *Card needed.* The goal across 1a, 3
   and 34 was **three wireless cards a user can buy with confidence**, so
   nobody is forced onto one part. The Intel 8265 (Wi-Fi 4 October, Bluetooth
   and BLE 8 October), the RTL8822CE (5 December, item 3) and the Killer 1535
   (5 December, item 34) are proven, so this would be card four: still worth
   doing, because its Wi-Fi firmware ships in every image already.

   **Its Wi-Fi should be easy**, because that firmware is already in the
   image: `brcmfmac4356-pcie.bin`, pulled from the SHIELD OTAs. The
   RTL8822CE's firmware was "already there" too, and it still needed a
   loader fix, an install rule and a second driver, so treat this as a
   prediction.

   **Its Bluetooth is not covered by the SHIELD's file** (found 5 December,
   before a card was bought). On an M.2 card the Bluetooth half is a USB
   device, which btusb hands to btbcm, and this 4.9 kernel asks for
   `brcm/BCM4354A2-<vid>-<pid>.hcd`: `BCM4354A2` is its name for the chip
   (`btbcm.c`, subversion `0x230f`), which upstream renamed `BCM4356A2` in
   bf0ddd104167 (Linux 5.8). The image's `BCM4356A3.hcd` is for the SHIELD's
   own controller, on a UART (`/dev/ttyTHS3` in `vnd_foster.txt`), and is
   named for another revision; nothing asks for it. Broadcom's patch for the
   Lenovo card exists, from its Windows driver, as `BCM4356A2-0a5c-640e.hcd`
   in winterheart/broadcom-bt-firmware, but its licence allows personal use
   only and no redistribution: fine on a bench box under the name above, not
   in a published image. Without it btbcm logs "BCM: Patch ... not found" and
   the controller runs its ROM firmware, which is what a published image
   would get. Nobody has reported how well that works.

   Buy a Lenovo **BCM94356Z**, FRU `00JT478` (Lite-On WCBN807B) or `00JT479`
   (Foxconn); Lenovo's T460p FRU list gives both as "Wireless,CMB,...,4356".
   M.2 2230 Key A/E, Wi-Fi `14e4:43ec`, and the Lite-On has MHF4 antenna
   sockets like the 8265. Its Bluetooth is most likely `0a5c:640e`, which
   Broadcom's driver calls "Lenovo 4356 NGFF combo"; check it on arrival,
   because the patch's file name depends on it. AzureWave's AW-CB210NF is a
   BCM4356 too, but its Bluetooth ID varies by build (`13d3:3488`, `3473`,
   `3492`, or ASUS's `0b05:181d`).

   What to check, in order:
   - `perform_enumeration` reports `0x14e4` and the Broadcom branch of
     `load_modules` picks the right module for the device id. Both branches
     are ours and have **never run on a Broadcom card**.
   - The Cypress stack is *kept* this time rather than unloaded — see the
     `lkm_loader_target.sh` note under item 1.
   - Wi-Fi associates and passes traffic; compare 5 GHz throughput with the
     8265, which is the reference.
   - Bluetooth comes up and a SHIELD remote pairs over BLE, first on the ROM
     firmware, which is what a published image would ship, then with the
     patch pushed by hand.

   **Caveat worth stating before anyone buys one on this entry's say-so:** the
   claim that it works is an inference from "its firmware is present", not an
   observation, and that premise now holds for Wi-Fi only. No Broadcom card
   has ever been in this board.

1b. ~~**Bluetooth on the Intel 8265.**~~ *Closed 4 October.* The adapter
   reaches ON at boot. One sepolicy line: AOSP grants the HAL
   `self:bluetooth_socket`, a class that only exists from Linux 4.13, so on
   this 4.9 kernel the access arrived as generic `self:socket` and the rule
   was never consulted. `docs/wireless.md`. This also closes item 5 — the
   Bluetooth crash loop was the HAL failing to start, not the absent radio.
2. **BLE pairing works** — *answered 8 October.* An Xbox Wireless Controller
   (`045E:0B13`) bonded over **HID over GATT** (`le_acl:true`,
   `hogp_available:true`, `bredr_acl:false`), produced an input device through
   `uhid`, and drives the launcher. That settles the long-standing "BLE does
   not work on ARM64 Tegra" question, and confirms the kernel fork's
   `CONFIG_BT_LE` booted. `docs/wireless.md`. Still open underneath it:
   - ~~**A SHIELD remote specifically.**~~ *Done 8 October.* The 2019 remote
     (`0955:7217`) bonded over BLE and `hid-jarvis-remote` bound to it. All
     sixteen keys in `Vendor_0955_Product_7217.kl` fire, including the gear
     key as `SETTINGS` and the Netflix key as `BUTTON_4` — the latter reaches
     the kernel and nothing handles it, as predicted. `docs/wireless.md`.
     Left over from it:
     - **The microphone is not an ALSA capture card.** An earlier note here
       claimed `hid-atv-jarvis` makes one; it does not. Android gives the
       device a `MIC` class and the button reports `ASSIST`, but
       `/proc/asound/cards` never gains an entry. Voice search is unproven,
       and would need a different audio path.
     - **Decide what `BUTTON_4` should do.** It is a free, labelled button on
       every SHIELD remote. Obvious candidates: a configurable app launch, or
       Jellyfin/Kodi.
     - The 2015 and 2017 remotes (`7212`, `7213`) are still untested, as is
       the IR blaster and remote finder, which need NVIDIA's own app.
   - ~~**Complete the setup wizard for real.**~~ *Done 8 October.* On a
     genuine first boot after `cmd recovery wipe ext4`, the accessory step
     paired the SHIELD remote by itself in 42 seconds and advanced, with no
     key pressed. The wizard set `tv_user_setup_complete` itself and is not
     left disabled. It was never inherently captive; it was captive because
     there was no radio. Full detail and the recovery procedure are in
     `CLAUDE.md`. Two things that came out of it:
     - **A factory reset turns adb off** (`adb_enabled` is in `/data`). The
       serial console is the way back: `/dev/ttyUSB0`, uid 2000, no login,
       `settings put global adb_enabled 1`, then accept the RSA prompt on the
       TV with the HID injector.
     - **Our Settings.Secure defaults survive a wipe**, because they are code
       defaults rather than stored values: the Netflix key still launched
       Kodi on the freshly reset device with `jetsontv_button4_package` null.
   - **The Xbox button as Home.** `Vendor_045e_Product_0b13.kl` maps it to
     `BUTTON_MODE`, the keycode our `GamepadKeyHandler` intercepts, so the
     Settings toggle ought to work for this pad too. Needs one deliberate
     press to confirm.
   - **Rumble over BLE.** Unproven, and `bta_hh_co` logs
     `Invalid event from internal uhid-dev: 115` repeatedly, which is likely
     the output report. See `docs/wireless.md`.
3. ~~**Verify an RTL8822CE end to end.**~~ *Closed 5 December: Wi-Fi and
   Bluetooth both work from a cold boot.* The second verified card, and the
   interesting one for cost: ~$8-12, M.2 2230 Key E, sold everywhere. Joined a WPA2 network
   on 5 GHz at 867 Mbit/s, `VALIDATED`, 573-584 Mbit/s down; Bluetooth
   adapter `ON`, the bench SHIELD remote's October BLE bond reconnected
   through the new radio with no re-pairing, and after being forgotten it
   paired fresh over BLE in 2.8 s. A second module, AzureWave's
   (`1a3b:3751`, Bluetooth `13d3:3549`), came up on its first boot with the
   fixes in place and measured within a few per cent. Everything is in
   `docs/wireless.md`, "RTL8822CE".

   As fitted it did nothing, for reasons this entry had mostly wrong. The
   branch still lacked the Cypress unload (defect 4 again); the driver will
   not probe without `/vendor/firmware/rtl8822_setting.bin`, which nothing
   installed; and the Bluetooth half belongs to `rtk_btusb`, which `btusb`
   deliberately leaves it to and nothing loaded. **No linux-firmware pin was
   needed**: all three files were already unpacked by `extract` from L4T, and
   tegra-common already had the makefile. Two more fixes after that: scans no
   longer stall the connection for four seconds (`backop_flags_sta`), and
   **turning Wi-Fi off and on no longer kills transmit** — the driver's
   inactive power save left the card reading unmapped buffers (an SMMU
   fault), so the loader now passes `rtw_ips_mode=0`. That one was found on
   the second module; the first was only ever checked for "connected".

   The changes are in two forks: `wifi_loader.sh` and `init.comms.rc` in
   `device/nvidia/tegra-common`, one `inherit-product` in porg's `device.mk`.
   Still open underneath it:
   - ~~**A fresh pairing through it.**~~ *Done 5 December:* forgotten,
     Back + Home, Pair accessory, bonded over LE in 2.8 s and driving the UI.
     The setup wizard itself has not been run with this card; it uses the
     same activity in no-input mode.
   - **Upload is CPU-bound**, 64-200 Mbit/s against ~580 down: the driver's
     transmit path pins one core. Fine for a receiver; would matter for
     anything that sends.
   - **Real suspend/resume is untested.** The screen went off and on; the SoC
     never suspended.
   - **Licence for the three files.** They are L4T files under the NVIDIA
     Driver License Agreement, the same terms as the L4T blobs the image
     already carries. Clause 1(d) permits redistribution with an OSI-licensed
     OS if the binaries are unmodified and "this Agreement is provided to each
     SOFTWARE recipient". `docs/source-release.md` does not cover that for
     any L4T blob yet; this adds three more to the same question.
   - **The Intel branch was refactored but not re-run.** Same four `rmmod`s,
     now in `unload_cypress_stack()`; confirm on the next 8265 boot.

34. **Killer 1535 (Qualcomm QCA6174A).** *Verified 5 December.* Wi-Fi and
   Bluetooth come up from a cold boot with nothing done by hand: it joined
   the bench router on 5 GHz at 867 Mbit/s with PMF on, `VALIDATED`, 506-539
   Mbit/s down and about 60 up per stream, passed traffic after Wi-Fi was
   turned off and on three times, and Bluetooth reached `ON` with no crashes
   on both boots of the final build, one of them cold. Everything is in
   `docs/wireless.md`, "Killer 1535".

   It was the first card to need kernel source changes, not just
   configuration. The kernel had no `ath10k` and would not build it under
   GCC 9 until a struct in `htt.h` was marked aligned; the driver as forked
   could not ask for `firmware-6.bin`, and the `firmware-4.bin` it did take
   lacks management frame protection, which cut downloads to an eighth and
   uploads to half on any network using PMF; the loader
   matched on vendor alone and so found the Nano's own Realtek Ethernet
   instead of the card; and Android's Bluetooth stack crash-looped on the
   controller's reply to a vendor command, so vendor capabilities are off
   for this card only.

   The changes are in four places: the kernel fork (`ath10k` on, the
   `htt.h` build fix, and upstream's firmware API 6 request backported),
   tegra-common (`wifi_loader.sh`, `init.comms.rc`), porg (one property and
   the sepolicy to set it), and this repo (eight pinned files in
   `firmware.json`). Still open underneath it:
   - **Networks that require PMF are untested** — WPA3 (SAE), OWE, or WPA2
     with PMF set to required. They should work now that the firmware has
     MFP and PMF runs at full speed on the bench router, but none has been
     tried. WPA3 can be tried on the bench: the router's transition mode
     accepts SAE, so add the network as WPA3-Personal. The other two need
     another access point.
   - **Bluetooth vendor capabilities, narrower switch.**
     `bluetooth.le.disable_apcf_extended_features=1` with vendor
     capabilities on also fixes the crash, and would enable hardware scan
     filters, batch scan, 16 advertisers and energy reporting. Of those, only
     APCF's "set filtering parameters" and energy info have been seen
     answered correctly; APCF's enable and filter-content sub-commands,
     multi-advertising, batch scan and extended scan parameters are
     unverified on this firmware, and a bad reply to any of them would abort
     the stack while an app used it. Switch only after exercising all of
     them with an HCI snoop (`docs/wireless.md`, "Killer 1535", fix 4).
   - **The loader's new PCI class filter has only run with this card
     fitted.** The RTL8822CE and the 8265 are network controllers too
     (`0x0280`) and should pass it unchanged; confirm on their next boots.
   - **Upload is about 60 Mbit/s per stream** and 100-136 in total with
     four streams, with no core saturated. The cause is not isolated;
     `docs/wireless.md` names two candidates. Fine for a receiver.
   - **A fresh BLE pairing through it.** The bench SHIELD remote's existing
     bond reconnected through this radio with no re-pairing; forgetting it
     and pairing again has not been tried on this card. With vendor
     capabilities off, that discovery path is the one most worth checking.
   - **Real suspend/resume is untested**, as on the RTL8822CE: the screen
     went off and on, the SoC never suspended. Nor has the setup wizard run
     with this card.

4. **Bluetooth audio and controllers on real hardware.** The Audio output tile
   is verified against a virtual A2DP speaker only
   (`docs/emulator-bluetooth.md`). Controllers matter for game streaming, below.
~~5. **The Bluetooth crash loop at boot.**~~ *Closed 18 October by the radio,
   as the item predicted.* With an Intel 8265 fitted and a controller
   answering, there is no loop: **10 h 33 m uptime with zero tombstones and
   zero Bluetooth dropbox entries**, Bluetooth `state: ON` throughout. The
   660 KB-per-abort write cost in `docs/emmc-writes.md` therefore applies only
   to a box with no radio.

   The open half of the question — what a radio-less box *should* do — is moot
   for the supported configuration, which needs a radio anyway: the setup
   wizard's accessory step wants a BLE remote. If anyone builds one without,
   the answer is to set `config.disable_bluetooth` in the product makefile
   rather than let the stack crash-loop.

6. **Miracast sink**, for Windows and Android senders. It needs Wi-Fi
   Direct; the 8265 advertises a `P2P-device` interface, so this is now
   startable. See `docs/streaming-targets.md`.

## Waiting on Apple hardware

7. **AirPlay — mostly closed, 10 October.** An iPhone 13 Pro Max paired,
   played audio and mirrored: all three `pair-setup-pin` steps, a returning
   device let through without a code, metadata and a progress bar on the TV,
   RMS 0.17 measured on HDMI, FairPlay passed, and
   `OMX.Nvidia.h264.decode` with the picture letterboxed and legible.
   `docs/airplay.md`, "Verified with a real sender".

   It needed a fix first: PIN pairing was impossible for any client, because
   upstream demanded a 64-byte SRP proof where the configured SHA-1 produces
   20. Ours is `external/uxplay` `c4e3844`, and unlike upstream's it also
   closes the heap over-read that upstream master still has. **Worth
   sending** — see `patches/README.md`.

   Left over, cheap to do with the phone in hand:
   - ~~**The now-playing panel drops one element per session.**~~ *Fixed and
     verified 10 October.* Three partial-DAAP defects, all presenting as one
     symptom; `docs/airplay.md`, "Partial DAAP updates". Left over from it:
     a track with genuinely no artwork keeps the previous track's cover,
     because `image/none` is ignored rather than clearing. Not observed in
     use, and fixing it risks a flicker, so it is recorded rather than done.
   - ~~A wrong code being refused~~ *done 10 October: refused at
     `client proof not validated`, nothing entered the register.* But **a
     mistyped code cannot be retried** -- the PIN is spent at step 1, before
     the proof is compared, and the screen is torn down by
     `onConnectionsClosed`. A three-attempt budget was designed and
     **rejected in review**: enforced at step 1 it would allow 12 guesses per
     code, worse than today. **Fixed and verified 12 October** with the budget
     enforced at step 2 behind a generation number: two wrong codes then the
     right one, on the same code. `docs/airplay.md`, "The PIN gate". **The whole PIN matrix is now
     covered** (14 October): code shown, wrong code refused, retry works,
     budget exhausts, spent code retired, fresh code differs, returning device
     skips the code, forget works. The budget is 4 because a sender holding a
     stale password spends one by itself.
   - **Decide what the PIN is for.** `pair-pin-start` is unauthenticated and
     unthrottled and the code is 4 digits, so a LAN attacker needs a mean
     9,361 guesses -- minutes, not hours, at any plausible rate. No retry fix
     changes that. Either throttle and lengthen, or accept it for a home LAN
     and say so in the notices.
   - `FORGET_DEVICES` making a device ask again; `FORGET_DEVICES` making a device ask again;
     `persist.jetsontv.airplay.pin off`.
   - Rotation, lip sync, volume, pause/skip, Back ending the session.
   - ~~A **Mac**, mirror and extend.~~ *Done 10 and 14 October:* MacBookPro18,2 paired with its
     own code, 1920x1080 native, no errors; two devices in the register with
     distinct keys. Extend mode gives a real second desktop at the same 1920x1080, and
     re-creates the decoder three times across the mode switch. Still untried:
     Mac audio output (`Sound > output`), which should give AAC-LC -- the one
     codec of the three not yet seen.

## Documentation accuracy (new, 18 October)

28. **Audit the repo for hardware claims that are no longer true.** Found by
    the project owner reading the README: it said the **only** supported
    wireless card is a BCM4356 and that the Intel AC8265 is unsupported —
    exactly backwards. The 8265 is the card that works and the one every Nano
    vendor sells; the BCM4356 has never been fitted to this board at all.
    `docs/jetson-nano-hardware-plan.md` carried the same conclusion, quoting
    LineageOS maintainers from 2023-24 who were right about a stock build.

    Both are corrected (README rewritten, hardware plan marked superseded with
    its research kept). **What is not done is the sweep**: if those two were
    wrong for six weeks on a public repo, others may be. The pattern to look
    for is a confident claim inherited from upstream or from an early session
    that a later finding quietly overturned — the same shape as the VP9 and
    MPEG-2 codec table in CLAUDE.md (RAIL 13), which called both codecs broken
    from September until 18 October.

    Worth checking specifically: `docs/streaming-targets.md`,
    `docs/prebuilt-apps.md`, the "Key findings" and "Hard blockers" sections of
    `CLAUDE.md`, and anything in `docs/` written before a bring-up that has
    since succeeded. This matters more now that the repo is public and tagged:
    a reader buys hardware on these claims.

## Waiting on other hardware

8. **HDMI audio beyond stereo.** Multichannel LPCM and Dolby/DTS passthrough
   need an AVR or soundbar. The MS2109 captures 2-channel LPCM only.
9. **HDR output.** Needs an HDR television. The capture device's EDID offers
   no HDR, so the bench cannot say. Matters for Kodi/Plex and game streaming.
10. **HDMI-CEC** with a real television. The CEC HAL is running; nothing has
    been checked: TV remote passthrough, and power on and off with the TV.
11. **The remote's Settings button.** The framework consumes
    `KEYCODE_SETTINGS` (`PhoneWindowManager`, `config_settingsKeyBehavior` =
    0 opens Settings), so the launcher's handler for it (Catapult/0001) never
    runs. The keyboard Menu key does open the panel. Fixable with a config
    overlay; confirm the behaviour with a real remote first.
12. **A developer module (P3448-0000, microSD).** Only a production eMMC
    module has been flashed and booted.

## Can be done on the bench now

~~13. **VP9 and MPEG-2 decode** with Surface output.~~ *Closed 18 October,
    and both codecs work.* `decodetest` grew a `-s` flag that decodes to a
    Surface supplied by `AImageReader` — a real `ANativeWindow` with no
    display, whose frames are acquired back, so a count under `-s` is evidence
    pictures were produced rather than merely that input was accepted.

    **The theory it was built to test was wrong, which is the finding.**
    Neither component needs a Surface. Both decode in both modes, on real
    content of their own format:

    | codec | clip | result |
    | --- | --- | --- |
    | VP9 | `bear-vp9.webm` 320x240 | 83 frames, 712 fps |
    | VP9 | 854x480 | 25 frames, 257 fps |
    | MPEG-2 | 720x576 PAL program stream | 143 frames, 110 fps |
    | H.264 (control) | 320x240 | 300 frames, 671 fps |

    So the September `ERROR(0x80001020)` with zero frames was **clip-specific**
    — almost certainly the wrong bitstream forced through a component by name
    — and CLAUDE.md's codec table, which had called both of them broken since
    September, is corrected. The general lesson is in it too: when a decoder
    reports that error with zero frames, suspect the clip before the codec.

    The MPEG-2 clip came from `samples.ffmpeg.org/MPEG2/mm-short.mpg`
    (2,048,000 bytes, sha256 8d71f453…), verified as a genuine MPEG-2 program
    stream before use — `000001ba` pack header, five sequence headers. Nothing
    in the tree had one and thebe has no ffmpeg to make one.

~~14. **A virtual BLE remote** on the emulator (Bumble and Rootcanal).~~
    *Closed 18 October as superseded, not done.* Its purpose was to answer
    whether BLE pairing works on ARM64 Tegra without a radio fitted. Real
    hardware answered that on 8 October: an Xbox Wireless Controller and a
    2019 SHIELD remote both bonded over HID-over-GATT on an Intel 8265, and
    `hid-jarvis-remote` drives all sixteen keys of the remote's layout. The
    rig would re-answer a settled question. The emulator Bluetooth harness
    itself still exists and is still useful for audio routing — see
    `docs/emulator-bluetooth.md`.

~~15. **UxPlay hardening pass.**~~ *Done 18 October.* Both remaining findings
    fixed in the fork. The HEVC parameter-set sizes were read off the wire into
    a **signed** short, so anything from 0x8000 up went negative and walked the
    parse pointer backwards, with nothing bounding it against the end of the
    payload; they are unsigned now and every advance is checked.
    `X-Apple-Session-ID`'s allocation was covered by `assert()`, which is a
    no-op because `-DNDEBUG` is a Soong global, so a failed `calloc` fell
    through to a NULL `memcpy` on an attacker-supplied, unbounded header; it
    answers 500 now.

~~16. **Pairing controls on the TV.**~~ Done 1 October: the Streaming tile
    turns the code on and off and lists and forgets paired devices. See
    `docs/airplay.md`, "Pairing with a PIN".
~~17. **Shairport leftovers** in the porg fork.~~ *Done 18 October, and only
    part of it was actually dead.* The `shairport` domain, `shairport_exec`
    type and the binary's `file_contexts` labels are gone — that binary has not
    been built since 30 September. But `shairport_prop` was **not** a leftover:
    it is the label that makes every `persist.jetsontv.airplay.*` setting
    writable, including the pin, open-audio and legacy-service controls.
    Removing it with the rest would have silently broken all of them; it is
    renamed `airplay_prop`. Uid 7500 is kept deliberately — a device flashed
    before September may still own files as 7500, and dropping a uid underneath
    existing files misbehaves only on upgrade.

18. **eMMC write reduction.** See `docs/emmc-writes.md`.
18a. **Write barriers on /data**, for routine power pulls. *Shelved 30
    September.* Measured cost: about 1-1.5 ms per fsync. The plan: porg ships
    its own fstab with `barrier=1`, drops `noauto_da_alloc`, and checks
    `/cache` at boot. First, a relay-controller power-pull test to see whether
    this eMMC ever corrupts with barriers off, or only loses its last writes.
    Barriers do not help asynchronous saves such as `SharedPreferences.apply()`,
    which the AirPlay paired-devices list uses. See `docs/emmc-writes.md`,
    "Power loss".
18b. **Source release, before any image is published.** Every image carries
    copyleft code: the kernel, about two dozen AOSP userspace projects, our
    AirPlay stack and the four third-party apps. Each release needs its
    pinned manifest, a source bundle published beside the image, and a
    pointer to it in the device's notices. See `docs/source-release.md`.

    **Two of the three are done, 18 October.** `releases/jetsontv-0.1.0.xml`
    pins all 1177 projects to exact SHAs, every fork is tagged `v0.1.0`, and
    all twelve of our pinned repos were verified fetchable from GitHub, so
    the manifest reproduces rather than merely describing. The pointer is on
    the device too: Settings > About > About JetsonTV carries the source URL
    and the licence statement, and the image's own notices now credit every
    licence of the modules the build knows about. Not the copied firmware:
    that is listed under Apache-2.0, see 18e.

    **The bundle script landed 18 October**: `scripts/source-bundle.sh` reads
    a pinned manifest and archives every copyleft project **at the commit the
    manifest names**, adds this repo (GPL-3 counts the scripts that build and
    install the work), writes a `MANIFEST.txt` recording what is included and
    at which commit, and refuses to call an incomplete bundle complete — a
    missing project is a non-zero exit, not a warning.

    Proven on 0.1.0: **36 projects, 0 skipped, 429 MB compressed**, with
    `external/uxplay` present at its pinned commit. The project list is the
    one `compliance_listshare` produced over a real build, kept deliberately
    broader than the strict minimum — angle, icu and freetype are flagged only
    for a few files or a dual licence Android takes the permissive half of,
    and including them costs a few hundred megabytes and removes the argument.

    **So 18b is now a publishing step, not an engineering one.** Manifest,
    device pointer and bundle all exist. What remains is attaching the bundle
    to a GitHub Release beside an image, which cannot happen until there is an
    image to publish (RAIL 22).
18c. **Kodi's eMMC writes, once it has a real library:** thumbnails and its
    SQLite databases. Use `scripts/emmc-*`. Also HEVC playback in Kodi, which
    needs a clip made somewhere with an HEVC encoder.
~~18d. **The box calls itself "SHIELD Android TV".**~~ Done 30 September: it
    is JetsonTV, for the device name, Bluetooth and AirPlay. See
    `docs/branding.md`.
18e. **Firmware licences, before any image is published.** Found 5 December
    while adding the Killer 1535; `docs/source-release.md`, "Wireless
    firmware", has the detail.
    - ~~**The eCos source in Qualcomm's `firmware-4.bin`.**~~ *Settled 5
      December, the same day:* the image ships `firmware-6.bin` instead, whose
      notice has no eCos entries, after the kernel fork backported the API 6
      request (item 34). Do not bring `firmware-4.bin` back without solving
      this: its notice lists `cmnos_printf.c` and `cmnos_sscanf.c` under a
      licence that requires their source with the binary.
    - **The licence screen credits copied firmware to Apache-2.0.** The
      owner's call. Intel's,
      Qualcomm's and NVIDIA's blobs all reach `/vendor/etc/NOTICE.xml.gz`
      through `PRODUCT_COPY_FILES`, which carries no licence metadata, so
      they inherit the platform's Apache text. The real licence files are on
      the device in `/vendor/firmware`; the screen does not show them. A fix
      would generate licence modules for the pinned files from
      `firmware.json`.
~~19. **Housekeeping.**~~ *Closed 18 October.* `/dlcache` is primed: **12 GB
    across sixteen sources** — the four SHIELD OTAs, the L4T trees for
    t186/t194/t210/t234, NVIDIA's licensed TLK binaries, and the stock
    images — so a tree wipe or a `repo sync` no longer costs that download
    again, which is the whole reason the cache lives outside the tree.

    Verified after the run that the forks survived: `external/uxplay` is still
    at our commit, not LineageOS's. That is the one genuinely dangerous
    failure here — a sync putting the forks back on upstream produces an image
    missing our work with no error — and it is what `local-manifest.sh
    --check` exists to catch.

    *`patches/README.md` was brought up to date 3 October: every entry now
    carries a status, the DocumentsUI, atv, UxPlay and libplist changes are
    exported, and the Shairport-era porg entries are marked superseded.*
19a. **Send the upstreamable changes.** Nothing has been offered to anyone
    yet. Every one of these is exported and written up in
    `patches/README.md`; the subsection below is the shortlist and what to
    say when sending each. Taken 4 October from an inventory of all 12 forks.

### What is ready to send, and to whom

Of 26 changes across 12 forks, these stand on their own — they fix something
general and carry nothing specific to this box. The rest depend on our AirPlay
receiver, our key handler, or porg policy, and are ours to keep.

**To AOSP, and to LineageOS**

- **`DocumentsUI/0001` — a d-pad can reach the file list.** The strongest
  candidate here. Directional focus does not cross from the picker's header
  into its file list, and the Tab key that would is on no remote or game
  controller, so on a television the files cannot be reached at all. It fixes
  the picker for *any* d-pad device; Android TV is simply the case nobody
  tests. Say that focus still starts on the header button when one is shown,
  which one press now leaves — before, it could not be left.

**To LineageOS**

- **`Catapult/0009` — one tile per app.** An app with separate TV and phone
  launchers appeared twice. Apps with only a phone launcher are unaffected.
- **`Catapult/0010` — show the wallpaper on the home screen.** The launcher
  painted a flat colour over whatever wallpaper was set. A stock build would
  show LineageOS's own default.
- **`TvSettings/0002` — a row for the screen saver's own settings.** A screen
  saver with anything to configure is configurable exactly once, at the moment
  it is first chosen, because `onPreferenceChange` only fires on a *change*.
- **`tegra-common/0001`, the path half only.** Loading modules from
  `/vendor/lib/modules` is unambiguous. **Do not send the Realtek half**: no
  radio has ever run it. Split the commit before offering it.
- **`kernel/0003` — build mac80211 and iwlwifi.** The only one of the wireless
  patches that is tested on hardware and needs no splitting.
- **`tegra-common/0002` — wifi_loader never ran its own code.** The headline
  is that `perform_enumeration()` and `load_modules()` are defined and neither
  is called, on any board, so this path has demonstrably never executed. Split
  off the Intel branch and the Cypress unload; the latter is a workaround for
  a bug in `foster/initfiles/lkm_loader_target.sh` and should go as a report
  instead. `porg/0007` goes with it, and belongs in
  `device/nvidia/sepolicy` rather than porg.

**To UxPlay** (<https://github.com/FDH2/UxPlay>) — the most useful thing here
to anyone else, and nothing to do with Android:

- **`uxplay/0003` — bound the fp-setup mode and the SETUP ekey/eiv sizes.**
  A sender chose both and neither was checked, so any device on the same
  network could walk a mode off the end of a table or overrun the buffers the
  key material is copied into. **No pairing needed to reach it.**
- **`uxplay/0004` — make PIN pairing required, not merely offered.** A client
  could skip pair-verify and stream anyway, and one that asked to pair without
  requesting a code was handed "0000".
- **`uxplay/0002` — bound the ALAC decoder against crafted frames.** Any LAN
  device could overrun the heap. The same decoder came from Shairport and
  exists in other projects, so report it there too.

Say plainly in all three that **no real Apple sender has met this build**: the
fixes are compiled, running and fuzzed, but not demonstrated against the
hardware they defend against.

**Not a patch, a question** — `atv/0001`. An Android TV product cannot add its
own device key handler without editing `device/lineage/atv`, because
`config_deviceKeyHandlerLibs` and `config_deviceKeyHandlerClasses` are one
resource each: an overlay replaces them rather than extending them, and a
product overlay listed *after* that file still loses. Worth asking LineageOS
whether products are meant to append, rather than sending our one-line entry.

**Android plumbing, offer but do not push**: `uxplay/0001`, `uxplay/0005` and
both libplist patches build these libraries with Soong and host UxPlay's
protocol library over JNI. Useful to anyone putting UxPlay on Android, of no
use to a desktop build. `uxplay/0006` and `libplist/0002` only declare licences
for Android's notice system.

## Unauthenticated reachability (new, 14 October)

Found while reviewing the PIN gate, not by looking for them. Both predate
anything we changed and both are reachable from any device on the LAN with
the PIN on, because `pin_gate` only covers `fp-setup` and `SETUP`.

~~24. **An unpaired device can crash the receiver with one request.**~~
    *Done 18 October.* `raop_init` copied the embedder's callback struct
    verbatim, so the six AirPlay-video callbacks the Android embedder does not
    assign stayed NULL while `lib/http_handlers.h` called them from seven
    unguarded sites. Fixed with no-op defaults in `raop_init` rather than
    seven null checks: a check has to be remembered at every future call site,
    a default cannot be forgotten. The second half is fixed too — the gate
    meant to keep non-HLS builds out of those handlers read
    `!cseq && !raop->hls_support && !ble`, so any request carrying a `CSeq`
    header, which is every RTSP request, walked straight past it. The video
    URLs are now refused outright when `hls_support` is off, independently of
    `CSeq`. Two defences, not one.

~~25. **An unpaired device can drop the owner's live session.**~~
    *Narrowed 18 October; the residual is stated rather than closed.* `nohold`
    let **any** `CSeq`-bearing request from anyone evict the live session — a
    bare `OPTIONS` from a stranger ended whatever the owner was watching.
    Eviction now happens only on a request that actually begins a session:
    `ANNOUNCE`, `SETUP`, or a pairing/fp-setup `POST`. Every real sender opens
    with one of those; a prober does not.

    **What is not fixed, and cannot be at that point in the flow:** a
    determined device on the LAN can still displace the current session by
    sending a genuine pairing request. The eviction happens on first contact,
    before any authentication could have occurred, so "make it pair first" is
    not expressible there. Closing it properly would mean deferring the
    eviction until the new sender passes `pin_gate` at SETUP, which is a
    larger change to the connection-slot logic. The bound is unchanged:
    someone already on your network.

    The smaller siblings are unchanged and still true: `GET_PARAMETER` returns
    the current volume to anyone, and `FLUSH`/`TEARDOWN` are ungated
    per-connection no-ops.

## macOS Apple Music audio (new, 15 October)

26. **Done, 18 October. Mirroring, system audio and Apple Music all work at
    once.** No `legacyonly`, no sidecar. Full account in `docs/airplay.md`,
    "macOS audio: two paths, and both work now".

    The finding that resolved it: **macOS has two audio paths, not one.**
    Only Apple Music's own menu uses classic RAOP (FairPlay `0x02`, needs the
    RSA key). `Sound > Output` is an ordinary AirPlay 2 client on `0x03` and
    needs none of the classic machinery. An earlier note here said all macOS
    audio was classic; that was drawn from one test where both failed the same
    way, before `et`/`ek` were touched.

    | path | protocol | served by |
    | --- | --- | --- |
    | Apple Music menu | classic RAOP | `JetsonTV (Audio)` |
    | `Sound > Output` | AirPlay 2 | `JetsonTV` |
    | mirroring | AirPlay 2 | `JetsonTV` |

    Apple Music needed a second `_raop._tcp` advertised as a legacy device
    (`dnssd_register_legacy()`), because a sender that sees an AirPlay 2
    service will not offer RSA. Both services share the RTSP port, so the PIN
    gate, now-playing panel and renderers are the same for either.

    Measured, not judged by ear: L/R non-zero ratio 1.000 and lag-1
    autocorrelation 0.962 / 0.995 on the two audio paths, 0 silent windows in
    119 on both, mirroring clean at 1920x1080 through `OMX.Nvidia.h264.decode`.

    **A bench harness came out of this.**
    `./scripts/airplay/classic-selftest.sh` streams a 440 Hz tone through the
    whole classic path with no Apple device and no LAN, and checks it by
    frequency off the HDMI capture. It covers ANNOUNCE, the SDP parse, the
    unencrypted branch, the Transport SETUP, RECORD, the RTP loop and the L16
    render path; it does not cover the RSA unwrap, Apple-Challenge or ALAC,
    which need a real sender.

    **Still untested:** iPhone audio over AirPlay 2. It uses the same
    `_raop._tcp` record that `et` and `ek` were changed in, so it is the last
    untested regression from this work.

    **Known and not a defect:** system audio cannot connect to
    `JetsonTV (Audio)` -- it will not speak classic RAOP. It does not need to.

## Naming and attribution (new, 17 October)

27. **Done, 18 October. The fork is BearPortExpress, licensed
    GPL-3.0-or-later, with attribution in place.**

    The fork's README now leads with the name, the credits and the licence,
    and upstream's README is preserved unaltered below it rather than
    replaced. JetsonTV's own README and `docs/airplay.md` carry a short
    version with links.

    Credited: **UxPlay** (fduncanh), forked from; **shairport-sync** (Mike
    Brady), not forked but the reference the whole classic RAOP path was
    written from; **shairplay** (Juho Vähä-Herttua), the LGPL core most of
    `lib/` descends from; **David Hammerton** (ALAC) and **Tom Cocagne**
    (SRP).

    **The licence survey corrected what this item originally said.** It had
    UxPlay as GPLv3 and shairport-sync as MIT and stopped there, missing the
    LGPL-2.1 shairplay lineage inside UxPlay itself. Actual counts across
    `lib/` and `android/`: 44 files LGPL-2.1-or-later, 4 MIT (`srp`, `alac`),
    2 GPL (`crypto`). LGPL-2.1+ and MIT are both GPL-3 compatible, so
    GPL-3.0-or-later as the most restrictive is correct — but the reasoning
    now matches the tree.

    **The obligation, which is the easy thing to get wrong:** relicensing the
    whole does not relicense the parts. Every file keeps the copyright and
    permission text it arrived with. `libplist` is linked, not merged, and
    keeps its own LGPL-2.1 terms.

    **Not a licence question:** `lib/airport_key.h` is Apple's AirPort Express
    private key, covered by none of the above, included on the owner's
    explicit decision. `lib/rsakey.c` carries the reasoning. It is still
    gated on RAIL 18b in the sense that publishing an image is what triggers
    any source obligation at all.

## Distribution (new, 13 October)

Both of these turn a bench procedure into something a stranger can run, and
both are gated on **18b**: publishing an image is distribution, which is what
triggers the source obligations. Do not put a release anywhere public before
that is in place.

22. **One file per release.** Today an install is two artifacts and five
    manual steps (`CLAUDE.md`, "Flashing porg, end to end"):
    `p3450_flash_package.txz` (22 MB, tegraflash writes bootloader and
    recovery) and `lineage-22.2-<date>-UNOFFICIAL-porg.zip` (~979 MB,
    sideloaded from recovery). The goal is a single
    `JetsonTV-<date>-<n>.bin` a user downloads and hands to the flasher.

    Prerequisites, because today both artifacts need hand-fixing every time
    and a release process cannot:
    - **`m p3450_flash_package` is not re-runnable.** The signing step does
      `mv $OUT/signed $OUT/signed_boot`, which moves *into* the destination
      once it exists, and packaging ends with `cd $(dir $@); tar -cJf $@ *`,
      which tars the archive into itself on a second run. Fix the rules, or
      wrap them in a script that cleans first; do not keep doing it by hand.
    - **The version files are built wrong.** The recipe uses
      `$(TOYBOX_HOST) cksum` and AOSP's toybox has no `cksum`; the failure is
      swallowed because it sits in a pipeline whose status comes from `awk`.
      `emmc_bootblob_ver.txt` and `qspi_bootblob_ver.txt` are flashed into
      VER/VER_b, so the missing `BYTES:/CRC32:` line has to be appended.

    What the container needs to carry: both payloads, the device
    (`porg`) and a build id, per-payload checksums, the minimum bootloader or
    partition expectations if any, and a pointer to the matching source
    bundle for 18b. Prefer something self-describing and boring — a tar with
    a manifest, or a short header plus concatenated payloads — over a bespoke
    format. Sign it, or at least publish checksums beside it.

23. **JetsonTV Flasher.** A Linux desktop application that takes a `.bin` and
    walks a user through flashing a Nano, starting from recovery mode. **Its
    own repository**, not a directory in this one.

    The steps it has to own, with the traps already known from this bench:
    - **Getting into recovery.** The module needs FC_REC pulled to GND at
      power-on — a jumper on the carrier for a normal user, the recovery
      relay on this bench. The app should detect `0955:7f21` and, until it
      sees it, show how to get there rather than failing.
    - **Running tegraflash.** `flash.sh` exits unless `EUID` is 0 and needs
      `xxd` and `fdtput`. A desktop app therefore needs a privilege story:
      ship a udev rule for the RCM device and drop root, or use pkexec. Decide
      early; it shapes the packaging.
    - **The second stage.** Reboot to recovery, **format cache and data
      first** — CAC is flashed with no filesystem, so recovery cannot stage an
      install and `adb sideload` ends instantly with `Total xfer: 0.00x` and
      `Can't mount /cache/recovery/last_install` — then sideload the zip.
    - **adb in recovery is `unauthorized`** and there is no way to accept the
      prompt, so use `adb reboot sideload-auto-reboot` rather than planning to
      `adb reboot` back out.
    - **Only one adb server may hold the device.** A host adb server and a
      containerised one fight for the USB claim and the device appears in
      neither. The app should detect and say so, not hang.

    **Check the redistribution terms before bundling anything.** The flasher
    would carry NVIDIA's tegraflash from the L4T BSP, which is licensed
    separately from everything else here. If it cannot be redistributed, the
    app has to fetch it on first run instead, which changes its design. Settle
    this before building much.

## Enclosure (new, 29 November)

**Its own repository**, `jetsontv-enclosure`, beside this one and not yet
published; not a directory in this one. It holds a two-part printed case for
the **A02** developer-kit carrier, modelled in SolidCraft: a SHIELD-style
faceted shell over a base that carries the board and the rear I/O panel. That
repository's `README.md` has the geometry, where each number came from, and
how to print and assemble it. The case has been checked in CAD against a block
model of the board and **has never been printed**. A review of it on
29 November found one weak point and some tight fits, and the design was
revised for them on 1 December (item 33, closed below). The items stay on
this list because it is the one list for the whole project.

29. **Print it and fit a board.** *Waiting on a print.* In this order, so
    that each step is done before a dearer one that depends on it:
    - Before printing anything, three readings off a real board, and the
      look at its underside in 30:
      - Put a card in a developer module, push it in until it latches, and
        measure how far it stands out past the module's front edge. The
        shell's front wall is 3.0 mm from that edge. The mock-up now has a
        card standing 2.5 mm out, which leaves 0.5 mm, but the 2.5 mm is an
        estimate; NVIDIA's drawing only shows at least 1.3 mm. If the card
        stands out more than about 2 mm, cut a pocket in the inside of the
        front wall before printing the shell. One 15 mm wide, 5 mm tall and
        1.2 mm deep (X −4.4 to 10.6, Z 12.2 to 17.2) was tried in CAD: it
        leaves 1.2 mm of wall and needs no support.
      - Measure the height of the DC jack above the board. The CAD model has
        11.0 mm, read off NVIDIA's drawing to ±0.25 mm, and the insert rib
        in the shell passes over it at 11.8 mm.
      - Look at the board's two rear corners, within 8 mm of the side edge
        and 22 mm of the rear edge. The shell's two insert ribs come down
        there, to 11.8 mm above the board on the DC-jack side and 5.9 mm on
        the micro-USB side; they end up within 18 mm of the rear edge, and
        the shell is lowered up to 4 mm forward of that. On the B01 layout
        and in NVIDIA's top view of the A02 only the DC jack, the micro-USB
        connector and chip-size parts are there. Nothing else should reach
        that height.
    - The rear 6 mm of the base on its own, cut in the slicer: every
      connector sits in its window. The windows have 0.32 to 0.40 mm a side
      and 0.8 to 0.9 mm above. The last review's idea for this piece once it
      has served: break it on purpose, to see what the strips stand across
      their layers on this printer and filament.
    - Before printing the whole base, decide whether to strengthen its
      DC-jack side first (the last paragraph of 33). Then the base alone,
      with the fan already screwed to the heatsink (the README's Assembly,
      step 3): the board tilts in ports first, the four holes line up, and
      every connector sits in its window without rubbing.
    - A plug seats fully in every port. Micro-USB and HDMI are the ones to
      watch: micro-USB overhangs the board edge least and relies on a relief
      pocket, and HDMI overhangs most.
    - Before printing the shell, decide whether the rim's chamfer goes round
      the two sides (33) and whether it gets any of the openings that were
      left out (31). Then the shell drops on 2 to 4 mm forward and slides
      home, the front latch catches, the rear panel lies flat against the
      two insert ribs, and the two rear screws start without forcing. If it
      stops about 1.5 mm short of home, the latch ribs are catching on the
      tops of their windows. Then try the DC plug and the micro-USB plug
      again: a screw head now stands 1.7 mm proud just above each, and both
      plugs have to be straight ones.
    - The fan and its screw heads clear the roof. The CAD model says 3.6 mm
      over the frame and 1.1 mm over a 2.5 mm head.
    - Temperature under load with the shell on, against the open bench.
      Nothing about the airflow has been measured or simulated.
    - Last, because it can crack the rear panel: with the shell screwed on,
      pull each plug with a luggage scale while holding the case by its shell
      alone, at 5 N, then 10 (about 0.5 and 1 kg), and at 20 or 30 only on a
      base you can lose. The shell will give a little and should spring back
      when the pull is let go: the models have its DC-jack side 0.2 to
      0.8 mm forward at 10 N on a plug at that end, and it takes 1.5 mm to
      unlatch. The latch should stay caught, the strips between the windows
      should not whiten or crack, and neither insert should creep out of its
      rib. What the plate models expect of the strips depends on what
      printed PETG stands across its layers, and its maker has published two
      figures: 30 ± 5 MPa in its datasheet of 2020 and 18 ± 4 MPa in the
      later one. An even pull brings the strips to the first between 20 and
      30 N and to the second between 13 and 16 N, and a 10 N pull on a plug
      at the DC-jack end already puts the strip beside the jack at 10 to
      20 MPa. The latch lets go, at 1.5 mm of slide, from about 25 N for an
      HDMI plug with the fits as drawn and from about 20 N with a loose lap.
      The same scale on your own cables in a bare board says what the pull
      really is. If the strip beside the micro-USB pocket whitens first, the
      change to try is a pilaster on its outside (X −50.4 to −47.7, Z 5.0 to
      14.9, 2 mm proud of the panel). One of the two models has it, at 35 to
      44 % less stress there for an even pull. It changes the rear face, a
      micro-USB plug with an overmould wider than the pocket would no longer
      seat, and it is not in the design. For the strip beside the DC jack,
      which a plug at that end loads hardest, it does less: 10 to 35 % by
      arithmetic on that model, and little or nothing if the lap is loose.
      The change proposed for that side, and not taken, is the
      DC-jack-side screw further inboard on a wider rib (33).
30. **Look at the underside of an A02 around its four mounting holes.** The
    standoffs meet the board on a 6.0 mm land and widen to 7.6 mm from 0.8 mm
    below it, so anything taller than 0.8 mm has to be 3.8 mm or more from a
    hole centre. Only the B01 layout was available, where nothing is within
    3.87 mm. A photo settles it.
31. **Decide the openings that were left out.** There is no microSD slot and
    no opening for the camera connector or the 40-pin header; the reasons are
    in the enclosure's README. The microSD position is measured from NVIDIA's
    drawing of the module's underside, centre about 47 mm in from the carrier's
    DC-jack-side edge, and assumes an A02 module matches that drawing, so
    measure a developer module before cutting one. With the shell on there is
    also no way to reach the J48 power jumper, the recovery pins on J40 or the
    UART header, and there are no antenna holes for an M.2 Wi-Fi card. Since
    5 December its two antennas have seats inside instead, under the roof,
    for stick-on antennas of up to 40 × 10 mm; no antenna has been fitted.
32. **Give the two front LEDs something to show.** The case has the holders
    and nothing drives them. The 40-pin header's GPIOs go through TXB0108
    level shifters and cannot source LED current, so each needs a transistor,
    or a power LED goes straight on a supply pin. On the software side nothing
    in the image knows about them yet.
33. ~~**Revise the enclosure before printing it.**~~ *Done 1 December, in
    CAD only; the detail is in the enclosure's README.* What the review of
    29 November found, and what was done about each:
    - **The shell could slide forward.** The two rear screws were in the
      panel's top corners. They are now just above the DC jack's window and
      the micro-USB pocket, on ribs in the shell that run from there to the
      roof, and the front latch lets go at 1.5 mm of slide, not 1.0. Two
      independent plate models put the joint at 7 to 12 times its old
      stiffness; the pull at which the strips between the windows reach
      their strength only about doubled. On the 30 MPa that the plastic's
      maker gave in 2020 that covers a light pull and not a stiff HDMI plug;
      on the 18 MPa of its later datasheet a light pull is marginal too. So
      the README still says to hold the base, and the pull test in 29 has
      numbers now. Nothing has been measured.
    - Every window top is 0.8 to 0.9 mm above its connector and on a whole
      0.2 mm layer: DC, HDMI and micro-USB up 0.3, 0.3 and 0.2 mm, USB 0.1,
      Ethernet 0.4.
    - `slash_w` is 2.0 and the inlay should drop in.
    - The rim's front edge has a 0.4 mm chamfer.
    - Mock-up: the module and fan blocks are where NVIDIA's hole positions
      put them, and there is a microSD card, which turns out to be the
      tightest fit between the shell and the board (29, first step).
    - The seam groove starts clear of the corner, with 0.8 mm of roof left
      beside it, and the names and parameter comments agree with the README.

    More went in than the item listed, on the reviewers' advice, and each can
    be undone:
    - The two bosses were not moved but replaced by ribs that run to the
      roof, which adds 4.5 cm³ to the shell.
    - The latch ribs are 0.5 mm longer (the 1.5 mm above).
    - The two latch windows in the base are 0.2 mm taller, so that the bridge
      over each clears its latch rib by 0.5 mm and not 0.3.
    - The screw counterbores are 0.4 mm deep, not 0.8. That leaves 1.6 mm of
      plastic under the heads, which then stand 1.7 mm proud, not 1.3.
    - The micro-USB window and its relief pocket were raised with the others,
      by 0.2 and 0.05 mm.
    - The inlay is cut 61 mm, not 62, and the bill of materials says so. A
      62 mm piece still fits; it stands 0.35 mm proud.
    - In the mock-up the heatsink block moved with the module, and the inlay
      is drawn as a round rod.
    - One file is new, `build/renders.sh`, which retakes the nine pictures.

    The command script, the exports and the pictures were regenerated, the
    two volumes in `build/rebuild.sh` were updated, and
    `build/rebuild.sh --check` passes.

    Three things got worse, and the README says each. A screw head now sits
    just above the DC jack and another just above the micro-USB pocket, so a
    right-angle plug in either can no longer point up: a right-angle barrel
    plug is left, in practice, with the direction across the
    HDMI/DisplayPort ports, and both plugs have to be straight ones. With
    the screws out of the panel's top corners, nothing pulls a panel that
    prints bowed outward back in at its top. And the strip of panel over the
    HDMI/DisplayPort window is 2.1 mm tall, not 2.4, because that window's
    top went up.

    Three changes were modelled and left for a decision: the pilaster and the
    card pocket described under 29, and carrying the rim chamfer round the two
    sides, which is a matter of looks and has to be decided before the shell
    is printed. Four more were proposed and not taken: the insert ribs' rear
    faces 0.1 mm further forward, so that they print on a whole layer (as
    drawn, their 0.1 mm from the panel prints as nothing or as 0.2 mm); the
    rear vent slots 0.1 mm up onto the layer grid; the DC-jack-side screw
    further inboard on a wider rib; and keeping the two top-corner screws as
    well.

    The reviews of the revised design (1 December) proposed more that was
    not taken and is not in the design: the latch-window tops another layer
    up, at Z 13.0, or a lead-in on the latch ribs' tips; a 0.3 mm chamfer on
    the inside of the front skirt's bottom edge; the lap's step on a whole
    layer, like the insert ribs' faces above; the screw counterbores dropped
    or widened to 5.8 mm; the 0.3 mm slot between the front lip and each
    latch tab filled; foot recesses of 8.8 mm; two screw-head bodies in the
    mock-up; `build/renders.sh` pinned to the CPU renderer as
    `build/rebuild.sh` is; and a line in the README on where to put the
    slicer's seam and on which way the fan blows. The design file has also
    lost its embedded thumbnail, which one save in the SolidCraft app
    restores, and it still lists a hidden sketch that no longer exists
    (id 100, the old light-pipe sketch); `build/rebuild.sh --check` passes
    with it.

    One question came out of the last review and is the owner's: whether to
    print the base as drawn or to strengthen the DC-jack side first. On the
    lower of the two strength figures in 29, a 10 N pull on an HDMI or DC
    plug with only the shell held can already bring the strip beside the DC
    jack into the range of that figure (10 to 20 MPa against 14 to 22).
    Holding the base takes the panel out of the load path whichever figure
    is right. The candidates are two of the ones above: the DC-jack-side
    screw further inboard on a wider rib, and the pilaster, which helps the
    micro-USB side most. Keeping the two top-corner screws as well is not a
    third: in the one plate model that has it, it changes nothing once the
    insert ribs bear on the panel (52 N/mm with and without), and helps
    only if they do not (33 against 13 N/mm). Each changes a printed part
    and none has been checked for fit.

## Game streaming (new, 30 September)

20. **Moonlight (with a Sunshine host) and Steam Link.** *Moonlight measured
    30 September: viable, and now in the image (`docs/prebuilt-apps.md`).* 1080p60 is solid (60/60 fps, 0% drops, ~1 ms
    decode). 4K60 decodes at a full 60 fps too, at the same ~70%-of-400% CPU.
    See `docs/game-streaming.md`. Still to do:
    - 4K against a real gaming PC with GPU capture: thebe's rootless
      Xephyr/XShm capture was the 4K bottleneck.
    - Controllers: USB now; Bluetooth waits on items 2 and 4. See 21.
    - Audio and surround, and HDR (items 8 and 9).
    - Wi-Fi, once the radio is in.
    - ~~Steam Link.~~ **Out of scope, decided 18 October.** It is distributed
      through the Play Store and this image has no Play, so there is nothing
      for us to ship or test. A user who wants it can sideload an APK, which
      is their call to make — worth knowing that Valve does not publish one
      outside Play, so in practice that means a third-party mirror rather
      than an official download. Not a gap in the box: Moonlight covers the
      same need, is in the image, and is measured.
    The assessment below was written before measuring and is kept for
    comparison.
21. **8BitDo pads over USB and 2.4 GHz.** Looked at 1 October. The kernel
    has the gamepad drivers (`xpad` with rumble, `hid-nintendo` backported,
    `hid-sony`, `hid-microsoft`, `hid-steam`), all registered on porg, and
    the image has key maps for Xbox, PlayStation, Switch Pro, Steam and the
    8BitDo SN30 Pro (`2dc8:6101`, Android mode). Bluetooth in 8BitDo's
    Android/D-input mode is plain HID and should work once there is a radio.
    The gap is X-input over USB or 8BitDo's 2.4 GHz receiver: newer pads
    report 8BitDo's own vendor ID there (`2dc8:3106` Ultimate / Pro 2 wired,
    `2dc8:310a` Ultimate 2C, plus the Ultimate 2), and this 4.9 `xpad` does
    not list `0x2dc8` at all. Upstream added it in 2024-25. *Backported 1
    October (kernel/0002), with key layouts for the seven IDs; in the image
    and booted. Confirmed 2 October with an Ultimate 2C on its own 2.4 GHz
    receiver*: `xpad` claims it, and all four face buttons, both shoulders,
    Select, Start, both stick clicks, both sticks at full travel, both
    analogue triggers and the d-pad are correct. The key layout is provably
    ours, not the generic fallback: Android reads the right stick as Z/RZ
    and the triggers as LTRIGGER/RTRIGGER, which only our file specifies.
    Two things to know about that receiver:
    - **Idle, it is `2dc8:301c` with the product string "IDLE"**, a
      vendor-specific HID interface with no gamepad descriptor, so
      `hid-generic` takes it and no input device appears. It re-enumerates
      as `2dc8:310a` when the pad connects. Not a fault: no pad is attached
      to it yet.
    - **It also presents two further HID interfaces**, which Android
      registers as a separate mouse and keyboard device sharing the same
      key layout. Harmless so far; the thing to watch is an app seeing two
      controllers.
    **Confirmed in Moonlight 2-3 October**, against Sunshine on thebe with
    `CONTROLLER=enabled`: the pad drives Moonlight's own UI, Moonlight
    advertises it to Sunshine as an Xbox Series pad, and A, B, X, Y, L1, R1,
    L3, R3, the d-pad, Select, Start, both sticks and both analogue triggers
    all arrive on the host. **Rumble works** in both directions
    (`gamepad_probe.py rumble`). `scripts/gamestream/gamepad_hud.py` draws
    the pad's state onto the streamed picture, so this is now testable by
    looking at the television.
    - **Square, Star, L4 and R4 send nothing.** Pressed repeatedly on the
      2.4 GHz receiver, they produce no event at all on the Jetson, on either
      of the dongle's HID interfaces. They are pad-internal: Star switches
      profile, and the paddles report an existing button only once 8BitDo's
      own software assigns them one. Nothing to map.
    - **The centre button is a setting**, System > Buttons > Controller Home
      button (TvSettings/0004): on, `JetsonTVKeyHandler` makes it go Home;
      off, apps get `BUTTON_MODE`, so Moonlight hands the host a real Guide
      button for Steam Big Picture. Both verified on porg. Moonlight also
      synthesises Guide from Start+Select either way.
    Still to do: the pad inside Lemuroid (needs a ROM) and Kodi. Lemuroid's
    folder picker was unreachable with a d-pad until 3 October; see
    `docs/prebuilt-apps.md` and the DocumentsUI fork.

### Moonlight and Steam Link on this platform

This is the same silicon and the same decoder stack as the 2015 and 2017
SHIELD TV, which Moonlight's Android client was largely developed around
(NVIDIA GameStream began on SHIELD). porg ships SHIELD's own
`OMX.Nvidia.*` decoders, extracted from SHIELD OTAs. So "about as good as a
SHIELD TV" is the expectation to test against.

From the image and the bench:

| | This box | What it means for streaming |
| --- | --- | --- |
| Decoders | H.264, HEVC, VP9 to 3840x2176, rated 4K60, 120 Mbps cap | 4K60 HEVC is inside the rated envelope; 1080p60 has a lot of headroom |
| Measured throughput, 1080p | HEVC 409-589 fps, H.264 346 fps (`media_codecs_performance.xml`) | About 2-3 ms per frame of decoder time at 1080p. Latency is not the same as throughput, but this is fast |
| AV1 | none (T210) | Irrelevant: use HEVC, which Sunshine and Moonlight both prefer here anyway |
| Output | 3840x2160 at 60 Hz active; 50/60/30 Hz modes | No 120 Hz mode, so 4K60 or 1080p60 is the ceiling |
| Network | Gigabit Ethernet, full duplex | Far more than 4K60 needs (roughly 50-80 Mbps). Wired is the recommendation |
| CPU | 4x A57 at 1.48 GHz | Enough: the client's work is network and input, and decode is in hardware |
| HDR | unknown on this bench | HEVC Main10 decode exists; whether porg's display path signals HDR needs an HDR television (item 9) |
| Surround | unknown | Moonlight can play 5.1/7.1 as LPCM; untested here (item 8) |
| Controllers | USB works today; Bluetooth waits on the radio | Xbox Series pads are BLE, so they also wait on item 2 |

**Estimate (to be measured):** 1080p60 H.264 or HEVC should be solid over
Ethernet, with decode a few milliseconds. 4K60 HEVC should work, but inside the
decoder's rated limit rather than with headroom. End to end, a SHIELD-class
client on a wired LAN is typically in the low tens of milliseconds, and the
television's own input lag often dominates. None of these numbers has been
measured on this box yet.

**Risks:**
- Moonlight may tune behaviour by device model, and this box reports
  `porg`/Jetson Nano, not a SHIELD.
- There is no Play Store. Moonlight is available as an APK from its GitHub
  releases and from F-Droid, which is how it is pinned in
  `scripts/in-container/PrebuiltApps/apps.json`. Steam Link is Play-only and
  is now out of scope (above).
- Bluetooth controllers are the real gap until the radio arrives.

**Test plan:** install Moonlight from its GitHub release. Pair it with a
Sunshine host on the wired LAN. Run 1080p60 and 4K60, H.264 and HEVC, with
Moonlight's performance overlay on, and record network latency, decode time
and dropped frames. Then repeat with Steam Link if it can be installed.
