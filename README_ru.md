# WxTerm — Терминал, который думает

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Ваш терминал наконец-то получил мозг.**

WxTerm — кроссплатформенный мультипротокольный терминал со встроенным ИИ-ассистентом. Первый терминал, где вы не вводите команды по одной — вы просто говорите, что нужно получить.

«Проверь занятость диска и найди самые большие лог-файлы.» ИИ выполнит `df -h` и `du` на вашем сервере — прямо в вашей живой сессии терминала — и доложит результат. «Смени порт сервиса с 8080 на 9090.» Он прочитает удалённый файл, точно заменит нужное, запишет обратно и покажет diff. «Почему не подключается порт 3306?» Он прогонит диагностику, просмотрит логи и скажет, в чём дело.

**ИИ работает там, где работаете вы.** Ассистент действует только на машине, подключённой к текущей вкладке — SSH, Telnet, последовательный порт или локальная оболочка. Каждая команда внедряется в настоящий канал терминала: вы видите её выполнение в реальном времени, как будто ввели сами. Никаких чёрных ящиков, никакой скрытой магии. Он даже управляет CLI устройств — межсетевых экранов, коммутаторов: читает экран, распознаёт окружение, отправляет команды, ждёт приглашение.

**Контроль всегда при вас.** Три режима разрешений — «Спрашивать», «Умный» и «Полный автомат» — задают степень свободы ИИ. Запись файлов и опасные команды вроде `rm -rf` требуют вашего явного одобрения в любом режиме, без исключений. Одно нажатие — и команда навсегда в белом списке.

**Модель выбираете вы.** WxTerm говорит на протоколах OpenAI, Anthropic и Responses — DeepSeek, Qwen, GLM или полностью локальный Ollama. Ваши ключи остаются на вашей машине; переписка уходит только к провайдеру, которого настроили вы. Встроенный веб-поиск и поиск по документации библиотек работают вообще без API-ключа; MCP-серверы и система навыков позволяют ИИ расти вместе с вашим рабочим процессом.

**Под капотом — полноценный терминал:**

- 9 протоколов: SSH / Telnet / последовательный / локальный / TCP / UDP / WebSocket / VNC / RDP
- Встроенные VNC/RDP-клиент удалённого рабочего стола и X11-сервер
- SFTP-передачи с drag-and-drop, очередью, X/Y/Zmodem/Kermit
- Удалённый редактор с подсветкой синтаксиса для 20+ языков
- Управление SSH-ключами (Ed25519/RSA/ECDSA), проброс портов / X11 / агента
- Мониторинг удалённых систем, запись сессий, пакетные команды
- Темы, 21 язык интерфейса (полная поддержка арабского RTL), облачная синхронизация

**Нативная скорость, нулевой балласт.** Создан на Rust и Slint — без Electron, без браузера, без Java. Один исполняемый файл — Windows / macOS / Linux / FreeBSD.

Командная строка ждала этого момента сорок лет.

**Хватит печатать. Начинайте приказывать. → [Скачать WxTerm](https://www.oupula.com/products/wxterm.html)**

## Скачать

- [Документация](https://www.oupula.com/wiki/wxterm.html)
- [Скачать](https://www.oupula.com/download/wxterm.html)
- [История изменений](https://github.com/oupula/wxterm/releases)
- [Продукты](https://www.oupula.com/products.html)

## Онлайн-установка (рекомендуется) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Зависимость среды выполнения: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Ручная установка

- **wxrt-common** → `wxrt-common_*` packages (Зависимость среды выполнения)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Все права защищены

[Продукты](https://www.oupula.com/products.html) · [Условия использования](https://www.oupula.com/terms.html) · [Политика конфиденциальности](https://www.oupula.com/privacy.html)
