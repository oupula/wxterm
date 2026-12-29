# WxTerm — Il terminale che pensa

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Il tuo terminale ha appena ricevuto un cervello.**

WxTerm è un terminale multipiattaforma e multiprotocollo con un assistente IA integrato — il primo terminale in cui non digiti comandi: chiedi risultati.

«Controlla l'occupazione del disco e trova i file di log più grandi.» L'IA esegue `df -h` e `du` sul tuo server — dentro la tua sessione di terminale attiva — e ti riferisce l'esito. «Cambia la porta del servizio da 8080 a 9090.» Legge il file remoto, applica la sostituzione esatta, riscrive e ti mostra il diff. «Perché non raggiungo la porta 3306?» Esegue le diagnosi, esamina i log e ti dice qual è il problema.

**Un'IA che lavora dove lavori tu.** L'assistente agisce solo sulla macchina collegata alla scheda corrente — SSH, Telnet, seriale o shell locale. Ogni comando viene iniettato nella pipe reale del terminale: lo vedi eseguire in tempo reale, come se l'avessi digitato tu. Nessuna scatola nera, nessuna magia nascosta. Sa persino guidare le CLI dei dispositivi — firewall, switch — leggendo lo schermo, riconoscendo l'ambiente, inviando comandi, attendendo il prompt.

**Il controllo resta sempre tuo.** Tre modalità di permesso — Chiedi, Smart e Tutto automatico — decidono quanta autonomia ha l'IA. Le scritture e i comandi pericolosi come `rm -rf` richiedono la tua approvazione esplicita in ogni modalità, senza eccezioni. Un clic, e il comando entra nella whitelist permanente.

**Il modello lo scegli tu.** WxTerm parla i protocolli OpenAI, Anthropic e Responses — DeepSeek, Qwen, GLM o un Ollama completamente locale. Le tue chiavi restano sul tuo computer; le conversazioni vanno solo al provider che configuri. Ricerca web e documentazione delle librerie sono integrate senza alcuna API Key; server MCP e un sistema di Skill fanno crescere l'IA con il tuo flusso di lavoro.

**Sotto, un terminale completo:**

- 9 protocolli: SSH / Telnet / seriale / locale / TCP / UDP / WebSocket / VNC / RDP
- Client desktop remoto VNC/RDP e server X11 integrati
- Trasferimenti SFTP con drag-and-drop, coda, X/Y/Zmodem/Kermit
- Editor remoto con evidenziazione della sintassi per 20+ linguaggi
- Gestione chiavi SSH (Ed25519/RSA/ECDSA), port / X11 / agent forwarding
- Monitoraggio remoto del sistema, registrazione sessioni, comandi in batch
- Temi, 21 lingue di interfaccia (arabo RTL completo), sincronizzazione cloud

**Velocità nativa, zero peso.** Costruito con Rust e Slint — niente Electron, niente browser, niente Java. Un unico eseguibile, su Windows / macOS / Linux / FreeBSD.

La riga di comando aspettava questo momento da quarant'anni.

**Smetti di digitare. Inizia a comandare. → [Scarica WxTerm](https://www.oupula.com/products/wxterm.html)**

## Scarica

- [Documentazione](https://www.oupula.com/wiki/wxterm.html)
- [Scarica](https://www.oupula.com/download/wxterm.html)
- [Registro modifiche](https://github.com/oupula/wxterm/releases)
- [Prodotti](https://www.oupula.com/products.html)

## Installazione online (consigliata) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Dipendenza runtime: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installazione manuale

- **wxrt-common** → `wxrt-common_*` packages (Dipendenza runtime)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Tutti i diritti riservati

[Prodotti](https://www.oupula.com/products.html) · [Termini di servizio](https://www.oupula.com/terms.html) · [Privacy](https://www.oupula.com/privacy.html)
