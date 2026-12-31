# Full Changelog — NileOS (HyperOS 4.0)

**Version:** `OS4.0.8.0.XKLCNXM` (shown in Settings as `4.0.8.0.XKLCNXM.D02`)  
**OS:** Android 17 (`SDK 37.0`) | **Build ID:** `CP4A.261205.010` | **Security Patch:** `2026-12-05`  
**Supported Devices:** Redmi Note 10S / Poco M5s (`rosemary` / `secret` / `maltose`) — dumped from `secret` (`M2101K7BG`)  
**Kernel:** `HyperKernel v2.3` (`4.19.325` + `KazeSU`, `MPMM=2`)  
**Release Date:** `2026-12-29` (Final Public Release)  
**Package:** Fastboot GUI-Only Installer (`NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261229_FINAL_RELEASE_GUI.zip`, `7.13 GiB`, `SHA-256: 9706247aceca0514667bd870557361726509134f63e9d6beaeffe40982cefc89`, `MD5: 6caad66cebc05ace5dedc97c2019b9fa`)

> **Final Release Additions (`2026-12-29`):**
> - **Kaeru v2.0.0 Default-ON:** Integrated `images/lk.img` (`8924e4e4...`, hardware Beanpod TEE `lock_state=0x1` / `verifiedbootstate=green`, `fastboot getvar is-spoofing`) + RSA-2048 signed `images/vbmeta.img` (`AVB flags=3`, `6fedb573...`), keeping Fastboot, Recovery, and Root unlocked & functional (AGPL-3.0 patch included in [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch)).
> - **Hotspot / BT / Wi-Fi Direct Rename Fix:** Patched `miui.securitycenter.utils.WNCheckManager` directly inside `/system_ext/framework/miui-framework.jar` (`1cf1b88f...`) permanently fixing rename failures under CN region (zero scripts/modules; `Settings.apk` still checks `isNetworkAvailable()` during save).
> - **Native Monet Removal:** Disabled `bool/flag_monet=false` and neutered `ThemeOverlayController` directly in `MiuiSystemUI.apk` (`87428de5...`), removing `/product/overlay/DisableMonetOverlay.apk` and `/product/etc/init/init.secret.nomonet.rc` (zero overlays, zero scripts, zero SELinux denials).
> - **Scroll Blur Fix:** Restored `persist.sys.background_blur_scale_hwui=25` (>4.3× pixels) and `persist.sys.self_blur_interval=16` (`60Hz`) in `/product/etc/build.prop` (`0600 0:0`).
> - **Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:** Updated backend (`classes8.dex` duplicate `KeyStoreException` fix) + `KaoriosToolbox.apk` (`527e9d2b...`) + patched `framework.jar` (`c5e3e3ec...`) & `services.jar` (`a947bb05...`, `verifySignatures` bypass preserved) + `libkaoripif.so` (64-bit `57a5904a...` & 32-bit `14c5ae43...`, 16K aligned).
> - **CN Setup Wizard + Google SetupWizard:** Baked sorted `Provision_CN.apk` (`98617f91...`, `DefaultActivity priority=10 > SetupWizard priority=5`) into `system_ext_a` with Google SetupWizard preserved.
> - **EROFS FULL Strict Audit:** Fixed `product_a` bootloop (`/product/apex` `0755 root:root u:object_r:system_file:s0`) — **`0` unintended diffs** across `system_a` (`4,668` entries), `system_ext_a` (`2,946` entries), and `product_a` (`2,341` entries).
> - **NileOS Flash Studio GUI (30 languages, zero `.bat`/`.cmd`/`.sh`):** Native Win64 & Win32 (`Windows 10/11`), Linux amd64 & macOS arm64 builds with NileOS icon, bundled `platform-tools v37.0.3` (PE32), Kaeru detection, proper `md_udc`+`metadata`+`userdata` Clean Flash format, and double `set_active a` lock.

> **Important Technical Note:** Built as **EROFS FULL (`lz4hc,level=9`)** (`SELinux: Enforcing`, clean `secilc`). The underlying OS platform is Android 17 (`SDK 37.0`, originally `CP2A.260605.016` / `OS4.0.8.0.XBNMIXM`), harmonized to `OS4.0.8.0.XKLCNXM` / `CP4A.261205.010` / `2026-12-05`.

---

## `2026-12-31` Final Release Update (`NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip`)
- **Size:** `7,660,755,957` bytes (`7.13 GiB`) | **SHA-256:** `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b` | **MD5:** `d657f79bae1be4aea0d5c5aae81c278b`
- **HyperKernel Native (`0383ba4d`, `24.0-lineage`):** Repacked `images/boot.img` (`833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d`) with `hyperkernel_00420270101-KazeSU` while keeping EROFS ramdisk (`fq_codel`, `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, `8MiB`, `bpf_jit_harden=1`, `wlan0 MTU 1440`, `MT6631 PowerSave=0 & AdvPws=0`, `UFS deadline`, `zram ra=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`, `hyper_profiles v2.3 performance`).
- **RC / Script Cleanup (`product_a` & `vendor_a`):** Deleted `init.rosemary.hyperprofiles.rc`, `init.rosemary.smoothui.rc`, `init.secret.connfix.rc`, and `secret-connfix.xml`; moved `audio.timecheck` to `/product/etc/build.prop` (`0600`), `persist.vendor.connsys.coredump.mode=1` to `/vendor/build.prop`, `sdc queue` (`iostats=0, read_ahead_kb=256`) to `init.mt6785.rc`; fixed `netfix.rc` (zero `$` expansion) and `rom_opt.rc` (`user root`).
- **Quick Share & MT6631 Stability:** Unblocked Google Play Quick Share, set `p2p_search_delay=500` and `p2p_go_he=0` in `p2p_supplicant_overlay.conf`, kept `MiLink`/`Smart Hub`/`Mi Fitness`/`MIShare` intact with `mishare_auto_start_scan=0` and `mi_connect_service` background-restricted.
- **Battery-Sensor Charging Thermals:** Switched all 9 `/vendor/etc/thermal-*.conf` `MONITOR-BAT` rules to real `mtktsbattery` (`38/40/42/44/46°C` normal, `37/39/41/43/45°C` active) + `mtktsAP` `54/58°C` backstop.
- **EROFS Strict Audit:** `0` unintended diffs across `product_a` (`2,337` entries), `vendor_a` (`4,145` entries, EROFS `fstab` preserved), `system_a`, `system_ext_a`, and `mi_ext_a`.

---

## 1. System Base, Compatibility & Optimization
- **Vendor / Device Sync (`secret` / `rosemary`):**
  - Fixed `6` mismatched-arch `.so` libraries in `/system_ext/lib/` → **`0`**.
  - Fixed `2` broken symlinks → **`0`**.
  - Fixed `21` broken RRO overlays → **`0`**, enabling `CellbroadcastUIResOverlay` on `com.google.android.cellbroadcastreceiver`.
  - Synced `/vendor/build.prop` for `secret` while preserving **ST NFC** (`Nfc_st.apk`, `com.st.android.nfc_extensions*`) for NFC-equipped `rosemary` units via `/product/etc/init/init.secret.nfc_gate.rc` (`android.hardware.nfc = false` on `secret`/`maltose`).
- **Build Naming & Security Patch Alignment:**
  - Harmonized `OS4.0.8.0.XBNMIXM` → **`OS4.0.8.0.XKLCNXM`** (`D02` via `mi_ext`) and `security_patch` / build dates to **`2026-12-05`** (`utc=1796428800`) across `system`, `system_ext`, `product`, `vendor`, `mi_ext`, `odm`, and `boot_a` ramdisk.
- **~5.6s Faster Boot:**
  - Disabled `wait`/`mount` calls for non-existent `opconfig`/`opcust` partitions (`init.miui.opconfig.rc`, `init.miui.opcust.rc`) — `boot_progress_start: 17,053ms → 11,432ms`.
- **Google Play Fix & Package Audit:**
  - Re-enabled `com.android.vending` installs/updates in `services.jar` (`PackageInstallerService.enforceNotBlockedPaiInstall`) while keeping ad-auto-install PAI blocked.
  - Audited `448` packages across all partitions (`0` denied `signature|privileged` permissions).
- **ART & Memory Tuning:**
  - `speed-profile` for `post-boot`, `boot-after-ota`, `boot-after-mainline-update`, `install-bulk-secondary`, and `secondary` (`first-boot=verify` kept for fast initial boot).
  - `max_cached_processes=48` via `/product/etc/init/init.secret.rom_opt.rc`.
- **Monet Disabled:** Set `flag_monet=false` in `MiuiSystemUI.apk` to prevent wallpaper-driven Material You recoloring.
- **Kaorios Framework (Core System):** Integrated `KaoriosToolbox` (`2.0.6.4-g2ec97a8`) in `/system/priv-app/KaoriosToolbox/` with `framework.jar`/`services.jar`/`libkaoripif.so` hooks (`v2.0.6.4`).

---

## 2. UI, Settings, Launcher, AOD & Core Apps
- **Settings (`Settings.apk`):** Custom **`Nilos – THE EGYPTIAN EDITION`** adaptive dark (obsidian/gold) and light (ivory/alabaster) header; displays `4.0.8.0.XKLCNXM.D02`, `CP4A.261205.010`, `2026-12-05`; unlocked `isSupportDefaultCallScreening`, `isSupportUninstallSysApp`; disabled `hidePrivacyRevoke` and `AdPreferenceController`.
- **Always-On Display (`MIUIAod.apk` + `MiuiSystemUI.apk`):** Updated to clean `DEV-2466.1.0.1-11241948` with international/global/blur/depth/template gates unlocked, plus **8 unlocked `MiuiFullAodManager` / AOD gates** (534 B) in `MiuiSystemUI.apk`.
- **SystemUI & Global Features:** Official **`[Vo/LTE]`** status bar icon (replacing `[HD]`), `WLAN → Wi-Fi` (8 places), RTL `e&` carrier alignment fix, `QuickAccessWalletTile`, `sensors_off` tile, `AssistManager` hints, CTA checks disabled (`isCTARequiredLocation=0`, `getCtaSupported=0`), `NearbyUtils.supportNearby`, XiaoAI power-key long-press disabled.
- **Launcher:** HyperOS 4 Rust Launcher Mod v1.6 (`MiuiHome RELEASE-8.01.03.1036`, `HyperLauncherExt.apk`, 67-permission XML, Rust runtime libs).
- **Keyboard & Blur:** Enhanced Keyboard Unlocker v2.0.3 (HyperOS mode) + `MIUIFrequentPhrase.apk` iOS-style bottom blur bar (`subwin`, `scope=full`, `corner_dp=15`, `kb_zero=1`, `sub_alpha=1`, `bar_alpha=26`).
- **Screen Recorder (`4.16.3.9.1`):** Unlocked `15/24/30/48/60/90/120fps`, `1–200 Mbps`, internal + A2DP + dual audio, removed credit banner cleanly.
- **NileOS Native Updater (`com.android.updater 9.7.9`):** Integrated in `/system_ext/priv-app/Updater/` (no `sharedUserId`, `versionCode=99999` to block Xiaomi store auto-overwrite, GitHub `ota.json` v2 + SHA-256 verification + native `DailyCheckJobService`, fixed disabled `UpdateService`).
- **Gaming:** `Joyose 2.5.48` integrated in `/product/app/Joyose/`; fixed Game Turbo Voice Changer typo (`flase → true`, `youme.support=true`, `version=2`, `fpsop.game.effect.switch=true`).

---

## 3. Camera (`MiuiCamera.apk` + Native C++ HAL/App Libraries)
- **Stability & Orientation:** Fixed `sus_kstat` APK-size mismatch crash, `libsdk_sr.so` post-processing crash, and EXIF/JPEG orientation bug (`Lq7/c;.a`). Enabled rear **EIS 60fps** (`1080p/720p`).
- **Native C++ Portrait Zoom (`1.0x–2.0x`):** Added `/vendor/lib64/libportrait_zoom_hal.so` and `libportrait_zoom_app.so` (`ARMv8.1-A NEON`, `4-tap Catmull-Rom Bicubic`) cropping/scaling `output_bokeh`, `output_raw`, and XOR-decoded `output_depth` (`1024×768`) simultaneously, with focus-point mapping, `f/` aperture UI restored, and `ZoomRatioConverter::UpdateCaptureResultMeta` fix.
- **Native Portrait HDR (`1x` & `2x`):** Fixed `Lp6/a;->i()` (`mutexMode=1`) enabling real `ARC_LLHDR_Process ret=0` + `MiaNodeCaptureBokeh` on both `1x` and `2x`.
- **Safe `Secret` Feature Unlocks & `device_features`:** Video Watermark (`h4`), OCR (`t3`), Ultra-Wide LDC (`S2`), Street MFNR (`c6`), `burst_shoot_count: 20→50`, `camera_reduce_preview_flag: 12→0`, `camera_supported_scene=true`, `support_auto_mirror=true`.
- **MovieBokeh & Live Cinematography:** Exact `ARC_RTB` aperture table matching, `MasterLiveCfg` for `OV64B40`, LiveShot/LivePhoto orientation & crash fixes.
- **Advanced Options v7:** `AdvTone`, 60fps GPU `AdvGlPreview`, and `AdvVideoPipe` baking Video Saturation & Contrast directly into MP4 with identity `SurfaceTexture` matrix (eliminating MTK double-rotation).
- **Camera Thermal:** Relaxed aggressive `thermal-camera.conf` throttling (no longer kills `cpu5` at `42°C` AP / `cpu7` at `46°C`).

---

## 4. Audio, Haptics & Telephony
- **IMS SMS + VoLTE/VoWiFi:** Fixed `ImsService.apk` (`HidlBridge.sendImsSmsEx` → `ImsSmsMessage`, `tech=1/2`) + `system_ext_mac_permissions.xml` (`u:r:radio:s0`).
- **IRadioIms Slot Fix:** Patched `telephony-common.jar` (eliminated `IRadioIms/slot1` & `/slot2` error spam).
- **Dolby Crash Fix (`tombstone_04`):** Lock-free atomic (`ldrex`/`strex` + `dmb ish`) patch in `/vendor/lib/soundfx/libswdap.so` (v2).
- **Audio TimeCheck:** `timeout_duration_ms=10000`, `second_chance_duration_ms=5000` (`init.secret.connfix.rc`).
- **In-Call Proximity Audio Fix:** `RosemaryCallAudioOverlay.apk` (`mSuspendWhenScreenOffDueToProximityConfig=false`), `screen_off_profile=0`, permanent Doze whitelist (`rosemary-call-audio.xml`) for `incallui`/`phone`.
- **Media Haptics:** Native `media_hapticsd` (`init.secret.media_haptics.rc`) + `/vendor/firmware/aw8622_f0_info.bin` (`0x01`, `208 Hz`, 10/10 waveforms).
- **Fast Dormancy:** Raised `fd.counter` / `fd.r8.counter` from `300` (30s) → `600` (60s) in `/vendor/build.prop`.

---

## 5. Display, Video, I/O & Kernel
- **SurfaceFlinger CPU Fix:** 20-byte patch in `/system_ext/lib64/libsurfaceflinger.so` (`getDisplayConnectionType`: `35×/s` error spam → `0`, `composer@2.2` CPU `27%+ → 7.0%`).
- **DisplayFeature (`libdfintf.so`):** Fixed visual styles / enhanced visuals communication.
- **Video / Dailymotion White-Screen Fix:** `debug.hwui.renderer=skiagl`, `vendor.mtk.c2.vdec.force.output.cc=1`, disabled heavy software `c2.android.av1` decoders in `/vendor/etc/media_codecs_c2.xml`.
- **UFS 2.2 I/O Tuning (`init.rosemary.smoothui.rc`):** `deadline` on `sda/sdb/sdc`, `read_ahead_kb=256`, `iostats=0`, `rq_affinity=2`, `read_expire=100ms`, `write_expire=1500ms`, `writes_starved=4`, `fifo_batch=8`, `front_merges=1`.
- **Kernel (`HyperKernel v2.3`, `4.19.325` + `KazeSU`, `MPMM=2`):** Stock safe ceilings (`774–2000 MHz` LITTLE / `919–2050 MHz` BIG, GPU `420–900 MHz`), `hp_performance` active + `screen_off_profile=0` (`balanced`), `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`, relaxed `thermal-normal.conf` (`55°C`/`57°C` AP).

---

## 6. Wi-Fi, Bluetooth & Network (`MT6631`)
- **Network Stack (`init.rosemary.netfix.rc`):** `fq_codel` + `cubic`, `tcp_fastopen=0`, `tcp_mtu_probing=1`, tightened TCP keepalive, `8 MiB` buffers, `bpf_jit_harden=1`, balanced Doze timers, signed `GoogleNetworkStackResOverlay.apk` (`v2+v3`).
- **MT6631 Stability (`init.secret.connfix.rc`):** Removed `-dd` from `wpa_supplicant`, removed stale `persist.vendor.bluetooth.le.scan.bypass`, disabled `AdvPws`/`PowerSave` + `iw power_save off`, `wlan0 mtu 1440` with targeted `system_ext_sepolicy.cil` allow rule (`0` `avc: denied`), `SecretConnFixSettingsOverlay.apk` static RRO defaults, `secret-connfix.xml` Quick Share background override.

---

## 7. Known Notes & Excluded Items
- `com.hyperos.wellbeingchooser` (`v1.1.0`) and `com.kousei.framework` (`2.0.6.4-g3623126`) currently reside in `/data/app/` (not baked into `super.img`).
- KazeSU modules (`susfs_manager`, `zygisk_lsposed`) live in `/data/adb/modules/` and are not bundled.
- Includes `images/lk.img` (Kaeru v2.0.0 Default-ON) and RSA-2048 signed `images/vbmeta.img` (`flags=3`), while strictly excluding private/dangerous partitions: `nvram`, `nvdata`, `nvcfg`, `persist`, `protect1/2`, `proinfo`, `otp`, `efuse`, `seccfg`, `frp`, `userdata`, `md_udc`/`metadata`, `preloader`, empty `vendor_boot`.
- Rolled-back experiments NOT included: experimental `Video HDR`, `HyperSpoof`, `2.20 GHz` OC.
- Fastboot archive is **`7.13 GiB`** (`7,660,598,189` bytes, Zip64 — extract with 7-Zip / WinRAR; exceeds GitHub Releases' 2 GiB single-file limit). Requires official **MIUI 14 firmware** and unlocked bootloader — **NEVER run `fastboot flashing lock`!**
