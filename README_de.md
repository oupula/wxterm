# WxTerm — Das Terminal, das denkt

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Ihrem Terminal fehlte nur noch ein Gehirn. Jetzt hat es eins.**

WxTerm ist ein plattformübergreifendes Multi-Protokoll-Terminal mit integriertem KI-Assistenten — das erste Terminal, in dem Sie keine Befehle mehr eintippen, sondern Ergebnisse bestellen.

„Prüf die Festplattenauslastung und find die größten Log-Dateien." Die KI führt `df -h` und `du` auf Ihrem Server aus — direkt in Ihrer laufenden Terminalsitzung — und meldet das Ergebnis. „Ändere den Dienstport von 8080 auf 9090." Sie liest die Remotedatei, ersetzt präzise, schreibt zurück und zeigt Ihnen das Diff. „Warum erreiche ich Port 3306 nicht?" Sie führt Diagnosen aus, liest Logs und sagt Ihnen, was los ist.

**KI, die dort arbeitet, wo Sie arbeiten.** Der Assistent wirkt ausschließlich auf die Maschine, die mit dem aktuellen Tab verbunden ist — SSH, Telnet, seriell oder lokale Shell. Jeder Befehl wird in die echte Terminal-Pipe injiziert: Sie sehen die Ausführung in Echtzeit, genau wie selbst getippt. Keine Blackbox, kein verstecktes Zauberwerk. Sogar Geräte-CLIs auf Firewalls und Switches steuert sie — Bildschirm lesen, Umgebung erkennen, Befehle senden, auf den Prompt warten.

**Sie bleiben am Steuer.** Drei Berechtigungsmodi — Nachfragen, Smart und Vollautomatik — bestimmen den Spielraum der KI. Schreiboperationen und gefährliche Befehle wie `rm -rf` benötigen in jedem Modus Ihre ausdrückliche Freigabe. Einmal genehmigt — Befehl dauerhaft auf die Whitelist.

**Ihr Modell, Ihre Wahl.** WxTerm spricht die OpenAI-, Anthropic- und Responses-API-Protokolle — DeepSeek, Qwen, GLM oder ein komplett lokales Ollama. Ihre Schlüssel bleiben auf Ihrem Rechner; Konversationen gehen nur an den von Ihnen konfigurierten Anbieter. Eingebaute Websuche und Bibliotheksdokumentation brauchen gar keinen API-Key; MCP-Server und ein Skills-System lassen die KI mit Ihrem Workflow wachsen.

**Darunter: ein komplettes Terminal-Kraftpaket:**

- 9 Protokolle: SSH / Telnet / seriell / lokal / TCP / UDP / WebSocket / VNC / RDP
- Eingebauter VNC/RDP-Remote-Desktop-Client und X11-Server
- SFTP-Transfers mit Drag-and-Drop, Warteschlange, X/Y/Zmodem/Kermit
- Remote-Editor mit Syntax-Highlighting für 20+ Sprachen
- SSH-Schlüsselverwaltung (Ed25519/RSA/ECDSA), Port- / X11- / Agent-Forwarding
- Remote-Systemüberwachung, Sitzungsaufzeichnung, Batch-Befehle
- Themes, 21 Oberflächensprachen (Arabisch voll RTL)

**Native Geschwindigkeit, null Ballast.** Mit Rust und Slint gebaut — kein Electron, kein Browser, kein Java. Eine einzige ausführbare Datei, Windows / macOS / Linux / FreeBSD.

Die Kommandozeile hat vierzig Jahre auf diesen Moment gewartet.

**Hören Sie auf zu tippen. Fangen Sie an zu befehlen. → [WxTerm herunterladen](https://www.oupula.com/products/wxterm.html)**

## Herunterladen

- [Dokumentation](https://www.oupula.com/wiki/wxterm.html)
- [Herunterladen](https://www.oupula.com/download/wxterm.html)
- [Änderungsprotokoll](https://github.com/oupula/wxterm/releases)
- [Produkte](https://www.oupula.com/products.html)

## Online-Installation (empfohlen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Laufzeit-Abhängigkeit: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Anleitung zur manuellen Installation

- **wxrt-common** → `wxrt-common_*` packages (Laufzeit-Abhängigkeit)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Alle Rechte vorbehalten

[Produkte](https://www.oupula.com/products.html) · [Nutzungsbedingungen](https://www.oupula.com/terms.html) · [Datenschutz](https://www.oupula.com/privacy.html)
