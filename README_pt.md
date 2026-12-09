# WxTerm — O terminal que pensa

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**O seu terminal acaba de ganhar um cérebro.**

O WxTerm é um terminal multiplataforma e multiprotocolo com um assistente de IA integrado — o primeiro terminal onde você não digita comandos: pede resultados.

«Verifica a utilização do disco e encontra os maiores ficheiros de log.» A IA executa `df -h` e `du` no seu servidor — dentro da sua sessão de terminal ativa — e reporta a conclusão. «Muda a porta do serviço de 8080 para 9090.» Lê o ficheiro remoto, aplica a substituição exata, reescreve e mostra-lhe o diff. «Porque é que não consigo alcançar a porta 3306?» Executa diagnósticos, examina os logs e diz-lhe o que se passa.

**Uma IA que trabalha onde você trabalha.** O assistente atua apenas na máquina ligada ao separador atual — SSH, Telnet, série ou shell local. Cada comando é injetado no canal real do terminal: vê-lo executar em tempo real, como se o tivesse digitado. Sem caixa negra, sem magia escondida. Chega até a conduzir as CLI de equipamentos — firewalls, switches — lendo o ecrã, identificando o ambiente, enviando comandos, aguardando a prompt.

**O controlo é sempre seu.** Três modos de permissão — Perguntar, Inteligente e Tudo automático — decidem a autonomia da IA. As escritas e os comandos perigosos como `rm -rf` exigem a sua aprovação explícita em qualquer modo, sem exceções. Um clique, e o comando entra na lista branca permanente.

**O modelo é sua escolha.** O WxTerm fala os protocolos OpenAI, Anthropic e Responses — DeepSeek, Qwen, GLM ou um Ollama totalmente local. As suas chaves ficam na sua máquina; as conversas vão apenas para o fornecedor que configurar. Pesquisa web e documentação de bibliotecas integradas, sem qualquer API Key; servidores MCP e um sistema de Skills fazem a IA crescer com o seu fluxo de trabalho.

**Por baixo, um terminal completo:**

- 9 protocolos: SSH / Telnet / série / local / TCP / UDP / WebSocket / VNC / RDP
- Cliente VNC/RDP de ambiente de trabalho remoto e servidor X11 integrados
- Transferências SFTP com arrastar e largar, fila, X/Y/Zmodem/Kermit
- Editor remoto com realce de sintaxe para 20+ linguagens
- Gestão de chaves SSH (Ed25519/RSA/ECDSA), encaminhamento de portas / X11 / agente
- Monitorização remota do sistema, gravação de sessões, comandos em lote
- Temas, 21 idiomas de interface (árabe RTL completo), sincronização na cloud

**Velocidade nativa, zero excesso.** Construído com Rust e Slint — sem Electron, sem navegador, sem Java. Um único executável, em Windows / macOS / Linux / FreeBSD.

A linha de comandos esperava este momento há quarenta anos.

**Pare de digitar. Comece a mandar. → [Descarregar WxTerm](https://www.oupula.com/products/wxterm.html)**

## Baixar

- [Documentação](https://www.oupula.com/wiki/wxterm.html)
- [Baixar](https://www.oupula.com/download/wxterm.html)
- [Registro de alterações](https://github.com/oupula/wxterm/releases)
- [Produtos](https://www.oupula.com/products.html)

## Instalação online (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Dependência de runtime: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalação manual

- **wxrt-common** → `wxrt-common_*` packages (Dependência de runtime)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Todos os direitos reservados

[Produtos](https://www.oupula.com/products.html) · [Termos de serviço](https://www.oupula.com/terms.html) · [Política de privacidade](https://www.oupula.com/privacy.html)
