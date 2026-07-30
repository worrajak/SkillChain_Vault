---
area: Platform Operations
status: ongoing
updated: 2026-06-09
---

# 🛠️ Platform Operations

> ความรับผิดชอบต่อเนื่อง — ดูแล SkillChain ระบบหลังออน · admin actions · monitoring

## 🔄 Daily / Weekly Tasks

| Task | Frequency | Owner |
|---|---|---|
| ตรวจ Telegram noti (admin chat 6357711108) | daily | admin |
| ตรวจ "งานที่ต้องการคุณ" บน /admin/dashboard | daily | admin |
| Verify donation slips (queue ใน /admin/payments) | as-needed | admin |
| Review cron logs (idle reminders + daily summary) | weekly | admin |
| ปล่อย escrow ที่ค้าง (status=COMPLETED + unpaid) | as-needed | staff |
| ตรวจสอบงานไม่มีผู้กำกับ (auto-supervise mode) | daily | staff |

## 🚨 SLA Targets

- Job stuck > 4h → idle reminder ส่ง Telegram + deep link
- Job stuck > 24h → daily summary 9 am
- Payment slip upload → admin confirm ภายใน 2 ชม.

## 📊 Key Metrics ที่ติดตาม

- Active users last 7 days (target ≥ 30% ของผู้ใช้ทั้งหมด)
- Completion rate รายเดือน (target ≥ 60%)
- TRPB หมุนเวียน MoM growth
- Pending review / stuck jobs (target 0)

## 🔗 Related

- [[SkillChain-RMUTL-Dashboard-Brief]] — โครงการหลัก
- [[SkillChain-Decision-Log]] — ตัดสินใจที่กระทบ ops
