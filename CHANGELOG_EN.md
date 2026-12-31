# Full Changelog — NileOS (HyperOS 4.0) — Final Fastboot Release

**Version:** `OS4.0.8.0.XKLCNXM` (shown in Settings as `4.0.8.0.XKLCNXM.D02`)  
**OS:** Android 17 (`SDK 37.0`) | **Build ID:** `CP4A.261205.010` | **Security Patch:** `2026-12-05`  
**Supported Devices:** Redmi Note 10S / Poco M5s (`rosemary` / `secret` / `maltose`) — dumped from `secret` (`M2101K7BG`)  
**Kernel:** `HyperKernel Native 0383ba4d` (`24.0-lineage` / `hyperkernel_00420270101-KazeSU`, `4.19.325`, `MPMM=2`)  
**Release Date:** `2026-12-31`  
**Package Type:** **FASTBOOT (GUI-Only Installer — PC flasher, NOT a Recovery/OTA zip)**  
**File Name:** `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip`  
**Size:** `7,660,755,957` bytes (`7.13 GiB` / `7,306 MiB`, Zip64)  
**SHA-256:** `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b`  
**MD5:** `d657f79bae1be4aea0d5c5aae81c278b`

> **Official Google Drive Downloads:**
> - **Drive Page (Browser / Mirror):** https://drive.google.com/file/d/1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h/view?usp=sharing
> - **Direct Download (`HTTP 200`, `accept-ranges: bytes`):** https://drive.usercontent.google.com/download?id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h&export=download&confirm=t
> - **Mirror (`uc`):** https://drive.google.com/uc?export=download&id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h

> **Architecture Note:** Built as **EROFS FULL (`lz4hc,level=9`)** (`SELinux: Enforcing`, clean `secilc`, **`0` unintended diffs** across all dynamic partitions). Underlying platform is Android 17 (`SDK 37.0`, originally `CP2A.260605.016` / `OS4.0.8.0.XBNMIXM`), harmonized to `OS4.0.8.0.XKLCNXM` / `CP4A.261205.010` / `2026-12-05`.

---

## 1. New in `2026-12-31` (Final Fastboot Release)
- **HyperKernel Native (`0383ba4d`, `24.0-lineage`):**
  - Repacked `images/boot.img` (`833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d`) with `hyperkernel_00420270101-KazeSU` while preserving the EROFS ramdisk.
  - Tunings baked natively into the kernel (surviving factory reset):
    - Network: `fq_codel` (`quantum 1454`), `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, `8 MiB` buffers, `bpf_jit_harden=1`, `wlan0 MTU 1440`.
    - `MT6631`: `PowerSave=0` and `AdvPws=0` natively disabled.
    - Storage & VM: `UFS 2.2 deadline` (`iostats=0`, `rq_affinity=2`, `read_ahead_kb=256`, `read_expire=100ms`, `write_expire=1500ms`), `zram read_ahead_kb=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`.
    - Performance: `hyper_profiles v2.3 performance` active, `screen_off_profile=0` (`balanced`), safe stock ceilings `774–2000 MHz` (LITTLE) / `919–2050 MHz` (BIG), GPU `420–900 MHz`.
- **RC / Script Cleanup (`product_a` & `vendor_a`):**
  - Removed obsolete `init.rosemary.hyperprofiles.rc`, `init.rosemary.smoothui.rc`, `init.secret.connfix.rc`, and `secret-connfix.xml`.
  - Moved `audio.timecheck` (`timeout_duration_ms=10000`, `second_chance_duration_ms=5000`) to `/product/etc/build.prop` (`0600 0:0`).
  - Moved `persist.vendor.connsys.coredump.mode=1` to `/vendor/build.prop`.
  - Moved `sdc` queue tuning (`iostats=0`, `read_ahead_kb=256`) to `init.mt6785.rc`.
  - Fixed `netfix.rc` (zero `$` expansion) and `rom_opt.rc` (`user root`).
- **Quick Share & `MT6631` Stability:**
  - Unblocked **Google Play Quick Share** (removed `secret-connfix.xml`).
  - Set `p2p_search_delay=500` and `p2p_go_he=0` in `p2p_supplicant_overlay.conf` to prevent Wi-Fi drops during P2P discovery/transfer.
  - Preserved `MiLink` / `Smart Hub` / `Mi Fitness` / `MIShare` with `mishare_auto_start_scan=0` and `mi_connect_service` background-restricted (`RUN_ANY_IN_BACKGROUND=ignore`).
- **Battery-Sensor Charging Thermals (`mtktsbattery`):**
  - Switched all 9 `/vendor/etc/thermal-*.conf` `MONITOR-BAT` rules from `mtktsAP` to real `mtktsbattery` (`38/40/42/44/46°C` normal, `37/39/41/43/45°C` active) + `mtktsAP` `54/58°C` overheat backstop (fixes false `~2.5W` AP throttling while preserving cell safety).
- **Strict EROFS Audit:**
  - **`0` unintended diffs** across `product_a` (`2,337` entries), `vendor_a` (`4,145` entries, EROFS `fstab.mt6785` intact), `system_a`, `system_ext_a` (`2,946` entries), and `mi_ext_a`.
  - SHA-256 verified for all 7 images inside the archive.

---

## 2. Included from `2026-12-29` Final Release
- **Kaeru v2.0.0 Default-ON:** `images/lk.img` (`8924e4e4...`, hardware Beanpod TEE `lock_state=0x1` / `verifiedbootstate=green`, `fastboot getvar is-spoofing`) + RSA-2048 signed `images/vbmeta.img` (`AVB flags=3`, `6fedb573...`), keeping Fastboot/Recovery/Root unlocked (`AGPL-3.0-or-later` patch: [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch)).
- **Hotspot / BT / Wi-Fi Direct Rename Fix:** Patched `miui.securitycenter.utils.WNCheckManager` directly in `/system_ext/framework/miui-framework.jar` (`1cf1b88f...`) under CN region (zero scripts/modules; `Settings.apk` still checks `isNetworkAvailable()` during save).
- **Native Monet Removal:** Disabled `bool/flag_monet=false` and neutered `ThemeOverlayController` directly in `MiuiSystemUI.apk` (`87428de5...`), deleted `/product/overlay/DisableMonetOverlay.apk` and `/product/etc/init/init.secret.nomonet.rc`.
- **Scroll Blur Fix:** Restored `persist.sys.background_blur_scale_hwui=25` (>4.3× pixels) and `persist.sys.self_blur_interval=16` (`60Hz`) in `/product/etc/build.prop` (`0600 0:0`).
- **Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:** Updated backend (`classes8.dex` duplicate `KeyStoreException` fix), `KaoriosToolbox.apk` (`527e9d2b...`), patched `framework.jar` (`c5e3e3ec...`) & `services.jar` (`a947bb05...`, `verifySignatures` bypass intact), `libkaoripif.so` (64-bit `57a5904a...` & 32-bit `14c5ae43...`, 16K aligned).
- **CN Setup Wizard + Google SetupWizard:** Sorted `Provision_CN.apk` (`98617f91...`, `DefaultActivity priority=10 > SetupWizard priority=5`) in `system_ext_a` with Google SetupWizard preserved.
- **`product_a` `/apex` Bootloop Fix:** `0755 root:root u:object_r:system_file:s0`.
- **NileOS Flash Studio GUI (30 languages, zero `.bat`/`.cmd`/`.sh`):** Native Win64 & Win32 (`Windows 10/11`), Linux amd64 & macOS arm64 builds with official NileOS icon, bundled `platform-tools v37.0.3` (PE32), Kaeru detection, proper `md_udc`+`metadata`+`userdata` Clean Flash format, and double `set_active a` lock.

---

## 3. System Base, Compatibility & Optimization
- **Vendor / Device Sync (`secret` / `rosemary` / `maltose`):** Fixed `6` wrong-arch `.so` libs (`→ 0`), `2` broken symlinks (`→ 0`), and `21` broken RRO overlays (`→ 0`), enabling `CellbroadcastUIResOverlay`; preserved **ST NFC** (`Nfc_st.apk`, `com.st.android.nfc_extensions*`) for NFC `rosemary`/`rosemaryp` units via `init.secret.nfc_gate.rc` (`android.hardware.nfc=false` on `secret`/`maltose`).
- **Build Naming & Security Patch:** Harmonized `OS4.0.8.0.XBNMIXM` → `OS4.0.8.0.XKLCNXM` (`4.0.8.0.XKLCNXM.D02`) and `security_patch` / build dates to `2026-12-05` (`utc=1796428800`) across all partitions & `boot_a` ramdisk.
- **~5.6s Faster Boot:** Disabled missing `opconfig`/`opcust` waits (`boot_progress_start: 17,053ms → 11,432ms`).
- **Google Play Fix & Package Audit:** Re-enabled `com.android.vending` installs/updates in `services.jar` (ad auto-install PAI stays blocked). Audited `448` packages (`0` denied `signature|privileged` permissions).
- **ART & Memory:** `speed-profile` dexopt (`post-boot`, `boot-after-ota`, `boot-after-mainline-update`, `install-bulk-secondary`, `secondary`; `first-boot=verify`), `max_cached_processes=48` via `init.secret.rom_opt.rc` (`user root`).

---

## 4. UI, Settings, Launcher, AOD & Core Apps
- **Settings (`Settings.apk`):** Custom **`Nilos – THE EGYPTIAN EDITION`** adaptive dark/light header; displays `4.0.8.0.XKLCNXM.D02`, `CP4A.261205.010`, `2026-12-05`; unlocked `isSupportDefaultCallScreening` & `isSupportUninstallSysApp`; disabled `hidePrivacyRevoke` & `AdPreferenceController`.
- **AOD (`MIUIAod.apk` + `MiuiSystemUI.apk`):** Clean `DEV-2466.1.0.1-11241948` with global/blur/depth/template gates unlocked + **8 unlocked `MiuiFullAodManager` / AOD gates** (534 B) in `MiuiSystemUI.apk`.
- **SystemUI & Global Features:** Official **`[Vo/LTE]`** status bar icon (both SIMs), `WLAN → Wi-Fi` (8 locations), RTL `e&` carrier alignment fix, `QuickAccessWalletTile`, `sensors_off` tile, `AssistManager` hints, CTA checks disabled, `NearbyUtils.supportNearby`, XiaoAI power long-press disabled.
- **Launcher:** HyperOS 4 Rust Launcher Mod v1.6 (`MiuiHome RELEASE-8.01.03.1036`, `HyperLauncherExt.apk`, 67-permission XML, Rust runtime libs).
- **Keyboard & Blur:** Enhanced Keyboard Unlocker v2.0.3 (HyperOS mode) + `MIUIFrequentPhrase.apk` iOS-style bottom blur (`subwin`, `scope=full`, `corner_dp=15`, `kb_zero=1`, `sub_alpha=1`, `bar_alpha=26`).
- **Screen Recorder (`4.16.3.9.1`):** Unlocked `15/24/30/48/60/90/120fps`, `1–200 Mbps`, internal + A2DP + dual audio, credit banner cleanly removed.
- **NileOS Updater (`com.android.updater 9.7.9`):** Integrated in `/system_ext/priv-app/Updater/` (no `sharedUserId`, `versionCode=99999`, GitHub `ota.json` v2 + SHA-256 + `DailyCheckJobService`, fixed `UpdateService`). *(Fastboot zips are PC-installed and kept `draft`/`local_only` so Updater never tries to flash them in Recovery.)*
- **Gaming:** `Joyose 2.5.48` in `/product/app/` + Game Turbo Voice Changer typo fix (`flase → true`, `youme.support=true`, `version=2`, `fpsop.game.effect.switch=true`).

---

## 5. Camera (`MiuiCamera.apk` + Native C++ Libraries)
- **Stability & Orientation:** Fixed `sus_kstat` APK-size mismatch crash, `libsdk_sr.so` post-processing crash, EXIF/JPEG orientation (`Lq7/c;.a`). Enabled rear **EIS 60fps** (`1080p/720p`).
- **Native C++ Portrait Zoom (`1.0x–2.0x`):** `/vendor/lib64/libportrait_zoom_hal.so` & `libportrait_zoom_app.so` (`ARMv8.1-A NEON`, `4-tap Catmull-Rom Bicubic`) cropping/scaling `output_bokeh`, `output_raw`, and XOR-decoded `output_depth` (`1024×768`), focus mapping, `f/` aperture UI, `ZoomRatioConverter::UpdateCaptureResultMeta` fix.
- **Native Portrait HDR (`1x` & `2x`):** Fixed `Lp6/a;->i()` (`mutexMode=1`) enabling real `ARC_LLHDR_Process ret=0` + `MiaNodeCaptureBokeh`.
- **Safe Unlocks:** Video Watermark (`h4`), OCR (`t3`), Ultra-Wide LDC (`S2`), Street MFNR (`c6`), `burst_shoot_count: 20→50`, `camera_reduce_preview_flag: 12→0`, `camera_supported_scene`, `support_auto_mirror`.
- **MovieBokeh & Live Cinematography:** Exact `ARC_RTB` aperture table matching, `MasterLiveCfg` for `OV64B40`, LiveShot/LivePhoto orientation & crash fixes.
- **Advanced Options v7:** `AdvTone`, 60fps GPU `AdvGlPreview`, `AdvVideoPipe` baking Saturation/Contrast/Sharpness directly into MP4 with identity `SurfaceTexture` matrix.
- **Camera Thermals:** Removed premature `cpu5` (`42°C`) / `cpu7` (`46°C`) AP kills and switched `MONITOR-BAT` to `mtktsbattery`.

---

## 6. Audio, Haptics & Telephony
- **IMS SMS + VoLTE/VoWiFi:** Patched `ImsService.apk` (`HidlBridge.sendImsSmsEx` → `ImsSmsMessage`, `tech=1/2`) + `system_ext_mac_permissions.xml` (`u:r:radio:s0`).
- **IRadioIms Fix:** Patched `telephony-common.jar` (zero `/slot1` & `/slot2` error spam).
- **Dolby Fix (`tombstone_04`):** Lock-free atomic (`ldrex`/`strex` + `dmb ish`) patch in `/vendor/lib/soundfx/libswdap.so` (v2).
- **Audio TimeCheck:** `timeout_duration_ms=10000`, `second_chance_duration_ms=5000` in `/product/etc/build.prop` (`0600 0:0`).
- **In-Call Proximity Audio:** `RosemaryCallAudioOverlay.apk` (`mSuspendWhenScreenOffDueToProximityConfig=false`), `screen_off_profile=0`, permanent Doze whitelist (`rosemary-call-audio.xml`) for `incallui`/`phone`.
- **Media Haptics:** Native `media_hapticsd` (`init.secret.media_haptics.rc`) + `/vendor/firmware/aw8622_f0_info.bin` (`0x01`, `208 Hz`, 10/10 waveforms).
- **Fast Dormancy:** `fd.counter` / `fd.r8.counter` raised `300 → 600` (60s) in `/vendor/build.prop`.

---

## 7. Display, Video & Network
- **SurfaceFlinger CPU Fix:** 20-byte patch in `/system_ext/lib64/libsurfaceflinger.so` (`getDisplayConnectionType`: `35×/s → 0`, `composer@2.2` CPU `27%+ → 7.0%`).
- **DisplayFeature (`libdfintf.so`):** Fixed visual styles / enhanced visuals communication.
- **Video / Dailymotion White-Screen Fix:** `debug.hwui.renderer=skiagl`, `vendor.mtk.c2.vdec.force.output.cc=1` (`init.rosemary.videofix.rc`), disabled heavy software `c2.android.av1` decoders in `/vendor/etc/media_codecs_c2.xml`.
- **Network & `MT6631` (Native Kernel + Fixed `netfix.rc`):** Removed `-dd` from `wpa_supplicant`, removed stale `persist.vendor.bluetooth.le.scan.bypass`, targeted `system_ext_sepolicy.cil` allow rule for `wlan0 mtu 1440` (`0` `avc: denied`), signed `GoogleNetworkStackResOverlay.apk` (`v2+v3`), `SecretConnFixSettingsOverlay.apk` static RRO defaults, `p2p_search_delay=500` & `p2p_go_he=0`, Google Play Quick Share unblocked.

---

## 8. Checksums (`SHA256SUMS.txt`)
```text
4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b  NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip
8924e4e4559215416b9a70a42ff607cadf3a6d84375a1b5a9c0abf978d90e556  images/lk.img
833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d  images/boot.img
557087d0a6aa056cbc2e0283a06764dea71764298c5d763633b620efc5515c6e  images/dtbo.img
6fedb57357819ed168454e9c1dd17ea8b98fad5413b356fd8c180769961be731  images/vbmeta.img
20eec1688ff42a1c9c87167c4a5ba01189597e7473f173dd51866875367cd8ca  images/vbmeta_system.img
c274dc5aef898bf4f19ec50e01e7b08858d69543f5e2b922a7ef63e37ad6efd1  images/vbmeta_vendor.img
f8ef0236a163e7f923465cf4655442086241c2e99c1bf1787bbc5849a7e53bdf  images/super.img
```

---

## 9. Important Notes & Flashing Rules
- **FASTBOOT-ONLY release** (NOT a Recovery/OTA zip — `status: "draft"` / `install_method: "local_only"` in `ota.json`).
- Extract with **7-Zip** or **WinRAR** to a short path (Zip64 archive, `7.13 GiB`).
- Requires unlocked bootloader + official **MIUI 14 firmware** (`rosemary`/`secret`/`maltose`).
- **NEVER** run `fastboot flashing lock`, and do NOT pass `--disable-verity`/`--disable-verification` when flashing `images/vbmeta.img` manually.
- Strictly excluded partitions: `nvram`, `nvdata`, `nvcfg`, `persist`, `protect1/2`, `proinfo`, `otp`, `efuse`, `seccfg`, `frp`, `userdata`, `md_udc`/`metadata`, `preloader`, `vendor_boot`.
- Not baked into `super.img`: `com.hyperos.wellbeingchooser`, `com.kousei.framework` (`/data/app/`), and KazeSU modules (`susfs_manager`, `zygisk_lsposed`).
- Excluded unstable experiments: experimental `Video HDR`, `HyperSpoof`, `2.20 GHz` OC.
