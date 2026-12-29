# WxTerm — La terminal que piensa

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Tu terminal acaba de conseguir un cerebro.**

WxTerm es una terminal multiplataforma y multiprotocolo con un asistente de IA integrado — la primera terminal donde no tecleas comandos: pides resultados.

«Revisa el uso de disco y encuentra los archivos de log más grandes.» La IA ejecuta `df -h` y `du` en tu servidor — dentro de tu sesión de terminal en vivo — y te informa del resultado. «Cambia el puerto del servicio de 8080 a 9090.» Lee el archivo remoto, aplica el reemplazo exacto, lo reescribe y te muestra el diff. «¿Por qué no alcanzo el puerto 3306?» Ejecuta diagnósticos, revisa logs y te dice qué pasa.

**Una IA que trabaja donde tú trabajas.** El asistente solo actúa sobre la máquina conectada a la pestaña actual — SSH, Telnet, serie o shell local. Cada comando se inyecta en el conducto real de la terminal: lo ves ejecutarse en tiempo real, como si lo hubieras tecleado tú. Sin cajas negras, sin magia oculta. Incluso maneja las CLI de dispositivos — firewalls, switches — leyendo la pantalla, identificando el entorno, enviando comandos, esperando el prompt.

**El control siempre es tuyo.** Tres modos de permiso — Preguntar, Inteligente y Todo automático — deciden cuánta autonomía tiene la IA. Las escrituras y los comandos peligrosos como `rm -rf` exigen tu aprobación explícita en cualquier modo, sin excepciones. Un clic, y el comando entra en la lista blanca permanente.

**Tu modelo, tu elección.** WxTerm habla los protocolos OpenAI, Anthropic y Responses — DeepSeek, Qwen, GLM o un Ollama totalmente local. Tus claves se quedan en tu máquina; las conversaciones solo van al proveedor que configures. Búsqueda web y documentación de librerías integradas, sin necesidad de API Key; servidores MCP y un sistema de Skills hacen que la IA crezca con tu flujo de trabajo.

**Debajo, una terminal completa:**

- 9 protocolos: SSH / Telnet / serie / local / TCP / UDP / WebSocket / VNC / RDP
- Cliente VNC/RDP de escritorio remoto y servidor X11 integrados
- Transferencias SFTP con arrastrar y soltar, cola, X/Y/Zmodem/Kermit
- Editor remoto con resaltado de sintaxis para 20+ lenguajes
- Gestión de claves SSH (Ed25519/RSA/ECDSA), reenvío de puertos / X11 / agente
- Monitorización remota del sistema, grabación de sesiones, comandos por lotes
- Temas, 21 idiomas de interfaz (árabe RTL completo), sincronización en la nube

**Velocidad nativa, cero lastre.** Construida con Rust y Slint — sin Electron, sin navegador, sin Java. Un único ejecutable, en Windows / macOS / Linux / FreeBSD.

La línea de comandos llevaba cuarenta años esperando este momento.

**Deja de teclear. Empieza a ordenar. → [Descargar WxTerm](https://www.oupula.com/products/wxterm.html)**

## Descargar

- [Documentación](https://www.oupula.com/wiki/wxterm.html)
- [Descargar](https://www.oupula.com/download/wxterm.html)
- [Registro de cambios](https://github.com/oupula/wxterm/releases)
- [Productos](https://www.oupula.com/products.html)

## Instalación en línea (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Componente dependiente: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalación manual

- **wxrt-common** → `wxrt-common_*` packages (Componente dependiente)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Todos los derechos reservados

[Productos](https://www.oupula.com/products.html) · [Términos de servicio](https://www.oupula.com/terms.html) · [Política de privacidad](https://www.oupula.com/privacy.html)
