# أدوات توفير التوكنات — sqz + tokenfold
ثُبّتت 2026-12-28 بموافقة المستخدم الصريحة بعد إخباره بخطر تنفيذ كود خارجي.
بيئة معزولة: `~/workspace/tools/token-saving/venv` (sqz 2.2.0، tokenfold 0.7.0 من PyPI).
لا مفاتيح، لا صلاحيات نظام. sqz يجلّب ثنائي Rust من إصدارات GitHub الرسمية عند أول تشغيل (بلا تحقق checksum — خطر موثّق)؛ لوحة تحكمه محلية 127.0.0.1 فقط. tokenfold محلي، telemetry بلا عناوين شبكية في الكود المفحوص.

## الاستعمال
- لوغات/مخرجات أوامر طويلة مكررة: `cat file.log | ~/workspace/tools/token-saving/venv/bin/sqz compress`
  تنبيه: التشغيل الثاني لنفس المحتوى يرجع مرجع dedup فقط (`§ref:...§`) ويُسترجع بـ `sqz expand`.
- JSON/جداول: 
  `~/workspace/tools/token-saving/venv/bin/python -c "import tokenfold,sys; print(tokenfold.prepare(sys.stdin.read()).output)" < data.json`
  الاسترجاع: `tokenfold.restore(output)`.

## قياسات فعلية 2026-12-28
- sqz على لوغ 202 سطر مكرر + خطأ ومسار: 4838 ← 2826 توكن (توفير 41%)، سطر ERROR والمسار محفوظان.
- tokenfold على JSON من 100 صف موحّد: 5802 ← 4603 توكن (توفير 20.7%)، lossless، والاسترجاع أعاد الأصل مطابقا تماما.
