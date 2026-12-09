# WxTerm — الطرفية التي تفكّر

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**طرفيّتك حصلت للتوّ على عقل.**

WxTerm طرفية متعددة الأنظمة والبروتوكولات مع مساعد ذكاء اصطناعي مدمج — أول طرفية لا تكتب فيها الأوامر بنفسك، بل تطلب النتائج.

«افحص استخدام القرص وابحث عن أكبر ملفات السجل.» ينفّذ الذكاء الاصطناعي `df -h` و`du` على خادمك — داخل جلسة الطرفية الحيّة نفسها — ثم يعرض لك النتيجة. «غيّر منفذ الخدمة من 8080 إلى 9090.» يقرأ الملف البعيد، ويجري الاستبدال بدقة، ويعيد كتابته، ويعرض لك الفرق. «لماذا لا أستطيع الوصول إلى المنفذ 3306؟» يشغّل التشخيص، ويطّلع على السجلات، ويخبرك أين تكمن المشكلة.

**ذكاء اصطناعي يعمل حيث تعمل أنت.** يعمل المساعد حصراً على الجهاز المتصل بالتبويب الحالي — SSH أو Telnet أو المنفذ التسلسلي أو الصدفة المحلية. كل أمر يُحقن في أنبوب الطرفية الحقيقي: تراه يُنفَّذ في الوقت الفعلي، وكأنك كتبته بنفسك. لا صندوق أسود ولا سحر خفي. بل يستطيع حتى قيادة واجهات أوامر الأجهزة — الجدران النارية والمبدّلات — بقراءة الشاشة، والتعرّف على البيئة، وإرسال الأوامر، وانتظار المُوجِّه.

**السيطرة تبقى دائماً بيدك.** ثلاثة أوضاع صلاحيات — اسأل، وذكي، وتلقائي بالكامل — تحدّد درجة حرية الذكاء الاصطناعي. عمليات الكتابة والأوامر الخطيرة مثل `rm -rf` تتطلب موافقتك الصريحة في كل وضع، دون استثناء. نقرة واحدة، ويدخل الأمر قائمة السماح الدائمة.

**النموذج تختاره أنت.** يتحدث WxTerm ببروتوكولات OpenAI وAnthropic وResponses — DeepSeek أو Qwen أو GLM أو Ollama محلي بالكامل. مفاتيحك تبقى على جهازك؛ والمحادثات تُرسل فقط إلى المزوّد الذي ضبطته أنت. البحث في الويب والاطلاع على وثائق المكتبات مدمجان دون أي مفتاح API؛ وخوادم MCP ونظام المهارات يجعلان الذكاء الاصطناعي ينمو مع سير عملك.

**تحت الغطاء: طرفية متكاملة:**

- 9 بروتوكولات: SSH / Telnet / تسلسلي / محلي / TCP / UDP / WebSocket / VNC / RDP
- عميل سطح مكتب بعيد VNC/RDP وخادم X11 مدمجان
- نقل SFTP بالسحب والإفلات، مع طابور وX/Y/Zmodem/Kermit
- محرّر بعيد بتظليل الصياغة لأكثر من 20 لغة
- إدارة مفاتيح SSH (Ed25519/RSA/ECDSA)، وتوجيه المنافذ / X11 / الوكيل
- مراقبة الأنظمة البعيدة، تسجيل الجلسات، الأوامر الدفعية
- السمات، 21 لغة واجهة (دعم كامل للعربية RTL)، المزامنة السحابية

**سرعة أصلية، وصفر أعباء.** مبنيّ بـ Rust وSlint — بلا Electron، بلا متصفح، بلا Java. ملف تنفيذي واحد — Windows / macOS / Linux / FreeBSD.

سطر الأوامر انتظر هذه اللحظة أربعين عاماً.

**توقّف عن الكتابة. وابدأ بالأمر. → [حمّل WxTerm](https://www.oupula.com/products/wxterm.html)**

## تحميل

- [التوثيق](https://www.oupula.com/wiki/wxterm.html)
- [تحميل](https://www.oupula.com/download/wxterm.html)
- [سجل التغييرات](https://github.com/oupula/wxterm/releases)
- [المنتجات](https://www.oupula.com/products.html)

## التثبيت عبر الإنترنت (مستحسن) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- مكوّن تابع: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## دليل التثبيت اليدوي

- **wxrt-common** → `wxrt-common_*` packages (مكوّن تابع)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · جميع الحقوق محفوظة

[المنتجات](https://www.oupula.com/products.html) · [شروط الخدمة](https://www.oupula.com/terms.html) · [سياسة الخصوصية](https://www.oupula.com/privacy.html)
