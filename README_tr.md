# WxTerm — Düşünen Terminal

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Terminalinize nihayet bir beyin takıldı.**

WxTerm, yerleşik yapay zekâ asistanına sahip, platformlar arası çok protokollü bir terminal — komut yazdığınız değil, sonuç sipariş ettiğiniz ilk terminal.

»Disk kullanımını kontrol et ve en büyük log dosyalarını bul.« Yapay zekâ, sunucunuzda `df -h` ve `du` komutlarını çalıştırır — canlı terminal oturumunuzun içinde — ve sonucu rapor eder. »Servis portunu 8080'den 9090'a değiştir.« Uzak dosyayı okur, kesin değişimi uygular, geri yazar ve diff'i gösterir. »3306 portuna neden ulaşamıyorum?« Tanılamayı çalıştırır, logları inceler ve sorunun ne olduğunu söyler.

**Sizin çalıştığınız yerde çalışan yapay zekâ.** Asistan yalnızca geçerli sekmeye bağlı makine üzerinde hareket eder — SSH, Telnet, seri port veya yerel kabuk. Her komut gerçek terminal hattına enjekte edilir: kendiniz yazmışsınız gibi gerçek zamanlı olarak çalıştığını görürsünüz. Kara kutu yok, gizli sihir yok. Güvenlik duvarlarının ve switch'lerin cihaz CLI'lerini bile yönetir — ekranı okur, ortamı tanır, komut gönderir, komut istemini bekler.

**Kontrol her zaman sizde.** Üç izin modu — Sor, Akıllı ve Tam otomatik — yapay zekânın özgürlüğünü belirler. Dosya yazma işlemleri ve `rm -rf` gibi tehlikeli komutlar her modda açık onayınızı gerektirir, istisnasız. Tek tıkla komut kalıcı beyaz listeye girer.

**Modeli siz seçersiniz.** WxTerm, OpenAI, Anthropic ve Responses protokollerini konuşur — DeepSeek, Qwen, GLM veya tamamen yerel bir Ollama. Anahtarlarınız makinenizde kalır; konuşmalar yalnızca yapılandırdığınız sağlayıcıya gider. Yerleşik web araması ve kütüphane dokümanı sorgulaması hiçbir API anahtarı gerektirmez; MCP sunucuları ve beceri sistemi, yapay zekânın iş akışınızla birlikte büyümesini sağlar.

**Altında eksiksiz bir terminal:**

- 9 protokol: SSH / Telnet / seri / yerel / TCP / UDP / WebSocket / VNC / RDP
- Yerleşik VNC/RDP uzak masaüstü istemcisi ve X11 sunucusu
- Sürükle-bırak, kuyruk, X/Y/Zmodem/Kermit ile SFTP aktarımları
- 20+ dil için sözdizimi vurgulamalı uzak düzenleyici
- SSH anahtar yönetimi (Ed25519/RSA/ECDSA), port / X11 / agent yönlendirme
- Uzak sistem izleme, oturum kaydı, toplu komut gönderimi
- Temalar, 21 arayüz dili (tam Arapça RTL), bulut senkronizasyonu

**Doğal hız, sıfır yük.** Rust ve Slint ile inşa edildi — Electron yok, tarayıcı yok, Java yok. Tek bir çalıştırılabilir dosya — Windows / macOS / Linux / FreeBSD.

Komut satırı bu anı kırk yıldır bekliyordu.

**Yazmayı bırakın. Emir vermeye başlayın. → [WxTerm'i indirin](https://www.oupula.com/products/wxterm.html)**

## İndir

- [Belgeler](https://www.oupula.com/wiki/wxterm.html)
- [İndir](https://www.oupula.com/download/wxterm.html)
- [Değişiklik günlüğü](https://github.com/oupula/wxterm/releases)
- [Ürünler](https://www.oupula.com/products.html)

## Çevrimiçi Kurulum (Önerilen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Çalışma zamanı bağımlılığı: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuel kurulum

- **wxrt-common** → `wxrt-common_*` packages (Çalışma zamanı bağımlılığı)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Tüm hakları saklıdır

[Ürünler](https://www.oupula.com/products.html) · [Hizmet Şartları](https://www.oupula.com/terms.html) · [Gizlilik Politikası](https://www.oupula.com/privacy.html)
