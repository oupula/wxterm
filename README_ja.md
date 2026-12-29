# WxTerm —— 考えるターミナル

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**あなたのターミナルに、ついに脳が宿る。**

WxTerm は AI アシスタント内蔵のクロスプラットフォーム・マルチプロトコルターミナル。コマンドを一つずつ打つ必要はありません。やりたいことを、言葉で伝えるだけです。

「ディスク使用量を確認して、一番大きいログファイルを探して。」——AI が接続先サーバーで `df -h` や `du` を実行し、結果を報告します。「ポートを 8080 から 9090 に変更して。」——リモートファイルを読み、正確に置換し、diff を見せます。「3306 に繋がらないのはなぜ？」——診断を実行し、原因を答えます。

コマンドはすべてライブターミナルのパイプに注入され、自分で打ったかのようにリアルタイムで見えます——ブラックボックスなし。AI が操作するのは現在のタブが接続するマシンだけ（SSH/Telnet/シリアル/ローカル）。ファイアウォールやスイッチの装置 CLI まで操れます。

**主導権はあなたに**：3 つの権限モード。`rm -rf` などの危険なコマンドはどのモードでも承認必須。一度の承認で恒久ホワイトリストに追加できます。

**モデルはあなた次第**：OpenAI/Anthropic/Responses の 3 プロトコルに対応——DeepSeek、Qwen、GLM、完全オフラインの Ollama。鍵はローカルに保存。Web 検索とライブラリドキュメントは API キー不要で内蔵。MCP とスキルで AI はワークフローと共に成長します。

**強力な基盤**：9 プロトコル、VNC/RDP と X11 サーバー内蔵、SFTP ドラッグ＆ドロップ、20+ 言語のシンタックスハイライト、SSH 鍵管理・転送、システム監視、セッション録画、21 の UI 言語（アラビア語 RTL）、クラウド同期。Rust + Slint 製、Electron 無し、単一実行ファイルで全 OS を走ります。

コマンドラインは 40 年、この日を待っていました。**打つのをやめて、頼み始めよう。→ [ダウンロード](https://www.oupula.com/products/wxterm.html)**

## ダウンロード

- [ドキュメント](https://www.oupula.com/wiki/wxterm.html)
- [ダウンロード](https://www.oupula.com/download/wxterm.html)
- [変更履歴](https://github.com/oupula/wxterm/releases)
- [製品](https://www.oupula.com/products.html)

## オンラインインストール（推奨） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- ランタイム依存コンポーネント: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動インストール手順

- **wxrt-common** → `wxrt-common_*` packages (ランタイム依存コンポーネント)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · 著作権所有

[製品](https://www.oupula.com/products.html) · [利用規約](https://www.oupula.com/terms.html) · [プライバシーポリシー](https://www.oupula.com/privacy.html)
