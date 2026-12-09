# WxTerm — The Terminal That Thinks

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Your terminal just got a brain.**

WxTerm is a cross-platform, multi-protocol terminal with a built-in AI assistant — the first terminal where you don't just type commands, you ask for outcomes.

"Check disk usage and find the biggest log files." The AI runs `df -h` and `du` on your server — inside your live terminal session — and reports back with the answer. "Change the service port from 8080 to 9090." It reads the remote file, makes the precise edit, and shows you the diff before writing it back. "Why can't I reach port 3306?" It runs the diagnostics, reads the logs, and tells you what's wrong.

**AI that works where you work.** The assistant operates on the machine connected to your current tab — SSH, Telnet, serial, or a local shell. Every command is injected into the live terminal pipe: you watch it execute in real time, exactly as if you'd typed it yourself. No black box, no hidden magic. It even drives device CLIs on firewalls and switches — reading the screen, sending commands, waiting for the prompt.

**You stay in control.** Three permission modes — Ask, Smart, and Full — decide how much autonomy the AI gets. Read-only commands can run automatically; every file write and every dangerous command like `rm -rf` requires your explicit approval, in every mode, no exceptions. Approve once, or whitelist a command forever.

**Bring your own model.** WxTerm speaks the OpenAI, Anthropic, and Responses API protocols — DeepSeek, Qwen, GLM, or a fully offline Ollama all work. Your keys stay on your machine; your conversations go only to the provider you configure. Built-in web search and library-docs lookup need no API key at all, and MCP servers plus a Skills system let the AI grow with your workflow.

**A complete terminal powerhouse underneath:**

- 9 protocols: SSH, Telnet, serial, local, TCP, UDP, WebSocket, VNC, RDP
- Built-in VNC/RDP remote desktop client and X11 server
- SFTP transfers with drag-and-drop, queues, and X/Y/Zmodem/Kermit
- Remote editor with syntax highlighting for 20+ languages
- SSH key management (Ed25519/RSA/ECDSA), port / X11 / agent forwarding
- Remote system monitoring, session recording, batch commands
- Themes, 21 interface languages with full Arabic RTL support

**Native speed, zero bloat.** Built with Rust and Slint — no Electron, no browser, no Java. A single executable, blazing fast, running on Windows, macOS, Linux, and FreeBSD.

The command line has waited forty years for this.

**Stop typing. Start asking. → [Download WxTerm](https://www.oupula.com/products/wxterm.html)**

## Download

- [Documentation](https://www.oupula.com/wiki/wxterm.html)
- [Download](https://www.oupula.com/download/wxterm.html)
- [Changelog](https://github.com/oupula/wxterm/releases)
- [Products](https://www.oupula.com/products.html)

## Online Install (Recommended) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Runtime dependency: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manual installation

- **wxrt-common** → `wxrt-common_*` packages (Runtime dependency)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Table of Contents
| Chapter | Content | Target audience |
|---------|---------|-----------------|
| 01 Getting Started & UI Overview | Installation, first launch, main window layout, welcome screen | All users |
| 02 Session Management & Connections | Session manager, quick connect, new session, 9 protocol configurations | All users |
| 03 Terminal, Tabs & Split Views | Multi-tab, tab groups, vertical split, copy/paste, find, clear screen | All users |
| 04 File Transfer | SFTP upload/download, drag-and-drop transfer, transfer queue, TFTP server, X/Y/Zmodem/Kermit | Users who need file transfer |
| 05 SSH Advanced Features | SSH key management, public key assistant, port forwarding, X11 forwarding, SSH Agent forwarding | Advanced SSH users |
| 06 Remote Desktop (VNC/RDP) | VNC/RDP connections, toolbar, fullscreen, clipboard, drive mapping | Remote desktop users |
| 07 System Management | System info, processes, services, cron, users, network, logs, firewall | Operations users |
| 08 Scripts & Batch Commands | Terminal recording & playback, script manager, batch command sending | Automation/ops users |
| 09 Personalization | Themes, custom themes, background images, fonts, keymap editor, multi-language | Users who want to customize the look |
| 10 Account & Activation | One-click login, account login, activation codes, plans, deactivation | Paid users |
| 11 Settings Dialog | Terminal settings, connection defaults, timeouts, key mappings, background image | All users |
| 12 Keyboard Shortcut Reference | Full default shortcut cheat sheet | All users |
| 13 Plan Feature Matrix | Feature comparison across Free / Trial / Pro / Ent / Edu / Dev plans | Buyers/upgraders |
| 14 FAQ & Troubleshooting | Connection failures, key issues, performance issues, etc. | Users who run into problems |
| 15 AI Assistant | Model configuration, permission modes, tool approvals, session history, MCP extensions, skills | Users of the AI features |

---

© 2009–2026 Oupula Tech · All Rights Reserved

[Products](https://www.oupula.com/products.html) · [Terms of Service](https://www.oupula.com/terms.html) · [Privacy Policy](https://www.oupula.com/privacy.html)
