# WxTerm — 생각하는 터미널

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**당신의 터미널에 드디어 뇌가 생겼습니다.**

WxTerm은 AI 어시스턴트를 내장한 크로스 플랫폼 멀티 프로토콜 터미널입니다. 명령어를 하나하나 입력할 필요가 없습니다. 원하는 결과를 말로 전달하세요.

"디스크 사용량 확인하고 가장 큰 로그 파일 찾아줘." — AI가 현재 연결된 서버에서 `df -h`와 `du`를 실행하고 결과를 보고합니다. "포트를 8080에서 9090으로 바꿔줘." — 원격 파일을 읽고 정확히 교체한 뒤 diff를 보여줍니다. "3306에 왜 연결이 안 되지?" — 진단을 실행하고 원인을 알려줍니다.

모든 명령은 라이브 터미널 파이프에 주입되어 직접 입력한 것처럼 실시간으로 보입니다 — 블랙박스 없음. AI가 조작하는 것은 현재 탭이 연결된 머신뿐(SSH/Telnet/시리얼/로컬). 방화벽과 스위치의 장비 CLI까지 조작할 수 있습니다.

**주도권은 당신에게**: 세 가지 권한 모드. `rm -rf` 같은 위험 명령은 어떤 모드에서도 승인 필수. 한 번 승인하면 영구 화이트리스트에 추가됩니다.

**모델은 당신이 선택**: OpenAI/Anthropic/Responses 3가지 프로토콜 지원 — DeepSeek, Qwen, GLM, 완전 오프라인 Ollama. 키는 로컬에만 저장. 웹 검색과 라이브러리 문서는 API 키 없이 내장. MCP와 스킬 시스템으로 AI는 워크플로우와 함께 성장합니다.

**강력한 기반**: 9가지 프로토콜, VNC/RDP와 X11 서버 내장, SFTP 드래그 앤 드롭, 20+ 언어 구문 강조, SSH 키 관리·포워딩, 시스템 모니터링, 세션 녹화, 21가지 UI 언어(아랍어 RTL), 클라우드 동기화. Rust + Slint 제작, Electron 없음, 단일 실행 파일로 모든 OS에서 작동합니다.

커맨드 라인은 40년간 이 날을 기다렸습니다.**입력을 멈추고, 요청하기 시작하세요. → [다운로드](https://www.oupula.com/products/wxterm.html)**

## 다운로드

- [문서](https://www.oupula.com/wiki/wxterm.html)
- [다운로드](https://www.oupula.com/download/wxterm.html)
- [변경 로그](https://github.com/oupula/wxterm/releases)
- [제품](https://www.oupula.com/products.html)

## 온라인 설치 (권장) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- 런타임 의존성 구성 요소: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 수동 설치 방법

- **wxrt-common** → `wxrt-common_*` packages (런타임 의존성 구성 요소)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · 모든 권리 보유

[제품](https://www.oupula.com/products.html) · [서비스 약관](https://www.oupula.com/terms.html) · [개인정보 보호정책](https://www.oupula.com/privacy.html)
