# WxTerm — Le terminal qui pense

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Votre terminal vient de recevoir un cerveau.**

WxTerm est un terminal multi-protocole multiplateforme doté d'un assistant IA intégré — le premier terminal où vous ne tapez plus de commandes, vous demandez des résultats.

« Vérifie l'occupation disque et trouve les plus gros fichiers de log. » L'IA exécute `df -h` et `du` sur votre serveur — dans votre session de terminal en direct — et vous rapporte la réponse. « Change le port du service de 8080 à 9090. » Elle lit le fichier distant, applique le remplacement exact, réécrit et vous montre le diff. « Pourquoi je n'atteins pas le port 3306 ? » Elle lance les diagnostics, fouille les logs et vous dit ce qui cloche.

**Une IA qui travaille là où vous travaillez.** L'assistant n'agit que sur la machine connectée à l'onglet courant — SSH, Telnet, série ou shell local. Chaque commande est injectée dans le vrai tuyau du terminal : vous la voyez s'exécuter en temps réel, comme si vous l'aviez tapée vous-même. Aucune boîte noire, aucune magie cachée. Elle pilote même les CLI d'équipements — pare-feu, switchs — lisant l'écran, identifiant l'environnement, envoyant les commandes, attendant l'invite.

**Vous gardez la main.** Trois modes de permission — Demander, Intelligent, Tout auto — fixent le degré d'autonomie de l'IA. Les écritures et les commandes dangereuses comme `rm -rf` exigent votre approbation explicite, dans tous les modes, sans exception. Une validation, et la commande rejoint la liste blanche permanente.

**Votre modèle, à vous.** WxTerm parle les protocoles OpenAI, Anthropic et Responses — DeepSeek, Qwen, GLM, ou un Ollama entièrement local. Vos clés restent sur votre machine ; les conversations ne partent que vers le fournisseur que vous configurez. Recherche web et documentation de bibliothèques intégrées, sans aucune clé API ; serveurs MCP et système de Skills font grandir l'IA avec vos habitudes.

**Dessous, un terminal complet :**

- 9 protocoles : SSH / Telnet / série / local / TCP / UDP / WebSocket / VNC / RDP
- Client bureau à distance VNC/RDP et serveur X11 intégrés
- Transferts SFTP en glisser-déposer, file d'attente, X/Y/Zmodem/Kermit
- Éditeur distant avec coloration syntaxique pour 20+ langages
- Gestion de clés SSH (Ed25519/RSA/ECDSA), redirections port / X11 / agent
- Supervision système distante, enregistrement de sessions, commandes par lots
- Thèmes, 21 langues d'interface (arabe RTL complet), synchronisation cloud

**Vitesse native, zéro surcharge.** Conçu en Rust et Slint — pas d'Electron, pas de navigateur, pas de Java. Un unique exécutable, sous Windows / macOS / Linux / FreeBSD.

La ligne de commande attendait ce moment depuis quarante ans.

**Arrêtez de taper. Commencez à commander. → [Télécharger WxTerm](https://www.oupula.com/products/wxterm.html)**

## Télécharger

- [Documentation](https://www.oupula.com/wiki/wxterm.html)
- [Télécharger](https://www.oupula.com/download/wxterm.html)
- [Journal des modifications](https://github.com/oupula/wxterm/releases)
- [Produits](https://www.oupula.com/products.html)

## Installation en ligne (recommandée) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Composant dépendant: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installation manuelle

- **wxrt-common** → `wxrt-common_*` packages (Composant dépendant)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Tous droits réservés

[Produits](https://www.oupula.com/products.html) · [Conditions d'utilisation](https://www.oupula.com/terms.html) · [Politique de confidentialité](https://www.oupula.com/privacy.html)
