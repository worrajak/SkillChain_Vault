---
source: SkillChain_MasterPlan_v3.docx
url: 3_Resources/Refs/Source-Docs/SkillChain_MasterPlan_v3.docx
fetched: 2026-06-09
topic: Master Project Plan — Single Source of Truth
used_in: [[SkillChain-Architecture-Overview]], [[SkillChain-RMUTL-Dashboard-Brief]], [[SkillChain-Decision-Log]]
---

# SkillChain มทร.ล้านนา — Master Project Plan v3.0

> ฉบับสมบูรณ์ มีนาคม 2569 · กลุ่มใต้ร่มพระบารมี · เป็น Single Source of Truth สำหรับทีมพัฒนาและผู้มีส่วนได้ส่วนเสียทุกฝ่าย

## 1. ภาพรวมโครงการ

**ชื่อ:** SkillChain มทร.ล้านนา — ระบบจัดการงานจ้างนักศึกษาช่างบน TRON Blockchain พร้อมระบบ Escrow, NFT Credential, กองทุนบริจาค และการฝึกทักษะแบบมีพี่เลี้ยง

### วัตถุประสงค์หลัก
1. สร้าง Platform เชื่อมนักศึกษาช่างกับผู้ว่าจ้างภายใน มทร.ล้านนา อย่างโปร่งใส
2. บันทึกประวัติ ทักษะ และผลงานบน TRON Blockchain ตรวจสอบได้ แก้ย้อนหลังไม่ได้
3. สร้างระบบ Escrow เพื่อความยุติธรรมในการจ่ายค่าตอบแทน
4. สร้างเส้นทางพัฒนา Trainee → Apprentice → Certified Technician
5. บริหารกองทุนบริจาคโปร่งใสตามมาตรฐานสากล

### Pilot Phase Scope

| รายการ | ค่า |
|---|---|
| พื้นที่ | วิทยาเขตห้วยแก้ว + ดอยสะเก็ด |
| ระยะเวลา | เม.ย. – ส.ค. 2569 (5 เดือน) |
| นักศึกษาเป้าหมาย | ≥ 20 คน |
| งานเป้าหมาย | ≥ 30 รายการ (≥ 4 ประเภทบริการ) |
| ความพึงพอใจ | ≥ 3.5 / 5.0 |
| งบประมาณ | 100,000 บาท (ตาม ง.9) |

---

## 2. Stakeholders & Roles (9 บทบาท)

| บทบาท | คำอธิบาย | สิทธิ์หลัก |
|---|---|---|
| **Trainee** | นักศึกษาใหม่ ยังไม่ผ่านการรับรอง | ทำงาน TRAINING เท่านั้น มีพี่เลี้ยง |
| **Apprentice** | ผ่าน TRAINING ≥ 5 งาน | รับ PAID/VOLUNTEER (มูลค่าจำกัด) |
| **Certified** | ช่างเต็มตัว ผ่านอาจารย์รับรอง | รับงานทุกประเภท ทำอิสระ |
| **Mentor** | Certified Score ≥ 4.0 ยินดีรับ | กำกับ Trainee · รับ Mentorship Points + Badge |
| **Employer** | บุคลากร/หน่วยงานใน มทร. | โพสงาน · เลือก · อนุมัติ · จ่ายเงิน |
| **Admin** | กลุ่มใต้ร่มพระบารมี | จัดสรร · Override · ไกล่เกลี่ย · บริหารกองทุน |
| **Teacher** | อาจารย์ประจำสาขาช่าง | ประเมิน 4 มิติ · Mint NFT · อนุมัติเลื่อนระดับ |
| **Donor** | บุคคล/องค์กรที่บริจาคทุน | บริจาค · ติดตาม Audit Trail · รับ Impact Report |
| **Superadmin** | ดูแลสูงสุด | Config · Emergency · จัดการ Role |

---

## 3. ประเภทงาน (4 types)

| ประเภท | รหัส | แหล่งเงิน | ผู้รับ | คุณภาพ |
|---|---|---|---|---|
| งานจ้างปกติ | PAID | ผู้ว่าจ้างจ่ายเอง | Certified/Apprentice | มาตรฐานเต็ม |
| งานจิตอาสา | VOLUNTEER | กองทุน/บริจาค | Certified/Apprentice | มาตรฐานเต็ม |
| งานฝึกทักษะ | TRAINING | กองทุน/ผู้ว่าจ้างยอมรับลด | Trainee + Mentor | ระดับฝึกหัด |
| งานยกเว้นค่าบริการ | EXEMPTED | กองทุนตัดแทนผู้ว่าจ้าง | Certified | มาตรฐานเต็ม |

### กฎสร้างงาน
- **PAID** — Employer Deposit เข้า Smart Contract → status CONFIRMED
- **VOLUNTEER** — Admin อนุมัติ + ตัดจาก Donation Fund
- **TRAINING** — Admin สร้าง/อนุมัติ + จับคู่ Mentor + Employer ยอมรับระดับฝึกหัด
- **EXEMPTED** — Admin อนุมัติ + ตรวจสิทธิ์ + ตัดจากกองทุน

---

## 4. Student Tier System (3 ระดับ)

| Tier | ชื่อ | เงื่อนไข | งานที่รับ | รายได้ |
|---|---|---|---|---|
| 1 | TRAINEE | นักศึกษาใหม่ทุกคน | TRAINING เท่านั้น | น้อย/ไม่มี |
| 2 | APPRENTICE | TRAINING ≥ 5 งาน + Admin อนุมัติ | PAID/VOLUNTEER (จำกัด) | บางส่วน |
| 3 | CERTIFIED | อาจารย์ประเมิน Score ≥ 3.5 + NFT Cert | ทุกประเภท | เต็ม 97% |

### เงื่อนไขเลื่อนระดับ

**TRAINEE → APPRENTICE**
- TRAINING สำเร็จ ≥ 5 งาน
- Mentor score เฉลี่ย ≥ 3.0/5.0
- Safety Incidents = 0
- Admin + อาจารย์อนุมัติ

**APPRENTICE → CERTIFIED**
- PAID/VOLUNTEER สำเร็จ ≥ 3 งาน (ฐานะ Apprentice)
- คะแนนอาจารย์เฉลี่ย ≥ 3.5/5.0
- NFT Credential ≥ 1 ใบ
- ไม่มี Penalty สำคัญใน 60 วัน

---

## 5. Job State Machine (8 สถานะ)

| สถานะ | ความหมาย | บันทึก On-Chain |
|---|---|---|
| OPEN | เปิดรับ พร้อมให้รับงาน | ✓ |
| ASSIGNED | มีผู้รับ รอยืนยัน | ✓ |
| CONFIRMED | Escrow ล็อคเงินแล้ว | ✓ |
| IN_PROGRESS | กำลังดำเนินงาน | ✓ |
| SUBMITTED | นักศึกษาส่งงาน รอตรวจ | ✓ |
| (... ครบ 8 สถานะ ดูใน Refs/) | | |

---

## 6. Tech Stack

- **Frontend:** Next.js 14 App Router · TypeScript · Tailwind · Zustand
- **Backend:** Supabase PostgreSQL + Auth + Realtime
- **Blockchain:** TRON Network · 11 Smart Contracts (Solidity/TVM)
  - JobEscrow · SkillCredential · StudentReputation · DonationFund · ProcurementManager · ...
- **Deploy:** Docker on Cloud VPS (Coolify)
- **Evaluation:** 4 มิติ — คุณภาพงาน / ทักษะวิชาชีพ / ตรงเวลา / ดูแลเครื่องมือ

---

## 7. ความสัมพันธ์กับโน้ตอื่น

- [[SkillChain-Architecture-Overview]] — รายละเอียด stack + features
- [[SkillChain-RMUTL-Dashboard-Brief]] — ภาพรวม project + checklist deliverables
- [[SkillChain-Decision-Log]] — ตัดสินใจ design + เหตุผล
- [[SkillChain-NgKao9-Proposal]] — ข้อเสนอ ง.9 (งบประมาณ + timeline ที่อ้างใน plan นี้)
- [[TOR-Royal-Project-2569]] — ToR กลุ่มใต้ร่มฯ ที่ผูกกับโครงการ

## 8. Source

- Raw: `3_Resources/Refs/Source-Docs/SkillChain_MasterPlan_v3.docx`
- Version: 3.0 · มีนาคม 2569
- Status: Canonical (Single Source of Truth)
