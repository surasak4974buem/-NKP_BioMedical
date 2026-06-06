# คู่มือการติดตั้งและใช้งาน Claw-Empire
### เปลี่ยน AI Agent ให้กลายเป็น "บริษัทซอฟต์แวร์จำลอง" (AI Agent Office Simulator)

> เอกสารฉบับนี้เรียบเรียงขั้นตอนตั้งแต่เริ่มต้นจนถึงการใช้งานจริง โดยอ้างอิงจาก
> 1. วิดีโอแนะนำแนวคิด: https://youtu.be/-X1wqJxYtfk
> 2. โครงการต้นทาง (Source Repository): https://github.com/GreenSheep01201/claw-empire.git
> 3. ประสบการณ์จริงจากการทดสอบติดตั้งและแก้ไขปัญหา (กรณีศึกษา: แผนงานสอบเทียบ NIBP ISO 17025 ในโปรเจกต์ `med-eq-project`)
>
> **เวอร์ชันอ้างอิง:** Claw-Empire v2.0.x | **License:** Apache 2.0

---

## 📑 สารบัญ (Table of Contents)

1. [Claw-Empire คืออะไร? (แนวคิดจากวิดีโอ)](#1-claw-empire-คืออะไร-แนวคิดจากวิดีโอ)
2. [การเตรียมเครื่องและติดตั้งโปรแกรมพื้นฐาน](#2-การเตรียมเครื่องและติดตั้งโปรแกรมพื้นฐาน)
3. [การติดตั้ง Google Gemini CLI (Google CLI)](#3-การติดตั้ง-google-gemini-cli-google-cli)
4. [การใช้ Antigravity ช่วยติดตั้งและแก้ไขปัญหา](#4-การใช้-antigravity-ช่วยติดตั้งและแก้ไขปัญหา)
5. [การติดตั้งและรันโปรเจกต์ Claw-Empire](#5-การติดตั้งและรันโปรเจกต์-claw-empire)
6. [การเตรียมโฟลเดอร์โครงการปลายทาง (med-eq-project)](#6-การเตรียมโฟลเดอร์โครงการปลายทาง-med-eq-project)
7. [ทดสอบใช้งานผ่าน http://127.0.0.1:8800/ และสร้างทีม/บทบาท](#7-ทดสอบใช้งานผ่าน-http1270018800-และสร้างทีมบทบาท)
8. [การตั้งค่าพนักงานและโมเดลในฐานข้อมูล SQLite](#8-การตั้งค่าพนักงานและโมเดลในฐานข้อมูล-sqlite)
9. [ลำดับขั้นตอนการอนุมัติและการประชุม (Review Consensus)](#9-ลำดับขั้นตอนการอนุมัติและการประชุม-review-consensus)
10. [สรุปปัญหาที่พบบ่อยและวิธีแก้ไข (Troubleshooting)](#10-สรุปปัญหาที่พบบ่อยและวิธีแก้ไข-troubleshooting)
11. [คำแนะนำเพิ่มเติมและ Best Practices](#11-คำแนะนำเพิ่มเติมและ-best-practices)

---

## 1. Claw-Empire คืออะไร? (แนวคิดจากวิดีโอ)

อ้างอิงวิดีโอ: **https://youtu.be/-X1wqJxYtfk**

**Claw-Empire** คือแอปพลิเคชันแบบ *Local-first* (ทำงานบนเครื่องตัวเองทั้งหมด ไม่พึ่งคลาวด์) ที่เปลี่ยน AI Coding Assistant หลายตัวให้กลายเป็น **"บริษัทซอฟต์แวร์จำลอง"** โดยมีแนวคิดหลักดังนี้:

- **คุณคือ CEO** — สั่งงานและอนุมัติงานผ่านหน้าจอออฟฟิศแบบ Pixel-Art
- **AI Agent คือพนักงาน** — เชื่อมต่อผ่าน CLI, OAuth หรือ API โดยตรง แล้วทำงานตามแผนกต่างๆ
- **แผนกต่างๆ (Departments):** Planning, Development, Design, QA/QC, DevSecOps, Operations
- **กระดาน Kanban:** Inbox → Planned → Collaborating → In Progress → Review → Done
- **Git Worktree Isolation:** พนักงานแต่ละคนทำงานบนกิ่ง (branch) แยกของตัวเอง แล้วจึง Merge เข้าโปรเจกต์จริงเมื่อ CEO อนุมัติ
- **ระบบประชุม (Meeting System):** มีการประชุมทบทวนงานหลายรอบ พร้อมสรุปรายงานการประชุมอัตโนมัติ

**ผู้ให้บริการ AI ที่รองรับ:** Claude Code, Codex CLI, **Gemini CLI**, OpenCode, Kimi Code, GitHub Copilot และ **Antigravity**

> 💡 ในคู่มือนี้เราเลือกใช้ **Gemini CLI** เป็นเครื่องมือหลักของพนักงาน เพราะใช้โควตาระดับเครื่อง (machine-level) ที่เสถียรและสูงกว่าการเรียกผ่าน API Key ฟรี

---

## 2. การเตรียมเครื่องและติดตั้งโปรแกรมพื้นฐาน

### 2.1 โปรแกรมที่ต้องติดตั้ง

| โปรแกรม | เวอร์ชันขั้นต่ำ | เหตุผล |
|---------|----------------|--------|
| **Node.js** | v22 ขึ้นไป | ระบบใช้ฟีเจอร์ฐานข้อมูล SQLite ในตัว (`node:sqlite` DatabaseSync) ซึ่งมีเฉพาะ Node.js v22+ |
| **Git** | เวอร์ชันใดก็ได้ | ใช้จัดการคลังโปรเจกต์ และสร้าง Git Worktree อัตโนมัติ |
| **PNPM** | ล่าสุด | Package Manager หลักของโปรเจกต์ |

**ติดตั้ง PNPM:**
```bash
npm install -g pnpm
```
> หรือเปิดใช้ผ่าน Corepack ที่มากับ Node.js: `corepack enable`

### 2.2 ปลดล็อกสิทธิ์ความปลอดภัยบน Windows (สำคัญมาก ⚠️)

ตามค่าเริ่มต้น Windows จะล็อกไม่ให้รันสคริปต์ภายนอก (`.ps1`) ทำให้ไม่สามารถสั่งงาน `gemini.ps1` (Gemini CLI) หรือสคริปต์ติดตั้งได้

เปิด **PowerShell ในฐานะ Administrator** แล้วรัน:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

ตรวจสอบผลลัพธ์ด้วยคำสั่ง (ต้องได้ค่าเป็น `RemoteSigned`):
```powershell
Get-ExecutionPolicy
```

---

## 3. การติดตั้ง Google Gemini CLI (Google CLI)

เราใช้ Gemini CLI เพื่อให้พนักงาน AI ใช้โควตาระดับเครื่องที่เสถียร แทนการชน Rate Limit ของ API Key ฟรี

### 3.1 ติดตั้ง Gemini CLI
```bash
npm install -g @google/gemini-cli
```

### 3.2 ลงชื่อเข้าใช้งาน (Login)
```bash
gemini
```
> เมื่อรันครั้งแรก ระบบจะเปิดหน้าเบราว์เซอร์ให้ลงชื่อเข้าใช้ด้วยบัญชี Google (OAuth) ทำตามขั้นตอนจนเสร็จ

### 3.3 ทดสอบว่าใช้งานได้
```bash
gemini --version
```

> ⚠️ **หากเจอ Error:** `gemini.ps1 cannot be loaded because running scripts is disabled on this system.`
> แปลว่ายังไม่ได้ปลดล็อก Execution Policy ให้ย้อนกลับไปทำขั้นตอน [2.2](#22-ปลดล็อกสิทธิ์ความปลอดภัยบน-windows-สำคัญมาก-️)

---

## 4. การใช้ Antigravity ช่วยติดตั้งและแก้ไขปัญหา

**Antigravity** เป็นหนึ่งใน AI Provider ที่ Claw-Empire รองรับ และมีประโยชน์มากในขั้นตอน **ติดตั้งและดีบักปัญหา** บนเครื่องใหม่ โดยสามารถใช้ในบทบาท "ผู้ช่วยทางเทคนิค" ได้ดังนี้:

1. **ช่วยตรวจสอบ Environment:** ให้ Antigravity ช่วยตรวจว่า Node.js, Git, PNPM, Gemini CLI ติดตั้งครบและเวอร์ชันถูกต้องหรือไม่
2. **ช่วยอ่าน Error Log:** เมื่อเจอข้อผิดพลาด (เช่น Worktree ล้มเหลว, Error 429) ให้คัดลอกข้อความ Error มาให้ Antigravity วิเคราะห์สาเหตุและเสนอวิธีแก้
3. **ช่วยรันคำสั่งติดตั้ง:** ใช้ช่วยไล่คำสั่ง `pnpm install`, ตั้งค่า `.env`, และตรวจสอบไฟล์คอนฟิก
4. **ใช้เป็น Agent ในระบบ:** สามารถตั้งค่าพนักงานบางคนใน Claw-Empire ให้ใช้ Antigravity เป็น Provider ได้ผ่านเมนู **Settings > CLI Tools**

> 💡 แนวทางที่ใช้จริง: ระหว่างการติดตั้งบนเครื่องใหม่ ใช้ Antigravity เป็น "พี่เลี้ยง" คอยตอบคำถามและช่วยแก้ปัญหาทีละขั้น ทำให้ลดเวลาในการแก้ไขปัญหาที่ไม่คาดคิดได้มาก

---

## 5. การติดตั้งและรันโปรเจกต์ Claw-Empire

### 5.1 โคลนโปรเจกต์

```bash
git clone https://github.com/GreenSheep01201/claw-empire.git
cd claw-empire
```

### 5.2 ติดตั้งแบบ One-Click (แนะนำ)

**Windows PowerShell:**
```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

**macOS / Linux:**
```bash
bash install.sh
```

### 5.3 หรือติดตั้งแบบ Manual (ทีละขั้นตอน)

```bash
corepack enable
pnpm install
cp .env.example .env
```

**สร้าง Encryption Secret** (สำหรับเข้ารหัส Token):
```bash
node -e "const fs=require('fs');const crypto=require('crypto');const p='.env';const c=fs.readFileSync(p,'utf8');fs.writeFileSync(p,c.replace('__CHANGE_ME__',crypto.randomBytes(32).toString('hex')))"
```

### 5.4 รันเซิร์ฟเวอร์

| โหมด | คำสั่ง | รายละเอียด |
|------|--------|------------|
| Development (เฉพาะเครื่อง) | `pnpm dev:local` | Bind ที่ 127.0.0.1 (แนะนำ) |
| Development (เปิดในเครือข่าย) | `pnpm dev` | Bind ที่ 0.0.0.0 |
| Production | `pnpm build` แล้ว `pnpm start` | สำหรับใช้งานจริง |

> **พอร์ตของระบบ:**
> - `8790` = Backend API & WebSocket
> - **`8800` = Frontend (หน้าเว็บที่เราเปิดใช้งาน)** ← เปิดที่พอร์ตนี้
> - `8810` = E2E Test server

---

## 6. การเตรียมโฟลเดอร์โครงการปลายทาง (med-eq-project)

นี่คือโฟลเดอร์ที่ AI จะสร้างไฟล์งานจริงลงไป (เช่นเอกสารแผนงานสอบเทียบ NIBP ISO 17025)
ในกรณีศึกษานี้อยู่ที่ **`C:\Users\User\CLI\med-eq-project`**

### 6.1 สร้างโฟลเดอร์และเริ่มระบบ Git

```bash
# สร้างโฟลเดอร์
cd C:\Users\User\CLI
mkdir med-eq-project
cd med-eq-project

# เริ่ม Git และตั้งค่าผู้ใช้
git init -b master
git config user.name "Claw-Empire Bot"
git config user.email "claw-empire@local"

# ⚠️ สำคัญที่สุด: ต้องมี Initial Commit เสมอ
git commit --allow-empty -m "Initial commit"
```

> [!IMPORTANT]
> **ห้ามลืม Initial Commit เด็ดขาด!**
> หากเป็นโฟลเดอร์ Git ว่างที่ไม่มีประวัติ Commit เลย ระบบสร้าง Git Worktree จะล้มเหลวทันที
> (จะเจอ Error `fatal: ambiguous argument 'HEAD'` ดูรายละเอียดที่ [ส่วน Troubleshooting](#10-สรุปปัญหาที่พบบ่อยและวิธีแก้ไข-troubleshooting))

### 6.2 เชื่อมโฟลเดอร์เข้ากับ Claw-Empire
เมื่อเข้าหน้าเว็บแล้ว ให้ระบุ path ของโปรเจกต์ปลายทาง (`C:\Users\User\CLI\med-eq-project`) ในเมนูตั้งค่าโปรเจกต์ เพื่อให้ระบบรู้ว่าจะ Merge ไฟล์ผลงานลงที่ไหน

---

## 7. ทดสอบใช้งานผ่าน http://127.0.0.1:8800/ และสร้างทีม/บทบาท

### 7.1 เปิดหน้าเว็บ
เมื่อรัน `pnpm dev:local` สำเร็จ ให้เปิดเบราว์เซอร์ไปที่:

👉 **http://127.0.0.1:8800/**

จะพบหน้าจอออฟฟิศแบบ Pixel-Art ที่มีพนักงาน AI เดินทำงานอยู่ในแผนกต่างๆ

### 7.2 สร้างทีมและบทบาท (Hire Agents)

1. เข้าเมนู **Hire / Agents** เพื่อจ้างพนักงานใหม่
2. กำหนดข้อมูลให้แต่ละคน:
   - **ชื่อ (Name)** เช่น "ถิรวุฒิ", "ทนงศักดิ์"
   - **บทบาท (Role)** และ **แผนก (Department)** เช่น Development, DevSecOps
   - **บุคลิก (Personality)** และ **ทักษะ (Skills)** เลือกได้จากคลังกว่า 600 ทักษะ
3. ตัวอย่างทีมที่ใช้ในกรณีศึกษา:

| ชื่อ | แผนก | บทบาท |
|------|------|--------|
| ถิรวุฒิ | Development | พนักงานเขียนร่างเอกสาร/โค้ด |
| ทนงศักดิ์ | DevSecOps | หัวหน้าตรวจสอบความปลอดภัย (ผู้ขอแก้ไขรอบประชุม) |

### 7.3 สร้างงานและสั่งรัน

1. สร้างการ์ดงานใหม่ในคอลัมน์ **Inbox** (เช่น "แผนงานสอบเทียบ NIBP ISO 17025")
2. กดปุ่ม **`▶ รัน`** เพื่อเริ่มงาน
3. การ์ดงานจะย้ายไป **In Progress** → พนักงานเริ่มทำงานบน Git Worktree แยก
4. เมื่อรันผ่าน (Exit Code 0) การ์ดจะย้ายไป **Review**

---

## 8. การตั้งค่าพนักงานและโมเดลในฐานข้อมูล SQLite

เพื่อป้องกันปัญหา Rate Limit (Error 429) เราจะตั้งค่าพนักงานทุกคนให้เรียกใช้โมเดลผ่าน **Gemini CLI** แทน API Key ฟรี

### 8.1 ตำแหน่งฐานข้อมูล
ไฟล์ฐานข้อมูลคือ **`claw-empire.sqlite`** (อยู่ในโฟลเดอร์โปรเจกต์ Claw-Empire ตามค่า `DB_PATH`)
สามารถเปิดด้วยโปรแกรม **DB Browser for SQLite** หรือรันสคริปต์ Node.js

### 8.2 คำสั่ง SQL เปลี่ยนพนักงานทุกคนให้ใช้ Gemini CLI

```sql
-- เปลี่ยนให้พนักงานทุกคนใช้งานผ่าน Gemini CLI
UPDATE agents
SET cli_provider = 'gemini',
    cli_model = 'gemini-2.5-flash';
```

> 💡 การตั้งค่านี้บังคับให้ตัวจำลองไปสั่งงานโปรแกรม `gemini` บนเครื่อง ซึ่งผ่านการยืนยันตัวตนระดับเครื่อง ทำให้งานเสร็จได้โดยไม่ติด Error 429
>
> **ทางเลือกที่ปลอดภัยกว่า:** ตั้งค่าผ่านเมนู **Settings > CLI Tools** ในหน้าเว็บ แทนการแก้ไขฐานข้อมูลตรงๆ (ลดความเสี่ยงข้อมูลเสียหาย)

---

## 9. ลำดับขั้นตอนการอนุมัติและการประชุม (Review Consensus)

เมื่อพนักงานทำงานผ่านด่านแรก เอกสารจะยังไม่ถูกบันทึกทันที แต่ต้องผ่านกระบวนการประชุมทบทวนของหัวหน้าแผนก

```mermaid
graph TD
    A[กด ▶ รัน ในบอร์ดงาน Inbox] --> B(ถิรวุฒิ/พนักงาน เริ่มเขียนร่างแรกผ่าน Gemini CLI)
    B --> C{ตรวจสอบผลลัพธ์}
    C -- ผ่าน Exit Code 0 --> D[สถานะย้ายไป Review]
    D --> E[กดปุ่ม Decisions ด้านบน -> Start Team-Lead Meeting]
    E --> F[ประชุมรอบที่ 1: ทนงศักดิ์ DevSecOps ขอ Hold ให้แก้เรื่อง Security]
    F --> G[กดส่งแก้ไข: Run Selected]
    G --> H(พนักงานรับข้อเสนอและรันแก้ไขรอบสอง)
    H --> I[ประชุมรอบที่ 2 -> อนุมัติสิ้นสุด]
    I --> J[ระบบผสานสาขา Git และสร้างไฟล์ลงใน med-eq-project จริง]
```

**ขั้นตอนโดยสรุป:**

1. **ส่งงานตรวจ:** เมื่อรันผ่าน การ์ดงานย้ายไป **Review**
2. **เริ่มการประชุม:** กดปุ่ม **`🧭 Decisions`** ด้านบน → เลือก *Start Team-Lead Meeting* (ประชุมรอบแรก)
3. **ส่งกลับไปแก้ตามฟีดแบ็ก:** รอบแรกหัวหน้า DevSecOps (ทนงศักดิ์) จะขอให้เพิ่มประเด็นความปลอดภัย → เลือกหัวข้อนั้นแล้วกด **`Run Selected`**
4. **ประชุมรอบสุดท้าย:** เมื่อ AI แก้เสร็จ ให้เริ่มประชุมรอบสอง ระบบจะเห็นพ้องและบันทึกไฟล์จริงลงโฟลเดอร์ปลายทาง (`med-eq-project`)

---

## 10. สรุปปัญหาที่พบบ่อยและวิธีแก้ไข (Troubleshooting)

### ❌ ปัญหาที่ 1: งานดีดกลับไปที่ Inbox ทันที / Worktree ล้มเหลว

- **อาการ:** กดปุ่ม **`▶ รัน`** แล้วการ์ดงานย้ายไป In Progress ราว 1 วินาที แล้วเด้งกลับมา Inbox
- **วิธีตรวจสอบ:** ดู Log ของตัวรันระบบ หรือตาราง `task_logs` ในฐานข้อมูล จะพบ:
  ```
  [api] [Claw-Empire] Failed to create worktree for task ...
  Command failed: git rev-parse HEAD
  fatal: ambiguous argument 'HEAD': unknown revision or path not in the working tree.
  ```
- **สาเหตุ:** โฟลเดอร์โปรเจกต์ปลายทางเพิ่งผ่าน `git init` แต่ยังไม่มี Commit ใดๆ Git จึงไม่มี reference `HEAD` → สร้าง Worktree ไม่ได้
- **วิธีแก้:** สั่ง Initial Commit ในโฟลเดอร์งานจริงก่อนเริ่มรัน
  ```bash
  git commit --allow-empty -m "Initial commit"
  ```

### ❌ ปัญหาที่ 2: โควตา API ฟรีเต็ม (Rate Limit 429)

- **อาการ:** งานรันไม่ผ่าน เด้งกลับ Inbox และตารางประวัติงานขึ้น Error `429 (Too Many Requests)`
- **สาเหตุ:** API Key ฟรีของ Google AI (Gemini) ถูกจำกัดที่ ~15-20 ครั้ง/นาที แต่ AI พนักงานเรียกใช้เครื่องมือวนซ้ำ (Multi-tool calling) จึงชนเพดานเร็วมาก
- **วิธีแก้:**
  1. ติดตั้ง **Gemini CLI** และ `gemini login` ให้เรียบร้อย (ดู[ส่วนที่ 3](#3-การติดตั้ง-google-gemini-cli-google-cli)) เพื่อใช้โควตาระดับเครื่องที่สูงและเสถียรกว่า
  2. เปลี่ยนพนักงานในฐานข้อมูลให้สลับไปใช้ CLI Tool แทน API HTTP (ดู[ส่วนที่ 8](#8-การตั้งค่าพนักงานและโมเดลในฐานข้อมูล-sqlite))

### ❌ ปัญหาที่ 3: Windows บล็อกการรัน Gemini CLI

- **อาการ:** รัน `gemini --version` แล้วขึ้น
  ```
  gemini.ps1 cannot be loaded because running scripts is disabled on this system.
  ```
- **สาเหตุ:** Windows Execution Policy บล็อกการรันสคริปต์ `.ps1` ของ Node Global Package
- **วิธีแก้:** รันใน PowerShell (Administrator):
  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

---

## 11. คำแนะนำเพิ่มเติมและ Best Practices

### ✅ ก่อนเริ่มงานทุกครั้ง (Checklist)
- [ ] Node.js เวอร์ชัน ≥ 22 (`node -v`)
- [ ] PNPM ติดตั้งแล้ว (`pnpm -v`)
- [ ] Gemini CLI ล็อกอินแล้ว (`gemini --version`)
- [ ] Execution Policy เป็น `RemoteSigned` (เฉพาะ Windows)
- [ ] โฟลเดอร์ปลายทางมี **Initial Commit** แล้ว
- [ ] พนักงานทุกคนตั้งค่าใช้ `cli_provider = 'gemini'`

### ✅ คำแนะนำด้านการใช้งาน
1. **ใช้ `pnpm dev:local` แทน `pnpm dev`** หากใช้งานคนเดียวบนเครื่องตัวเอง เพื่อความปลอดภัย (ไม่เปิดให้เครือข่ายภายนอกเข้าถึง)
2. **เลือกใช้ Gemini CLI เป็นหลัก** เพื่อเลี่ยงปัญหา Rate Limit และไม่ต้องเสียค่า API
3. **สำรองฐานข้อมูล** `claw-empire.sqlite` เป็นระยะ เพราะเก็บข้อมูลพนักงาน งาน และรายงานการประชุมทั้งหมด
4. **ตั้งค่าผ่านหน้าเว็บ (Settings)** แทนการแก้ไข SQLite ตรงๆ เมื่อทำได้ เพื่อลดความเสี่ยงข้อมูลเสียหาย
5. **เลือก Office Pack ให้ตรงงาน** เช่น `report` (RPT) สำหรับงานเอกสาร, `development` (DEV) สำหรับงานเขียนโค้ด
6. **อย่า Commit ไฟล์ `.env`** ขึ้น Git เด็ดขาด เพราะมี Encryption Secret และข้อมูลลับ

### ✅ การดูแลความปลอดภัย (Security)
- ข้อมูลทั้งหมดเป็น Local-first เก็บบนเครื่องตัวเอง ไม่ขึ้นคลาวด์
- Token ต่างๆ ถูกเข้ารหัสด้วย AES-256-GCM เก็บใน SQLite
- ค่าเริ่มต้น Bind ที่ `127.0.0.1` เท่านั้น (ไม่เปิดสู่เครือข่าย)

### 📚 แหล่งอ้างอิง
- วิดีโอแนะนำ: https://youtu.be/-X1wqJxYtfk
- โครงการต้นทาง: https://github.com/GreenSheep01201/claw-empire.git

---

*จัดทำเป็นคู่มือสำหรับติดตั้งและทดสอบ Claw-Empire บนเครื่องใหม่ — เรียบเรียงจากเอกสารทดสอบจริงในกรณีศึกษาแผนงานสอบเทียบ NIBP ISO 17025*
