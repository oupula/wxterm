# WxTerm — सोचने वाला टर्मिनल

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**आपके टर्मिनल को अभी-अभी एक दिमाग मिला है।**

WxTerm एक क्रॉस-प्लेटफ़ॉर्म मल्टी-प्रोटोकॉल टर्मिनल है जिसमें AI असिस्टेंट बिल्ट-इन है — पहला टर्मिनल जहाँ आप कमांड टाइप नहीं करते, आप नतीजे मँगते हैं।

"डिस्क उपयोग जाँचो और सबसे बड़ी लॉग फ़ाइलें ढूँढो।" AI आपके सर्वर पर `df -h` और `du` चलाता है — आपकी लाइव टर्मिनल सेशन के भीतर — और नतीजा रिपोर्ट करता है। "सर्विस पोर्ट 8080 से 9090 कर दो।" वह रिमोट फ़ाइल पढ़ता है, सटीक बदली करता है, वापस लिखता है और diff दिखाता है। "पोर्ट 3306 क्यों नहीं जुड़ रहा?" वह डायग्नोस्टिक्स चलाता है, लॉग देखता है और बताता है कि दिक्कत क्या है।

**AI वहीं काम करता है जहाँ आप काम करते हैं।** असिस्टेंट सिर्फ़ उस मशीन पर काम करता है जो मौजूदा टैब से जुड़ी है — SSH, Telnet, सीरियल या लोकल शेल। हर कमांड असली टर्मिनल पाइप में इंजेक्ट होती है: आप उसे रीयल-टाइम में चलते देखते हैं, बिल्कुल जैसे खुद टाइप किया हो। न कोई ब्लैक बॉक्स, न छुपा जादू। वह डिवाइस CLI तक चला लेता है — फ़ायरवॉल, स्विच — स्क्रीन पढ़कर माहौल पहचानता है, कमांड भेजता है, प्रॉम्प्ट का इंतज़ार करता है।

**कंट्रोल हमेशा आपके हाथ में।** तीन परमिशन मोड — पूछो, स्मार्ट और फुल ऑटो — तय करते हैं कि AI को कितनी आज़ादी मिलेगी। फ़ाइल लिखना और `rm -rf` जैसे ख़तरनाक कमांड हर मोड में आपकी साफ़ मंज़ूरी माँगते हैं, बिना किसी अपवाद के। एक क्लिक, और कमांड परमानेंट व्हाइटलिस्ट में चली जाती है।

**मॉडल आप चुनते हैं।** WxTerm तीनों प्रोटोकॉल बोलता है — OpenAI, Anthropic और Responses — DeepSeek, Qwen, GLM, या पूरी तरह लोकल Ollama। आपकी कुंजियाँ आपकी मशीन पर रहती हैं; बातचीत सिर्फ़ आपके कॉन्फ़िगर किए प्रोवाइडर को जाती है। बिल्ट-इन वेब सर्च और लाइब्रेरी डॉक्युमेंटेशन किसी API Key के बिना चलते हैं; MCP सर्वर और स्किल सिस्टम AI को आपके वर्कफ़्लो के साथ बढ़ने देते हैं।

**नीचे एक पूरा टर्मिनल:**

- 9 प्रोटोकॉल: SSH / Telnet / सीरियल / लोकल / TCP / UDP / WebSocket / VNC / RDP
- बिल्ट-इन VNC/RDP रिमोट डेस्कटॉप क्लाइंट और X11 सर्वर
- SFTP ड्रैग-एंड-ड्रॉप ट्रांसफ़र, क्यू, X/Y/Zmodem/Kermit
- 20+ भाषाओं के सिंटैक्स हाइलाइट वाला रिमोट एडिटर
- SSH कुंजी प्रबंधन (Ed25519/RSA/ECDSA), पोर्ट / X11 / एजेंट फ़ॉरवर्डिंग
- रिमोट सिस्टम मॉनिटरिंग, सेशन रिकॉर्डिंग, बैच कमांड
- थीम, 21 इंटरफ़ेस भाषाएँ (पूरा अरबी RTL), क्लाउड सिंक

**नेटिव रफ़्तार, ज़ीरो बोझ।** Rust और Slint से बना — न Electron, न ब्राउज़र, न Java। एक ही एक्ज़ीक्यूटेबल — Windows / macOS / Linux / FreeBSD।

कमांड लाइन चालीस साल से इस पल का इंतज़ार कर रही थी।

**टाइप करना छोड़िए। हुक्म देना शुरू कीजिए। → [WxTerm डाउनलोड करें](https://www.oupula.com/products/wxterm.html)**

## डाउनलोड

- [दस्तावेज़](https://www.oupula.com/wiki/wxterm.html)
- [डाउनलोड](https://www.oupula.com/download/wxterm.html)
- [चेंजलॉग](https://github.com/oupula/wxterm/releases)
- [उत्पाद](https://www.oupula.com/products.html)

## ऑनलाइन इंस्टॉल (अनुशंसित) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- रनटाइम निर्भरता: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## मैन्युअल इंस्टॉलेशन

- **wxrt-common** → `wxrt-common_*` packages (रनटाइम निर्भरता)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · सर्वाधिकार सुरक्षित

[उत्पाद](https://www.oupula.com/products.html) · [सेवा की शर्तें](https://www.oupula.com/terms.html) · [गोपनीयता नीति](https://www.oupula.com/privacy.html)
