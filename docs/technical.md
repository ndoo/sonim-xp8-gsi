# Technical notes

For maintainers and porters: the device facts the scripts depend on, what
the build changes in each image and why, and the bootloader unlock
mechanism.

## Contents

- [Device facts](#device-facts)
- [Partitions](#partitions)
- [Kernel limits](#kernel-limits)
- [What the build changes and why](#what-the-build-changes-and-why)
  - [Boot image](#boot-image)
  - [Vendor image](#vendor-image)
  - [Init script and boot-time fixes](#init-script-and-boot-time-fixes)
  - [System image changes](#system-image-changes)
- [Bootloader unlock](#bootloader-unlock)
- [A/B updates](#ab-updates)

## Device facts

| Property | Value |
|---|---|
| Model / device | `XP8800` / `XP8800` |
| SoC | Snapdragon 630 (SDM630), platform `sdm660`; Sahara HWID `0x000ac0e1` |
| RAM / display | 3.7 GB / 1080x1920 |
| Storage | eMMC, one LUN, 512-byte sectors (about 58 GiB) |
| Stock software | Android 10, build `8A.0.0-03-10.0.0-00.40.00`, security patch 2020-09-01, kernel `4.4.205-perf+`, launch API 25 |
| Layout | A/B (`ro.build.ab_update=true`), legacy system-as-root (`/` is `/dev/root`), no dynamic partitions, no `metadata` partition |
| Treble | Not enabled on stock (`ro.treble.enabled=false`, `ro.vndk.lite=true`, VNDK 29). `/vendor` is a symlink to `/system/vendor`; `vendor_a`/`vendor_b` hold empty filesystems. The vendor SELinux policy is already split, and the stock DTB carries a disabled early-mount `vendor` fstab node. The build moves `/system/vendor` to `vendor_a` |
| Verified boot | AVB 1.0 / dm-verity; boot image header v0 with gzip kernel, appended DTBs and an appended AVB1 signature |
| Encryption on stock | FDE (`forceencrypt=footer`) |
| Bootloader | edk2 LinuxLoader in `abl_a`; the stock ABL has no `fastboot flashing` or `flash:` command |
| EDL | Qualcomm 9008 in the boot ROM, reachable by keys from any state; needs the Sonim-signed firehose loader |
| USB IDs | `05c6:9008` (EDL), `18d1:d00d` (fastboot) |

Both slots hold the same firmware on the supported build, except
`mdtpsecapp_b` (a different build of the MDTP trusted app). `abl_b` holds the
stock ABL. The inactive slot's partitions carry Qualcomm's inactive type
GUID (`77036cd4-…`); a slot switch swaps the type GUIDs of every `_a`/`_b`
pair. The install writes the GSI to slot `_a`; from slot `_a`, `flash.sh`
also writes the slot-b firmware, see [A/B updates](#ab-updates).

## Partitions

Partition facts the scripts rely on. `dump-stock.sh` checks that the
required partitions exist; `unlock.sh` checks the `abl_a` and `frp` sizes.

| Partition | Size | Role |
|---|---|---|
| `boot_a` | 64 MiB | Kernel and ramdisk (recovery is inside boot). The GSI boot image goes here |
| `system_a` | 4 GiB | Stock system with `/system/vendor`; the GSI goes here. `assemble.sh` reads the stock vendor tree, properties and libraries from the backup copy |
| `vendor_a` | 1 GiB | Empty on stock; the assembled vendor image goes here |
| `abl_a` | 1 MiB | Bootloader. `unlock.sh` writes the userdebug ABL; `--relock` writes the stock one back |
| `abl_b`, `mdtpsecapp_b`, `modem_b` | 1 MiB, 4 MiB, 110 MiB | Slot-b firmware; `flash.sh` (from slot a) and `enable-ab.sh` write the userdebug ABL and copy `mdtpsecapp_a` and `modem_a`. `--relock` writes the stock `abl_b` back |
| `boot_b`, `system_b`, `vendor_b` | as slot a | Written by `flash.sh --slot b` or by `update_engine` (`ota-update.sh`) |
| `frp` | 512 KiB | Factory Reset Protection data; the last byte (offset 524287) is the OEM-unlock flag |
| `misc` | 1 MiB | Bootloader control block; stock content is all zeros |
| `userdata` | about 46 GiB | Erased on install, formatted by `fs_mgr` on first boot |
| `modemst1`, `modemst2`, `fsg`, `fsc` | | Per-unit modem NV (IMEI, calibration); only `--restore-nv` writes them |
| `persist` | 32 MiB | Per-unit Wi-Fi, Bluetooth and sensor calibration; Magisk pre-init data |
| `devinfo` | 4 KiB | All zeros on stock; not used for the lock state, never written |
| `gpt_main0` (backup file) | 20 sectors | Protective MBR, primary GPT header and entries; written with `edl ws 0` only for [recovery](troubleshooting.md#phone-ends-in-fastboot) |

Never written by any script: `xbl*`, `tz*`, `rpm*`, `hyp*`, `pmic*`,
`keymaster*`, `keystore`, `devcfg*`, `cmnlib*`, `devinfo`. A bad keymaster
write is the hard brick reported for this phone.

`flash.sh` uses fixed sizes for `boot`, `vendor`, `system` and `misc`
because the userdebug ABL answers no `getvar partition-size` query.
`fastboot` splits images larger than `max-download-size` (512 MiB) into
sparse chunks.

## Kernel limits

The stock 4.4 kernel stays; its source is not published. These limits
follow from it and do not change with a newer GSI:

- No eBPF (`CONFIG_BPF_SYSCALL` off): `NetBpfLoad` refuses to run. Mobile
  data and Wi-Fi work through TrebleDroid's fallback; per-app data usage and
  limits do not.
- No `userfaultfd`: ART uses its fallback garbage collector.
- memcg on cgroup v1 only, no PSI (`/proc/pressure`), no cgroup v2 freezer:
  `lmkd` acts on memcg vmpressure events; the cached-app freezer is
  unavailable.
- Pre-4.6 ext4 encryption with Qualcomm PFK/ICE: file-based encryption v1
  only; no metadata encryption.

## What the build changes and why

### Boot image

[`build/lib/repack.py`](../build/lib/repack.py) rebuilds the stock `boot_a`
(or its Magisk-patched copy) and keeps the kernel, ramdisk, offsets and OS
version:

- In every appended DTB with `/firmware/android/fstab/vendor`, it sets
  `status = "okay"` and `fsmgr_flags = "wait,slotselect"`. First-stage init
  then mounts `vendor_a` at `/vendor`. `verify` is dropped because the
  vendor image has no verity metadata. No ramdisk fstab is needed.
- It appends `androidboot.selinux=permissive` to the kernel command line.
  Enforcing mode has not been attempted.
- The appended AVB1 signature is carried over and no longer matches; the
  unlocked bootloader accepts it (`verifiedbootstate=orange`).

With `--magisk`, [`build/lib/magisk-patch.sh`](../build/lib/magisk-patch.sh)
first runs Magisk's own `boot_patch.sh` on the host with the flags the
Magisk app picks on this phone: `KEEPVERITY=true`, `KEEPFORCEENCRYPT=true`,
`PATCHVBMETAFLAG=false` (AVB 1.0 has no vbmeta flags), `LEGACYSAR=true`.

### Vendor image

[`build/lib/mkvendor.py`](../build/lib/mkvendor.py) reads `/system/vendor`
from the raw stock `system_a` with `debugfs` (no root, no loop mount) and
writes a 1 GiB ext4 image. Stock entries keep their owner, mode and file
capabilities; SELinux labels are recomputed from `plat_file_contexts` and
`vendor_file_contexts`, as for a real `/vendor` partition. Timestamps and
the filesystem UUID are fixed. The image is checked against the planned
metadata before it is written to `out/`. The changes, with
[`vendor/fs_config.tsv`](../vendor/fs_config.tsv) listing every added or
removed entry:

| Change | Why | Source |
|---|---|---|
| `fstab.qcom`: `verify` dropped from the `system` line | The GSI has no verity metadata | [`vendor/fstab.qcom.diff`](../vendor/fstab.qcom.diff) |
| `fstab.qcom`: `userdata` uses `formattable,fileencryption=ice:aes-256-cts:v1` in place of `forceencrypt=footer,crashcheck` | Android 16 has no FDE. On this kernel `ice` selects the private mode that routes contents encryption through the eMMC inline crypto engine. `aes-256-xts` passes a loop-device test but on `/data` causes dm-verity and EIO errors and a hard reset during the first boot. `formattable` lets `fs_mgr` format an erased `userdata`; this is why the install uses `fastboot erase userdata` and not `fastboot format`, whose host mke2fs 1.47 sets a feature the phone's e2fsck rejects | [`vendor/fstab.qcom.diff`](../vendor/fstab.qcom.diff) |
| `ro.vndk.version=29`, `ro.vndk.lite=true` | Stock sets them on `/system`, which the GSI replaces | [`vendor/props/vndk.prop`](../vendor/props/vndk.prop) |
| Device properties from stock `/default.prop` (`ro.zygote`, `ro.bionic.*`, `dalvik.vm.isa.*`, `ro.oem_unlock_supported`), `/system/sdm660_64.prop` and `/system/build.prop`, appended to the vendor `build.prop`; `/system/vendor/` rewritten to `/vendor/` | They live on the stock `system_a`. Without `ro.zygote`, init cannot expand `init.${ro.zygote}.rc` and `odrefresh` aborts. Build identity, product, Google, Treble, APEX, carrier and dexopt properties are skipped | `mkvendor.py` |
| `ro.telephony.default_network=9,9`, `telephony.lteOnCdmaDevice=0` | Replace the stock values: LTE/GSM/WCDMA on both slots, no CDMA | [`vendor/props/override.prop`](../vendor/props/override.prop) |
| `ro.adb.secure=1`, `ro.debuggable=0`, `persist.sys.usb.config=none` | Stock user-build adb policy: host authorization, no `adb root`. The GSI's `/system/build.prop` enables adb, so adb is off after every wipe until turned on in Developer options | [`vendor/props/append.prop`](../vendor/props/append.prop) |
| `ro.product.property_source_order=vendor,odm,product,system_ext,system` | The phone reports the stock model Sonim XP8800 and fingerprint `Sonim/XP8800/XP8800:16/...`; Device name defaults to `XP8800` | [`vendor/props/append.prop`](../vendor/props/append.prop) |
| `ro.vendor.xp8.layout=3` | Layout 2: the repo's overlays, side keys, boot scripts and audio patches are on `system`, where A/B OTAs carry them; `xp8-gsi.rc` there acts only when this property is set. Layout 3: the image was written by a `flash.sh` that also prepared slot b. `ota.json` names the lowest layout a payload needs (`min_vendor_layout`, 3) | [`vendor/props/append.prop`](../vendor/props/append.prop) |
| `ro.telephony.sim_slots.count=2`, `ro.com.android.dataroaming=false` | Two SIM slots; the stock roaming default. The GSI's product `build.prop` loads later and overrides it (see [System image changes](#system-image-changes)) | [`vendor/props/append.prop`](../vendor/props/append.prop) |
| 190 libraries copied from stock `/system/lib*` and `/system/product/lib*` | Stock vendor blobs link against them (mostly non-VNDK HIDL interface libraries, plus `libdrm`, `libchrome`, `libinput` and others). The GSI's linker namespace for vendor processes cannot see them on `/system`; without them about 40 HALs fail with `CANNOT LINK EXECUTABLE`, including `qcrild`, audio, camera and the hardware composer. The list is specific to this stock build and GSI | [`vendor/libs.txt`](../vendor/libs.txt) |
| `etc/cgroups.json` mounting memcg v1 at `/dev/memcg` | Android 16's `cgroups.json` mounts memory cgroups only on v2. Without a memcg mount `lmkd` exits and `system_server` dies waiting for its socket | [`vendor/cgroups.json`](../vendor/cgroups.json) |
| `libxp8shim.so`, added as a dependency of `/vendor/lib/libgui_vendor.so` | Provides `PermissionCache::checkPermission`, `fgetfilecon_raw` and `setsockcreatecon_raw`, which the stock 32-bit vendor libraries need and the GSI's VNDK 29 `libbinder`/`libselinux` lack | [`vendor/shim/`](../vendor/shim/) |
| `xp8-vibrator` AIDL `IVibrator` service | Android 16 uses only the AIDL vibrator interface; the stock HAL is HIDL. The service switches `/sys/class/timed_output/vibrator/enable` | [`vendor/vibrator/`](../vendor/vibrator/) |
| `xtra-daemon` byte patch (four instructions in `XtraIzatAdapter::onReceiveXtraServers`) | The modem reports XTRA servers as bare host names, which the daemon rejects as "unsupported url"; the patch loads its built-in `https://path{1,2,3}.xtracloud.net` URLs. The input and output SHA-256 are checked | [`vendor/xtra-daemon.bpatch`](../vendor/xtra-daemon.bpatch) |
| `etc/selinux/precompiled_sepolicy` compiled from the GSI's policy (`out/components/sepolicy/`, exported by `build-system.sh`) and the stock vendor policy, with the GSI's `*_sepolicy_and_mapping.sha256` copied next to it | init loads a precompiled policy only when these hashes match the system's; otherwise it runs `secilc` on the phone at every boot. `mkvendor.py` passes `secilc` the same files and options init would. When `secilc` or `components/sepolicy/` is missing (for example an older `xp8-gsi-build` image or release), the stock file stays and the phone compiles at boot as before. A system update that changes the platform policy changes its hash, and the phone falls back to compiling at boot | `mkvendor.py` |
| `CACertService` re-signed with the AOSP test platform key; its `oat/` removed | It runs as `android.uid.phone`. With the Sonim signature the package manager skips it, and XTRA's HTTPS download blocks waiting for `vendor.qti.hardware.cacert@1.0` | `mkvendor.py` |

### Init script and boot-time fixes

[`vendor/xp8-gsi.rc`](../vendor/xp8-gsi.rc) (init triggers) and
[`vendor/xp8-gsi.sh`](../vendor/xp8-gsi.sh) (started at `boot_completed`),
installed on `system` as `/system/etc/init/xp8-gsi.rc` and `/system/bin/`,
so that A/B OTAs update them. Every trigger also needs
`ro.vendor.xp8.layout` (2 or later), which the vendor image sets: a
layout-1 vendor image sets none and still carries its own copy of these
files.

| Item | Why |
|---|---|
| `/odm/lib64/sensors.xp8.so` on the system image (the stock `/odm/lib64` symlink into `/vendor` is replaced by a directory), and `vendor/sensors/hals.conf.diff` listing it in `etc/sensors/hals.conf` in place of `sensors.ssc.so` | The module loads the stock `sensors.ssc.so` and, while the screen is off, raises the maximum report latency of continuous non-wakeup accelerometer, magnetometer, gyroscope, pressure and rotation sensors to 1 s. Google Play services streams these sensors at 50 Hz with no batching; each sample wakes the application processor from the LPASS DSP (`IPCRTR_lpass_rx`) and aborts every suspend attempt. The vendor linker namespace searches `/odm/lib64` before `/vendor/lib64` and cannot read `/system/lib64`, so the library sits in `/odm/lib64` and an A/B OTA carries it. `xp8-vendor-patch.sh` applies the `hals.conf` diff at boot | [`vendor/sensors/xp8-sensors.c`](../vendor/sensors/xp8-sensors.c) |
| `/odm/lib64/hw/lights.qcom.so` on the system image; `on early-boot`: `chown system system` on `/sys/class/leds/{red,green,blue}/pwm_us` | libhardware tries `ro.hardware` (`qcom`) before `ro.board.platform` (`sdm660`) and `/odm` before `/vendor`, so the light HAL loads this module. It opens the stock `lights.sdm660.so` for every light and keeps the stock backlight and buttons handlers. For the battery, notifications and attention lights, which share the PM660L RGB LED, it uses the stock arbitration (battery while lit, otherwise notifications; attention only re-applies). The kernel has no `blink` attribute or timer trigger: the stock module writes `brightness` 64 or 128 for a flash and relies on the 2 s `qcom,pwm-us` in Sonim's device tree, so a colour with a channel between 0 and 255 flickered and every flash lit for 0.5 s (on and off times differ) or 1 s (equal) of each 2 s. The module sets `pwm_us` to `flashOnMS + flashOffMS` and the duty to `on / (on + off)` for a flash, and 1 ms for a steady colour. | [`vendor/lights/xp8-lights.c`](../vendor/lights/xp8-lights.c) |
| `on property:debug.tracing.screen_state=1` and `=2`: [`xp8-sensors-screen.sh`](../vendor/sensors/xp8-sensors-screen.sh) sends `SIGUSR1` (screen off) or `SIGUSR2` (screen on) to `android.hardware.sensors@1.0-service` | `sensors.xp8.so` re-issues the batch request of every active sensor when the screen state changes. The property is set by `PowerManagerService`; the signal handler only writes a byte to a pipe |
| `sensors.xp8.so` also lists two sensors the stock HAL lacks: pick-up gesture (type 25) and wake gesture (type 23) | Both are one-shot wake-up copies of the QTI Tilt Detector (type 22), with handles after the last stock handle. The module maps `activate` and `batch` on them to the Tilt Detector (on while any client wants it), turns each Tilt Detector event into one event per active virtual sensor, and returns `-EINVAL` from `flush` on them. SystemUI's lift to check phone and PowerManager's lift to wake look sensors up by type, and the stock HAL has no sensor of either type. Android defines the Tilt Detector as an event once the 2-second window average of gravity has moved 35 degrees; on the XP8 the event arrives 1.3 to 2.2 s after the phone passes 35 degrees, so the screen wakes about 2 to 3 s after a lift. Detecting faster needs continuous accelerometer sampling while the screen is off. The stock sensor list is 104 bytes per entry with `flags` at offset 80, and the module extends the list only for that layout | [`vendor/sensors/xp8-sensors.c`](../vendor/sensors/xp8-sensors.c) |
| `/system/bin/xp8-health`, an AIDL `android.hardware.health` (version 3) `IHealth/default` service, declared in `/odm/etc/vintf/manifest/android.hardware.health-xp8.xml` on the system image (the stock `/odm/etc` symlink into `/vendor/odm`, which does not exist, is replaced by a directory). It runs from `/system/bin` because the Android 10 vendor linker namespace, which `/odm/bin` would use, has no `libbinder_ndk` | Android 16 uses an AIDL health HAL when one is declared and falls back to the stock HIDL `health@2.0` service otherwise. The service reads the `power_supply` nodes as healthd does (the charger types, `present` and `online`, and the battery's status, health, level, voltage, temperature, current, cycle count, full charge, charge counter and technology) and reports them to BatteryService through `IHealthInfoCallback` on every `power_supply` uevent and every 60 s while a charger is attached (600 s otherwise). It also implements the charging policy (`setChargingPolicy`), kept in `persist.vendor.xp8.charging_policy`. `ADAPTIVE` (the default) follows Pixel Adaptive Charging, Apple Optimized Battery Charging and Samsung's Adaptive protection: the service records each charging session in `/data/vendor/xp8/charging_history`, and for a session that starts between 20:00 and 04:00 local time it holds the battery at 80 % until it can charge to full one hour before the usual unplug time (the median unplug time of overnight sessions of 4 hours or more in the last 14 days, at least 3 of them; with fewer, it charges to 100 % at once). While the phone stays on a charger at 100 % it stops charging and resumes at 95 % (Samsung's Basic protection), reported as Full. While the battery is at 45 °C or more (the fuel gauge's `temp_warm`; the charger stops by itself at `temp_hot`, 55 °C) it holds at 80 % until the battery cools to 40 °C. `LONG_LIFE` holds at 80 % and resumes at 75 %, and `DEFAULT` never holds. Two transactions beyond `IHealth` serve XP8 Buttons and the XP8 daemon: 1000 lifts the hold (except the heat hold) until the charger is unplugged or a charging policy is set, and 1001 returns the hold's reason and, for the overnight hold, the time the battery will be full. A hold writes `battery/input_suspend`; the kernel then reports the charger offline, so the service counts a charger as attached while its `present` node is set and reports it online with status Not charging and charging state `TOO_HOT`, `ADAPTIVE` or `LONG_LIFE`, which stock Settings shows on the Battery page. With no hold the charging state is `NORMAL` whatever the policy, so Settings shows no protection card. Android 16 itself never sets a charging policy | [`vendor/health/xp8-health.c`](../vendor/health/xp8-health.c) |
| `on post-fs`: [`xp8-vendor-patch.sh`](../vendor/xp8-vendor-patch.sh) applies `/system/etc/xp8/vendor-patches/*.diff` ([`vendor/audio/`](../vendor/audio/), [`vendor/sensors/`](../vendor/sensors/)) to copies of the stock vendor files in `/dev/xp8` with toybox `patch` and bind-mounts them over the originals | The patched files hold Qualcomm and Sonim content, so `system` carries only the diffs; the audio HAL starts later and reads the patched copies |
| `on post-fs`: `cpu.rt_runtime_us` 450000 for the `foreground` cpu group, 200000 for `top-app` and 100000 each for `system` and `rt` | The 4.4 kernel has real-time group scheduling, and the cpu groups that Android 16's `init.rc` creates start with no real-time time, so the kernel refuses `SCHED_FIFO` for every thread in them. SurfaceFlinger (in `foreground`) then ran its main and RenderEngine threads at normal priority, below the apps' render threads; it waited for a CPU, missed vsync and held apps' buffers. Audio's FastMixer threads lost real-time priority the same way. The budgets total 850000 µs per second, below the root group's 950000 |
| `on late-fs`: unmount TrebleDroid's binds over `/vendor/lib{,64}/libpdx_default_transport.so` | TrebleDroid masks the library at `post-fs`; the stock `libgui_vendor.so` needs it. Without the unmount the OMX media HAL fails to link and crash-loops, and on a fresh install Rescue Party then stores a recovery wipe prompt in `misc` |
| `on late-fs`: `ro.config.media_vol_steps` 15 and `ro.config.media_vol_default` 5, set with `resetprop_phh` | TrebleDroid's `rw-system.sh` sets 25 steps and a default of 8 for every device at `post-fs`. Stock sets neither, so Android uses 15 steps with a default of 15/3 = 5. The volume curves are unchanged; only the step size differs (#11) |
| `on post-fs && property:ro.boot.veritymode=logging`: reboot with reason `dm-verity enforcing` | After a dm-verity error (for example a failed stock boot) the ABL stays in dm-verity EIO mode (`androidboot.veritymode=logging`). Android 16's `update_verifier` then reboots every boot of a slot not yet marked successful, until the ABL marks `boot_a` unbootable. This reboot reason switches the ABL back to enforcing, at the cost of one extra reboot on the first boot |
| Stop `sudaemon`; with Magisk, `/system/xbin/su` becomes a symlink to Magisk | Magisk `su` is the only root path. A bind mount would be shadowed by later TrebleDroid mounts |
| `vendor.xp8-vibrator` service | Starts the AIDL vibrator with the `hal_vibrator_default` domain |
| `vendor.xp8-health` service, and `chown system system` on `battery/input_suspend` at `early-boot` | Starts the health HAL as `system` in the `hal_health_default` domain. When the service stops, init writes 0 to `input_suspend` so that charging is never left suspended |
| `vendor.xp8-daemon` service, started at `boot_completed` | Runs the XP8 daemon as root (`su` domain, like `xp8-gsi`); it reads `/dev/input`, sends broadcasts and starts activities. init restarts it if it exits |
| `persist.sys.phh.adb_secure=1` | TrebleDroid hook that sets `ro.adb.secure=1` and restarts adbd at each boot |
| Restart the phone process once when the SIM is loaded and no IMS service is bound | TrebleDroid enables CAF IMS (`persist.sys.phh.ims.caf`) after the phone process has started on the first boot, so IMS would bind only from the second boot |
| Set `com.android.webview` when the WebView provider is null | After a wipe, WebViewUpdateService picks no provider and does not retry; Play services setup screens then crash |
| Mount `emulated;0` again until MediaProvider sees `external_primary` (up to three tries); `persist.xp8.no_sm_mount=1` turns it off | StorageManagerService does not record the unlock of user 0 on this GSI, so `/sdcard` stays unavailable to MediaProvider |
| `persist.wm.debug.predictive_back_anim=0` | Turns off the predictive back animation |

### System image changes

[`build/build-system.sh`](../build/build-system.sh) starts from TrebleDroid
`ci-20250617` `system-td-arm64-vanilla-old`. The `-old` variant carries the
VNDK 28/29 libraries and `/system/etc/selinux/mapping/29.0.cil`, which the
Android 10 vendor policy needs.

| Change | Why | Source |
|---|---|---|
| MindTheGapps 16 | Google apps and Play services | [`build/inputs.lock`](../build/inputs.lock) |
| `/system/product/etc/build.prop`: `ro.com.android.dataroaming=false` | Data roaming is off for a new SIM or after a wipe. TrebleDroid sets `true` there, and product properties override vendor ones. A phone set up on an earlier release keeps its roaming setting; turn it off under Settings → Network & internet → SIMs → Roaming | [`build/build-system.sh`](../build/build-system.sh) |
| `/system/product/etc/build.prop`: `ro.lmk.debug=false` | Stock sets `ro.lmk.debug=true` in its `/system/build.prop`, which the vendor image carries over; `lmkd` then logs every memory pressure event (over 1,200 within 50 minutes of one boot). The product `build.prop` loads after the vendor's, so its value wins | [`build/build-system.sh`](../build/build-system.sh) |
| AOSP QuickSearchBox (`/system/product/app/QuickSearchBox`) removed | The Google app from MindTheGapps provides search. With both installed, QuickSearchBox comes first as the global search activity, whose widget Launcher3's search bar shows | [`build/build-system.sh`](../build/build-system.sh) |
| `XP8GmsQueryable` overlay (`/system/product/overlay`): `config_forceQueryablePackages` adds Google Play services | Play services runs in its own uid (its `sharedUserMaxSdkVersion` keeps it out of `com.google.uid.shared` on Android 16), and the framework reads `forceQueryable` only from `<application>`, where GmsCore does not set it. Without the overlay, an app without a `<queries>` entry for `com.google.android.gms` cannot see Play services: the client library reports it missing ("won't run without Google Play services") although it is installed. Google's own builds list Play services through a framework overlay that MindTheGapps does not ship. The array keeps the three AOSP entries | [`system/rro/XP8GmsQueryable/`](../system/rro/XP8GmsQueryable/) |
| Tethering APEX: null checks for `sLocalNetBlockedUidMap` in `BpfNetMaps`; `NetworkStatsService` does not start its socket-destroy listener when `mCookieTagMap` is null; the APEX is rebuilt, re-signed with AOSP's tethering test key (the key TrebleDroid's APEX already carries, or `APEX_KEY`) and stored uncompressed | Without eBPF the maps are null. The connectivity service dereferences `sLocalNetBlockedUidMap`; the socket-destroy listener calls `mCookieTagMap.deleteEntry` for every closed socket, logging a `NullPointerException` stack trace each time (about 50 lines per second in use) | [`system/apexfix/`](../system/apexfix/) |
| phh's IMS app `ims-caf-u` as `ImsCafXp8`, platform-signed | VoLTE. The Sonim IMS HAL numbers `IImsRadioIndication` transactions one higher than the interface the app implements from code `0x17` on; the patch drops code `0x17` and shifts the higher codes down by one | [`system/ims/`](../system/ims/) |
| Launcher3 `isTaskbarEnabled` | With taskbar/navigation bar unification, Launcher3 enables its Taskbar even when the navigation bar is off for the hardware keys; the patch enables it only when the window manager has a navigation bar | [`system/launcher3/`](../system/launcher3/) |
| Launcher3 `Utilities.SHOULD_SHOW_FIRST_PAGE_WIDGET` set to true | The first home screen then has no fixed search bar, as in LineageOS Trebuchet (`QSB_ON_FIRST_SCREEN` false): the top row is free for icons and widgets, and a search widget can be added, moved or removed like any other. R8 folded `QSB_ON_FIRST_SCREEN` (true) into every read of this flag, so setting it to true takes the `QSB_ON_FIRST_SCREEN` false paths. `WorkspaceItemSpaceFinder.findSpaceForItem` also reports the screen an auto-added icon lands on as a new screen; without it, an icon placed on an emptied first screen (which the workspace removes, while the model still offers it) is not shown until the launcher restarts. Android 16 r1 has this with `QSB_ON_FIRST_SCREEN` false too; later Launcher3 (LineageOS 23.2) binds every screen its added items use | [`build/build-system.sh`](../build/build-system.sh) |
| `AuthService` in `services.jar` keeps the HIDL fingerprint configuration when AIDL instances exist | The stock fingerprint HAL is HIDL; unpatched, `AuthService` drops the HIDL configuration (`config_biometric_sensors`) when AIDL fingerprint instances are declared | [`system/services/`](../system/services/) |
| BatteryService in `services.jar` sets the battery LED to `0xFF11FF00` while the health HAL holds charging | AOSP's battery light is off whenever the status is Not charging. While battery protection holds the charge, the HAL reports Not charging with charging state `TOO_HOT`, `LONG_LIFE` or `ADAPTIVE`, and the light then shows a yellow-green between the medium (`0xFFFFFF00`) and full (`0xFF00FF00`) colours; red is at 17/255 because this LED's red is much brighter than its green, so red 128 still looked yellow. Not charging with any other charging state still turns the light off | [`system/services/`](../system/services/) |
| `/system/bin/lmkd`: the `/proc/zoneinfo` node marker `"  per-node stats"` becomes `"  pages free"` | Android 16's `lmkd` starts reading a memory node at its per-node statistics, which kernels before 4.8 do not print. On the 4.4 kernel every read then fails (`/proc/zoneinfo parse error`, `Failed to get free memory!`) and `lmkd` returns before choosing a process, so no app is ever stopped to free memory: RAM and swap fill up and the phone slows down while the kernel swaps. With the patch the first zone's header line serves as the marker, the parse succeeds, and `lmkd` stops cached and then background apps as memory pressure rises | [`system/lmkd/`](../system/lmkd/) |
| Messaging manifest gains `RECEIVE_WAP_PUSH` and `READ_CELL_BROADCASTS` | Without them Android 16 rejects the GSI's Messaging as the default SMS app. The patched APK replaces the GSI's | [`system/messaging/`](../system/messaging/) |
| `ro.sf.lcd_density=480` in `/system/build.prop`; TrebleDroid's `on property:ro.sf.lcd_density=*` trigger (`restart surfaceflinger`) removed from `vndk.rc` | The vendor's `init.qcom.early_boot.sh` sets the density from the panel resolution after zygote has started. TrebleDroid's trigger then restarted SurfaceFlinger, which restarts zygote, so the framework started twice on every boot. With the density set before zygote, the vendor's later `setprop` is a no-op. The Display size setting is a separate override and is unaffected | [`build/build-system.sh`](../build/build-system.sh) |
| TrebleDroid's `rw-system.sh` no longer runs `find /sys -name fts_gesture_mode` | The search walks all of sysfs for a Focaltech touch panel node while init waits; the XP8 panel is a Cypress `cyttsp5`. The loop it fed now runs over an empty list | [`build/build-system.sh`](../build/build-system.sh) |
| `blkio` removed from `/system/etc/cgroups.json`; the `blkio` `JoinCgroup` actions removed from the `LowIoPriority`, `NormalIoPriority`, `HighIoPriority` and `MaxIoPriority` profiles in `/system/etc/task_profiles.json` | The 4.4 kernel is built without the blkio controller (`CONFIG_BLK_CGROUP`), so it cannot be mounted. Otherwise, each time a process or thread changes I/O priority, `libprocessgroup` logs that `/dev/blkio/cgroup.procs` does not exist and that the profile failed (about 450 lines per boot). The profiles stay, empty, because the aggregate profiles and services name them. The I/O priority groups never took effect on this kernel | [`build/build-system.sh`](../build/build-system.sh) |
| `parallel_restorecon enabled` in `/system/etc/ueventd.rc` | ueventd relabels `/sys` and `/sys/devices` in parallel workers during cold boot, which init waits for | [`build/build-system.sh`](../build/build-system.sh) |
| AOSP Provision (`/system/system_ext/priv-app/Provision`) removed | With it, two activities handle `SETUP_WIZARD`; the package manager then grants nothing to Google SetupWizard, which crash-loops on the Wi-Fi screen | [`build/build-system.sh`](../build/build-system.sh) |
| XP8 daemon `/system/etc/xp8/xp8-daemon.dex`, the XP8 Buttons app `/system/product/app/XP8Buttons`, and the key layouts `/system/product/usr/keylayout/gpio-keys.kl` and `PTT-Headset-Button.kl` | On stock, Sonim's framework turned the PTT and SOS keys into broadcasts that push-to-talk apps such as Zello receive also in the background, and a Settings screen (Programmable Keys) chose the app per key and a press-and-hold timer. Both are Sonim system code the GSI cannot install. The daemon reads the scancodes directly (PTT 149, SOS 148, camera 766 on `gpio-keys`; PTT 249 on `PTT-Headset-Button`). Per key, it forwards press and release to one push-to-talk app as stock did, after an optional hold time that, as on stock, does not apply while that app is in front of an unlocked screen (the app also gets the intent then, as on stock). The app is the one chosen in XP8 Buttons or, by default, the one Sonim's AppKey policy picks: apps claim a key with `app_key_ptt_*` (`app_key_sos_*`) manifest meta-data, the highest `app_key_*_priority` wins and equal priorities go to the earlier install (stock sorts its `appkeys` table by `priority DESC`); with no claimant, the earliest installed push-to-talk app is used. When the app a key follows changes, or the key has none, XP8 Buttons shows a toast with the stock wording ("PTT KEY assigned to an application named: X", "No app assigned to PTT KEY") instead of stock's modal dialog. XP8 Buttons follows stock's Programmable Keys page: "Select PTT / YELLOW / ALARM Key app" lists "No Application", Automatic and every launchable app (built from the installed apps). An app that takes the key as a push-to-talk button gets it; any other app opens when the PTT or ALARM key is pressed, after the hold time. The PTT key has the stock "Press and Hold timer" (the ALARM key has none on A10). A key can also run a short-press and a long-press action instead (flashlight, camera, a call, an app, voice assistant, play/pause, Do Not Disturb); a long press lasts Android's touch & hold delay (`long_press_timeout`, under Accessibility), as on the touch screen. As on stock, each push-to-talk app gets one PTT action, the last of Sonim's `com.sonim.intent.action.PTT_KEY_DOWN/UP`, Kodiak's `com.kodiak.intent.action.PTT_BUTTON` and MCPTT's `com.mcx.intent.action.CRITICAL_COMMUNICATION_CONTROL_KEY` it declares a receiver or service for, with the key event in `android.intent.extra.KEY_EVENT`; SOS goes out as `com.sonim.intent.action.SOS_KEY_DOWN/UP` and `com.kodiak.intent.action.KEYCODE_SOS`. The broadcasts include stopped apps (`FLAG_INCLUDE_STOPPED_PACKAGES`), so an app that was force-stopped still gets the key. While PTT is forwarded to an app that takes Kodiak's `PTT_BUTTON` action the daemon sets the stock audio HAL's `ptt_call_state=on`, as Sonim's `com.kodiak.pttExtensions` did; other apps get none, as on stock. With it on, Zello 7.17.1 recorded on `voice-speaker-qmic` (ACDB 151) and played on `snd_device` 103, where stock uses `handset-mic` (ACDB 4) and `snd_device` 4, and its echo reply at a matched volume was 6 to 9 dB below stock between 300 Hz and 3 kHz. `debug.xp8.ptt_profile` (`on` or `off`, set from the shell) overrides the choice for measurements. XP8 Buttons also adds Battery protection to the Settings Battery page (category `com.android.settings.category.ia.battery`): Automatic, Limit to 80 % or Off, set with `IHealth.setChargingPolicy` on the health HAL; the choices are disabled while the HAL is not reachable. XP8 Buttons, an untrusted app, calls the HAL directly; SELinux denies it `find` on `hal_health_service` and `call` on `hal_health_default` and allows both only because the GSI runs permissive. With SELinux enforcing, the page would show the choices disabled, Charge now would do nothing, and the notification would appear only from the daemon's broadcasts, not after boot. While the HAL holds the charge, the page shows why and offers Charge to full now, and an ongoing notification shows the same with a Charge now button: the daemon registers an `IHealthInfoCallback` with the HAL and sends `sg.ndoo.xp8.buttons.BATTERY_HOLD` when the hold starts, changes or ends. `POST_NOTIFICATIONS` is granted by `product/etc/default-permissions/default-permissions-xp8buttons.xml`. The XP8 Buttons app is the Settings > Programmable keys page, injected into the Settings home page just above System, where stock Android 10 had it, with the keys under Sonim's names PTT, YELLOW (camera) and ALARM (SOS); it stores the choices in its `files/keys.properties`; without it PTT and SOS go to every push-to-talk app and the camera key opens the camera. Android 16 rejects the stock vendor key layouts for Sonim's `PTT` and `SOS` labels; the layouts on `system`, which Android reads first, map PTT and SOS to keycodes 228 and 227 (`KEYCODE_12` and `KEYCODE_11`), Sonim's values for `KEYCODE_PTT` and `KEYCODE_SOS`, so the app in front sees them as on stock | [`vendor/daemon/`](../vendor/daemon/), [`vendor/keys/`](../vendor/keys/) |
| `XP8FrameworksRes` overlay (`/system/product/overlay`) | `config_showNavigationBar=false` (hardware Back, Home and Recents keys); `config_dozePulsePickup=true` enables lift to check phone, which the pick-up sensor above feeds; `config_biometric_sensors` declares the fingerprint sensor; `config_locationProviderPackageNames` lists Google Play services and the fused provider, so the default permission grants give Play services location; Google Password Manager (`PasswordAndPasskeyService`) is the default credential provider and `AutofillService` the default autofill service, and Play services' `RemoteService` is the hybrid credential service. `config_systemAutomotiveProjection` names Android Auto as the holder of the system automotive projection role, which carries the permission it needs to register a car with the companion device manager; without it Android Auto stops at every car, wired or wireless. Without these, no credential provider is enabled, so passkey sign-in finds no passkeys, and the credential manager drops Play services' "use a passkey from another device" entry because it is not the configured hybrid service | [`vendor/rro/XP8FrameworksRes/`](../vendor/rro/XP8FrameworksRes/) |
| `XP8Settings` and `XP8SystemUI` overlays (`/system/product/overlay`) | Fingerprint enrolment text and sensor position for the sensor in the Home button; `config_show_wifi_hotspot_speed=false`, so Settings uses the hotspot screen that hides WPA3 when the hotspot reports no SAE (the stock hostapd HAL is 1.1; the newer screen offers WPA3 regardless); SystemUI status bar padding and the app-ops indicator dot; `pip_shadow_radius` and `pip_corner_radius` 0, so the picture-in-picture window has no shadow or rounded corners. SurfaceFlinger draws a layer shadow on the GPU, and with it the whole screen was GPU-composited while PiP was open; without it the display hardware composites PiP | [`vendor/rro/`](../vendor/rro/) |
| Audio, patched at boot: `SND_DEVICE_OUT_SPEAKER_SAFE` mapped to the speaker ACDB ID; `speaker-safe` mixer paths routed to the speaker | Android 16 selects the speaker-safe device for ringtones during a call and for notifications; the stock files have no ACDB ID for it and route its mixer paths to the default device | [`vendor/audio/`](../vendor/audio/) |
| Audio, patched at boot: `DEC6 Volume` 76 (-8 dB) in the `amic1` path | `amic1` is the single handset mic (`handset-mic`, `speaker-mic`, `voice-rec-mic`, `camcorder-mic`), which apps recording with `AUDIO_SOURCE_MIC` get, Zello among them. The stock TX chain limits at -2 dBFS; at the stock 84 (0 dB) a voice at push-to-talk distance sat at -9 to -16 dBFS RMS and was limited much of the time, which listeners heard as overmodulated with no bass. At 76 the same voice measured -23.6 dBFS RMS with the limiter almost idle (17 instead of 410 samples at the ceiling over 5 s). The value is set in the path, not in the defaults: the multi-mic paths that also use DEC6 (`three-mic` for calls, `quad-mic`, `voice-speaker-qmic`) keep 84, so the mics stay balanced for Fluence. The XP8 daemon leaves `ptt_call_state` off for Zello, which records on `handset-mic` (ACDB 4) with a key press as on stock; with it on the HAL used `voice-speaker-qmic`, which keeps 84 | [`vendor/audio/mixer_paths_tavil.xml.diff`](../vendor/audio/mixer_paths_tavil.xml.diff) |

The GSI is a userdebug build (`test-keys`); the vendor properties restore
the stock adb policy. The platform key is public, so anyone who can install
a package with system privileges can already replace system code; signing
the tethering APEX with AOSP's public key does not add a new class of
attacker.

## Bootloader unlock

The stock Android 10 ABL has no `fastboot flashing` commands and does not
keep its lock state in `devinfo`. The AT&T Android 8.1 userdebug ABL
(`abl.elf`, 110592 bytes) has `fastboot flashing unlock`, boots stock
Android 10, and carries the same root certificate and `HW_ID` as the stock
ABL, with `SW_ID` `0x1C` (rollback version 0), so secure boot accepts it.

[`scripts/unlock.sh`](../scripts/unlock.sh), in one EDL session:

1. writes the userdebug ABL to `abl_a`, zero-padded to the 1 MiB partition
   so that no stock bytes remain, and reads it back;
2. sets the last byte of `frp` (offset 524287) to `0x01`, the OEM-unlock
   flag that `fastboot flashing get_unlock_ability` reads, and reads it
   back;
3. rewrites the `frp` checksum when `frp` holds Android's data block
   (magic `19901873` at byte 32): bytes 0-31 are the SHA-256 of 32 zero
   bytes followed by bytes 32 to the end. Android's PersistentDataBlockService
   reformats `frp` at boot when the checksum does not match, which would
   clear the byte;
4. checks that nothing else in `frp` changed.

Then `fastboot flashing unlock` sets the unlocked state and wipes userdata.
`fastboot flashing unlock_critical` is not needed. Relocking is the reverse:
`fastboot flashing lock` while the userdebug ABL is still in `abl_a`, then
the stock `abl_a` and a zeroed `frp` over EDL
([restore.md](restore.md#relock-the-bootloader)).

## A/B updates

Releases carry an A/B OTA payload when CI holds the signing key
(`build/make-ota.sh`, packed with [avbroot](https://github.com/chenxiaolong/avbroot)).
The payload is a partial update holding only `system`, signed with the key
whose certificate the system image carries in
`/system/etc/security/otacerts.zip` (`build/ota/xp8-ota.x509.pem`). `boot`
and `vendor` are built from each user's own backup, so no release can carry
them. For partial updates `update_engine` adds a copy from the running slot
for every partition in `ro.vendor.build.ab_ota_partitions`
(`boot,system,vendor`, from the vendor image) that the payload omits.

| Step | What runs |
|---|---|
| Prepare slot b | Every `flash.sh` run from slot a, before it writes the GSI, and `enable-ab.sh` on its own, over fastboot: userdebug ABL to `abl_b` (XBL loads the ABL of the active slot; the stock ABL has no `flash` or `set_active`), `mdtpsecapp_a` and `modem_a` to `_b`. Nothing on the phone shows without root what slot b holds, so the vendor image stands in for it: `ro.vendor.xp8.layout=3` comes only from a vendor image that `flash.sh` wrote, and `ota.json` asks for layout 3, so System update and `ota-update.sh` send a phone whose vendor image is older to a PC update ([erratum](errata/slot-b-unprepared.md)) |
| Check and install | Settings → System update opens `XP8Updater` (`/system/system_ext/priv-app`, platform-signed, intent-filter priority 100 so it comes before Play services' `SystemUpdateActivity`). It reads `releases/latest/download/ota.json`, compares its `tag` with `ro.xp8.release` (set by `build-system.sh` from `XP8_RELEASE`) and `min_vendor_layout` with `ro.vendor.xp8.layout`, and calls `UpdateEngine.applyPayload` with the payload URL, so `update_engine` streams it from GitHub. `ota-update.sh` does the same from a computer over adb |
| Notifications | While `update_engine` is busy, the foreground service `UpdateService` binds it and keeps an ongoing progress notification; Pause and Resume call `UpdateEngine.suspend`/`resume`. At `UPDATED_NEED_REBOOT` it posts Restart now, and on a failed apply it posts the error. `UpdateCheckJob` reads `ota.json` once a day and posts "System update available" once per tag; for an installable tag it schedules a one-off job that needs an unmetered network and battery not low, which calls `applyPayload` with `NETWORK_ID` set to that network, so the download does not move to mobile data. The download job is not scheduled, and does not start, while `Settings.Global` `ota_disable_automatic_update` is 1 (Developer options > Automatic system updates off); the System update screen has a switch for the same setting, written with `WRITE_SECURE_SETTINGS`. An automatic download that fails posts nothing and is scheduled again by the next daily check. Download & install refuses while the battery is low and the phone is not charging. After a boot whose `ro.xp8.release` differs from the last boot, `BootReceiver` posts "System updated". `POST_NOTIFICATIONS` is granted by `system_ext/etc/default-permissions/default-permissions-xp8updater.xml` |
| Install | `update_engine` writes `system` to the other slot, copies `boot` and `vendor`, and makes that slot active through the boot control HAL (`bootctrl.sdm660`) |
| First boot | The ABL boots the new slot with retry count 7; `update_verifier` and `boot_control` mark it successful once Android has booted |
| Fallback | A slot that is not marked successful after 7 boots is marked unbootable, and the ABL switches back to the previous slot |

A dm-verity failure does not trigger the fallback: the ABL uses AVB 1.0 on
this phone, and only AVB 2.0 failures mark a slot unbootable.
`flash.sh --switch a` or `--switch b` changes the active slot from fastboot
without writing.
