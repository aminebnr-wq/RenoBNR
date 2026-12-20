# RenoBNR — ملف متابعة المشروع (Project Progress)

> آخر تحديث: 2026-12-20 — للمطور/AI التالي: اقرأ هذا الملف أولاً ثم `PROGRESS_AR.md` إن وُجد.

## الهدف العام
إعادة بناء تطبيق RenoBNR (محطة برمجة وحدات رأس السيارات) بالكامل: ديزاين جديد، تسريع، إصلاح التحديثات، نصوص احترافية، صفحة منتج احترافية، ونقل الاستضافة إلى GitHub لتفادي قيود Firebase المجانية — مع الإبقاء على Firebase لتسجيل الدخول/التراخيص.

## ما تم إنجازه ✅

### 1) إصلاح قناة التحديثات (كانت لا تعمل)
- `my sourse code/src/WindowsApplication1/FirebaseAuthService.cs`
  - أُضيف `GitHubManifestUrl = https://raw.githubusercontent.com/aminebnr-wq/RenoBNR/main/docs/app/manifest.json`
  - `DefaultManifestUrl` أصبح يشير إلى GitHub بدل Firebase.
  - `CurrentAppVersion` = `2026.2.0`.
- `my sourse code/src/WindowsApplication1/DeltaUpdater.cs`
  - `CheckForUpdatesFromFirebaseAsync` يجرب الآن GitHub أولاً ثم أي URL من Firestore كـ fallback، ويرمي آخر خطأ إن فشلت كلها.
- **السبب الجذري لعطل التحديث**: manifest كان يُتوقع في `docs/app/` لكن الملف لم يكن موجوداً في المستودع (كان مبعثراً في `docs/` مباشرة). أُصلح الهيكل: `docs/app/RenoBNR.exe` + `docs/app/manifest.json`.

### 2) إعادة بناء الواجهة من الصفر — مشروع جديد `src-next/`
- `src-next/RenoBNR.Next.csproj`: net48 WinForms x64، يجمع **كل** ملفات المحركات من `my sourse code/src/**` + مجلد `UI/` الجديد، مع `StartupObject = RenoBNR.Next.Program`.
- `src-next/UI/Program.cs`: نقطة الدخول — يعرض `FrmModernLogin` (نفس تسجيل الدخول Firebase/HWID)، يملأ `GlobalData`، ثم يفتح الشل الجديد.
- `src-next/UI/FrmRenoShell.cs`: الواجهة الرئيسية الجديدة — sidebar داكن، 5 صفحات (الرئيسية/الأجهزة/مركز الأدوات/التحديثات/حول)، فحص أجهزة ADB/WiFi، معلومات الجهاز، إجراءات سريعة، فحص تحديثات بديالوج `FrmDeltaUpdate`، وسجل مدمج `FrmLogPanel`.
- `src-next/UI/ToolCatalog.cs`: كتالوج ~25 أداة يفتح نماذج الأدوات القديمة (`Frm*`) من داخل الشل الجديد.
- البناء ناجح: `src-next/bin/Release/RenoBNR.exe` (≈11.7 MB).

### 3) صفحة المنتج (index.html)
- `_gh/RenoBNR/docs/index.html`: صفحة هبوط احترافية كاملة (RTL عربي): hero، إحصائيات، مزايا، خطوات، منصات، قناة تحديثات تجلب manifest مباشرة بـ fetch، FAQ، footer.
- `_gh/RenoBNR/index.html`: نفس الصفحة بروابط مطلقة للمستودع (تُعرض على github.com).

### 4) النشر على GitHub
- `_gh/RenoBNR` هو clone المستودع `github.com/aminebnr-wq/RenoBNR`.
- نُشر: `index.html`, `docs/index.html`, `docs/app/RenoBNR.exe` (البناء الجديد 2026.2.0), `docs/app/manifest.json` (version 2026.2.0, sha256 mới), `docs/README.md`, `PROGRESS.md`.

## كيف تُبنى الواجهة الجديدة
```bash
cd src-next
dotnet build RenoBNR.Next.csproj -c Release
# الناتج: src-next/bin/Release/RenoBNR.exe
```
ملاحظة: `System.Resources.Extensions 4.7.1` + `GenerateResourceUsePreserializedResources=true` مطلوبان لأن resx فيها صور.

## ما تبقى / مهام قادمة ⬜

### أ) داخل التطبيق
1. **نقل الأدوات تدريجياً إلى الشل**: حالياً `ToolCatalog` يفتح نماذج `Frm*` القديمة داخل الشل. الخطوة التالية: إعادة كتابة كل أداة كـ UserControl/Panel داخل `FrmRenoShell` ثم حذف النماذج القديمة.
   - الأولوية: `FrmGeelyUdsServices`, `FrmAppDebloater`, `FrmDeveloperTerminal`, `FrmScrcpy`.
2. **`FrmMain` الكلاسيكي** ما زال متاحاً من مركز الأدوات ("اللوحة الكاملة") — يُنصح بإزالته بعد اكتمال النقل.
3. **تسريع إضافي**: مراجعة `DependencyManager`/`EnsureAppsProvisionedForCurrentSession` (كانت تُستدعى في form4) — الشل الجديد لا يستدعيها بعد؛ تحقق أن كل الأدوات تعمل بدونه أو أضف التهيئة عند الحاجة.
4. **الـ resx**: الموارد مربوطة بأسماء قد لا تطابق ما تتوقعه النماذج القديمة (خارج project cone) — إن ظهرت صور/نصوص ناقصة في نموذج قديم، اضبط `LogicalName` لكل resx.
5. **الإعدادات**: صفحة إعدادات غير موجودة بعد (لغة، مسارات، سلوك التحديث).
6. **الاختبارات**: اختبر على جهاز حقيقي: دخول Firebase، فحص الأجهزة USB/WiFi، كل أداة في ToolCatalog، التحديث end-to-end.

### ب) الموقع والاستضافة
7. **المستودع خاص (Private) حالياً — يجب تحويله إلى Public**: تحقق 2026-12-20: `github.com/aminebnr-wq/RenoBNR` يرجع 404 للزوار و`raw.githubusercontent.com` لا يعمل بدون توكن، لذلك قناة التحديثات والموقع لن يعملا للجمهور حتى تحويل المستودع إلى Public:
   - GitHub → Repo → Settings → General → Danger Zone → Change visibility → Public.
   - بعدها فعّل Pages: Settings → Pages → Source: Deploy from a branch → Branch: main /docs → الموقع على `https://aminebnr-wq.github.io/RenoBNR/`.
   - بديل إن أردت إبقاءه خاصاً: انقل `docs/` إلى Vercel/Netlify (يعملان مع المستودعات الخاصة) وغيّر `GitHubManifestUrl` في `FirebaseAuthService.cs` و`manifest.json baseUrl` إلى الدومين الجديد.
8. **Firebase**: أبقِ Firebase للاستضافة الحالية `renotech-c03a8.web.app` (الموقع القديم ما زال يعمل) وللمصادقة/التراخيص — لا تغيّر `firebase-license.json`.
   - عند الحاجة للنقل إلى Vercel: انشر مجلد `_gh/RenoBNR` (أو docs/) كموقع static.
9. **الحد الأقصى لملف GitHub Pages**: ملف ~100MB مسموح؛ RenoBNR.exe ~12MB جيد. تنبيه: GitHub يرفض ملفات >100MB في git عادي — لا ترفع ملفات `Apps/` الضخمة للمستودع.

### ج) عمليات النشر Future
10. عند إصدار جديد: ابنِ `src-next` → انسخ `RenoBNR.exe` إلى `_gh/RenoBNR/docs/app/` → حدّث `manifest.json` (version + sha256 + size) → commit + push. التطبيق يلتقط التحديث تلقائياً.
11. `FinalRelease/App` و `docs/app` (جذر المشروع) نسخ قديمة — زامنها مع آخر بناء عند الحاجة.

## بنية الملفات المهمة
```
my sourse code/src/          ← السورس الكامل (محركات + نماذج قديمة) — يبني بنجاح
src-next/                    ← مشروع الواجهة الجديدة (يبني RenoBNR.exe)
src-next/UI/                 ← Program.cs, FrmRenoShell.cs, ToolCatalog.cs
_gh/RenoBNR/                 ← clone GitHub (main)
_gh/RenoBNR/docs/index.html  ← صفحة المنتج (GitHub Pages)
_gh/RenoBNR/docs/app/        ← RenoBNR.exe + manifest.json (قناة التحديث)
FinalRelease/                ← نسخ الإصدار السابقة + سكربتات Firebase
```
