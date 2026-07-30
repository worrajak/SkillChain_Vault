# SkillChain RMUTL — Knowledge Vault

Obsidian vault (PARA + Zettelkasten hybrid) เก็บฐานความรู้ของโครงการ **SkillChain มทร.ล้านนา** — ระบบจัดการงานจ้างนักศึกษาช่างบน TRON Blockchain

> **หน่วยงาน:** กลุ่มแผนงานใต้ร่มพระบารมี · มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา
> **ปีงบประมาณ:** 2569 · **งบ:** 100,000 บาท (ตามข้อเสนอ ง.9)
> **Pilot:** เม.ย.–ก.ย. 2569 · วิทยาเขตห้วยแก้ว + ดอยสะเก็ด

---

## เกี่ยวกับ SkillChain

Platform ดิจิทัลบน Blockchain สำหรับจัดการงานจ้างนักศึกษาช่างครบวงจร ให้ มทร.ล้านนา ลดการพึ่งพาช่างภายนอก + สร้างประสบการณ์ทำงานจริงให้นักศึกษา

### ความสามารถหลัก
1. **Job Board** — ลงทะเบียนทักษะ + จัดหางานซ่อมบำรุง 4 ประเภท (PAID / VOLUNTEER / TRAINING / EXEMPTED)
2. **Escrow บน Smart Contract** — ความโปร่งใสในการจ่ายค่าตอบแทน
3. **3-Tier Career Path** — Trainee → Apprentice → Certified Technician + ระบบพี่เลี้ยง (Mentorship)
4. **NFT Credential** — ใบรับรองทักษะบน Blockchain ตรวจสอบได้ แก้ย้อนหลังไม่ได้
5. **ยืม-คืนเครื่องมือ** — บันทึกสภาพอุปกรณ์ผ่าน Blockchain
6. **Donation Fund** — บริหารเงินบริจาคตามมาตรฐานสากล + Audit Trail

### KPI
- นักศึกษา ≥ 20 คน · งาน ≥ 30 รายการ · 4 ประเภทบริการ (ไฟฟ้า/HVAC/ยานยนต์/ทั่วไป)
- ความพึงพอใจ ≥ 3.5/5.0 · NFT Credential ≥ 10 ใบ

### Tech Stack
- **Frontend:** Next.js 14 App Router · TypeScript · Tailwind · Zustand
- **Backend:** Supabase PostgreSQL + Auth + Realtime
- **Blockchain:** TRON Network · 11 Smart Contracts (JobEscrow, SkillCredential, StudentReputation, DonationFund, ProcurementManager, ...)
- **Deploy:** Docker + Cloud VPS (Coolify)

---

## Vault Structure (PARA)

```
SkillChain_vault/
├── 00_MOC.md                   ← Map of Content (เริ่มที่นี่)
├── 0_Inbox/                    ← Fleeting notes รอจัด
├── 1_Projects/
│   └── SkillChain-RMUTL-Dashboard/
├── 2_Areas/
│   └── Platform-Operations/    ← ดูแลระบบหลังออนไลน์
├── 3_Resources/
│   ├── Literature/             ← สรุปจากแหล่งอ่าน + design docs
│   ├── Zettel/                 ← Atomic permanent notes
│   └── Refs/
│       ├── Source-Docs/        ← ต้นฉบับ (MasterPlan, ง.9, acceptance)
│       ├── Deliverables/       ← ส่งมอบ (docx, pdf)
│       └── Screenshots/
│           └── Acceptance-Photos/
└── 4_Archives/
```

### PARA Rule

| ถ้า note เป็น... | ใส่ใน... |
|---|---|
| งานที่กำลังทำ มี deadline | `1_Projects/` |
| ความรับผิดชอบต่อเนื่อง | `2_Areas/` |
| สรุปจากแหล่งอ่าน | `3_Resources/Literature/` |
| ข้อมูลดิบ (PDF, docx, jpg) | `3_Resources/Refs/` |
| ความคิด atomic (1 เรื่อง = 1 โน้ต) | `3_Resources/Zettel/` |
| เสร็จแล้ว/ไม่ active | `4_Archives/` |

---

## Literature Notes ปัจจุบัน (6 ไฟล์)

| Note | เนื้อหา |
|---|---|
| [SkillChain-MasterPlan-v3](3_Resources/Literature/SkillChain-MasterPlan-v3.md) | 📌 **Single Source of Truth** — 9 บทบาท, 4 job types, 3 tiers, 8 states, tech stack |
| [SkillChain-NgKao9-Proposal](3_Resources/Literature/SkillChain-NgKao9-Proposal.md) | 📌 ข้อเสนอ ง.9 — งบ 100k แยกหมวด, KPI, timeline, ทีม 7 คน |
| [SkillChain-Architecture-Overview](3_Resources/Literature/SkillChain-Architecture-Overview.md) | สถาปัตยกรรมระบบ + key features |
| [SkillChain-Decision-Log](3_Resources/Literature/SkillChain-Decision-Log.md) | ประวัติการตัดสินใจ design + เหตุผล |
| [TOR-Royal-Project-2569](3_Resources/Literature/TOR-Royal-Project-2569.md) | ToR กลุ่มใต้ร่มฯ |
| [PromptPay-Integration-Plan](3_Resources/Literature/PromptPay-Integration-Plan.md) | Phase 1–4 roadmap PromptPay + cost analysis |

---

## วิธีใช้

### เปิดใน Obsidian
1. Download [Obsidian](https://obsidian.md/)
2. `Open folder as vault` → เลือก `SkillChain_vault/`
3. เริ่มที่ [`00_MOC.md`](00_MOC.md)

### Wiki Links
Note ทุกไฟล์เชื่อมกันด้วย `[[name]]` — ใช้ **ชื่อไฟล์ ไม่ใช่ path** ย้ายไฟล์ได้โดย link ไม่พัง

### Graph View
เปิด Graph — สีแยกตาม PARA:
- แดง = MOC · ส้ม = Projects · เขียว = Areas · ม่วง = Literature · เทา = อื่น ๆ

### Git Sync
```bash
git pull                      # ดึงล่าสุด
git add -A && git commit -m "..." && git push
```

---

## Cross-Reference

| ทำอะไร | ไปที่ |
|---|---|
| ดูภาพรวม vault | [00_MOC.md](00_MOC.md) |
| ดู Master Plan ฉบับสมบูรณ์ | [SkillChain-MasterPlan-v3](3_Resources/Literature/SkillChain-MasterPlan-v3.md) |
| ดูข้อเสนอ ง.9 (งบ + KPI) | [SkillChain-NgKao9-Proposal](3_Resources/Literature/SkillChain-NgKao9-Proposal.md) |
| Codebase | `~/Dropbox/.../SkillChain_RMUTL/skillchain-web3/` |
| Production | https://skillchain-rmutl.vercel.app |

---

## License

Internal — กลุ่มแผนงานใต้ร่มพระบารมี มทร.ล้านนา
