# خطة نشر التحديث على GitHub + المحدّث (Checklist)

هذا المجلد مطابق لهيكل مستودع **`FinalEditing/NilosOTA`** (`main`).

## 1. الملفات في `FinalEditing/NilosOTA` (`github_ota/`)
- `rosemary/V4/ota.json` — ملف Schema v2 الكامل للإصدار `NILEOS-ROSM-V4-008-EROFS-20261231` (`version_code: 4000803`, `status: "draft"`, `install_method: "local_only"`).
- `CHANGELOG_AR.md` — سجل التغييرات العربي الكامل (شامل تحديثات `2026-12-29` النهائية).
- `CHANGELOG_EN.md` — سجل التغييرات الإنجليزي الكامل.
- `RELEASE_NOTES_GITHUB.md` — نص جاهز للنشر في GitHub Releases / Telegram / Facebook.
- `SHA256SUMS.txt` — بصمات التحقق لجميع الصور الـ 7 والأرشيف النهائي.
- `kaeru-nileos-default-on.patch` — ملف تعديلات Kaeru للالتزام بترخيص `AGPL-3.0`.
- `portal/index.html` — صفحة بوابة المتابعة وإصدار التوكن لـ NileOS Flash Studio.
- `README.md` — الصفحة الرئيسية لمستودع `NilosOTA`.

## 2. خطوات النشر المتبقية
1. **رفع الأرشيف النهائي (`7.13 GiB`):**
   - الملف: `NileOS_rosemary_OS4.0.8.0.XKLCNXM_EROFS_FULL_FASTBOOT_20261231_FINAL_RELEASE_GUI.zip`
   - يتجاوز حد GitHub Releases (`2 GiB`)، لذلك ارفعه على **Google Drive / SourceForge / Cloudflare R2**.
2. **تحديث رابط التحميل في `rosemary/V4/ota.json` و`portal/index.html`:**
   - بدّل `download_url` بالرابط المباشر (`https://...`) مع إبقاء `install_method: "local_only"` و`status: "draft"` لحزم Fastboot (حتى لا يحاول `com.android.updater` تفليش أرشيف Fastboot في الريكفري!).
3. **إرسال إشعار المستخدمين (`ntfy.sh`):**
   - بعد وضع رابط التحميل الحقيقي، فعّل `send_push: true` وأرسل الإشعار على موضوع `nileos_rosemary_v4` عبر `https://ntfy.sh`.
4. **اختبار Clean Flash:**
   - تأكد من اختبار `Clean Flash` عبر **NileOS Flash Studio GUI** (مع `MIUI 14 Firmware` وبوتلودر مفتوح) والتأكد من `Kaeru Default-ON` + `Hotspot rename` + `Monet OFF` + `Scroll Blur` قبل التوزيع الواسع.
5. **AGPL-3.0:**
   - أضف رابط `kaeru-nileos-default-on.patch` (أو الـ fork الخاص بك من `R0rt1z2/kaeru`) في منشور الروم.
