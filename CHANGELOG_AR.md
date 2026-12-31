# سجل التغييرات الكامل — NileOS (HyperOS 4.0) — إصدار Fastboot النهائي

**الإصدار:** `OS4.0.8.0.XKLCNXM` (يُعرض في الإعدادات كـ `4.0.8.0.XKLCNXM.D02`)  
**النظام:** Android 17 (`SDK 37.0`) | **معرّف البناء:** `CP4A.261205.010` | **التصحيح الأمني:** `2026-12-05`  
**الأجهزة المدعومة:** Redmi Note 10S / Poco M5s (`rosemary` / `secret` / `maltose`) — سُحب من `secret` (`M2101K7BG`)  
**النواة:** `HyperKernel Native 0383ba4d` (`24.0-lineage` / `hyperkernel_00420270101-KazeSU`, `4.19.325`, `MPMM=2`)  
**تاريخ الإصدار النهائي:** `2026-12-31`  
**نوع الحزمة:** **FASTBOOT (GUI-Only Installer — تثبيت عبر الكمبيوتر، وليس تحديث Recovery/OTA تلقائي)**  
**اسم الملف:** `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip`  
**الحجم:** `7,660,755,957` بايت (`7.13 GiB` / `7,306 MiB`, Zip64)  
**SHA-256:** `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b`  
**MD5:** `d657f79bae1be4aea0d5c5aae81c278b`

> **روابط التحميل الرسمية (Google Drive):**
> - **صفحة التحميل (متصفح / بديل):** https://drive.google.com/file/d/1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h/view?usp=sharing
> - **رابط التحميل المباشر (`HTTP 200`, `accept-ranges: bytes`):** https://drive.usercontent.google.com/download?id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h&export=download&confirm=t
> - **رابط مرآة إضافي:** https://drive.google.com/uc?export=download&id=1xhHE0xh1SLDwpqg-YdsaVKi_r8dfnV0h

> **تنبيه معماري مهم:** الروم مبنية بصيغة **EROFS FULL (`lz4hc,level=9`)** (`SELinux: Enforcing`, `secilc` نظيف، **`0` فروقات غير مقصودة** عبر جميع الأقسام الديناميكية) مع بقاء قاعدة النظام الفعلية **Android 17 (`SDK 37.0`)** (`CP2A.260605.016` / `OS4.0.8.0.XBNMIXM` سابقًا) وتوحيد الاسم ومعرّف البناء وتاريخ التصحيح إلى `OS4.0.8.0.XKLCNXM` / `CP4A.261205.010` / `2026-12-05`.

---

## 1. الجديد في إصدار `2026-12-31` (Fastboot Final Release)
- **HyperKernel Native (`0383ba4d`, `24.0-lineage`):**
  - إعادة تجميع `images/boot.img` (`833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d`) بالكيرنل الجديد (`hyperkernel_00420270101-KazeSU`) مع الحفاظ الكامل على `EROFS ramdisk`.
  - نقل القيم الآتية مباشرة إلى الكيرنل لتعمل تلقائيًا وتعيش بعد ضبط المصنع:
    - الشبكة: `fq_codel` (`quantum 1454`), `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, بافر `8 MiB`, `bpf_jit_harden=1`, و`wlan0 MTU 1440`.
    - `MT6631`: تعطيل `PowerSave=0` و`AdvPws=0` من المصدر.
    - التخزين والذاكرة: `UFS 2.2 deadline` (`iostats=0`, `rq_affinity=2`, `read_ahead_kb=256`, `read_expire=100ms`, `write_expire=1500ms`), `zram read_ahead_kb=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`.
    - الأداء: بروفايل `hyper_profiles v2.3 performance` نشط أثناء التشغيل، `screen_off_profile=0` (`balanced`) عند إغلاق الشاشة، سقف آمن `774–2000 MHz` (LITTLE) و`919–2050 MHz` (BIG) وGPU `420–900 MHz`.
- **تنظيف ملفات `.rc` والسكربتات (`product_a` & `vendor_a`):**
  - حذف الملفات المتكررة والملغاة: `init.rosemary.hyperprofiles.rc`, `init.rosemary.smoothui.rc`, `init.secret.connfix.rc`, و`secret-connfix.xml`.
  - نقل `audio.timecheck` (`timeout_duration_ms=10000`, `second_chance_duration_ms=5000`) إلى `/product/etc/build.prop` (`0600 0:0`).
  - نقل `persist.vendor.connsys.coredump.mode=1` إلى `/vendor/build.prop`.
  - نقل ضبط طابور `sdc` (`iostats=0`, `read_ahead_kb=256`) إلى `init.mt6785.rc`.
  - إصلاح `netfix.rc` (إزالة توسّع `$` الخاطئ) و`rom_opt.rc` (`user root`).
- **Quick Share واستقرار `MT6631`:**
  - فك حظر **Google Play Quick Share** بعد حذف `secret-connfix.xml`.
  - ضبط `p2p_search_delay=500` و`p2p_go_he=0` في `p2p_supplicant_overlay.conf` لتفادي انقطاع الواي فاي أثناء البحث/الإرسال.
  - الإبقاء على منظومة `MiLink` / `Smart Hub` / `Mi Fitness` / `MIShare` مع `mishare_auto_start_scan=0` وتقييد `mi_connect_service` في الخلفية (`RUN_ANY_IN_BACKGROUND=ignore`).
- **ثيرمال الشحن الآمن (`mtktsbattery`):**
  - تحويل قواعد `MONITOR-BAT` في ملفات `/vendor/etc/thermal-*.conf` الـ 9 من `mtktsAP` إلى حساس البطارية الحقيقي `mtktsbattery` (`38/40/42/44/46°C` عادي، `37/39/41/43/45°C` نشط) مع حارس `mtktsAP` عند `54/58°C` لمنع خنق الشحن الوهمي (`~2.5W`) مع الحفاظ على حماية الخلية.
- **فحص EROFS الصارم:**
  - **`0` فروقات غير مقصودة** عبر `product_a` (`2,337` عنصر), `vendor_a` (`4,145` عنصر مع بقاء `EROFS fstab.mt6785`), `system_a`, `system_ext_a` (`2,946` عنصر), و`mi_ext_a`.
  - التحقق من SHA-256 لجميع الصور الـ 7 داخل الأرشيف (`images/lk.img`, `boot.img`, `dtbo.img`, `vbmeta.img`, `vbmeta_system.img`, `vbmeta_vendor.img`, `super.img`).

---

## 2. ميزات `2026-12-29` المشمولة بالكامل داخل هذه النسخة
- **Kaeru v2.0.0 Default-ON (تمويه حالة البوتلودر على مستوى Hardware TEE):**
  - دمج `images/lk.img` (`8924e4e4...`, `lock_state=0x1` في Beanpod TEE، `verifiedbootstate=green`، ودعم `fastboot getvar is-spoofing`) + `images/vbmeta.img` الموقّعة بـ `RSA-2048` (`AVB flags=3`، `6fedb573...`).
  - يبقي `Fastboot` والريكفري والروت مفتوحين بالكامل (ملف الباتش [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch) متوفر لترخيص `AGPL-3.0-or-later`).
- **إصلاح تغيير اسم الهوتسبوت / البلوتوث / Wi-Fi Direct:**
  - باتش `miui.securitycenter.utils.WNCheckManager` مباشرة داخل `/system_ext/framework/miui-framework.jar` (`1cf1b88f...`) للعمل الدائم مع منطقة `CN` (صفر سكربتات/موديولات؛ يظل فحص `isNetworkAvailable()` في `Settings.apk` يتطلب اتصال إنترنت أثناء الحفظ).
- **إزالة Monet / Material You نهائيًا من الملفات الأصلية:**
  - تعطيل `bool/flag_monet=false` وتعطيل `ThemeOverlayController` مباشرة داخل `MiuiSystemUI.apk` (`87428de5...`)، وحذف `/product/overlay/DisableMonetOverlay.apk` و`/product/etc/init/init.secret.nomonet.rc` (صفر أوفرلايز، صفر سكربتات، صفر رفض SELinux).
- **إصلاح Scroll Blur:**
  - استعادة `persist.sys.background_blur_scale_hwui=25` (>4.3× بيكسل) و`persist.sys.self_blur_interval=16` (`60Hz`) داخل `/product/etc/build.prop` (`0600 0:0`).
- **Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:**
  - باكند محدّث (`classes8.dex` لإصلاح تكرار `android/security/KeyStoreException`) + `KaoriosToolbox.apk` (`527e9d2b...`) + باتش `framework.jar` (`c5e3e3ec...`) و`services.jar` (`a947bb05...`, مع إبقاء تخطي `verifySignatures`) + `libkaoripif.so` (64-bit `57a5904a...` و32-bit `14c5ae43...` بمحاذاة 16K).
- **Setup Wizard الصيني + Google SetupWizard:**
  - دمج `Provision_CN.apk` (`98617f91...`, `ResourceMap` مرتّب، `DefaultActivity priority=10 > SetupWizard priority=5`) داخل `system_ext_a` مع إبقاء `Google SetupWizard`.
- **إصلاح بوتلوب `product_a`:**
  - `/product/apex` بصلاحية `0755 root:root u:object_r:system_file:s0`.
- **NileOS Flash Studio GUI (30 لغة، بدون أي `.bat`/`.cmd`/`.sh`):**
  - نسخ Windows 64-bit و32-bit (`Windows 10/11`) وLinux amd64 وmacOS arm64 بأيقونة الروم الرسمية.
  - مدمج به `platform-tools v37.0.3` (PE32)، كشف Kaeru، فورمات `md_udc`+`metadata`+`userdata` السليم في Clean Flash، وتثبيت `slot _a` مرتين.

---

## 3. هوية النظام والأساس وتوافق الهاردوير
- **توحيد هوية الجهاز وتوافق الـ Vendor (`secret` / `rosemary` / `maltose`):**
  - إصلاح `6` مكتبات `.so` بمعمارية خاطئة (`64-bit` داخل `/system_ext/lib/`) → **`0`**.
  - إصلاح رابطين رمزيين مكسورين (`2 → 0`).
  - إصلاح **`21` Overlay مكسورًا → `0`** مع تفعيل `CellbroadcastUIResOverlay` على `com.google.android.cellbroadcastreceiver`.
  - مزامنة `/vendor/build.prop` مع بورت `secret` مع الحفاظ على دعم **ST NFC** (`Nfc_st.apk` + `com.st.android.nfc_extensions*`) لنسخ `rosemary`/`rosemaryp` عبر بوابة `/product/etc/init/init.secret.nfc_gate.rc` التي تُبقي `android.hardware.nfc = false` على `secret`/`maltose`.
- **تسمية الإصدار وتاريخ التصحيح الأمني:**
  - توحيد `OS4.0.8.0.XBNMIXM` → **`OS4.0.8.0.XKLCNXM`** (`4.0.8.0.XKLCNXM.D02`) وتواريخ البناء والتصحيح الأمني إلى **`2026-12-05`** (`utc=1796428800`) عبر `system`, `system_ext`, `product`, `vendor`, `mi_ext`, `odm`, و`boot_a` ramdisk.
- **تسريع الإقلاع ~5.6 ثانية:**
  - تعطيل أوامر `wait`/`mount` للأقسام غير الموجودة `opconfig` و`opcust` داخل `init.miui.opconfig.rc` و`init.miui.opcust.rc` (`boot_progress_start`: من `17,053ms` → `11,432ms`).
- **متجر Google Play وتدقيق الحزم:**
  - إصلاح حظر تثبيتات وتحديثات `com.android.vending` داخل `services.jar` (`PackageInstallerService.enforceNotBlockedPaiInstall`) مع إبقاء حظر التثبيت التلقائي الإعلاني (`PAI`).
  - فحص **448 حزمة** عبر كل الأقسام والتأكد من **`0` صلاحيات `signature|privileged` مرفوضة**.
- **تحسينات ART والذاكرة:**
  - تفعيل `speed-profile` لـ `post-boot`, `boot-after-ota`, `boot-after-mainline-update`, `install-bulk-secondary`, و`secondary` مع إبقاء `first-boot=verify` لإقلاع أول سريع.
  - تثبيت `max_cached_processes=48` عبر `/product/etc/init/init.secret.rom_opt.rc` (`user root`).

---

## 4. الواجهة والإعدادات واللانشر والشاشة الدائمة (AOD)
- **تطبيق الإعدادات (`Settings.apk`):**
  - تصميم علوي مخصّص **`Nilos – THE EGYPTIAN EDITION`** متكيّف تلقائيًا مع الوضع الليلي (أوبسيديان + ذهبي) والوضع النهاري (عاجي + مرمر)، مع عرض `4.0.8.0.XKLCNXM.D02` و`CP4A.261205.010` و`2026-12-05`.
  - فتح `isSupportDefaultCallScreening` و`isSupportUninstallSysApp`.
  - تعطيل إخفاء `PrivacyRevocation` وإلغاء الإعلانات (`AdPreferenceController.isAvailable → 0`).
- **شاشة AOD ومحرّر شاشة القفل (`MIUIAod.apk` + `MiuiSystemUI.apk`):**
  - ترقية `/product/priv-app/MIUIAod/MIUIAod.apk` إلى النسخة النظيفة **`DEV-2466.1.0.1-11241948`** وفتح كل القيود الإقليمية والدولية (`International`/`Global`/Blur/Depth/Templates).
  - فتح **8 بوابات داخل `MiuiSystemUI.apk`** (534 بايت) لمنع إيقاف Full AOD مع قوالب `doodle` أو `maml` أو `super_wallpaper` أو خلفيات الطرف الثالث أو فيديو العمق.
- **SystemUI والمميزات الدولية (`IS_INTERNATIONAL_BUILD`):**
  - استبدال أيقونة `[HD]` بأيقونة **`[Vo/LTE]`** الرسمية في شريط الحالة للشريحتين.
  - استبدال `WLAN` بـ **`Wi-Fi`** في 8 مواضع (`MiuiWifiTile` + `WifiDetailAdapter`).
  - إصلاح اتجاه اسم الشبكة `e&` في اللغة العربية RTL (`ControlCenterCarrierText`, `CarrierTextInjector`).
  - تفعيل `QuickAccessWalletTile` وأيقونة `sensors_off` وتلميحات `AssistManager`.
  - تعطيل قيود `CTA` (`isCTARequiredLocation=0`, `getCtaSupported=0`)، تفعيل `NearbyUtils.supportNearby`، وتعطيل زر الباور المطوّل لـ XiaoAI.
- **اللانشر (`HyperOS 4 Rust Launcher Mod v1.6`):**
  - `MiuiHome.apk` (`RELEASE-8.01.03.1036`) + `HyperLauncherExt.apk` + ملف الصلاحيات الكامل ذي 67 صلاحية (`privapp-permissions-com.miui.home-mod.xml`) + مكتبات تشغيل HyperOS 4 Rust (`hyos_spawner`, `libhyper_os_flutter.so`, `librust_maml_sdk.so`, `libmisqlite3.so`).
- **لوحة المفاتيح وشريط الكيبورد الضبابي:**
  - دمج **Enhanced Keyboard Unlocker v2.0.3** (وضع HyperOS) مباشرة في النظام.
  - تعديل `MIUIFrequentPhrase.apk` لتفعيل تأثير البلور الشفاف أسفل الكيبورد افتراضيًا (`subwin`, `scope=full`, `corner_dp=15`, `kb_zero=1`, `sub_alpha=1`, `bar_alpha=26`).
- **مسجّل الشاشة (`MIUIScreenRecorder.apk` `4.16.3.9.1`):**
  - فتح جميع معدلات الإطارات (`15/24/30/48/60/90/120fps`) ومعدلات البت (`1Mbps` حتى **`200Mbps`**).
  - تفعيل الصوت الداخلي + A2DP + الصوت المزدوج (نظام + مايك).
  - إزالة قسم التوقيع/الاعتماد (`kashi_rec_credit_group`) بالكامل مع إبقاء المميزات الإضافية.
- **محدّث النظام (`com.android.updater` `9.7.9` — NileOS GitHub OTA):**
  - مدمج مباشرة في `/system_ext/priv-app/Updater/Updater.apk` بدون `sharedUserId` وبـ `versionCode=99999` لمنع استبداله من متجر شاومي.
  - مرتبط بـ `FinalEditing/NilosOTA` (`ota.json` v2) مع فحص `SHA-256` ودعم إشعارات `DailyCheckJobService` الرسمية بدون خدمة خلفية دائمة، مع إصلاح `UpdateService`.
  - *(ملاحظة: إصدارات Fastboot تُثبّت من الكمبيوتر ولا تُعرض كـ Recovery OTA داخل التطبيق حمايةً للمستخدمين).*
- **الألعاب و Joyose:**
  - دمج **`Joyose 2.5.48`** مباشرة في `/product/app/Joyose/Joyose.apk`.
  - إصلاح خطأ `flase` الإملائي وتفعيل `Voice Changer` (`ro.vendor.audio.voice.change.support=true`, `youme.support=true`, `version=2`, `fpsop.game.effect.switch=true`).

---

## 5. الكاميرا (`MiuiCamera.apk` + مكتبات C++ أصلية + `device_features`)
- **إصلاحات الاستقرار والاتجاه:**
  - إصلاح كراش فتح الكاميرا وإزالة قواعد `sus_kstat` القديمة التي كانت تكسر قراءة `MiuiCamera.apk`.
  - إصلاح كراش المعالجة بعد التصوير في `libsdk_sr.so`.
  - إصلاح اتجاه الصور وحفظ EXIF (`Lq7/c;.a` بتمرير زاوية دوران الصورة `LSh/C;.d`).
  - تفعيل **EIS على `1080p/720p 60fps`** (`pref_secret_eis_60fps`) للعدسة الخلفية الأساسية.
- **الزوم الأصلي في وضع البورتريت (`1.0x – 2.0x`) بمكتبات C++:**
  - إضافة **`/vendor/lib64/libportrait_zoom_hal.so`** و**`/vendor/lib64/libportrait_zoom_app.so`** (`ARMv8.1-A NEON`, `4-tap Catmull-Rom Bicubic`) وربطهما بـ `libmtkcam_device3_hal.so` و`libmtkcam_3rdparty.mtk.so` و`libmialgoengine.so`.
  - قص وتكبير متزامن لثلاثة مخارج: `output_bokeh` + `output_raw` + `output_depth` (`MiDepth 1024×768` مع فك/تشفير XOR الأصلي).
  - تحويل إحداثيات التركيز باللمس (`pz_hal_map_rtdof_focus`)، إصلاح `focuspoint` عند `2x` في `ZoomRatioConverter::UpdateCaptureResultMeta`، واستعادة زر فتحة العدسة `f/`.
- **الـ HDR الأصلي في وضع البورتريت (`1x` و`2x`):**
  - إصلاح `Lp6/a;->i()` (`mutexMode=1`) لتعمل معالجة **`ARC_LLHDR_Process` (`ret=0`)** فعليًا جنبًا إلى جنب مع `MiaNodeCaptureBokeh` على كل من `1x` و`2x`.
- **فتح المميزات الآمنة (`Secret.smali` + `rosemary.xml` / `secret.xml`):**
  - العلامات المائية للفيديو (`h4`), قراءة النصوص OCR (`t3`), تصحيح تشوّه العدسة العريضة Ultra-Wide LDC (`S2`), و`MFNR` في وضع الشارع (`c6`).
  - رفع `burst_shoot_count` (`20 → 50`)، `camera_reduce_preview_flag` (`12 → 0`)، تفعيل `camera_supported_scene` و`support_auto_mirror`.
- **MovieBokeh وLive Cinematography:**
  - مطابقة جدول فتحات `ARC_RTB` الحقيقي داخل `libmtkcam_3rdparty.mtk.so`.
  - إضافة `MasterLiveCfg` لعدسة `OV64B40` وإصلاح كراش واتجاه صور `Live Cinematography` و`LiveShot`/`LivePhoto`.
- **خيارات متقدمة v7 (`Advanced options`):**
  - إضافة **`AdvTone`** و**`AdvGlPreview` (معاينة GPU 60fps)** و**`AdvVideoPipe`** لحقن تعديلات التشبع اللوني (`Saturation`) والتباين (`Contrast`) والحدة (`Sharpness`) فعليًا داخل ملف الـ **MP4 المحفوظ** مع مصفوفة `SurfaceTexture` هوية لمنع الدوران المزدوج على MTK.
- **حراريات الكاميرا (`thermal-camera.conf`):**
  - إزالة الخنق الحراري المفرط الذي كان يطفئ `cpu5` عند `42°C` AP و`cpu7` عند `46°C` AP، مع تحويل قواعد البطارية إلى `mtktsbattery`.

---

## 6. الصوت والهابتك والاتصالات والمكالمات
- **إصلاح رسائل SMS مع بقاء `VoLTE` و`VoWiFi`:**
  - تعديل `ImsService.apk` (`HidlBridge.sendImsSmsEx` بتوقيع `ImsSmsMessage` و`tech=1/2`) وإضافة التوقيع في `system_ext_mac_permissions.xml` (`u:r:radio:s0`).
- **إيقاف أخطاء `IRadioIms/slot1` و`/slot2`:**
  - باتش دائم داخل `telephony-common.jar` (صفر رسائل خطأ في `dmesg`).
- **إصلاح كراش Dolby (`tombstone_04`):**
  - باتش lock-free atomic (`ldrex`/`strex` + `dmb ish`) في `/vendor/lib/soundfx/libswdap.so` (v2).
- **حماية استقرار `audioserver`:**
  - نقل `audio.timecheck.timeout_duration_ms=10000` و`second_chance_duration_ms=5000` إلى `/product/etc/build.prop` (`0600 0:0`).
- **إصلاح تقطّع صوت المكالمات عند حركة الجهاز:**
  - `RosemaryCallAudioOverlay.apk` (`mSuspendWhenScreenOffDueToProximityConfig=false`).
  - ضبط `screen_off_profile=0` (`balanced`) بدل `powersave` لمنع خنق المعالج أثناء المكالمة.
  - استثناء Doze الدائم (`rosemary-call-audio.xml`) لـ `com.android.incallui` و`com.android.phone`.
- **الميديا هابتك (`media_hapticsd` + `aw8622`):**
  - تشغيل `media_hapticsd` تلقائيًا من النظام عبر `init.secret.media_haptics.rc` و`secret_media_haptics.sh` للاستجابة الحية لإيقاع الفيديو والصوت.
  - إضافة ملف المعايرة `/vendor/firmware/aw8622_f0_info.bin` (`0x01`, `208 Hz`, تحميل 10/10 waveforms بنجاح).
- **تحسين Fast Dormancy للداتا:**
  - رفع `persist.vendor.radio.fd.counter` و`fd.r8.counter` من `300` (30ث) → **`600`** (60ث) في `/vendor/build.prop`.

---

## 7. العرض والفيديو والشبكة
- **إيقاف سبام `SurfaceFlinger` (`35×/ثانية → 0`):**
  - باتش 20 بايت في `/system_ext/lib64/libsurfaceflinger.so` (`HidlComposer::getDisplayConnectionType`) خفّض استهلاك `composer@2.2-service` من `27%+` → **`7.0%`**.
- **إصلاح `DisplayFeature` (`libdfintf.so`):**
  - إصلاح التواصل مع `DisplayFeature` للأوضاع البصرية و`Visual style`.
- **إصلاح الشاشة البيضاء في Dailymotion/Vulkan وتهنيج الفيديو:**
  - ضبط `debug.hwui.renderer=skiagl` و`vendor.mtk.c2.vdec.force.output.cc=1` (`init.rosemary.videofix.rc`).
  - تعطيل مفككات `c2.android.av1` البرمجية الثقيلة في `/vendor/etc/media_codecs_c2.xml`.
- **استقرار الشبكة و`MT6631` (مدمج في الكيرنل + `netfix.rc` المصلح):**
  - إزالة فلاغ التشخيص `-dd` من `wpa_supplicant` (`android.hardware.wifi.supplicant-service.rc`).
  - حذف خاصية `persist.vendor.bluetooth.le.scan.bypass` القديمة من `/system/build.prop`.
  - قاعدة SELinux الدقيقة في `system_ext_sepolicy.cil` لـ `wlan0 mtu 1440` (**`0` أخطاء `avc: denied`**).
  - `GoogleNetworkStackResOverlay.apk` (موقّع `v2+v3`) و`SecretConnFixSettingsOverlay.apk` (RRO افتراضي: `ble_scan_always_enabled=0`, `wifi_scan_always_enabled=0`, `wifi_sleep_policy=2`, `mobile_data_always_on=0`).
  - `p2p_search_delay=500` و`p2p_go_he=0` في `p2p_supplicant_overlay.conf`، وفك حظر Google Play Quick Share مع إبقاء خدمات `MiLink`/`Smart Hub`/`Mi Fitness`/`MIShare`.

---

## 8. بصمات الصور داخل الأرشيف (`SHA256SUMS.txt`)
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

## 9. ملاحظات مهمة وطريقة التثبيت
- حزمة **Fastboot فقط** (ليست ملف Recovery/OTA تلقائي — `status: "draft"` / `install_method: "local_only"` في `ota.json` لحماية تطبيق الـ Updater من محاولة تفليشها في الريكفري).
- فك الضغط بـ **7-Zip** أو **WinRAR** إلى مسار قصير (الأرشيف **Zip64** بحجم `7.13 GiB`).
- يتطلب بوتلودر حقيقي **مفتوح (Unlocked)** وفيرموير **MIUI 14 رسمي** (`rosemary` / `secret` / `maltose`).
- ⚠️ **ممنوع** تنفيذ `fastboot flashing lock` إطلاقًا، ولا تضف `--disable-verity`/`--disable-verification` عند تفليش `images/vbmeta.img` يدويًا.
- البارتيشنات الخاصة والخطرة مستبعدة تمامًا (`nvram`, `nvdata`, `nvcfg`, `persist`, `protect1/2`, `proinfo`, `otp`, `efuse`, `seccfg`, `frp`, `userdata`, `md_udc`/`metadata`, `preloader`, `vendor_boot`).
- التطبيقات/الموديولات غير المدمجة: `com.hyperos.wellbeingchooser`, `com.kousei.framework` (`/data/app/`), وموديولات `KazeSU` (`susfs_manager`, `zygisk_lsposed`).
- التجارب غير المستقرة المستبعدة: `Video HDR` التجريبي، `HyperSpoof`، وكسر السرعة `2.20 GHz`.
