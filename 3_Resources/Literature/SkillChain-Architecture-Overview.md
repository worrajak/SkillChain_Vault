---
source: SkillChain RMUTL codebase
fetched: 2026-06-09
topic: System Architecture
used_in: [[SkillChain-RMUTL-Dashboard-Brief]], [[00_MOC]]
---

# 🏗️ SkillChain Architecture Overview

## Stack ภาพรวม

| Layer | Tech | เวอร์ชัน | Why |
|---|---|---|---|
| Frontend | Next.js 16 + TypeScript + Tailwind | 16.x | App router · SSR · mobile-first |
| UI | shadcn/ui + Radix UI | Latest | Accessible · ทำเอง customize ได้ |
| Backend | Supabase (PostgreSQL + Auth + Storage) | Latest | RLS · realtime · low cost |
| Blockchain | TRON Nile Testnet (TRC-20) | TRPB token | ค่า fee ~$0.01 · 3s confirmation |
| Notification | Telegram Bot API | 8.x | Universal · no app install needed |
| AI | OpenRouter (BYOK) | Latest | ผู้ใช้กรอก key เอง — ไม่กระทบกำไร |
| Cron | Vercel Cron | - | daily summary 9am + idle reminder ทุก 2h |
| Payments | PromptPay (`promptpay-qr`) + easyslip | - | Phase 1: donation flow |

## 8 User Roles

| Role | Layout | Key Pages |
|---|---|---|
| student | `/student/*` | dashboard · jobs · profile · wallet |
| employer | `/employer/*` | dashboard · jobs/new · jobs |
| project_staff (ใต้ร่มฯ) | `/project-staff/*` | active-jobs · approvals · review-jobs · trpb · gov-batches |
| rmutl_staff (มทร.) | `/project-staff/*` | (shared with project_staff) |
| teacher | `/teacher/*` | evaluation · students · pending |
| admin | `/admin/*` | dashboard · jobs · users · payments · disputes |
| superadmin | `/admin/*` | (same as admin + override permissions) |
| donor | `/donor/*` | donate · audit · impact |

## Job Lifecycle (9 statuses)

```
PENDING_REVIEW → OPEN → ASSIGNED → CONFIRMED → IN_PROGRESS
  → SUBMITTED → COMPLETED → IN_WARRANTY → CLOSED
                ↓
            CANCELLED (จาก anywhere)
            DISPUTED (จาก anywhere)
```

## TRPB Token Economy

- Off-chain ledger (Supabase) + on-chain mirror (TRON)
- 90/5/5 split: นศ. (90%) · กองทุนใต้ร่มฯ (5%) · staff supervisor (5%)
- 1 TRPB = 1 THB (สำหรับ PromptPay onramp)

## Trust System

4-tier (secular framing — เปลี่ยนจาก Isnad เดิม):
- Verified Pro (≥90)
- Verified (70-89)
- Pending (40-69)
- New (<40)

4-layer score 0-100:
- Identity (30) — email + phone + ID card + approval
- Track Record (40) — completed jobs + success rate
- Chain (20) — vouching คนที่ verify มาเขา
- Social Proof (10) — review rating × 2

## Key Features

- Auto-supervise (staff คนใดทำได้ทุกงาน)
- Activity FCFS (20-100 คน group jobs)
- QR check-in (ผู้สนใจสแกนเช็คอินกิจกรรม)
- NFT credentials (TRON mint)
- Gov batch flow (อนุมัติหลายขั้น · DOCX gen)
- 5 PDF role guides (auto-generated per user)
- Telegram bot (26 routes mirror + idle reminder cron)
- PromptPay (Phase 1: donation with easyslip)

## Quick Stats (ตอน MVP)

- ~60+ routes/pages
- ~100+ API endpoints
- ~30+ DB tables (prefix `skc_*`)
- Mobile (375px) → Desktop (1440px+) responsive

## Production URLs

- App: https://skillchain-rmutl.vercel.app
- Bot: @SkillChainRMUTLBot (Telegram)
- Github: https://github.com/worrajak/skillchain_rmutl

## Links

- [[SkillChain-RMUTL-Dashboard-Brief]] — โครงการหลัก
- [[SkillChain-Decision-Log]] — ประวัติการตัดสินใจ
- [[PromptPay-Integration-Plan]] — PromptPay roadmap
