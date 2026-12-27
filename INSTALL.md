# Install, update and remove AssignmentZ 0.3.3

Download the installer and SHA256SUMS.txt from the AssignmentZ v0.3.3 release. Compare the entire SHA-256 with the trusted release record. On Windows run `certutil -hashfile "PATH_TO_FILE" SHA256`. A hash checks the bytes. Obtain the expected value independently of an untrusted file. Stop on any mismatch.

## Windows x64

1. Save and close both apps. Back up the entire AssignmentZ folder under your Windows Documents known folder, including teacher and student subfolders, and any exports saved elsewhere. Protect the backup. Remain in the same Windows account. OS credentials are separate.
2. Choose `AssignmentZ-Teacher-Windows-x64-0.3.3-Setup.exe` or `AssignmentZ-Student-Windows-x64-0.3.3-Setup.exe`. Both are **unsigned**. An unknown publisher or SmartScreen warning is possible. The name AlaAsas in file properties is not verified by a certificate. If unsure, blocked by policy or asked for administrator rights, stop and contact support. Keep security protections enabled.
3. Run the verified installer as the current user. Choose the desktop shortcut if wanted, then Install and Finish. Start **AssignmentZ Teacher** or **AssignmentZ Student** from Start. Open files inside the app. File defaults are unchanged.
4. Get updates manually from the website. Back up, close the app and run the newer same-role installer without removing the previous per-user release. Check work before retiring any old program copies. A portable engineering folder or older machine-wide Teacher install may have independent shortcuts. Keep its data and use the new Start entry. Never run two copies against the same workspace.
5. To remove one role, close it and select Settings → Apps → Installed apps → its exact name → Uninstall. Your documents, saved work, exports and credential storage remain. Uninstall does not cancel a subscription, release a device or erase private data. Reinstall under the same user and sign in if prompted. If an unmanaged folder blocks installation, preserve and move it aside after checking its contents.

## Android Student

Use the verified app-signed `AssignmentZ-Student-Android-0.3.3.apk` on Android 7.0 or later with a supported processor. A developer may verify the signer with `apksigner verify --print-certs FILE.apk`. The app certificate SHA-256 is `72:30:54:3A:E1:B8:D6:B4:4E:29:E9:C9:61:5A:BB:3D:5F:54:2B:63:BD:86:1E:10:D8:0F:7D:1F:21:22:EA:1C`.

Open the verified APK in Files, allow this source to install apps only if necessary, then restore the previous permission. Keep Play Protect enabled. Respect device and regional restrictions. Open AssignmentZ Student and use **Open assignment file**. For an update, back up first and install the newer same-signer APK over the current copy. Stop on a signature conflict. **Uninstalling Android Student can erase local work.**

### One-time switch from an engineering build

1. Keep the old installation while you gather original blank assignments, original attachments and any separate exports. In each eligible workspace choose **Review → Export submission file**, save outside the app, copy to secure independent storage and verify the files are readable. Export can lock student identity. Deliver completed work to the teacher through the normal channel. An internal recovery copy alone is unsafe.
2. An exported submission can only open its matching local workspace. It cannot recreate that workspace on a fresh installation. There is no supported full restore of drafts, attempt state, settings or internal recovery copies. Retain unfinished work on the old installation and postpone removal if any loss is unacceptable.
3. Only after the permanent APK is verified, backups checked and the owner explicitly approves the loss of remaining local data, remove the incompatible debug edition via Android Settings. Install the verified release. Retrieve external files, then open the original blank assignment to start a new attempt with teacher agreement. Give exported submissions to Teacher for import. Never edit submission identifiers to force a match.
4. For the next higher build, save a synthetic workspace first. Update in place, reopen offline, check answers and attachments and confirm a new export works. If the OS requests removal, stop.

## التثبيت والتحديث وإلغاء التثبيت

نزّل ملف التثبيت وملف SHA256SUMS.txt من إصدار AssignmentZ v0.3.3. قارن بصمة SHA-256 كاملة بالسجل الموثوق. في ويندوز استخدم الأمر `certutil -hashfile "PATH_TO_FILE" SHA256`. توقّف عند أي اختلاف.

### ويندوز 64 بت

1. احفظ العمل وأغلق التطبيقين. انسخ مجلد AssignmentZ كاملًا من «المستندات» بما فيه مجلدا المعلّم والطالب والملفات المصدّرة خارجه إلى مكان آمن. استخدم حساب ويندوز نفسه. بيانات الدخول محفوظة بشكل منفصل.
2. اختر مثبّت Teacher للمعلّم أو Student للطالب. **المثبّتان غير موقّعين**. قد يظهر تحذير SmartScreen أو ناشر غير معروف. الاسم في خصائص الملف لا يثبت هوية الناشر. إذا شككت في المصدر أو منع النظام التثبيت أو طلب صلاحيات المدير فتوقّف واتصل بالدعم. لا تعطّل الحماية.
3. شغّل المثبّت للمستخدم الحالي واختر اختصار سطح المكتب إن أردت، ثم ثبّت التطبيق وافتحه من قائمة ابدأ. افتح الملفات من داخل التطبيق. لن تتغيّر إعدادات فتح الملفات الافتراضية.
4. للتحديث اليدوي نزّل المثبّت الأحدث لنفس التطبيق، وخذ نسخة احتياطية وأغلق التطبيق ثم ثبّت التحديث فوق الإصدار السابق. قد تبقى اختصارات النسخة التجريبية أو المثبّتة لكل المستخدمين. تحقّق من عملك قبل الاستغناء عنها ولا تشغّل نسختين على نفس البيانات.
5. للإزالة أغلق التطبيق واختر الإعدادات ← التطبيقات ← التطبيقات المثبّتة ← اسم التطبيق ← إلغاء التثبيت. تبقى ملفاتك وإعداداتك وبيانات الدخول. لا تُلغي الإزالة الاشتراك ولا تحرّر الجهاز. أعد التثبيت بالحساب نفسه وسجّل الدخول إذا طُلب منك ذلك.

### أندرويد والانتقال من النسخة التجريبية

1. يتطلب تطبيق الطالب أندرويد 7.0 أو أحدث ومعالجًا مدعومًا. تحقّق من ملف APK وبصمة شهادة التطبيق المذكورة أعلاه. افتحه من مدير الملفات واسمح بالتثبيت لهذا المصدر عند الحاجة فقط، ثم أعد الإذن إلى حالته السابقة. أبقِ الحماية مفعّلة.
2. إذا كانت لديك نسخة تجريبية قديمة فلا تحذفها الآن. احتفظ بملفات الواجبات الأصلية والمرفقات. من كل مساحة عمل قابلة للتصدير اختر **Review** ثم **Export submission file** واحفظ الملف خارج التطبيق وانسخه إلى مكان آمن آخر وتحقّق من سلامته. قد يثبّت التصدير هوية الطالب. سلّم الملفات المكتملة للمعلّم. لا تعتمد على نسخة الاسترداد الداخلية وحدها.
3. لا يعيد ملف التسليم إنشاء مساحة العمل بعد حذفها. لا توجد استعادة كاملة للمسوّدات والمحاولات والإعدادات والنسخ الداخلية. أجّل الإزالة إذا كنت بحاجة إلى أي عمل غير مكتمل.
4. بعد التحقّق من النسخة الموقّعة والملفات المحفوظة وموافقة المالك صراحة على فقدان ما تبقّى محليًا، أزل النسخة التجريبية غير المتوافقة من إعدادات أندرويد وثبّت الإصدار الدائم. استرجع الملفات الخارجية وافتح ملف الواجب الأصلي الفارغ لبدء محاولة جديدة بموافقة المعلّم. يستورد المعلّم ملفات التسليم.
5. ثبّت التحديثات اللاحقة من الموقع فوق النسخة الحالية بالتوقيع نفسه دون حذفها. تحقّق من بقاء الإجابات والمرفقات وإمكانية التصدير دون اتصال. توقّف إذا طُلب حذف التطبيق.

للدعم راسل support@assignmentz.alaasas.com.
