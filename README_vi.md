# WxTerm — Terminal biết suy nghĩ

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**Terminal của bạn vừa được trang bị một bộ não.**

WxTerm là terminal đa nền tảng, đa giao thức với trợ lý AI tích hợp sẵn — terminal đầu tiên mà ở đó bạn không gõ lệnh, bạn đặt hàng kết quả.

"Kiểm tra mức sử dụng đĩa và tìm các file log lớn nhất." AI chạy `df -h` và `du` trên server của bạn — ngay trong phiên terminal đang hoạt động — rồi báo lại kết quả. "Đổi cổng dịch vụ từ 8080 sang 9090." Nó đọc file từ xa, thay thế chính xác, ghi lại và cho bạn xem diff. "Vì sao không kết nối được cổng 3306?" Nó chạy chẩn đoán, soi log và nói cho bạn biết vấn đề ở đâu.

**AI làm việc ngay nơi bạn làm việc.** Trợ lý chỉ tác động lên máy đang kết nối với tab hiện tại — SSH, Telnet, cổng nối tiếp hoặc shell cục bộ. Mỗi lệnh được bơm vào đường ống terminal thật: bạn thấy nó chạy theo thời gian thực, y như thể chính bạn vừa gõ. Không hộp đen, không ảo thuật giấu giếm. Nó thậm chí điều khiển được CLI của thiết bị — tường lửa, switch — đọc màn hình, nhận diện môi trường, gửi lệnh, chờ dấu nhắc.

**Quyền kiểm soát luôn thuộc về bạn.** Ba chế độ phân quyền — Hỏi, Thông minh và Tự động hoàn toàn — quyết định mức tự do của AI. Thao tác ghi và các lệnh nguy hiểm như `rm -rf` luôn cần bạn phê duyệt rõ ràng, trong mọi chế độ, không ngoại lệ. Một cú nhấp, lệnh vào danh sách trắng vĩnh viễn.

**Mô hình do bạn chọn.** WxTerm nói được cả ba giao thức OpenAI, Anthropic và Responses — DeepSeek, Qwen, GLM, hay Ollama chạy hoàn toàn cục bộ. Khóa của bạn nằm trên máy bạn; hội thoại chỉ gửi đến nhà cung cấp bạn cấu hình. Tìm kiếm web và tra tài liệu thư viện tích hợp sẵn, không cần API Key nào; máy chủ MCP và hệ thống kỹ năng giúp AI lớn lên cùng quy trình làm việc của bạn.

**Bên dưới là một terminal hoàn chỉnh:**

- 9 giao thức: SSH / Telnet / nối tiếp / cục bộ / TCP / UDP / WebSocket / VNC / RDP
- Máy client desktop từ xa VNC/RDP và máy chủ X11 tích hợp sẵn
- Truyền SFTP bằng kéo-thả, hàng đợi, X/Y/Zmodem/Kermit
- Trình soạn thảo từ xa tô màu cú pháp cho 20+ ngôn ngữ
- Quản lý khóa SSH (Ed25519/RSA/ECDSA), chuyển tiếp cổng / X11 / agent
- Giám sát hệ thống từ xa, ghi hình phiên, gửi lệnh hàng loạt
- Giao diện đa chủ đề, 21 ngôn ngữ (tiếng Ả Rập RTL đầy đủ), đồng bộ đám mây

**Tốc độ native, không đồ thừa.** Xây bằng Rust và Slint — không Electron, không trình duyệt, không Java. Một file thực thi duy nhất — Windows / macOS / Linux / FreeBSD.

Dòng lệnh đã chờ khoảnh khắc này bốn mươi năm.

**Đừng gõ nữa. Hãy ra lệnh. → [Tải WxTerm](https://www.oupula.com/products/wxterm.html)**

## Tải xuống

- [Tài liệu](https://www.oupula.com/wiki/wxterm.html)
- [Tải xuống](https://www.oupula.com/download/wxterm.html)
- [Nhật ký thay đổi](https://github.com/oupula/wxterm/releases)
- [Sản phẩm](https://www.oupula.com/products.html)

## Cài đặt trực tuyến (khuyến nghị) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- Thành phần phụ thuộc: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Hướng dẫn cài đặt thủ công

- **wxrt-common** → `wxrt-common_*` packages (Thành phần phụ thuộc)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · Bảo lưu mọi quyền

[Sản phẩm](https://www.oupula.com/products.html) · [Điều khoản dịch vụ](https://www.oupula.com/terms.html) · [Chính sách bảo mật](https://www.oupula.com/privacy.html)
