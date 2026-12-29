# WxTerm — Terminal yang Berpikir

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Terminal Anda baru saja mendapat otak.**

WxTerm adalah terminal lintas platform multi-protokol dengan asisten AI bawaan — terminal pertama tempat Anda tidak mengetik perintah, Anda memesan hasil.

"Periksa penggunaan disk dan temukan file log terbesar." AI menjalankan `df -h` dan `du` di server Anda — di dalam sesi terminal aktif Anda — lalu melaporkan hasilnya. "Ubah port layanan dari 8080 ke 9090." Ia membaca file remote, menerapkan penggantian yang persis, menulisnya kembali, dan menunjukkan diff-nya. "Kenapa port 3306 tidak bisa dihubungi?" Ia menjalankan diagnosis, menelaah log, dan memberi tahu apa masalahnya.

**AI yang bekerja di tempat Anda bekerja.** Asisten hanya beraksi pada mesin yang terhubung ke tab aktif — SSH, Telnet, serial, atau shell lokal. Setiap perintah disuntikkan ke pipa terminal yang sesungguhnya: Anda melihatnya berjalan secara real-time, persis seperti Anda mengetiknya sendiri. Tanpa kotak hitam, tanpa sulap tersembunyi. Ia bahkan bisa mengoperasikan CLI perangkat — firewall, switch — membaca layar, mengenali lingkungan, mengirim perintah, menunggu prompt.

**Kendali selalu di tangan Anda.** Tiga mode izin — Tanya, Cerdas, dan Otomatis penuh — menentukan seberapa bebas AI-nya. Operasi tulis dan perintah berbahaya seperti `rm -rf` selalu membutuhkan persetujuan eksplisit Anda, di semua mode, tanpa kecuali. Sekali klik, perintah masuk daftar putih permanen.

**Modelnya Anda yang pilih.** WxTerm berbicara dalam protokol OpenAI, Anthropic, dan Responses — DeepSeek, Qwen, GLM, atau Ollama yang sepenuhnya lokal. Kunci Anda tetap di mesin Anda; percakapan hanya dikirim ke penyedia yang Anda konfigurasi. Pencarian web dan dokumentasi pustaka terpasang bawaan tanpa perlu API Key; server MCP dan sistem Skill membuat AI tumbuh mengikuti alur kerja Anda.

**Di bawahnya, terminal yang lengkap:**

- 9 protokol: SSH / Telnet / serial / lokal / TCP / UDP / WebSocket / VNC / RDP
- Klien remote desktop VNC/RDP dan server X11 bawaan
- Transfer SFTP dengan drag-and-drop, antrean, X/Y/Zmodem/Kermit
- Editor remote dengan penyorotan sintaks untuk 20+ bahasa
- Manajemen kunci SSH (Ed25519/RSA/ECDSA), port / X11 / agent forwarding
- Pemantauan sistem remote, perekaman sesi, perintah batch
- Tema, 21 bahasa antarmuka (Arab RTL penuh), sinkronisasi cloud

**Kecepatan native, nol beban.** Dibangun dengan Rust dan Slint — tanpa Electron, tanpa browser, tanpa Java. Satu file eksekusi — Windows / macOS / Linux / FreeBSD.

Baris perintah telah menunggu momen ini selama empat puluh tahun.

**Berhenti mengetik. Mulailah memerintah. → [Unduh WxTerm](https://www.oupula.com/products/wxterm.html)**

## Unduh

- [Dokumentasi](https://www.oupula.com/wiki/wxterm.html)
- [Unduh](https://www.oupula.com/download/wxterm.html)
- [Catatan Perubahan](https://github.com/oupula/wxterm/releases)
- [Produk](https://www.oupula.com/products.html)

## Instalasi Online (Disarankan) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Komponen dependensi: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalasi manual

- **wxrt-common** → `wxrt-common_*` packages (Komponen dependensi)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Hak Cipta Dilindungi

[Produk](https://www.oupula.com/products.html) · [Ketentuan Layanan](https://www.oupula.com/terms.html) · [Kebijakan Privasi](https://www.oupula.com/privacy.html)
