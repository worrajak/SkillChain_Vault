---
source: Live audit https://skillchain-rmutl.vercel.app + code review
url: https://skillchain-rmutl.vercel.app
fetched: 2026-08-19
topic: UX critique + redesign recommendations
used_in: [[SkillChain-UX-Redesign-Wireframe]], [[SkillChain-UX-Research-Plan-2569]]
scope: Public pages (Landing, Jobs, Register, Login, Training, Verify, About, Guides) + mobile responsive
audience: หัวหน้าโครงการ, ทีมพัฒนา, กรรมการตรวจรับ
---

# SkillChain UX Critique — 2569-08-19

> ตรวจ **สภาพจริงบน production** วันที่ 19 ส.ค. 2569 · Desktop (1280) + Mobile (375)
> ไม่ได้ login — วิเคราะห์เฉพาะ public flows + code review ประกอบ

## TL;DR — จุดที่ต้องแก้เร่งด่วน 6 จุด

| # | ปัญหา | Severity | Impact | หน้า |
|---|---|---|---|---|
| 1 | Role/Campus dropdown แสดง enum ดิบ `student` / `huaykaew` (ควรเป็นไทย) | 🔴 P0 | user งง ไม่กล้าเลือก | Register |
| 2 | Landing โชว์งาน "เลยกำหนด" เป็น Top 1 | 🔴 P0 | first-impression พัง ระบบดูตาย | Landing |
| 3 | ปุ่ม ลงทะเบียน disabled โดยไม่บอกเหตุผล (ต้องเลื่อนหา PDPA checkbox) | 🔴 P0 | user คิดว่าเว็บพัง | Register |
| 4 | หลังลงทะเบียน "ต้องรอ admin ยืนยัน" ไม่มี timeframe/email | 🔴 P0 | drop-off สูง 20 นศ. เป้าอาจไม่ครบ | Register |
| 5 | Stats: 25 นศ. · 0 งานสำเร็จ · 0 ประเมิน · 0 ใบรับรอง | 🟠 P1 | trust ลด — "ไม่มีใครใช้จริง" | Landing |
| 6 | Mobile: stat bar 6 คอลัมน์บีบใน 375px อ่านไม่ออก | 🟠 P1 | มือถือคือช่องทางหลัก นศ. | Landing mobile |

---

---

## ความเสียหายจริงที่ยืนยันแล้ว (19 ส.ค. 2569)

ตรวจกับฐานข้อมูล production 40 บัญชี หลังพบว่าอาจารย์ 2 ท่านลงทะเบียนผิดบทบาท

### บั๊ก dropdown ทำให้อาจารย์ใช้งานไม่ได้ 2 เดือน

- `montri@rmutl.ac.th` (ผศ.มนตรี เงาเดช) สมัคร 24 มิ.ย. ได้ role `student`
- ได้รับอนุมัติแล้ว (`APPROVED`) แต่ login เข้าไปเจอหน้าจอนักศึกษา
- สมัครใหม่ด้วย `montri.ngaodat@gmail.com` 17 ก.ค. — ได้ `student` อีก
- `nattawat@rmutl.ac.th` (ณัฐวัฒน์ พัลวัล) สมัคร 8 มิ.ย. ได้ `student` เช่นกัน

ทั้งคู่เป็นอาจารย์ในทีมโครงการตาม [[SkillChain-NgKao9-Proposal]] และเป็นผู้ที่ต้องประเมินงาน 4 มิติ — ระบบไม่มีคนประเมินมา 2 เดือนเพราะ dropdown แสดง `student` เป็นค่าเริ่มต้นและเป็น enum ดิบ

### บั๊ก trigger ทำให้ข้อมูลสมัครหายทั้งหมด

Trigger `on_auth_user_created` insert เพียง 9 คอลัมน์ ไม่อ่าน metadata ที่ฟอร์มส่งมาอีก 9 ช่อง

| คอลัมน์ | มีข้อมูล / 40 |
|---|---|
| campus ที่ไม่ใช่ค่า default | **0** |
| student_id_card | 1 |
| faculty | 1 |
| year_level | 1 |
| teacher_id_card | **0** |

**วิทยาเขตทุกคนเป็นห้วยแก้ว** — กระทบการจัดสรรงานตาม ง.9 ที่ระบุ pilot 2 วิทยาเขต (ห้วยแก้ว + ดอยสะเก็ด) โดยตรง

ข้อมูลนักศึกษากู้กลับได้จาก `auth.users.raw_user_meta_data` แต่ **campus กู้ไม่ได้** เพราะผู้ใช้ส่ง `huaykaew` มาจริง (dropdown ตั้ง default ไว้และแสดง enum ดิบ คนจึงไม่รู้ว่าต้องเปลี่ยน)

### บั๊กที่ 3 — ชื่อว่าง

`COALESCE` ในคอลัมน์ `name` หยุดที่ค่าแรกที่ไม่ใช่ NULL เมื่อ metadata ส่งสตริงว่าง fallback ทั้ง 3 ชั้นจึงไม่ทำงาน บัญชีอาจารย์ทั้ง 3 มีชื่อว่าง

### สิ่งที่แก้แล้ว

| commit / ไฟล์ | แก้อะไร |
|---|---|
| `994849b` · `93716da` | dropdown บทบาทแสดงชื่อไทย + การ์ดเลือกบทบาทพร้อมคำอธิบาย |
| `4b76469` | `<SelectValue />` ที่เหลือทั้ง 15 จุดใน 8 ไฟล์ |
| `supabase/2026-08-19-signup-trigger-keep-profile-fields.sql` | trigger เก็บข้อมูลครบ + NULLIF ทุกชั้นของ fallback ชื่อ |
| `supabase/2026-08-19-fix-teacher-roles.sql` | บัญชีอาจารย์ 2 ท่าน + ปิดบัญชีซ้ำ (รันแล้ว ยืนยันผลแล้ว) |

**วิธีป้องกันไม่ให้เกิดซ้ำ** — ย้าย label map ไปรวมที่ `src/types/database.ts`
ข้าง `CAMPUS_LABELS` เดิม: `JOB_TYPE_LABELS` · `JOB_CATEGORY_LABELS` ·
`USER_ROLE_LABELS` · `DISPUTE_RESOLUTION_LABELS` แต่ละตัวมี getter ที่ fallback
เป็นค่าดิบ ทั้ง trigger และรายการตัวเลือก render จาก map เดียวกัน จึงไม่มีทาง
ไม่ตรงกันอีก และแก้คำเรียกครั้งเดียวมีผลทุกที่

### สิ่งที่ยังไม่แก้

- **วิทยาเขตของ 40 บัญชี** — ทุกคนเป็น `huaykaew` กู้จาก metadata ไม่ได้
  เพราะผู้ใช้ส่งค่านั้นมาจริง ต้องให้ยืนยันเอง · หน้าโปรไฟล์ตอนนี้แก้ได้แค่ชื่อ
  ต้องเปิดช่องวิทยาเขตก่อน
- **`teacher_id_card`** ของอาจารย์ 2 ท่าน — ตอนสมัครเลือกเป็นนักศึกษา
  ฟอร์มจึงไม่ได้ถาม
- **Auto-verify `@rmutl.ac.th`** — ยังเป็นแค่ hint ในฟอร์ม ยังไม่ verify จริง

---

## Flow 1 · Landing (`/`)

### สิ่งที่เห็น
- Banner สีม่วง-น้ำเงิน gradient · หัวเรื่อง "จ้างช่างนักศึกษา โปร่งใส ตรวจสอบได้"
- Subtitle: **"SkillChain RMUTL · 1 TRPB = 1 อาสา · TRON Nile Testnet"** ← jargon 3 คำ
- แถบสถิติ 6 ตัวเลขในบรรทัดเดียว: `25 · 2 · 11 · 0 · 0 · 0`
- Section "🔥 งานล่าสุด (Top 1)" — โชว์ 1 การ์ด
- Job card แสดง "⚠️ เลยกำหนด" ทับหน้าสำคัญ · icon ประแจว่าง (no photo)
- Footer

### 🔴 P0 · Trust-destroying first impression
- **งาน "อบรมมุ้งลวด" ที่เลยกำหนดแล้ว** ถูก highlight เป็น Top 1
  - ผู้ว่าจ้าง/นศ. เห็น → "ระบบนี้ไม่มีใครดู"
  - **Fix:** filter `deadline > NOW()` หรือ status `OPEN` เท่านั้นก่อนเรียง

- **Stat bar ขัดกันเอง:** 25 นักศึกษา · 11 งาน · **0 งานสำเร็จ · 0 การประเมิน · 0 ใบรับรอง**
  - ตัวเลข 0 สามตัวติดกัน = ระบบดูตาย
  - **Fix:** ในช่วง pilot ซ่อน metrics ที่เป็น 0 หรือเปลี่ยนเป็น "🟢 กำลังเปิดรับ" / "🚀 เริ่ม ก.ย. 2569"

### 🟠 P1 · Content strategy
- **Jargon ไม่อธิบาย:** "1 TRPB = 1 อาสา" — TRPB คืออะไร ใครรู้?
  - **Fix:** เปลี่ยนเป็น "1 อาสา = 1 เหรียญขอบคุณ" หรือ tooltip อธิบาย
- **"TRON Nile Testnet"** ใน hero ← ผู้ใช้ทั่วไปไม่ต้องรู้ ย้ายไปหน้า about
- ไม่มี **primary CTA** เด่นๆ ใน hero (login/register ปุ่มเล็กมุมขวาบน)
  - **Fix:** ใส่ปุ่ม "เริ่มต้นเป็นนักศึกษา" / "จ้างช่าง" ขนาดใหญ่กลางหน้า

### 🟡 P2 · Layout
- Job card avatar row = แถวของ **circle ว่างเปล่า 10 วง + "0/10"** — visual noise สูง
  - **Fix:** ถ้า `0/10` ให้แสดง badge "ยังเปิดรับ 10 ที่นั่ง" แทน grid
- ปุ่ม "ดูงานทั้งหมด" อยู่มุมขวาบน section เล็กมาก
- Footer โชว์ "Powered by Next.js, Supabase & TRON Blockchain (Nile Testnet)" ← dev-facing ไม่ใช่ user-facing

### Mobile
- Stat bar 6 คอลัมน์เบียดใน 375px width — ตัวเลขอ่านออก แต่ label ตัดหาย ("ใบรับรอง ทักษะ" wrap)
  - **Fix:** ให้ stat เป็น 2×3 grid บน mobile

---

## Flow 2 · Register (`/register`)

### 🔴 P0 · Role/Campus dropdown แสดง enum ดิบ

```
บทบาท: [ student ▼ ]     วิทยาเขต: [ huaykaew ▼ ]
```

- ผู้ใช้ไทย 60+% ไม่รู้ว่า `student` = นักศึกษา · `huaykaew` = ห้วยแก้ว
- ปรากฏใน [`src/app/register/page.tsx` (ตำแหน่ง select options)]
- **Fix:** map enum → label
  ```tsx
  const ROLE_LABELS = {
    student: "นักศึกษา",
    employer: "ผู้ว่าจ้าง",
    teacher: "อาจารย์",
    admin: "ผู้ดูแลระบบ",
  }
  const CAMPUS_LABELS = {
    huaykaew: "ห้วยแก้ว",
    doisaket: "ดอยสะเก็ด",
  }
  ```

### 🔴 P0 · Submit disabled ไม่บอกเหตุผล

- ปุ่ม "ลงทะเบียน" เทาตั้งแต่แรก → user คิดว่าเว็บพัง หรือกดไม่ได้
- Root cause: PDPA checkbox ยังไม่ติ๊ก (อยู่ล่าง fold)
- **Fix ทางเลือก:**
  1. ปุ่มเปิดเสมอ → กดแล้วโชว์ inline error "กรุณายอมรับนโยบาย PDPA ก่อน"
  2. ใส่ text ข้างปุ่ม disabled: "🔒 ติ๊กยอมรับ PDPA ก่อน"
  3. Multi-step form (ดูข้อ P1 ด้านล่าง)

### 🔴 P0 · "ต้องรอ admin ยืนยัน" = drop-off risk

- ข้อความ: "บัญชีจะต้องได้รับการยืนยันจากผู้ดูแลก่อนจึงจะใช้งานได้"
- **ไม่บอก:** รอกี่วัน · จะได้รับ email แจ้งไหม · ติดต่อใครได้ถ้าเกิน
- นศ. ที่คลิกไปแล้วอาจไม่กลับมา
- **Fix:**
  - Auto-verify นักศึกษาที่ email `@rmutl.ac.th` (SSO/domain)
  - ถ้า manual จริง → บอก "ทีมจะยืนยันภายใน 24 ชม. คุณจะได้รับ email"
  - ส่ง email confirmation ทันที + email reminder ให้ admin

### 🟠 P1 · Form ยาวหน้าเดียว (10 fields)

- ชื่อ · email · password · role · campus · รหัสนศ. · คณะ · ชั้นปี · [field ว่าง] · PDPA
- Mobile scroll ยาว 3 หน้าจอ
- **Fix:** Multi-step form
  ```
  Step 1: ฉันเป็นใคร (role + campus)
  Step 2: ข้อมูลบัญชี (name + email + password)
  Step 3: ข้อมูลเพิ่มเติม (ตาม role: student → รหัสนศ./คณะ/ปี, employer → หน่วยงาน)
  Step 4: ยอมรับ PDPA + สมัคร
  ```

### 🟠 P1 · Password requirement weak

- Placeholder: "อย่างน้อย 6 ตัวอักษร"
- 6 chars = ไม่ทน brute force แม้ธรรมดา
- **Fix:** ≥8 chars + ต้องมี number/symbol + strength indicator แบบ real-time

### 🟡 P2 · Extra field ไม่มี label

- ใต้ "ชั้นปี" มี textbox 1 อันไม่มี label (`f1e52`) — เดา: GPA หรือ note?
- **Fix:** ใส่ label ที่ชัดเจน หรือลบ

---

## Flow 3 · Jobs (`/jobs`)

### 🟠 P1 · Duplicate CTA + สีไม่คงเส้นคงวา

- Header nav มี "เข้าสู่ระบบ / ลงทะเบียน" (สีดำ)
- Sub-banner มี **"เข้าสู่ระบบ / ลงทะเบียน" อีกรอบ (สีเหลือง)**
- ผู้ใช้งง — ปุ่มเหลืองอันไหน primary?
- **Fix:** ลบชุดในสีเหลืองใน sub-banner (nav มีอยู่แล้ว) หรือทำเป็น "sticky login prompt" แค่รอบเดียว

### 🟠 P1 · Empty state weak

- 1 งาน · ที่มีอยู่ก็ "เลยกำหนด"
- **Fix ในช่วง pilot:**
  - Sample/demo job cards พร้อม badge "ตัวอย่าง"
  - Copy หลัก: "งานใหม่จะประกาศเร็วๆ นี้ · [แจ้งเตือนฉัน]"

### 🟡 P2 · Filter UX

- Filter chip 2 แถว (ประเภท + หมวดหมู่) — ok
- แต่: **URL params เท่านั้น** ไม่มี "combined filter" (จ้าง + ไฟฟ้า จะ URL งง)
- **Fix:** state ผสมใน URL: `/jobs?type=PAID&category=electrical`

---

## Flow 4 · Login (`/login`)

### 🟠 P1 · ขาด quality-of-life features

- ไม่มี "ลืมรหัสผ่าน?"
- ไม่มี "จำฉันไว้"
- ไม่มี social login (Google/RMUTL SSO)
- ไม่มี password visibility toggle
- **Fix:** เพิ่ม 4 อันขั้นต่ำ (forgot password critical)

---

## Cross-cutting issues (ทั้งทุกหน้า)

### 🟠 P1 · Page title ไม่คงเส้นคงวา

| หน้า | Title |
|---|---|
| `/` | "SkillChain มทร.ล้านนา" |
| `/register` | "SkillChain มทร.ล้านนา" ← ไม่บอกว่าเป็นหน้าอะไร |
| `/login` | "SkillChain มทร.ล้านนา" ← เหมือนกัน |
| `/guides` | **"คู่มือการใช้งาน · SkillChain RMUTL"** ← convention ต่าง |

**Fix:** template `{PageName} · SkillChain มทร.ล้านนา` ทุกหน้าใน `layout.tsx`

### 🟠 P1 · Console warnings 5 ตัวทุกหน้า, /training มี error

- ไม่ได้อ่าน detail แต่แจ้งไว้ให้ dev ตาม
- **Fix:** เปิด DevTools ทำความสะอาด warning ก่อนถึงมือ user จริง

### 🟡 P2 · Blockchain jargon leak

- "TRON Nile Testnet" · "TRPB" · น่าจะยังมี wallet addr / tx hash ในหน้า wallet
- ผู้ใช้เป้าหมาย (นักศึกษาไทย, อาจารย์, พนักงาน) ไม่ได้อยาก learn blockchain — อยากทำงานสำเร็จ
- **Fix:** ซ่อน blockchain concepts ใต้ "รายละเอียดขั้นสูง" · เปลี่ยน TRPB → "เหรียญ SkillChain" หรือแค่ "แต้ม"

---

## Recommended priority order (ทำอะไรก่อน)

### สัปดาห์นี้ (Quick wins · <1 วัน/รายการ)
1. Map role/campus dropdown เป็นไทย → **P0 · 30 นาที**
2. Filter งานที่ยัง OPEN + deadline > NOW บน landing/jobs → **P0 · 1 ชม.**
3. เพิ่ม inline error/tooltip ปุ่ม Register disabled → **P0 · 30 นาที**
4. Page title template ทุกหน้า → **P0 · 30 นาที**

### สัปดาห์หน้า (Trust building · 2-3 วัน)
5. Register success page: "รอ 24 ชม." + email confirmation flow → **P0**
6. Landing hero redesign: ซ่อน 0-metrics, add primary CTA, remove jargon → **P0**
7. Login: forgot password + remember me → **P1**
8. Mobile stat bar 2×3 grid → **P1**

### เดือนหน้า (Onboarding overhaul · 1 สัปดาห์)
9. Multi-step register form → **P1**
10. RMUTL SSO / Auto-verify @rmutl.ac.th email → **P0** (แก้ drop-off ที่รากเลย)
11. Empty-state coach (sample jobs, guided tour) → **P1**
12. Blockchain concepts hidden by default (progressive disclosure) → **P2**

---

## เกณฑ์วัดผล (ตอน pilot ได้ user จริง)

- [[SkillChain-UX-Research-Plan-2569]] — usability test protocol
- KPI ที่ต้องเก็บ:
  - Register completion rate (start → verified)
  - Time-to-first-job-applied (นศ. สมัคร → กดสมัครงานแรก)
  - Employer post-completion rate (คลิก post job → publish สำเร็จ)
  - Drop-off funnel per step

---

## Code-level findings (จาก codebase survey)

### 🔴 P0 · Fake-button chips ในหน้า Employer

- `employer/dashboard/page.tsx:211-225` และ `employer/jobs/page.tsx:159-173` render `<span>` ที่แต่งหน้าเป็นปุ่ม (เช่น "แชทกับ นศ.") — แต่ทั้ง card ถูกครอบด้วย `<Link>` ไปหน้าเดียว
- User คลิก "แชท" คาดว่าเปิด chat → ได้หน้ารายละเอียดงานแทน
- **Fix:** ทำให้แต่ละ chip เป็น action จริง หรือลบทิ้ง (อย่าโฆษณาสิ่งที่ไม่มี)

### 🔴 P0 · Teacher hand-off พัง

- `teacher/pending/page.tsx:53-55` ปุ่ม "ประเมิน" ใช้ `<Link href="/teacher/evaluation">` โดยไม่ส่ง `jobId`
- อาจารย์ต้องเลือกงานใหม่ในหน้า evaluation อีกรอบ · phase change ยัง wipe selectedJob แบบเงียบ ๆ (`evaluation/page.tsx:79-83`)
- **Fix:** ส่ง `?jobId=<id>&phase=<p>` ใน query · หน้า evaluation preload · เพิ่ม "งานถัดไป" หลัง submit

### 🔴 P0 · Admin tier promotion แบบ irreversible ไม่มี confirm

- `admin/tier/page.tsx:91-95` ปุ่ม "เลื่อน" กดครั้งเดียว → เลื่อน tier ทันที
- ไม่มี confirm dialog · ไม่มี reason field · ไม่มี demote path
- **Fix:** dialog + reason (mandatory) + audit log · undo ภายใน 24 ชม.

### 🔴 P0 · Invite PIN แสดงครั้งเดียว refresh หาย

- `invite/[token]/page.tsx:127` success page แสดง PIN + QR ดึงจาก `api.qrserver.com` (external)
- User refresh = PIN หายตลอดกาล · privacy leak (token ออก external)
- **Fix:**
  - Generate QR ใน server route ของเราเอง (`/api/invite/[id]/qr.png`)
  - บังคับให้ user download/save/email PIN ก่อนออก
  - "ส่ง PIN นี้ให้อีเมลฉัน" ปุ่ม default

### 🟠 P1 · ปัญหา cross-cutting

| ปัญหา | ที่พบ | Fix |
|---|---|---|
| Fixed pixel `text-[9|10|11px]` (banned per CLAUDE.md) | 30+ จุด: `page.tsx:106,117,133,210` · `wallet/page.tsx:103,138,159` · `donor/audit:66` · project-staff/* | เปลี่ยนเป็น `text-[0.65rem]` / `text-[0.72rem]` |
| Blockchain jargon leak (wallet addr, tx hash) | `student/wallet:69` · `student/profile:197` · `admin/approvals:76` (toast) · `jobs/[id]:178` (public) · `donor/audit:66` | ซ่อนใต้ "รายละเอียดขั้นสูง" · แสดง label แทน (เช่น "เชื่อมต่อกระเป๋าแล้ว ✓") |
| ~~Status label dictionary ซ้ำ 6+ ไฟล์~~ · **บางส่วนแก้แล้ว** `4b76469` | `student/dashboard:46-55` · `employer/dashboard:14-26` · `employer/jobs:13-36` · `admin/jobs:60-72` · `jobs/[id]:13-22` · `student/jobs/[id]:25-33` | label ของ job type / category / role / dispute ย้ายเข้า `src/types/database.ts` แล้ว · **เหลือ job status label** ที่ยังซ้ำ 6 ไฟล์ ควรย้ายตามไปที่เดียวกัน |
| Duplicate register pages | `/register` (มี PDPA) vs `/register-trainee` (ไม่มี PDPA) | รวม 1 หน้า · role selection ตัดสิน field ที่เห็น |
| Admin/wallets inline edit base58 | `admin/wallets/page.tsx` — พิมพ์ผิด → เงินสูญ | ต้อง confirm 2 ครั้ง · validate base58 client-side · show first/last 6 chars only |
| Admin/users 4-icon toolbar ไม่มี label | `admin/users:258-286` — activate & delete ติดกัน misclick ได้ | เพิ่ม label text · ย้าย delete เข้า overflow menu · confirm 2 step |
| Admin/trpb Select โหลด user list ทั้งหมด | `admin/trpb:52-57` | Combobox + async search (Radix Command) |
| Bloated 500+ line client components | `student/dashboard 468` · `admin/dashboard 551` · `admin/jobs 824` · `employer/jobs/[id] 455` | Split เป็น sub-components · move data fetching server-side |
| Loading state ไม่ consistent | Loader2 vs hand-rolled spinner | สร้าง `<PageSpinner />` + `<InlineSpinner />` shared |
| PDPA เฉพาะ `/register` ไม่มีใน `/register-trainee` | Legal risk | ต้องมีทุก entry point |

### 🟡 P2 · Type safety หลุด

- ใช้ `any` / `Record<string, unknown>` แพร่หลาย (`student/dashboard:58,61` · `admin/tier:19` · `admin/disputes:32` · `wallet:25` · `employer/jobs/[id]:44`)
- Refactor UI ยากเพราะไม่รู้ shape
- **Fix:** สร้าง types จาก Supabase schema (`supabase gen types typescript`) · แทน `any` ให้หมด

---

## สรุปเชิงกลยุทธ์

**3 หลักการที่โครงการนี้ควรยึด:**

1. **Progressive Disclosure** — blockchain concepts, TRPB, wallet ให้ซ่อนหลังจนกว่า user จะกด "ขั้นสูง"
2. **Single Source of Truth** — label/status dictionary + form components รวมที่เดียว (แก้ครั้งเดียว)
3. **Confirm irreversible actions** — tier promotion, delete user, mint TRPB, delete job = ต้องมี confirm + reason + audit

**Non-negotiable ก่อนเปิด pilot จริง 20 นศ.:**
- Auto-verify @rmutl.ac.th email (ไม่งั้น drop-off เกิน 30%)
- ลบข้อมูล "เลยกำหนด" ออกจาก landing
- แก้ role/campus dropdown เป็นไทย
- Register form ต้องมี inline error, ไม่ให้ user เผชิญปุ่มเทา

---

## Related

- [[SkillChain-Architecture-Overview]] — โครงสร้างระบบที่ user เจอ
- [[SkillChain-MasterPlan-v3]] — 9 บทบาท 4 job types ที่ UI ต้อง support
- [[SkillChain-NgKao9-Proposal]] — KPI 20 นศ./30 งาน — ถ้า drop-off > 30% เป้าไม่ครบ
- [[SkillChain-UX-Redesign-Wireframe]] — mockup ของหน้า Landing + Register ใหม่
- [[SkillChain-UX-Research-Plan-2569]] — usability test protocol
