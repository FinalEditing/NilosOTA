# NileOS — HyperOS `OS4.0.8.0.XKLCNXM` (EROFS FULL Final Public Release)

> **Redmi Note 10S / Poco M5s** (`rosemary` / `secret` / `maltose`) • **Android 17 (`SDK 37.0`)** • **Build ID:** `CP4A.261205.010` • **Security Patch:** `2026-12-05` • **HyperKernel v2.3 (`4.19.325` + `KazeSU`, `MPMM=2`)**

## معلومات الملف والتحقق (File & Checksums)
| البند | القيمة |
| :--- | :--- |
| **File Name** | `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261229_FINAL_RELEASE_GUI.zip` |
| **Size** | `7,660,598,189` bytes (**`7.13 GiB`** / `7,306 MiB`) — Zip64 |
| **SHA-256** | `9706247aceca0514667bd870557361726509134f63e9d6beaeffe40982cefc89` |
| **MD5** | `6caad66cebc05ace5dedc97c2019b9fa` |
| **Build ID / Incremental** | `CP4A.261205.010` / `OS4.0.8.0.XKLCNXM` (`4.0.8.0.XKLCNXM.D02` in Settings) |
| **Install Type** | **GUI-Only Fastboot** (`NileOS Flash Studio` — zero `.bat`/`.cmd`/`.sh` scripts) |
| **Layout / SELinux** | **EROFS FULL** (`lz4hc,level=9`) • `Enforcing` • `0` unintended metadata/SELinux diffs |
| **Bootloader Spoof** | **Kaeru v2.0.0 Default-ON** (`images/lk.img` + RSA-2048 signed `images/vbmeta.img`, `flags=3`) |

### بصمات الصور داخل الحزمة (`SHA256SUMS.txt`)
```text
8924e4e4559215416b9a70a42ff607cadf3a6d84375a1b5a9c0abf978d90e556  images/lk.img
db46747b8f32f7936fe7212b73d5e893213f51aa86287f19bd4470e4fdcc084d  images/boot.img
557087d0a6aa056cbc2e0283a06764dea71764298c5d763633b620efc5515c6e  images/dtbo.img
6fedb57357819ed168454e9c1dd17ea8b98fad5413b356fd8c180769961be731  images/vbmeta.img
20eec1688ff42a1c9c87167c4a5ba01189597e7473f173dd51866875367cd8ca  images/vbmeta_system.img
c274dc5aef898bf4f19ec50e01e7b08858d69543f5e2b922a7ef63e37ad6efd1  images/vbmeta_vendor.img
f1661ec1103c13d6a4cf36ca1b645d73897fbf8cba170bf31c37b8739d1becb3  images/super.img
```

---

## أبرز ما يميّز الإصدار النهائي (`2026-12-29`)
- **Kaeru v2.0.0 Default-ON:** مدمج مباشرة داخل `images/lk.img` مع `images/vbmeta.img` الموقّعة بـ `RSA-2048` (`AVB flags=3`) لإرجاع حالة **Locked / Green حقيقية في Beanpod TEE** (`verifiedbootstate=green`, `lock_state=0x1`) + متغير `fastboot getvar is-spoofing` — مع بقاء Fastboot والريكفري والروت مفتوحين 100%.
- **إصلاح تغيير اسم الهوتسبوت / البلوتوث / Wi-Fi Direct:** تعديل دائم داخل `miui.securitycenter.utils.WNCheckManager` في `/system_ext/framework/miui-framework.jar` للعمل مع منطقة `CN` (صفر سكربتات أو موديولات).
- **إزالة Monet الأصلية بالكامل:** تعطيل `bool/flag_monet=false` وتعطيل `ThemeOverlayController` مباشرةً داخل `MiuiSystemUI.apk`، مع حذف `DisableMonetOverlay.apk` و`init.secret.nomonet.rc` (صفر أوفرلايز/سكربتات/رفض SELinux).
- **إصلاح Scroll Blur:** استعادة دقة `SelfBlur` الأصلية (`persist.sys.background_blur_scale_hwui=25`, `persist.sys.self_blur_interval=16` @ `60Hz`) داخل `/product/etc/build.prop` (`0600`).
- **Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:** باكند محدّث (`classes8.dex` لحل تكرار `KeyStoreException`) + `KaoriosToolbox MIUIX` + `framework.jar`/`services.jar` (إبقاء تخطي `verifySignatures`) + `libkaoripif.so` (64-bit و32-bit بمحاذاة 16K).
- **Setup Wizard الصيني + Google SetupWizard:** دمج `Provision_CN.apk` (`ResourceMap` مرتّب تصاعدياً، `DefaultActivity priority=10 > SetupWizard priority=5`) مع إبقاء `Google SetupWizard`.
- **إصلاح بوتلوب `product_a` + مطابقة EROFS صارمة:** `/product/apex` بصلاحية `0755 root:root u:object_r:system_file:s0`، و**`0` فروقات غير مقصودة** عبر `system_a` (`4,668` عنصر) و`system_ext_a` (`2,946` عنصر) و`product_a` (`2,341` عنصر).
- **NileOS Flash Studio GUI (30 لغة — بدون أي سكربتات):** نسخ أصلية لـ **Windows 64-bit و32-bit (Windows 10/11)** و**Linux amd64** و**macOS arm64** بأيقونة الروم الرسمية، حزمة `platform-tools v37.0.3` (PE32)، كشف تلقائي لـ Kaeru، فورمات `md_udc`+`metadata`+`userdata` الصحيح، وتثبيت `slot _a` مرتين.
- **يشمل كل تحسينات HyperOS 4 السابقة:** واجهة `Nilos` في الإعدادات، `MIUIAod DEV-2466`، لانشر `Rust v1.6`، `Enhanced Keyboard v2.0.3`، مسجّل شاشة `120fps / 200Mbps`، كاميرا `Portrait Zoom NEON` و`HDR` و`EIS 60fps` و`AdvOptions v7`، رسائل `IMS SMS`، إصلاح `Dolby libswdap`، هابتك `208Hz`، باتش `SurfaceFlinger`، استقرار `MT6631`، `UFS 2.2`، و`HyperKernel v2.3`.

> للسجل التفصيلي الكامل راجع [CHANGELOG_AR.md](CHANGELOG_AR.md) و[CHANGELOG_EN.md](CHANGELOG_EN.md).

---

## طريقة التفليش (Flashing Instructions — GUI Only)
1. تأكد أن البوتلودر الحقيقي **مفتوح (Unlocked)** وأنك على فيرموير **MIUI 14 رسمي** (`rosemary`/`secret`/`maltose`).
2. فك ضغط الأرشيف بالكامل باستخدام **7-Zip** أو **WinRAR** إلى مسار قصير (لأنه Zip64 > 4 GB).
3. أدخل الهاتف وضع **Fastboot** (خفض الصوت + الباور) ووصّله بمنفذ USB خلفي.
4. شغّل أداة **`NileOS Flash Studio`** حسب نظامك:
   - Windows 64-bit: `NileOS-Flasher-GUI.exe`
   - Windows 32-bit: `NileOS-Flasher-GUI-32bit.exe`
   - Linux 64-bit: `./NileOS-Flasher-GUI-linux-amd64`
   - macOS ARM64: `./NileOS-Flasher-GUI-darwin-arm64`
5. اختر **Clean Flash** (موصى به — يفعّل `Kaeru TEE Spoof ON` تلقائياً ويمسح `md_udc`+`metadata`+`userdata` بشكل سليم) وانتظر **5–12 دقيقة** لأول إقلاع.

## تحذيرات مهمة وامتثال AGPL-3.0
- ⚠️ **ممنوع إطلاقاً** تنفيذ `fastboot flashing lock` أو قفل البوتلودر الحقيقي!
- عند تفليش `images/vbmeta.img` يدوياً **لا** تضف `--disable-verity` أو `--disable-verification` (التوقيع `RSA-2048` و`flags=3` مدمجان داخل الملف).
- عند تغيير اسم الهوتسبوت من الإعدادات، شغّل الإنترنت (Wi-Fi أو بيانات) لأن `Settings.apk` يفحص `isNetworkAvailable()`.
- مشروع **Kaeru** مرخّص تحت **`AGPL-3.0-or-later`** ([R0rt1z2/kaeru](https://github.com/R0rt1z2/kaeru)) — ملف التعديل الكامل مرفق في [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch).
- موديولات `/data/adb/` (`susfs_manager`, `zygisk_lsposed`) والتطبيقات الشخصية في `/data/app/` غير مدمجة داخل الروم.
