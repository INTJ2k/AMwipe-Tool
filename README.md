# AMwipe Tool

أداة سطح مكتب لتصفح أرشيفات RPF ومعاينة الملفات وتصديرها. هذه الصفحة للتحميل فقط، والكود المصدري غير منشور هنا.

## التحميل

اختر ملف نظامك من [الإصدارات](https://github.com/INTJ2k/AMwipe-Tool/releases).

| النظام | الملف |
| --- | --- |
| Windows x64 | `AMwipe-Tool-1.5-windows-x64.zip` |
| Linux x64 | `AMwipe-Tool-1.5-linux-x64.tar.gz` |
| Linux ARM64 | `AMwipe-Tool-1.5-linux-arm64.tar.gz` |
| macOS Apple silicon | `AMwipe-Tool-1.5-osx-arm64.tar.gz` |
| macOS Intel | `AMwipe-Tool-1.5-osx-x64.tar.gz` |

`AMwipe-Tool-1.5-SHA256SUMS.txt` فيه بصمة كل ملف.

## التشغيل

- ويندوز: فك الضغط وشغّل `rpf9-explorer.exe`. خلّ مجلد `Tools` بجانب البرنامج إذا كان موجوداً.
- لينكس: فك الأرشيف مع الإبقاء على الصلاحيات، ثم شغّل `rpf9-explorer` من المجلد.
- ماك: فك الأرشيف وافتح `rpf9-explorer.app`. التوقيع محلي وغير موثّق عند Apple.

من سطر الأوامر استخدم `rpf9-cli` الموجود داخل نفس الحزمة. شرح الاستخدام داخل `README.md` المرفق مع كل حزمة.

حزم 1.5 فيها البرنامج وأداة الأوامر. مشغلات الصوت والفيديو الأصلية غير مضمّنة. حزم ماك بدون توثيق Apple، وإذا رفض النظام فتحها فافتحها من إعدادات الخصوصية. على لينكس، إذا ما اشتغل الملف مباشرة:

```
chmod +x rpf9-explorer rpf9-cli
```

مشروع غير رسمي، وغير تابع لـ Rockstar Games أو Take-Two Interactive.
