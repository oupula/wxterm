# WxTerm —— 會思考的終端機

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**你的終端機，從此有了大腦。**

WxTerm 是內建 AI 助理的跨平台多協定終端機——不必逐條敲命令，說出目標即可。

「看看磁碟用量，找出最大的日誌檔案。」AI 在目前連線的伺服器上執行 `df -h`、`du` 並回報結論；「把連接埠從 8080 改成 9090。」它遠端讀檔案、精確替換、寫回並顯示 diff；「為什麼連不上 3306？」它跑診斷、查日誌，直接給出答案。

每條命令都注入真實終端機管道，即時可見，就像自己敲的一樣——沒有黑箱。AI 只作用於目前分頁連線的機器（SSH/Telnet/序列埠/本機），連防火牆、交換器的設備 CLI 都能駕馭。

**掌控權在你手中**：三種權限模式；`rm -rf` 等危險命令任何模式下都須經你核准；一次核准即可加入永久白名單。

**模型你定**：相容 OpenAI/Anthropic/Responses 協定——DeepSeek、Qwen、GLM 或完全離線的 Ollama；金鑰只存本機。內建網路搜尋與程式庫文件查詢，無需 API Key；MCP 與技能系統讓 AI 隨工作流程成長。

**強大底座**：9 種協定、內建 VNC/RDP 遠端桌面與 X11 伺服器、SFTP 拖曳傳輸、20+ 語言語法高亮遠端編輯器、SSH 金鑰與轉發、系統監控、工作階段錄製、21 種介面語言（阿拉伯文 RTL）、雲端同步。Rust + Slint 原生打造，無 Electron，單一執行檔，全平台執行。

命令列等這一天，已經四十年了。**別再敲命令，開始下指令。→ [下載 WxTerm](https://www.oupula.com/products/wxterm.html)**

## 下載

- [幫助文檔](https://www.oupula.com/wiki/wxterm.html)
- [下載](https://www.oupula.com/download/wxterm.html)
- [更新日誌](https://github.com/oupula/wxterm/releases)
- [產品中心](https://www.oupula.com/products.html)

## 線上安裝（推薦） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- 相依元件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動安裝說明

- **wxrt-common** → `wxrt-common_*` packages (相依元件)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目錄
| 章節 | 內容 | 適用讀者 |
|------|------|----------|
| 01 入門與介面概覽 | 安裝、首次啟動、主視窗版面配置、歡迎畫面 | 所有使用者 |
| 02 工作階段管理與連線 | 工作階段管理員、快速連線、新增工作階段、9 種協定設定 | 所有使用者 |
| 03 終端機、分頁與分割畫面 | 多分頁、分頁群組、垂直分割、複製貼上、尋找、清屏 | 所有使用者 |
| 04 檔案傳輸 | SFTP 上傳下載、拖曳傳輸、傳輸佇列、TFTP 伺服器、X/Y/Zmodem/Kermit | 需要檔案傳輸的使用者 |
| 05 SSH 進階功能 | SSH 金鑰管理、公鑰助手、連接埠轉送、X11 轉送、SSH Agent 轉送 | SSH 進階使用者 |
| 06 遠端桌面（VNC/RDP） | VNC/RDP 連線、工具列、全螢幕、剪貼簿、磁碟機對應 | 遠端桌面使用者 |
| 07 系統管理 | 系統資訊、程序、服務、Cron、使用者、網路、日誌、防火牆 | 營運使用者 |
| 08 腳本與批次命令 | 終端機錄製回放、腳本管理員、批次傳送命令 | 自動化營運使用者 |
| 09 個人化自訂 | 佈景主題、自訂主題、背景圖片、字型、快捷鍵編輯器、多語言 | 想要自訂外觀的使用者 |
| 10 帳號與啟用 | 一鍵登入、帳號登入、啟用碼、方案、取消啟用 | 付費使用者 |
| 11 設定對話方塊 | 終端機設定、連線預設值、逾時、鍵盤對應、背景圖 | 所有使用者 |
| 12 鍵盤快捷鍵參考 | 全部預設快捷鍵速查表 | 所有使用者 |
| 13 版本功能矩陣 | Free / Trial / Pro / Ent / Edu / Dev 各方案功能對比 | 選購/升級使用者 |
| 14 常見問題與故障排除 | 連線失敗、金鑰問題、效能問題等 | 遇到問題的使用者 |
| 15 AI 助理 | 模型設定、權限模式、工具核准、工作階段歷史、MCP 擴充、技能 | 使用 AI 功能的使用者 |

---

© 2009–2026 Oupula Tech · 版權所有

[產品中心](https://www.oupula.com/products.html) · [服務條款](https://www.oupula.com/terms.html) · [隱私政策](https://www.oupula.com/privacy.html)
