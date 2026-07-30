---
source: Internal decisions
fetched: 2026-06-09
topic: Design decisions
used_in: [[SkillChain-RMUTL-Dashboard-Brief]], [[00_MOC]]
---

# 🧭 SkillChain Decision Log

> บันทึกการตัดสินใจหลักของระบบ + เหตุผล · เพื่อให้อนาคตเข้าใจว่าทำไมทำแบบนี้

## 🎨 UI/UX Decisions

### 2026-06: Card-based job listing (แทน table)
- **เหตุผล:** Admin บอกว่า table ไม่สื่อ · เห็นข้อมูลเชิงสถานะยาก
- **ผลลัพธ์:** เปลี่ยนเป็น hero card 5×2 + tri-perspective panel (employer/staff/student เห็นอะไร)
- **กระทบ:** `/admin/jobs` · `/student/jobs` · landing `/` · `/jobs` ทั้ง 4 หน้าใช้ HeroJobCard component

### 2026-06: Dashboard 3-tier pyramid
- **เหตุผล:** Admin บ่นว่า dashboard เก่ามีตัวเลขเยอะแต่อ่านไม่รู้ตัดสินใจอะไร
- **ผลลัพธ์:** Insight bar 1 บรรทัด + 4 hero KPIs (MoM Δ) + Tier 2 sparkline + Tier 3 accordion drill-down
- **Test:** "5-sec scan test" ผ่าน

### 2026-06: Landing hero compact ~80px
- **เหตุผล:** Admin บอกอยากให้ "งานล่าสุด" เด่นกว่า hero
- **ผลลัพธ์:** Single-row billboard (title + stats inline + nav CTA only)

## 🛡️ Naming / Branding Decisions

### 2026-05: Isnad → Trust-Grade (secular)
- **เหตุผล:** อยากให้ใช้ทั่วไป ไม่ใช่เฉพาะกลุ่มศาสนา
- **ผลลัพธ์:** Sahih/Hasan/Da'if/Mawdu' → Verified Pro/Verified/Pending/New
- **ส่งผล:** Skill ใน ~/.claude/skills/trust-grade/ + ใช้ใน production

### 2026-04: "กิจกรรมหมู่" → "กิจกรรมกลุ่ม"
- **เหตุผล:** ฟังเป็นทางการกว่า เหมาะ context การศึกษา

## 🏗️ Architecture Decisions

### 2026-06: Auto-supervise mode
- **ปัญหา:** Staff supervisor หายไป งานค้าง
- **ผลลัพธ์:** Staff คนใดก็ตามทำ action ได้ทุกงาน · auto-assign supervisor ถ้ายังไม่มี
- **API affected:** confirm-completion · release-escrow

### 2026-06: Staff-created jobs = supervisor by default
- **ปัญหา:** Staff สร้างงานเอง แต่ approved_by_staff = null → ปรากฏใน "ไม่มีผู้กำกับ"
- **ผลลัพธ์:** ถ้า creator role ∈ [staff, admin, teacher] → set approved_by_staff = creator + status = OPEN ทันที
- **Migration:** `manual_staff_creator_supervisor.sql` (backfilled 1 job)

### 2026-06: PromptPay Phase 1 = Donation only
- **เหตุผล:** Low risk · ไม่ต้องสมัคร merchant · ทดสอบ flow ก่อนขยาย
- **ผลลัพธ์:** /donate flow + easyslip auto-verify + admin manual confirm + mint TRPB 1:1

## 📲 Operations Decisions

### 2026-06: Telegram bot mirror (26 routes)
- **เหตุผล:** Admin อยากเห็น activity แบบ realtime
- **ผลลัพธ์:** notifyAdmin() helper + wire ทุก state-changing route
- **Side benefit:** Idle reminder cron (4-8h thresholds + deep links)

### 2026-06: Vercel cron daily summary + idle reminders
- **เหตุผล:** Realtime ดี แต่ต้องการ proactive ping ถ้างานค้าง
- **Cron config:** vercel.json
  - 9am daily: pending-actions-summary
  - Every 2h work hours: idle-reminders

## 🔮 Phase ถัดไป (queued)

- [ ] PromptPay Phase 2: Employer top-up
- [ ] PromptPay Phase 3: Direct payment ผ่าน PromptPay ให้ นศ.
- [ ] TRON Mainnet migration (จาก Nile testnet)
- [ ] Production deploy + production Supabase database
- [ ] Other-role dashboards (project-staff/dashboard, employer/dashboard) ใช้ pyramid pattern

## Links

- [[SkillChain-RMUTL-Dashboard-Brief]]
- [[SkillChain-Architecture-Overview]]
- [[Platform-Operations]]
