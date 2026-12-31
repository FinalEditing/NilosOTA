# NileOS — HyperOS `OS4.0.8.0.XKLCNXM` (EROFS FULL — `2026-12-31` Release)

> **Redmi Note 10S / Poco M5s** (`rosemary` / `secret` / `maltose`) • **Android 17 (`SDK 37.0`)** • **Build ID:** `CP4A.261205.010` • **Security Patch:** `2026-12-05` • **HyperKernel Native `0383ba4d`** (`24.0-lineage` + `KazeSU`, `MPMM=2`)

## رابط التحميل الرسمي (Official Google Drive Download)
- **صفحة التحميل (Browser / Mirror):** https://drive.google.com/file/d/1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h/view?usp=sharing
- **رابط التحميل المباشر (`HTTP 200`, `accept-ranges: bytes`):** https://drive.usercontent.google.com/download?id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h&export=download&confirm=t
- **بديل إضافي:** https://drive.google.com/uc?export=download&id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h

## معلومات الملف والتحقق (File & Checksums)
| البند | القيمة |
| :--- | :--- |
| **File Name** | `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip` |
| **Size** | `7,660,755,957` bytes (**`7.13 GiB`** / `7,306 MiB`) — Zip64 |
| **SHA-256** | `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b` |
| **MD5** | `d657f79bae1be4aea0d5c5aae81c278b` |
| **Build ID / Incremental** | `CP4A.261205.010` / `OS4.0.8.0.XKLCNXM` (`4.0.8.0.XKLCNXM.D02` in Settings) |
| **Install Type** | **GUI-Only Fastboot** (`NileOS Flash Studio` — zero `.bat`/`.cmd`/`.sh` scripts) |
| **Layout / SELinux** | **EROFS FULL** (`lz4hc,level=9`) • `Enforcing` • `0` unintended diffs |
| **Bootloader Spoof** | **Kaeru v2.0.0 Default-ON** (`images/lk.img` + RSA-2048 signed `images/vbmeta.img`, `flags=3`) |

### بصمات الصور داخل الحزمة (`SHA256SUMS.txt`)
```text
8924e4e4559215416b9a70a42ff607cadf3a6d84375a1b5a9c0abf978d90e556  images/lk.img
833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d  images/boot.img
557087d0a6aa056cbc2e0283a06764dea71764298c5d763633b620efc5515c6e  images/dtbo.img
6fedb57357819ed168454e9c1dd17ea8b98fad5413b356fd8c180769961be731  images/vbmeta.img
20eec1688ff42a1c9c87167c4a5ba01189597e7473f173dd51866875367cd8ca  images/vbmeta_system.img
c274dc5aef898bf4f19ec50e01e7b08858d69543f5e2b922a7ef63e37ad6efd1  images/vbmeta_vendor.img
f8ef0236a163e7f923465cf4655442086241c2e99c1bf1787bbc5849a7e53bdf  images/super.img
```

## الجديد في إصدار `2026-12-31`
- **HyperKernel Native (`0383ba4d`, `24.0-lineage`):** دمج `hyperkernel_00420270101-KazeSU` داخل `images/boot.img` مع إبقاء EROFS ramdisk (`fq_codel quantum 1454`, `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, `8MiB`, `bpf_jit_harden=1`, `wlan0 MTU 1440`, `MT6631 PowerSave=0 & AdvPws=0`, `UFS deadline`, `zram ra=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`, `hyper_profiles v2.3 performance`) — مدمج في الكيرنل مباشرة ويعيش بعد ضبط المصنع.
- **تنظيف الـ `.rc` / السكربتات:** حذف `init.rosemary.hyperprofiles.rc`, `init.rosemary.smoothui.rc`, `init.secret.connfix.rc`, و`secret-connfix.xml`؛ نقل `audio.timecheck` إلى `/product/etc/build.prop`، و`persist.vendor.connsys.coredump.mode=1` إلى `/vendor/build.prop`، و`sdc queue` إلى `init.mt6785.rc`، وإصلاح `netfix.rc` (صفر `$` expansion) و`rom_opt.rc` (`user root`).
- **Quick Share + استقرار MT6631:** فك حظر **Google Play Quick Share**، وضبط `p2p_search_delay=500` و`p2p_go_he=0` في `p2p_supplicant_overlay.conf`، مع إبقاء `MiLink`/`Smart Hub`/`Mi Fitness`/`MIShare` شغالين (`mishare_auto_start_scan=0` وتقييد `mi_connect_service` في الخلفية).
- **ثيرمال الشحن الآمن (`mtktsbattery`):** تحويل قواعد `MONITOR-BAT` في ملفات `/vendor/etc/thermal-*.conf` الـ 9 من `mtktsAP` إلى حساس البطارية الحقيقي (`38/40/42/44/46°C` عادي، `37/39/41/43/45°C` نشط) مع حارس `mtktsAP` عند `54/58°C` لحل خنق الـ `~2.5W` الوهمي مع حماية الخلية.
- **مشمول من `2026-12-29`:** **Kaeru v2.0.0 Default-ON** + `vbmeta.img` الموقّعة `RSA-2048`، إصلاح الهوتسبوت (`WNCheckManager`)، إزالة Monet الأصلية (`MiuiSystemUI.apk`)، إصلاح `Scroll Blur` (`25`/`16`)، `Kaorios v2.0.6.4-g6d974b6` + `MIUIX g96423d0`، `Provision_CN` المرتّب + `Google SetupWizard`، إصلاح بوتلوب `product_a`، وفلاشر **NileOS Flash Studio GUI** (Win64/Win32/Linux/macOS، 30 لغة، بدون سكربتات).

> للسجل التفصيلي الكامل راجع [CHANGELOG_AR.md](CHANGELOG_AR.md) و[CHANGELOG_EN.md](CHANGELOG_EN.md).

## طريقة التفليش (GUI Only)
1. بوتلودر حقيقي **مفتوح (Unlocked)** + فيرموير **MIUI 14 رسمي** (`rosemary`/`secret`/`maltose`).
2. فك ضغط الأرشيف بـ **7-Zip** أو **WinRAR** إلى مسار قصير (Zip64 > 4 GB).
3. ادخل **Fastboot** وشغّل `NileOS-Flasher-GUI.exe` (Win64) أو `NileOS-Flasher-GUI-32bit.exe` (Win32) أو نسخة Linux/macOS.
4. اختر **Clean Flash** (يفعّل `Kaeru Default-ON` ويمسح `md_udc`+`metadata`+`userdata` بشكل سليم).
5. ⚠️ **ممنوع** تنفيذ `fastboot flashing lock` إطلاقاً، ولا تضف `--disable-verity`/`--disable-verification` لو بتفلش `vbmeta.img` يدوياً.
