# نشر الواجهة على tewba.seheltech.com

هذا المجلد يحتوي حزمة النشر الخاصة بالكوميت `c5e9661`
(صفحة كشف الحساب كصفحة كاملة + إبراز بطاقات نقدية الصندوق وإجمالي الديون وأرباح الحاويات
+ عنوان التبويب «مؤسسة التوبة» / «ETS TEWBA» + احتساب الدين القديم ضمن رأس المال
+ إزالة الديون المتأخرة وحالة الدين وزر السجل وتاريخ الاستحقاق
+ نافذة منبثقة مستقلة لتسجيل LIQUIDATION).

> **ملاحظة:** التغييرات واجهة فقط (Frontend). الخادم الخلفي وقاعدة البيانات لم يتغيرا،
> لذلك لا حاجة لإعادة تشغيل الـ backend.

## الملفات

| الملف | الوصف |
|---|---|
| `tewba-frontend-c5e9661.tar.gz` | محتويات `frontend/dist` جاهزة للفك في جذر الموقع |
| `deploy-tewba.sh` | سكربت نشر آمن: يتحقق من البصمة، يأخذ نسخة احتياطية، يفك الحزمة، يعمل `nginx -t` ثم يعيد التحميل |
| `README.md` | هذا الملف |

- بصمة الحزمة SHA256:
  `7bbc2554bafb612cc2796accc72d09ca3b30a1746d8a28f18ac2263a9d9ea495`
- الأصول المتوقعة بعد النشر:
  `assets/index-DF_W1uZ9.js` و `assets/index-D46rPkdH.css`

## 1) رفع الحزمة إلى السيرفر

من PowerShell على جهازك:

```powershell
scp "C:\Users\LMR\projects\GesTrans\deploy\tewba-frontend-c5e9661.tar.gz" root@62.84.188.109:/tmp/
scp "C:\Users\LMR\projects\GesTrans\deploy\deploy-tewba.sh" root@62.84.188.109:/tmp/
```

(استبدل `root` باسم المستخدم لديك إن اختلف.)

## 2) التنفيذ على السيرفر

```bash
sudo bash /tmp/deploy-tewba.sh /tmp/tewba-frontend-c5e9661.tar.gz
```

إذا لم يتمكن السكربت من اكتشاف مجلد الموقع تلقائياً:

```bash
nginx -T | grep -nE 'server_name|root '
sudo WEB_ROOT=/var/www/tewba bash /tmp/deploy-tewba.sh /tmp/tewba-frontend-c5e9661.tar.gz
```

## 3) التحقق

```bash
curl -fsS https://tewba.seheltech.com/ | grep -oE 'assets/index-[A-Za-z0-9_-]+\.(js|css)' | sort -u
```

يجب أن يظهر:

```
assets/index-DF_W1uZ9.js
assets/index-D46rPkdH.css
```

ثم افتح الموقع وسجّل الدخول كمدير:
- عنوان التبويب: «مؤسسة التوبة» في العربية و «ETS TEWBA» في الفرنسية.
- `لوحة التحكم`: البطاقات الثلاث الكبيرة (نقدية الصندوق، إجمالي الديون، أرباح الحاويات) في الصف الأول.
- `العملاء والديون` → زر `كشف حساب` يفتح صفحة `Compte client` بدل نافذة منبثقة.

## 4) الرجوع عن النشر (إن لزم)

السكربت يطبع مسار النسخة الاحتياطية بعد النشر، وبصيغة:

```bash
sudo rm -rf /path/to/site
sudo mv /path/to/site.bak-YYYYmmdd-HHMMSS /path/to/site
sudo systemctl reload nginx
```

## بناء حزمة جديدة لاحقاً

```powershell
cd C:\Users\LMR\projects\GesTrans\frontend
cmd /c npm.cmd run build
tar -czf ..\deploy\tewba-frontend-<commit>.tar.gz -C dist .
certutil -hashfile ..\deploy\tewba-frontend-<commit>.tar.gz SHA256
```

ثم حدّث `EXPECTED_SHA256` واسم الملف في `deploy-tewba.sh` وملف `README.md`.
