# WxTerm — Terminalen som tänker

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Din terminal har precis fått en hjärna.**

WxTerm är en plattformsoberoende multi-protokoll-terminal med en inbyggd AI-assistent — den första terminalen där du inte skriver kommandon, du beställer resultat.

»Kolla diskanvändningen och hitta de största loggfilerna.« AI:n kör `df -h` och `du` på din server — inne i din live-terminalsession — och rapporterar svaret. »Byt tjänsteporten från 8080 till 9090.« Den läser fjärrfilen, gör det exakta bytet, skriver tillbaka och visar dig diffen. »Varför når jag inte port 3306?« Den kör diagnostiken, granskar loggarna och talar om vad som är fel.

**En AI som arbetar där du arbetar.** Assistenten agerar endast på maskinen som är ansluten till den aktuella fliken — SSH, Telnet, seriell eller lokalt skal. Varje kommando injiceras i terminalens riktiga rör: du ser det köras i realtid, precis som om du själv hade skrivit det. Ingen svart låda, ingen dold magi. Den kan till och med köra enheters CLI:er — brandväggar, switchar — genom att läsa skärmen, känna igen miljön, skicka kommandon och vänta på prompten.

**Kontrollen är alltid din.** Tre behörighetslägen — Fråga, Smart och Helt automatiskt — avgör hur mycket frihet AI:n får. Skrivningar och farliga kommandon som `rm -rf` kräver ditt uttryckliga godkännande i varje läge, utan undantag. Ett klick — och kommandot hamnar permanent på vitlistan.

**Modellen väljer du.** WxTerm talar protokollen OpenAI, Anthropic och Responses — DeepSeek, Qwen, GLM eller en helt lokal Ollama. Dina nycklar stannar på din maskin; konversationerna går bara till den leverantör du konfigurerar. Inbyggd webbsökning och biblioteksdokumentation fungerar helt utan API-nyckel; MCP-servrar och ett färdighetssystem låter AI:n växa med ditt arbetsflöde.

**Under huven — en komplett terminal:**

- 9 protokoll: SSH / Telnet / seriell / lokal / TCP / UDP / WebSocket / VNC / RDP
- Inbyggd VNC/RDP-fjärrskrivbordsklient och X11-server
- SFTP-överföringar med dra-och-släpp, kö, X/Y/Zmodem/Kermit
- Fjärrredigerare med syntaxmarkering för 20+ språk
- SSH-nyckelhantering (Ed25519/RSA/ECDSA), port- / X11- / agent-vidarebefordran
- Fjärrövervakning av systemet, sessionsinspelning, batchkommandon
- Teman, 21 gränssnittsspråk (fullständigt arabiskt RTL), molnsynkronisering

**Naturlig hastighet, noll ballast.** Byggd med Rust och Slint — ingen Electron, ingen webbläsare, ingen Java. En enda körbar fil — Windows / macOS / Linux / FreeBSD.

Kommandoraden har väntat fyrtio år på detta ögonblick.

**Sluta skriva. Börja beordra. → [Ladda ner WxTerm](https://www.oupula.com/products/wxterm.html)**

## Ladda ner

- [Dokumentation](https://www.oupula.com/wiki/wxterm.html)
- [Ladda ner](https://www.oupula.com/download/wxterm.html)
- [Ändringslogg](https://github.com/oupula/wxterm/releases)
- [Produkter](https://www.oupula.com/products.html)

## Onlineinstallation (rekommenderas) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Körningsberoende: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuell installation

- **wxrt-common** → `wxrt-common_*` packages (Körningsberoende)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Alla rättigheter förbehållna

[Produkter](https://www.oupula.com/products.html) · [Användarvillkor](https://www.oupula.com/terms.html) · [Integritetspolicy](https://www.oupula.com/privacy.html)
