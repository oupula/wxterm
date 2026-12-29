# WxTerm — De terminal die denkt

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Uw terminal heeft zojuist een brein gekregen.**

WxTerm is een cross-platform multi-protocolterminal met een ingebouwde AI-assistent — de eerste terminal waarin je geen commando's meer intypt, maar resultaten vraagt.

„Controleer het schijfgebruik en zoek de grootste logbestanden." De AI voert `df -h` en `du` uit op je server — binnen je live terminalsessie — en rapporteert de uitkomst. „Wijzig de servicepoort van 8080 naar 9090." Het leest het externe bestand, past de exacte vervanging toe, schrijft terug en toont de diff. „Waarom kom ik niet op poort 3306?" Het draait de diagnostiek, spit de logs door en vertelt je wat er aan de hand is.

**AI die werkt waar jij werkt.** De assistent werkt alleen op de machine die aan het huidige tabblad is verbonden — SSH, Telnet, serieel of een lokale shell. Elk commando wordt in de echte terminalpijp geïnjecteerd: je ziet het in realtime uitvoeren, alsof je het zelf had getypt. Geen blackbox, geen verborgen toverkunst. Het bestuurt zelfs de CLI's van apparatuur — firewalls, switches — door het scherm te lezen, de omgeving te herkennen, commando's te sturen en op de prompt te wachten.

**Jij blijft aan het stuur.** Drie permissiemodi — Vragen, Slim en Volledig automatisch — bepalen hoeveel vrijheid de AI krijgt. Schrijfacties en gevaarlijke commando's als `rm -rf` vereisen in élke modus jouw expliciete goedkeuring. Eén keer toestaan, en het commando staat permanent op de whitelist.

**Jouw model, jouw keuze.** WxTerm spreekt de OpenAI-, Anthropic- en Responses-protocollen — DeepSeek, Qwen, GLM, of een volledig lokale Ollama. Je sleutels blijven op je eigen machine; gesprekken gaan alleen naar de provider die jij configureert. Ingebouwd zoeken op het web en bibliotheekdocumentatie, zonder enige API-key; MCP-servers en een Skills-systeem laten de AI meegroeien met jouw werkstroom.

**Daaronder: een complete terminal:**

- 9 protocollen: SSH / Telnet / serieel / lokaal / TCP / UDP / WebSocket / VNC / RDP
- Ingebouwde VNC/RDP-extern bureaublad-client en X11-server
- SFTP-overdrachten met slepen en neerzetten, wachtrij, X/Y/Zmodem/Kermit
- Externe editor met syntaxismarkering voor 20+ talen
- SSH-sleutelbeheer (Ed25519/RSA/ECDSA), poort- / X11- / agent-forwarding
- Externe systeembewaking, sessieopname, batchcommando's
- Thema's, 21 interfacetalen (Arabisch volledig RTL)

**Native snelheid, nul ballast.** Gebouwd met Rust en Slint — geen Electron, geen browser, geen Java. Eén enkel uitvoerbaar bestand, op Windows / macOS / Linux / FreeBSD.

De opdrachtregel heeft veertig jaar op dit moment gewacht.

**Stop met typen. Begin met opdrachten geven. → [WxTerm downloaden](https://www.oupula.com/products/wxterm.html)**

## Downloaden

- [Documentatie](https://www.oupula.com/wiki/wxterm.html)
- [Downloaden](https://www.oupula.com/download/wxterm.html)
- [Wijzigingslog](https://github.com/oupula/wxterm/releases)
- [Producten](https://www.oupula.com/products.html)

## Online installeren (aanbevolen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Runtime-afhankelijkheid: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Handmatige installatie

- **wxrt-common** → `wxrt-common_*` packages (Runtime-afhankelijkheid)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Alle rechten voorbehouden

[Producten](https://www.oupula.com/products.html) · [Servicevoorwaarden](https://www.oupula.com/terms.html) · [Privacybeleid](https://www.oupula.com/privacy.html)
