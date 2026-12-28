# JARVIS Desktop

يدير [@alkingking5034-coder](https://github.com/alkingking5034-coder) هذه النسخة. الفرع الرئيسي للتطوير والإصدارات هو `main`.

مساعد عربي لويندوز 64 بت. جرّب «يا جارفيس عندي ١٢ طلب والهدف ١٦»، «ذكرني بعد ١٥ دقيقة بالاجتماع» أو «افتح الحاسبة». تشتغل الأوامر السريعة من غير نموذج، وتقدر تضيف محادثة محلية وتشغّل الترحيب بتصفيقتين.

## التشغيل على ويندوز

- **الحزمة الجاهزة** تتضمن الملف **JARVIS.exe** وملفات الصوت. اتبع خطوات التشغيل أدناه.
- **الكود المصدري** شغّل **Start JARVIS.cmd** بعد تثبيت [uv](https://docs.astral.sh/uv/). يحتاج الإعداد الأول إلى الإنترنت لتنزيل المتطلبات والصوت العربي.

## البدء

1. فك ضغط حزمة ويندوز كاملة في مسار قصير، وافتح **JARVIS.exe**. استخدم **Check JARVIS.cmd** لو واجهت مشكلة. الحزمة محمولة وغير موقّعة رقمياً.
2. من **الإعدادات** نزّل **Qwen 2B** للسرعة أو **Qwen 4B** لجودة أعلى. تحتاج إنترنت للتنزيل الأول. جرّب سؤالاً بالعربي بعد اكتماله.
3. من **حساباتي** اختر الخدمة ثم **اختبر الاتصال**. تحتاج بعض الخدمات إلى تسجيل تطبيق وموافقة مرة واحدة، ومنها Google وGitHub. اكتب «ملخص اليوم» بعد الربط لعرض البريد والتقويم وآخر الملفات والإشعارات المتاحة.
4. من **الترحيب** اختر اسمك والاختصارات المفضلة. تفعيل الاستماع للتصفيق اختياري لكل جلسة. اترك جارفيس مفتوحاً للتنبيه في موعد التذكيرات.

راجع [دليل التشغيل والخصوصية والحسابات](docs/jarvis-ar.txt) قبل الربط. يعرض WhatsApp حالة الجلسة فقط، ويستعمل Telegram وDiscord هوية البوت. يمكن أن يستخدم الإملاء الصوتي خدمة إنترنت. تحمي نسخة ويندوز رموز الربط الجديدة عبر DPAPI. ملفات جلسة واتساب وملاحظاتك خارج هذه الحماية. احتفظ بمجلد إعداداتك الخاص بعيداً عن المشاركة والنسخ العامة.

## صوت جارفيس

اضغط **اختبار الصوت** فوق المحادثة. إذا كانت القراءة معطّلة في إعداداتك السابقة، اضغط **فعّل الصوت** مرة واحدة. صوت عربي مدمج في الحزمة يعمل محلياً حتى بدون نموذج محادثة. في الإعدادات يوجد **اختبار السماعة** بنغمة مستقلة عن الكلام. لإيقاف القراءة التلقائية أزل علامة القراءة واضغط **حفظ التفضيلات**.

## التحكم في الكمبيوتر

جرّب «حالة الجهاز»، «افتح إكسل»، «النوافذ المفتوحة»، «خلي الصوت ٣٠» أو «ابحث عن ملف تقرير». من **جهازي** افتح **فحص** للتحقق من قدرات ويندوز، أو **اختصاراتي** لحفظ روتين يصل إلى خمس خطوات. اختر وضع **جهازي** بجوار خانة الكتابة للمعاينة قبل التنفيذ. راجع [أمثلة التحكم وإدارة الملفات](docs/jarvis-ar.txt) للتفاصيل.

## تطوير نسختك

تُحفظ التغييرات في هذا المشروع. لإنشاء حزمة ويندوز من نسخة Git، شغّل [ملف البناء](scripts/build-windows-release.ps1) بعد تثبيت المتطلبات أدناه. يضع البرنامج الناتج في **dist/JARVIS-Windows-x64.zip**. راجع [دليل المساهمة](CONTRIBUTING.md) و[سجل التغييرات](CHANGES-FORK.md).

## Running from source

Use Python 3.12 or 3.13 and uv. For Windows audio controls use the provided Start JARVIS.cmd, which includes pycaw and comtypes. Start with `uv run --locked --extra server --with socksio==1.0.0 python -m ultron.desk_app` or run `Start JARVIS.cmd`. For local chat from source, run Ollama on 127.0.0.1 port 11434. The portable Windows package includes its own CPU runtime. The optional WhatsApp bridge needs Node.js and npm when running from source. Hermes is an optional, separately configured service.

Build a portable archive from a Git checkout with uv, Node 22.22.1 or later, npm 11, Git and ImageMagick 7. Run `python scripts/build_jarvis.py` or use `scripts/build-windows-release.ps1`. Build inputs are downloaded to `dist/inputs`. The output is `dist/JARVIS-Windows-x64.zip`. The Arabic speech model is bundled. Chat model weights, personal settings and OAuth registrations are excluded.

The source launcher downloads the pinned speech assets on first use. For manual setup, run the following commands from the checkout.

    python scripts/build_jarvis.py --voice-only
    uv run --locked --extra server --with socksio==1.0.0 --with sherpa-onnx==1.12.39 python -m ultron.desk_app

See [voice credits](docs/voice-notice.txt). If speech assets are missing, only a locally installed Arabic browser voice is eligible for fallback.

Run the desktop checks with `uv run --locked --extra server --with socksio==1.0.0 --with sherpa-onnx==1.12.39 python -m ultron.desk_app --check`. Device-specific tests are in [test_desk_pc.py](tests/test_desk_pc.py). The regression tests are in [test_jarvis_desk.py](tests/test_jarvis_desk.py) and [desk-voice.test.mjs](tests/desk-voice.test.mjs). Run the latter with `node --test tests/desk-voice.test.mjs tests/desk-speech.test.mjs` on Node 22.22 or later.

This distribution retains the internal Python package name and settings path for compatibility with [OpenUltron](https://github.com/codeWithNitish01/OpenUltron) by codeWithNitish01. See [LICENSE](LICENSE), [NOTICE](NOTICE) and [project changes](CHANGES-FORK.md). The independently implemented welcome routine draws on [hectorg2211/jarvis](https://github.com/hectorg2211/jarvis).

The [archived OpenUltron guide](OPENULTRON.md) covers the previous clients.
