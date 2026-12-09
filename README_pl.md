# WxTerm — Terminal, który myśli

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Twój terminal właśnie dostał mózg.**

WxTerm to wieloplatformowy terminal wieloprotokołowy ze wbudowanym asystentem AI — pierwszy terminal, w którym nie wpisujesz poleceń, tylko zamawiasz rezultaty.

„Sprawdź zajętość dysku i znajdź największe pliki logów." AI wykonuje `df -h` i `du` na Twoim serwerze — w Twojej aktywnej sesji terminala — i raportuje wynik. „Zmień port usługi z 8080 na 9090." Odczytuje zdalny plik, wprowadza dokładną zamianę, zapisuje i pokazuje Ci diff. „Dlaczego nie mogę się połączyć z portem 3306?" Uruchamia diagnostykę, przegląda logi i mówi Ci, co jest nie tak.

**AI, które tam pracuje, gdzie Ty.** Asystent działa wyłącznie na maszynie podłączonej do aktywnej karty — SSH, Telnet, port szeregowy lub lokalna powłoka. Każde polecenie jest wstrzykiwane do prawdziwego potoku terminala: widzisz jego wykonanie w czasie rzeczywistym, jakbyś sam je wpisał. Żadnych czarnych skrzynek, żadnej ukrytej magii. Potrafi nawet sterować CLI urządzeń — zapór sieciowych, przełączników — czytając ekran, rozpoznając środowisko, wysyłając polecenia i czekając na znak zachęty.

**Kontrola zawsze należy do Ciebie.** Trzy tryby uprawnień — Pytaj, Inteligentny i Pełna automatyzacja — określają swobodę AI. Zapisy plików i niebezpieczne polecenia jak `rm -rf` wymagają Twojej wyraźnej zgody w każdym trybie, bez wyjątków. Jedno kliknięcie i polecenie trafia na stałą białą listę.

**Model wybierasz Ty.** WxTerm mówi protokołami OpenAI, Anthropic i Responses — DeepSeek, Qwen, GLM albo w pełni lokalny Ollama. Twoje klucze zostają na Twojej maszynie; rozmowy trafiają wyłącznie do dostawcy, którego skonfigurowałeś. Wbudowane wyszukiwanie w sieci i dokumentacja bibliotek działają bez żadnego klucza API; serwery MCP i system umiejętności sprawiają, że AI rośnie razem z Twoim przepływem pracy.

**Pod spodem — kompletny terminal:**

- 9 protokołów: SSH / Telnet / szeregowy / lokalny / TCP / UDP / WebSocket / VNC / RDP
- Wbudowany klient zdalnego pulpitu VNC/RDP i serwer X11
- Transfery SFTP z przeciąganiem, kolejką, X/Y/Zmodem/Kermit
- Zdalny edytor z podświetlaniem składni dla 20+ języków
- Zarządzanie kluczami SSH (Ed25519/RSA/ECDSA), przekazywanie portów / X11 / agenta
- Zdalny monitoring systemu, nagrywanie sesji, polecenia wsadowe
- Motywy, 21 języków interfejsu (pełne arabskie RTL), synchronizacja w chmurze

**Natywna szybkość, zero balastu.** Zbudowany z Rust i Slint — bez Electrona, bez przeglądarki, bez Javy. Jeden plik wykonywalny — Windows / macOS / Linux / FreeBSD.

Wiersz poleceń czekał na tę chwilę czterdzieści lat.

**Przestań pisać. Zacznij rozkazywać. → [Pobierz WxTerm](https://www.oupula.com/products/wxterm.html)**

## Pobierz

- [Dokumentacja](https://www.oupula.com/wiki/wxterm.html)
- [Pobierz](https://www.oupula.com/download/wxterm.html)
- [Dziennik zmian](https://github.com/oupula/wxterm/releases)
- [Produkty](https://www.oupula.com/products.html)

## Instalacja online (zalecana) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Zależność środowiska: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalacja ręczna

- **wxrt-common** → `wxrt-common_*` packages (Zależność środowiska)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Wszelkie prawa zastrzeżone

[Produkty](https://www.oupula.com/products.html) · [Regulamin](https://www.oupula.com/terms.html) · [Polityka prywatności](https://www.oupula.com/privacy.html)
