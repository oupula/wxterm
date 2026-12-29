# WxTerm — เทอร์มินัลที่คิดได้

[![Latest version](https://api.oupula.com/product/wxterm/release?style=titanium&size=tiny)](https://github.com/oupula/wxterm/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

**เทอร์มินัลของคุณเพิ่งได้สมองมาครอบ**

WxTerm คือเทอร์มินัลมัลติโปรโตคอลข้ามแพลตฟอร์มที่มีผู้ช่วย AI ในตัว — เทอร์มินัลแรกที่คุณไม่ต้องพิมพ์คำสั่งทีละบรรทัด แต่แค่บอกว่าต้องการผลลัพธ์อะไร

"เช็กการใช้งานดิสก์แล้วหาไฟล์ log ที่ใหญ่ที่สุด" — AI รัน `df -h` และ `du` บนเซิร์ฟเวอร์ของคุณ ภายในเซสชันเทอร์มินัลที่กำลังใช้งานอยู่ แล้วรายงานผลกลับมา "เปลี่ยนพอร์ตของเซอร์วิสจาก 8080 เป็น 9090" — มันอ่านไฟล์รีโมต แก้จุดที่ต้องการอย่างแม่นยำ เขียนกลับ แล้วโชว์ diff ให้ดู "ทำไมเชื่อมต่อพอร์ต 3306 ไม่ได้" — มันรันคำสั่งวินิจฉัย ไล่ดู log แล้วบอกคุณว่าปัญหาอยู่ตรงไหน

**AI ที่ทำงานตรงที่คุณทำงาน** ผู้ช่วยทำงานเฉพาะบนเครื่องที่แท็บปัจจุบันเชื่อมต่ออยู่ — SSH, Telnet, พอร์ตอนุกรม หรือเชลล์ภายในเครื่อง ทุกคำสั่งถูกส่งเข้าไปในไปป์เทอร์มินัลจริง ๆ คุณเห็นมันทำงานสด ๆ เหมือนคุณพิมพ์เอง ไม่มีกล่องดำ ไม่มีเวทมนตร์แอบแฝง มันขับเคลื่อน CLI ของอุปกรณ์อย่างไฟร์วอลล์และสวิตช์ได้ด้วย — อ่านหน้าจอ จำแนกสภาพแวดล้อม ส่งคำสั่ง แล้วรอพร้อมต์

**อำนาจการตัดสินใจอยู่กับคุณเสมอ** โหมดสิทธิ์ 3 ระดับ — ถามก่อน / อัจฉริยะ / อัตโนมัติเต็มรูปแบบ — กำหนดเสรีภาพของ AI การเขียนไฟล์และคำสั่งอันตรายอย่าง `rm -rf` ต้องได้รับอนุมัติจากคุณทุกโหมด ไม่มีข้อยกเว้น คลิกครั้งเดียว คำสั่งก็เข้าไวทลิสต์ถาวร

**โมเดลเลือกได้ตามใจคุณ** WxTerm รองรับโปรโตคอล OpenAI, Anthropic และ Responses — DeepSeek, Qwen, GLM หรือ Ollama แบบออฟไลน์สมบูรณ์ คีย์ของคุณอยู่บนเครื่องคุณ บทสนทนาส่งไปยังผู้ให้บริการที่คุณตั้งค่าไว้เท่านั้น การค้นหาเว็บและเอกสารไลบรารีในตัวทำงานได้โดยไม่ต้องมี API Key เลย ส่วน MCP เซิร์ฟเวอร์และระบบ Skill ทำให้ AI เติบโตไปพร้อมเวิร์กโฟลว์ของคุณ

**ใต้ฝากระโปรงคือเทอร์มินัลระดับครบเครื่อง:**

- 9 โปรโตคอล: SSH / Telnet / อนุกรม / โลคัล / TCP / UDP / WebSocket / VNC / RDP
- ไคลเอนต์รีโมตเดสก์ท็อป VNC/RDP และ X11 เซิร์ฟเวอร์ในตัว
- โอนย้ายไฟล์ SFTP แบบลากวาง คิวโอนย้าย X/Y/Zmodem/Kermit
- โปรแกรมแก้ไขไฟล์รีโมตไฮไลต์ซินแทกซ์ 20+ ภาษา
- จัดการคีย์ SSH (Ed25519/RSA/ECDSA), ฟอร์เวิร์ดพอร์ต / X11 / เอเจนต์
- มอนิเตอร์ระบบรีโมต บันทึกเซสชัน ส่งคำสั่งแบบแบตช์
- ธีม, 21 ภาษาอินเทอร์เฟซ (อาหรับ RTL เต็มรูปแบบ), ซิงก์คลาวด์

**ความเร็วระดับเนทีฟ ไร้สิ่งเกินจำเป็น** สร้างด้วย Rust และ Slint — ไม่มี Electron ไม่มีเบราว์เซอร์ ไม่มี Java ไฟล์ปฏิบัติการเดียว — Windows / macOS / Linux / FreeBSD

คอมมานด์ไลน์รอวันนี้มาสี่สิบปีแล้ว

**เลิกพิมพ์เถอะ เริ่มสั่งงานเลย → [ดาวน์โหลด WxTerm](https://www.oupula.com/products/wxterm.html)**

## ดาวน์โหลด

- [เอกสาร](https://www.oupula.com/wiki/wxterm.html)
- [ดาวน์โหลด](https://www.oupula.com/download/wxterm.html)
- [บันทึกการเปลี่ยนแปลง](https://github.com/oupula/wxterm/releases)
- [ผลิตภัณฑ์](https://www.oupula.com/products.html)

## ติดตั้งออนไลน์ (แนะนำ) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxterm
```

- ไลบรารีที่จำเป็น: `wxrt-common` (>= 1.0.13) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## คู่มือการติดตั้งด้วยตนเอง

- **wxrt-common** → `wxrt-common_*` packages (ไลบรารีที่จำเป็น)
- `*.deb` — `sudo apt install ./wxterm*.deb`
- `*.rpm` — `sudo dnf install ./wxterm*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxterm*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxterm*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxterm*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`

---

© 2009–2026 Oupula Tech · สงวนลิขสิทธิ์ทั้งหมด

[ผลิตภัณฑ์](https://www.oupula.com/products.html) · [เงื่อนไขการให้บริการ](https://www.oupula.com/terms.html) · [นโยบายความเป็นส่วนตัว](https://www.oupula.com/privacy.html)
