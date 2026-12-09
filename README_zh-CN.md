# WxTerm —— 会思考的终端

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**你的终端，从此有了大脑。**

WxTerm 是内置 AI 助手的跨平台多协议终端——不必逐条敲命令，说出目标即可。

"看看磁盘占用，找出最大的日志文件。"AI 在当前连接的服务器上执行 `df -h`、`du` 并汇报结论；"把端口从 8080 改成 9090。"它远程读文件、精确替换、写回并展示 diff；"为什么连不上 3306？"它跑诊断、查日志，直接给出答案。

每条命令都注入真实终端管道，实时可见，就像自己敲的一样——没有黑盒。AI 只作用于当前标签页连接的机器（SSH/Telnet/串口/本地），连防火墙、交换机的设备 CLI 都能驾驭。

**掌控权在你手中**：三种权限模式；`rm -rf` 等危险命令任何模式下都须经你批准；一次审批即可加入永久白名单。

**模型你定**：兼容 OpenAI/Anthropic/Responses 协议——DeepSeek、Qwen、GLM 或完全离线的 Ollama；密钥只存本机。内置联网搜索与库文档查询，无需 API Key；MCP 与技能系统让 AI 随工作流成长。

**强大底座**：9 种协议、内置 VNC/RDP 远程桌面与 X11 服务器、SFTP 拖拽传输、20+ 语言语法高亮远程编辑器、SSH 密钥与转发、系统监控、会话录制、21 种界面语言（阿拉伯语 RTL）。Rust + Slint 原生打造，无 Electron，单一可执行文件，全平台运行。

命令行等这一天，已经四十年了。**别再敲命令，开始下指令。→ [下载 WxTerm](https://www.oupula.com/products/wxterm.html)**

## 下载

- [帮助文档](https://www.oupula.com/wiki/wxterm.html)
- [下载](https://www.oupula.com/download/wxterm.html)
- [更新日志](https://github.com/oupula/wxterm/releases)
- [产品中心](https://www.oupula.com/products.html)

## 在线安装（推荐） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- 依赖组件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手动安装说明

- **wxrt-common** → `wxrt-common_*` packages (依赖组件)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目录
| 章节 | 内容 | 适用读者 |
|------|------|----------|
| 01 入门与界面概览 | 安装、首次启动、主界面布局、欢迎屏 | 所有用户 |
| 02 会话管理与连接 | 会话管理器、快速连接、新建会话、9 种协议配置 | 所有用户 |
| 03 终端、标签页与分屏 | 多标签、标签组、垂直分屏、复制粘贴、查找、清屏 | 所有用户 |
| 04 文件传输 | SFTP 上传下载、拖拽传输、传输队列、TFTP 服务器、X/Y/Zmodem/Kermit | 需要文件传输的用户 |
| 05 SSH 高级功能 | SSH 密钥管理、公钥助手、端口转发、X11 转发、SSH Agent 转发 | SSH 进阶用户 |
| 06 远程桌面（VNC/RDP） | VNC/RDP 连接、工具栏、全屏、剪贴板、驱动器映射 | 远程桌面用户 |
| 07 系统管理 | 系统信息、进程、服务、Cron、用户、网络、日志、防火墙 | 运维用户 |
| 08 脚本与批量命令 | 终端录制回放、脚本管理器、批量发送命令 | 自动化运维用户 |
| 09 个性化定制 | 主题、自定义主题、背景图片、字体、快捷键编辑器、多语言 | 想要定制外观的用户 |
| 10 账户与激活 | 一键登录、账户登录、激活码、套餐、取消激活 | 付费用户 |
| 11 设置对话框 | 终端设置、连接默认值、超时、键盘映射、背景图 | 所有用户 |
| 12 键盘快捷键参考 | 全部默认快捷键速查表 | 所有用户 |
| 13 版本功能矩阵 | Free / Trial / Pro / Ent / Edu / Dev 各套餐功能对比 | 选购/升级用户 |
| 14 常见问题与故障排查 | 连接失败、密钥问题、性能问题等 | 遇到问题的用户 |
| 15 AI 助手 | 模型配置、权限模式、工具审批、会话历史、MCP 扩展、技能 | 使用 AI 功能的用户 |

---

© 2009–2026 Oupula Tech · 版权所有

[产品中心](https://www.oupula.com/products.html) · [服务条款](https://www.oupula.com/terms.html) · [隐私政策](https://www.oupula.com/privacy.html)
