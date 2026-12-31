# سجل التغييرات الكامل — NileOS (HyperOS 4.0)

**الإصدار:** `OS4.0.8.0.XKLCNXM` (يُعرض في الإعدادات كـ `4.0.8.0.XKLCNXM.D02`)  
**النظام:** Android 17 (`SDK 37.0`) | **معرّف البناء:** `CP4A.261205.010` | **التصحيح الأمني:** `2026-12-05`  
**الأجهزة المدعومة:** Redmi Note 10S / Poco M5s (`rosemary` / `secret` / `maltose`) — سُحب من `secret` (`M2101K7BG`)  
**النواة:** `HyperKernel v2.3` (`4.19.325` + `KazeSU`, `MPMM=2`)  
**تاريخ الحزمة:** `2026-12-29` (الإصدار النهائي للمستخدمين)  
**نوع الحزمة:** Fastboot GUI-Only Installer (`NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261229_FINAL_RELEASE_GUI.zip`, `7.13 GiB`, `SHA-256: 9706247aceca0514667bd870557361726509134f63e9d6beaeffe40982cefc89`, `MD5: 6caad66cebc05ace5dedc97c2019b9fa`)

> **تحديثات الإصدار النهائي (`2026-12-29`):**
> - **Kaeru v2.0.0 Default-ON:** دمج `images/lk.img` (`8924e4e4...`, `lock_state=0x1` في Beanpod TEE، `verifiedbootstate=green`، `fastboot getvar is-spoofing`) + `images/vbmeta.img` الموقّعة بـ `RSA-2048` (`AVB flags=3`، `6fedb573...`) مع إبقاء Fastboot والريكفري والروت مفتوحين بالكامل (ملف الباتش [kaeru-nileos-default-on.patch](kaeru-nileos-default-on.patch) لترخيص `AGPL-3.0-or-later`).
> - **إصلاح تغيير اسم الهوتسبوت / البلوتوث / Wi-Fi Direct:** باتش `miui.securitycenter.utils.WNCheckManager` مباشرةً داخل `/system_ext/framework/miui-framework.jar` (`1cf1b88f...`) للعمل الدائم مع منطقة `CN` (صفر سكربتات/موديولات؛ يظل فحص `isNetworkAvailable()` في `Settings.apk` يتطلب اتصال إنترنت أثناء الحفظ).
> - **إزالة Monet نهائياً من الملفات الأصلية:** تعطيل `bool/flag_monet=false` وتعطيل `ThemeOverlayController` مباشرةً داخل `MiuiSystemUI.apk` (`87428de5...`)، وحذف `/product/overlay/DisableMonetOverlay.apk` و`/product/etc/init/init.secret.nomonet.rc` (صفر أوفرلايز/سكربتات/رفض SELinux).
> - **إصلاح Scroll Blur:** استعادة `persist.sys.background_blur_scale_hwui=25` (>4.3× بيكسل) و`persist.sys.self_blur_interval=16` (`60Hz`) داخل `/product/etc/build.prop` (`0600 0:0`).
> - **Kaorios `v2.0.6.4-g6d974b6` + MIUIX `g96423d0`:** باكند محدّث (`classes8.dex` لإصلاح تكرار `android/security/KeyStoreException`) + `KaoriosToolbox.apk` (`527e9d2b...`) + باتش `framework.jar` (`c5e3e3ec...`) و`services.jar` (`a947bb05...`, مع إبقاء تخطي `verifySignatures`) + `libkaoripif.so` (64-bit `57a5904a...` و32-bit `14c5ae43...` بمحاذاة 16K).
> - **Setup Wizard الصيني + Google SetupWizard:** دمج `Provision_CN.apk` (`98617f91...`, `ResourceMap` مرتّب، `DefaultActivity priority=10 > SetupWizard priority=5`) داخل `system_ext_a` مع إبقاء `Google SetupWizard`.
> - **إصلاح بوتلوب `product_a` + مطابقة EROFS صارمة:** `/product/apex` بصلاحية `0755 root:root u:object_r:system_file:s0`، و**`0` فروقات غير مقصودة** عبر `system_a` (`4,668` عنصر) و`system_ext_a` (`2,946` عنصر) و`product_a` (`2,341` عنصر).
> - **NileOS Flash Studio GUI (30 لغة، بدون أي `.bat`/`.cmd`/`.sh`):** نسخ Windows 64/32 (`Windows 10/11`) وLinux amd64 وmacOS arm64 بأيقونة الروم الرسمية، `platform-tools v37.0.3` (PE32)، كشف Kaeru، فورمات `md_udc`+`metadata`+`userdata` السليم، وتثبيت `slot _a` مرتين.

> **تنبيه معماري مهم:** الروم مبنية حالياً بصيغة **EROFS FULL (`lz4hc,level=9`)** (`SELinux: Enforcing`) مع بقاء قاعدة النظام الفعلية **Android 17 (SDK 37.0)** (`CP2A.260605.016` / `OS4.0.8.0.XBNMIXM` سابقًا) وتوحيد الاسم ومعرّف البناء وتاريخ التصحيح إلى `OS4.0.8.0.XKLCNXM` / `CP4A.261205.010` / `2026-12-05`.

---

## تحديث الإصدار النهائي (`2026-12-31` — `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip`)
- **الحجم:** `7,660,755,957` بايت (`7.13 GiB`) | **SHA-256:** `4a10744dfe9b846f753b82e1caeccbde8a5a55bb744b0655c05cb520f877931b` | **MD5:** `d657f79bae1be4aea0d5c5aae81c278b`
- **HyperKernel Native (`0383ba4d`, `24.0-lineage`):** إعادة تجميع `images/boot.img` (`833e8f63d1276c7663b556983c7b80dcb948db4767aad4dddd04bbe0aae11b2d`) بالكيرنل الجديد (`hyperkernel_00420270101-KazeSU`) مع إبقاء EROFS ramdisk (`fq_codel`, `cubic`, `tcp_fastopen=0`, `mtu_probing=1`, `keepalive 60/15/4`, `8MiB`, `bpf_jit_harden=1`, `wlan0 MTU 1440`, `MT6631 PowerSave=0 & AdvPws=0`, `UFS deadline`, `zram ra=0`, `swappiness=55`, `page-cluster=0`, `watermark_scale_factor=50`, `hyper_profiles v2.3 performance`).
- **تنظيف `.rc` / السكربتات (`product_a` & `vendor_a`):** حذف `init.rosemary.hyperprofiles.rc`, `init.rosemary.smoothui.rc`, `init.secret.connfix.rc`, و`secret-connfix.xml`؛ نقل `audio.timecheck` إلى `/product/etc/build.prop` (`0600`) و`persist.vendor.connsys.coredump.mode=1` إلى `/vendor/build.prop` و`sdc queue` (`iostats=0, read_ahead_kb=256`) إلى `init.mt6785.rc`؛ إصلاح `netfix.rc` (صفر `$` expansion) و`rom_opt.rc` (`user root`).
- **Quick Share + استقرار MT6631:** فك حظر Google Play Quick Share + `p2p_search_delay=500` و`p2p_go_he=0` في `p2p_supplicant_overlay.conf` + إبقاء `MiLink`/`Smart Hub`/`Mi Fitness`/`MIShare` مع `mishare_auto_start_scan=0` وتقييد `mi_connect_service` في الخلفية.
- **ثيرمال الشحن الآمن (`mtktsbattery`):** تحديث ملفات `/vendor/etc/thermal-*.conf` الـ 9 لحساس البطارية الحقيقي (`38/40/42/44/46°C` عادي، `37/39/41/43/45°C` نشط) + حارس `mtktsAP` (`54/58°C`).
- **فحص EROFS الصارم:** `0` فروقات غير مقصودة في `product_a` (`2,337` عنصر) و`vendor_a` (`4,145` عنصر مع بقاء `EROFS fstab`) و`system_a` و`system_ext_a` و`mi_ext_a`.

---

## 1. هوية النظام والأساس وتوافق الهاردوير
- **توحيد هوية الجهاز وتوافق الـ Vendor (`secret` / `rosemary`):**
  - إصلاح `6` مكتبات `.so` بمعمارية خاطئة (`64-bit` داخل `/system_ext/lib/`) → **`0`**.
  - إصلاح رابطين رمزيين مكسورين (`2 → 0`).
  - إصلاح **`21` Overlay مكسورًا → `0`**, مع تفعيل `CellbroadcastUIResOverlay` على `com.google.android.cellbroadcastreceiver`.
  - مزامنة `/vendor/build.prop` مع بورت `secret` مع الحفاظ على دعم **ST NFC** (`Nfc_st.apk` + `com.st.android.nfc_extensions*`) لنسخ `rosemary`/`rosemaryp` عبر بوابة تلقائية `/product/etc/init/init.secret.nfc_gate.rc` تُبقي `android.hardware.nfc = false` على `secret`/`maltose`.
- **تسمية الإصدار وتاريخ التصحيح الأمني:**
  - توحيد `OS4.0.8.0.XBNMIXM` → **`OS4.0.8.0.XKLCNXM`** (`D02` في `mi_ext` لتظهر `4.0.8.0.XKLCNXM.D02`) وتحديث تواريخ البناء و`security_patch` إلى **`2026-12-05`** (`utc=1796428800`) عبر `system`, `system_ext`, `product`, `vendor`, `mi_ext`, `odm`, `boot_a` ramdisk.
- **تسريع الإقلاع ~5.6 ثانية:**
  - تعطيل أوامر `wait`/`mount` للأقسام غير الموجودة `opconfig` و`opcust` داخل `init.miui.opconfig.rc` و`init.miui.opcust.rc` (`boot_progress_start`: من `17,053ms` → `11,432ms`).
- **متجر Google Play وتدقيق الحزم:**
  - إصلاح حظر تثبيتات وتحديثات `com.android.vending` داخل `services.jar` (`PackageInstallerService.enforceNotBlockedPaiInstall`) مع إبقاء حظر التثبيت التلقائي الإعلاني (`PAI`).
  - فحص **448 حزمة** عبر كل الأقسام والتأكد من **`0` صلاحيات `signature|privileged` مرفوضة**.
- **تحسينات ART والذاكرة:**
  - تفعيل `speed-profile` لـ `post-boot`, `boot-after-ota`, `boot-after-mainline-update`, `install-bulk-secondary`, و`secondary` مع إبقاء `first-boot=verify` لإقلاع أول سريع.
  - تثبيت `max_cached_processes=48` عبر `/product/etc/init/init.secret.rom_opt.rc`.
- **إزالة Monet / Material You:**
  - تعطيل `flag_monet=false` داخل `MiuiSystemUI.apk` لمنع تلون الثيم بألوان الخلفية.
- **Kaorios Framework (الأساسي مدمج في النظام):**
  - دمج `KaoriosToolbox` (`2.0.6.4-g2ec97a8`) في `/system/priv-app/KaoriosToolbox/` وباتشات `framework.jar`/`services.jar`/`libkaoripif.so` (`v2.0.6.4`). *(ملاحظة: راجع قسم الملاحظات حول التطبيق المرافق `com.kousei.framework`.)*

---

## 2. الواجهة والإعدادات واللانشر والشاشة الدائمة (AOD)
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
  - `MiuiHome.apk` (`RELEASE-8.01.03.1036`) + `HyperLauncherExt.apk` + تحديث ملف الصلاحيات الكامل ذي 67 صلاحية (`privapp-permissions-com.miui.home-mod.xml`) + مكتبات تشغيل HyperOS 4 Rust (`hyos_spawner`, `libhyper_os_flutter.so`, `librust_maml_sdk.so`, `libmisqlite3.so`).
- **لوحة المفاتيح وشريط الكيبورد الضبابي:**
  - دمج **Enhanced Keyboard Unlocker v2.0.3** (وضع HyperOS) مباشرة في النظام.
  - تعديل `MIUIFrequentPhrase.apk` لتفعيل تأثير البلور الشفاف أسفل الكيبورد افتراضيًا (`subwin`, `scope=full`, `corner_dp=15`, `kb_zero=1`, `sub_alpha=1`, `bar_alpha=26`).
- **مسجّل الشاشة (`MIUIScreenRecorder.apk` `4.16.3.9.1`):**
  - فتح جميع معدلات الإطارات (`15/24/30/48/60/90/120fps`) ومعدلات البت (`1Mbps` حتى **`200Mbps`**).
  - تفعيل الصوت الداخلي + A2DP + الصوت المزدوج (نظام + مايك).
  - إزالة قسم التوقيع/الاعتماد (`kashi_rec_credit_group`) بالكامل مع إبقاء المميزات الإضافية.
- **محدّث النظام (`com.android.updater` `9.7.9` — NileOS GitHub OTA):**
  - مدمج مباشرة في `/system_ext/priv-app/Updater/Updater.apk` بدون `sharedUserId` وبـ `versionCode=99999` لمنع استبداله من متجر شاومي.
  - مرتبط مباشرة بـ `FinalEditing/NilosOTA` (`ota.json` v2) مع فحص `SHA-256` ودعم إشعارات `DailyCheckJobService` الرسمية بدون أي خدمة خلفية دائمة.
  - إصلاح `UpdateService` (حالة تعطل عرض شاشة التحديث السوداء).
- **الألعاب و Joyose:**
  - دمج **`Joyose 2.5.48`** مباشرة في `/product/app/Joyose/Joyose.apk`.
  - إصلاح خطأ `flase` الإملائي وتفعيل `Voice Changer` (`ro.vendor.audio.voice.change.support=true`, `youme.support=true`, `version=2`, `fpsop.game.effect.switch=true`).

---

## 3. الكاميرا (`MiuiCamera.apk` + مكتبات C++ أصلية + `device_features`)
- **إصلاحات الاستقرار والاتجاه:**
  - إصلاح كراش فتح الكاميرا وإزالة قواعد `sus_kstat` القديمة التي كانت تكسر قراءة `MiuiCamera.apk`.
  - إصلاح كراش المعالجة بعد التصوير في `libsdk_sr.so`.
  - إصلاح اتجاه الصور وحفظ EXIF (`Lq7/c;.a` بتمرير زاوية دوران الصورة `LSh/C;.d`).
  - تفعيل **EIS على `1080p/720p 60fps`** (`pref_secret_eis_60fps`) للعدسة الخلفية الأساسية.
- **الزوم الأصلي في وضع البورتريت (`1.0x – 2.0x`) بمكتبات C++:**
  - إضافة **`/vendor/lib64/libportrait_zoom_hal.so`** و**`/vendor/lib64/libportrait_zoom_app.so`** (`ARMv8.1-A NEON`, `4-tap Catmull-Rom Bicubic`) وربطهما بـ `libmtkcam_device3_hal.so` و`libmtkcam_3rdparty.mtk.so` و`libmialgoengine.so`.
  - قص وتكبير متزامن لثلاثة مخارج: `output_bokeh` + `output_raw` + `output_depth` (`MiDepth 1024×768` مع فك/تشفير XOR الأصلي).
  - تحويل إحداثيات التركيز باللمس (`pz_hal_map_rtdof_focus`)، وإصلاح خلل `focuspoint` عند `2x` في `ZoomRatioConverter::UpdateCaptureResultMeta`، واستعادة زر فتحة العدسة `f/`.
- **الـ HDR الأصلي في وضع البورتريت (`1x` و `2x`):**
  - إصلاح `Lp6/a;->i()` (`mutexMode=1`) لتعمل معالجة **`ARC_LLHDR_Process` (`ret=0`)** فعليًا جنبًا إلى جنب مع `MiaNodeCaptureBokeh` على كل من `1x` و`2x`.
- **فتح المميزات الآمنة (`Secret.smali` + `rosemary.xml` / `secret.xml`):**
  - العلامات المائية للفيديو (`h4`), قراءة النصوص OCR (`t3`), تصحيح تشوّه العدسة العريضة Ultra-Wide LDC (`S2`), و`MFNR` في وضع الشارع (`c6`).
  - رفع `burst_shoot_count` (`20 → 50`)، `camera_reduce_preview_flag` (`12 → 0`)، تفعيل `camera_supported_scene` و`support_auto_mirror`.
- **MovieBokeh و Live Cinematography:**
  - مطابقة جدول فتحات `ARC_RTB` الحقيقي داخل `libmtkcam_3rdparty.mtk.so`.
  - إضافة `MasterLiveCfg` لعدسة `OV64B40` وإصلاح كراش واتجاه صور `Live Cinematography` و`LiveShot`/`LivePhoto`.
- **خيارات متقدمة v7 (`Advanced options`):**
  - إضافة **`AdvTone`** و**`AdvGlPreview` (معاينة GPU 60fps)** و**`AdvVideoPipe`** لحقن تعديلات التشبع اللوني (`Saturation`) والتباين (`Contrast`) والحدة (`Sharpness`) فعليًا داخل ملف الـ **MP4 المحفوظ** مع مصفوفة `SurfaceTexture` هوية لمنع الدوران المزدوج على MTK.
- **حراريات الكاميرا (`thermal-camera.conf`):**
  - إزالة الخنق الحراري المفرط الذي كان يطفئ `cpu5` عند `42°C` AP ويطفئ `cpu7` عند `46°C` AP.

---

## 4. الصوت والهابتك والاتصالات والمكالمات
- **إصلاح رسائل SMS مع بقاء `VoLTE` و`VoWiFi`:**
  - تعديل `ImsService.apk` (`HidlBridge.sendImsSmsEx` بتوقيع `ImsSmsMessage` و`tech=1/2`) وإضافة التوقيع في `system_ext_mac_permissions.xml` (`u:r:radio:s0`).
- **إيقاف أخطاء `IRadioIms/slot1` و`/slot2`:**
  - باتش دائم داخل `telephony-common.jar` (صفر رسائل خطأ في `dmesg`).
- **إصلاح كراش Dolby (`tombstone_04`):**
  - باتش lock-free atomic (`ldrex`/`strex` + `dmb ish`) في `/vendor/lib/soundfx/libswdap.so` (v2).
- **حماية استقرار `audioserver`:**
  - ضبط `audio.timecheck.timeout_duration_ms=10000` و`second_chance_duration_ms=5000` داخل `init.secret.connfix.rc`.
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

## 5. العرض والفيديو والأداء والكيرنل و UFS 2.2
- **إيقاف سبام `SurfaceFlinger` (`35×/ثانية → 0`):**
  - باتش 20 بايت في `/system_ext/lib64/libsurfaceflinger.so` (`HidlComposer::getDisplayConnectionType`) خفّض استهلاك `composer@2.2-service` من `27%+` → **`7.0%`**.
- **إصلاح `DisplayFeature` (`libdfintf.so`):**
  - إصلاح التواصل مع `DisplayFeature` للأوضاع البصرية و`Visual style`.
- **إصلاح الشاشة البيضاء في Dailymotion/Vulkan وتهنيج الفيديو:**
  - ضبط `debug.hwui.renderer=skiagl` (`init.rosemary.smoothui.rc`) و`vendor.mtk.c2.vdec.force.output.cc=1` (`init.rosemary.videofix.rc`).
  - تعطيل مفككات `c2.android.av1` البرمجية الثقيلة في `/vendor/etc/media_codecs_c2.xml`.
- **ضبط تخزين UFS 2.2 (`init.rosemary.smoothui.rc`):**
  - `deadline` على `sda/sdb/sdc`، `read_ahead_kb=256`، `iostats=0`، `rq_affinity=2`، `read_expire=100ms`، `write_expire=1500ms`، `writes_starved=4`، `fifo_batch=8`، `front_merges=1`.
- **النواة `HyperKernel v2.3` (`4.19.325` + `KazeSU`, `MPMM=2`):**
  - سقف المعالج الآمن للهاردوير بدون أوفركلوك خطر (`774–2000 MHz` LITTLE و`919–2050 MHz` BIG)، مع GPU `420–900 MHz`.
  - بروفايل `hp_performance` أثناء التشغيل + `screen_off_profile=0` (`balanced`) عند إغلاق الشاشة.
  - ضبط الذاكرة: `page-cluster=0`, `zram read_ahead_kb=0`, `swappiness=55`, `watermark_scale_factor=50`.
  - تخفيف سقف `thermal-normal.conf` بأمان (`55°C` للأنوية الكبيرة / `57°C` للصغيرة).

---

## 6. الواي فاي والبلوتوث والشبكة (`MT6631`)
- **استقرار الشبكة (`init.rosemary.netfix.rc`):**
  - `default_qdisc=fq_codel` + `cubic` + `tcp_fastopen=0` + `tcp_mtu_probing=1` + keepalive محكم + `rmem_max`/`wmem_max` (`8 MiB`) + `bpf_jit_harden=1` + مؤقتات `Doze` متوازنة.
  - توقيع `GoogleNetworkStackResOverlay.apk` (`v2+v3`).
- **استقرار `MT6631` / Wi-Fi / Bluetooth (`init.secret.connfix.rc`):**
  - إزالة فلاغ التشخيص `-dd` من `wpa_supplicant` (`android.hardware.wifi.supplicant-service.rc`).
  - حذف خاصية `persist.vendor.bluetooth.le.scan.bypass` القديمة من `/system/build.prop`.
  - تعطيل `AdvPws`/`PowerSave` في درايفر `MT6631` + `iw power_save off`.
  - ضبط **`wlan0 mtu 1440`** مع إضافة قاعدة SELinux الدقيقة في `system_ext_sepolicy.cil` (**`0` أخطاء `avc: denied`**).
  - `SecretConnFixSettingsOverlay.apk` (إعدادات RRO افتراضية: `ble_scan_always_enabled=0`, `wifi_scan_always_enabled=0`, `wifi_sleep_policy=2`, `mobile_data_always_on=0`).
  - `secret-connfix.xml` (تعطيل خدمات Quick Share الخلفية الافتراضية).

---

## 7. ملاحظات مهمة ومحتويات غير مدمجة داخل الروم
- التطبيق المرافق **`com.hyperos.wellbeingchooser` (`v1.1.0`)** وتطبيق **`com.kousei.framework` (`2.0.6.4-g3623126`)** مثبّتان حاليًا في `/data/app/` وليس داخل `super.img`؛ لن يتواجدا تلقائيًا بعد التثبيت النظيف ما لم يُثبّتا لاحقًا.
- موديولات **KazeSU** (`susfs_manager`, `zygisk_lsposed`) موجودة في `/data/adb/modules/` وغير مدمجة داخل الروم.
- حزمة الفاست بوت النهائية تشمل `lk.img` (Kaeru Default-ON) و`vbmeta.img` (الموقّعة `RSA-2048`) لكنها **لا** تشمل أي بارتيشنات خاصة أو خطرة (`nvram`, `nvdata`, `nvcfg`, `persist`, `protect1/2`, `proinfo`, `otp`, `efuse`, `seccfg`, `frp`, `userdata`, `md_udc`/`metadata`, `preloader`) ولا `vendor_boot` (فارغ تمامًا 0 بايت).
- تم التراجع عن التجارب غير المستقرة ولم تُضمّن في هذه النسخة: `Video HDR` التجريبي، `HyperSpoof`، وكسر السرعة `2.20 GHz`.
- حجم ملف الفاست بوت النهائي **`7.13 GiB`** (`7,660,598,189` بايت — أكبر من حد GitHub Releases البالغ 2 GiB للملف الواحد)، ويجب فك ضغطه بـ **7-Zip** أو **WinRAR** (Zip64).
- يرجى **عدم قفل البوتلودر الحقيقي إطلاقًا** (`fastboot flashing lock`) بعد التفليش، ويتطلب التثبيت فيرموير **MIUI 14 رسمي**.
