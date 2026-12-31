# NileOS — HyperOS `OS4.0.8.0.XKLCNXM` (FASTBOOT — `2026-12-31` Final Release)

> **Redmi Note 10S / Poco M5s** (`rosemary` / `secret` / `maltose`) • **Android 17 (`SDK 37.0`)** • **Build ID:** `CP4A.261205.010` • **Security Patch:** `2026-12-05` • **HyperKernel Native `0383ba4d`** (`24.0-lineage` + `KazeSU`, `MPMM=2`) • **⚠️ FASTBOOT ONLY (GUI Flasher — ليس Recovery/OTA)**

## روابط التحميل الرسمية (Google Drive — Fastboot ZIP)
- **صفحة التحميل (متصفح / بديل):** https://drive.google.com/file/d/1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h/view?usp=sharing
- **رابط التحميل المباشر (`HTTP 200`, `accept-ranges: bytes`):** https://drive.usercontent.google.com/download?id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h&export=download&confirm=t
- **بديل إضافي (`uc`):** https://drive.google.com/uc?export=download&id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h

## معلومات الملف والتحقق
| البند | القيمة |
| :--- | :--- |
| **File Name** | `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip` |
| **Install Type** | **FASTBOOT Only (`NileOS Flash Studio GUI` — صفر `.bat`/`.cmd`/`.sh`)** |
| **Size** | `7,660,755,957` bytes (**`7.13 GiB`** / `7,306 MiB`) — Zip64 |
| **SHA-256** | `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b` |
| **MD5** | `d657f79bae1be4aea0d5c5aae81c278b` |
| **Build ID / Incremental** | `CP4A.261205.010` / `OS4.0.8.0.XKLCNXM` (`4.0.8.0.XKLCNXM.D02`) |
| **Layout / SELinux** | **EROFS FULL** (`lz4hc,level=9`) • `Enforcing` • `0` unintended diffs |
| **Bootloader Spoof** | **Kaeru v2.0.0 Default-ON** (`images/lk.img` + RSA-2048 signed `images/vbmeta.img`, `flags=3`) |

## أبرز المميزات الكاملة
- **HyperKernel Native (`0383ba4d`, `24.0-lineage` + `KazeSU`):** دمج `fq_codel (1454)`, `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, `8 MiB`, `bpf_jit_harden=1`, `wlan0 MTU 1440`, `MT6631 PowerSave/AdvPws=0`, `UFS 2.2 deadline`, `zram ra=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`, `hyper_profiles v2.3 performance` مباشرة داخل الكيرنل.
- **تنظيف `.rc` وQuick Share:** حذف `hyperprofiles.rc`/`smoothui.rc`/`connfix.rc`/`secret-connfix.xml`، نقل `audio.timecheck` و`connsys coredump` و`sdc queue` لأماكنها الصحيحة، إصلاح `netfix.rc` و`rom_opt.rc`، فك حظر **Google Play Quick Share** + `p2p_search_delay=500`/`p2p_go_he=0` مع بقاء `MiLink`/`Smart Hub`/`Mi Fitness`/`MIShare`.
- **ثيرمال الشحن الآمن (`mtktsbattery`):** تعديل ملفات `/vendor/etc/thermal-*.conf` الـ 9 لحساس البطارية الحقيقي (`38–46°C` عادي / `37–45°C` نشط) + حارس `mtktsAP 54/58°C` لحل خنق `~2.5W`.
- **Kaeru v2.0.0 Default-ON + Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:** `lk.img` (`lock_state=0x1`, `green`) + `vbmeta.img` الموقّعة `RSA-2048` + باتش [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch) (`AGPL-3.0-or-later`).
- **الواجهة والتطبيقات:** `Settings` **`Nilos – THE EGYPTIAN EDITION`**, إزالة Monet الأصلية (`MiuiSystemUI.apk`), إصلاح `Scroll Blur` (`25`/`16`), إصلاح تغيير اسم الهوتسبوت (`WNCheckManager`), `MIUIAod DEV-2466` + 8 بوابات, أيقونة `[Vo/LTE]` الرسمية + `Wi-Fi` + إصلاح RTL, `Rust Launcher Mod v1.6`, `Enhanced Keyboard v2.0.3` + بلور, مسجّل شاشة `120fps / 200Mbps`, `Joyose 2.5.48` + `Voice Changer`, `Provision_CN` المرتّب + `Google SetupWizard`, `Updater 9.7.9`.
- **الكاميرا (`MiuiCamera` + C++):** `Portrait Zoom 1.0x–2.0x` (`NEON`), `Portrait HDR (1x/2x)`, `EIS 60fps`, `MovieBokeh`, `Live Cinematography`, خيارات متقدمة `v7` (`AdvGlPreview`/`AdvVideoPipe`), `Video Watermark`/`OCR`/`UW LDC`/`Street MFNR`, وإصلاح حراريات الكاميرا.
- **الصوت والاتصالات والعرض:** `SMS` مع `VoLTE`/`VoWiFi`, إيقاف `IRadioIms`, إصلاح كراش `Dolby` (`libswdap.so`), صوت المكالمات مع الحساس, `Media Haptics 208Hz` (`aw8622`), `Fast Dormancy 60s`, باتش `SurfaceFlinger` (`27%+ → 7.0%`), `DisplayFeature`, `SkiaGL` + تعطيل `AV1` البرمجي, `ST NFC Gate`, تسريع الإقلاع `~5.6s`, وإصلاح `Google Play`.
- **الفلاشر:** `NileOS Flash Studio GUI` (Win64/Win32/Linux/macOS، 30 لغة، `platform-tools v37.0.3`، صفر سكربتات).

> للسجل التقني التفصيلي الكامل راجع [CHANGELOG_AR.md](CHANGELOG_AR.md) و[CHANGELOG_EN.md](CHANGELOG_EN.md).

## طريقة التفليش (Fastboot GUI Only)
1. بوتلودر حقيقي **مفتوح (Unlocked)** + فيرموير **MIUI 14 رسمي** (`rosemary`/`secret`/`maltose`).
2. فك الضغط بـ **7-Zip** أو **WinRAR** إلى مسار قصير (`Zip64`).
3. ادخل **Fastboot** وشغّل `NileOS-Flasher-GUI.exe` (Win64) أو `NileOS-Flasher-GUI-32bit.exe` (Win32) أو نسخة Linux/macOS.
4. اختر **Clean Flash** (يمسح `md_udc`+`metadata`+`userdata` بشكل سليم ويثبّت `slot _a`).
5. ⚠️ **ممنوع** تنفيذ `fastboot flashing lock`، ولا تضف `--disable-verity`/`--disable-verification` عند تفليش `vbmeta.img` يدوياً.
