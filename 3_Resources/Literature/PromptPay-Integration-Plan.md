---
source: Internal design
fetched: 2026-06-09
topic: PromptPay payment integration
used_in: [[SkillChain-RMUTL-Dashboard-Brief]], [[00_MOC]]
---

# 💸 PromptPay Integration Plan

> 4-phase roadmap จาก donation flow → full payment system

## Phase Overview

| Phase | Use case | Risk | Status |
|---|---|---|---|
| 1 | **Donation** (ฝ่ายเดียว · low risk) | Low | ✅ Done (commit 10989a9) |
| 2 | **Employer top-up** (THB → TRPB) | Med | Queued |
| 3 | **Direct payment ให้ นศ.** ผ่าน PromptPay | High | Queued |
| 4 | **Bank webhook** (KBank/SCB merchant) — auto verify | Med | Future |

## Architecture: PromptPay เสริม TRPB (chosen)

```
THB (real money via PromptPay) ⇄ TRPB (internal token)
1 THB = 1 TRPB (default exchange)
```

- Internal: TRPB เหมือนเดิม · escrow + 90/5/5 split
- External boundary: PromptPay เป็น on-ramp/off-ramp

## Phase 1: Donation Flow (Done)

### Stack
- `promptpay-qr` (npm) — gen EMV-QR
- `qrcode.react` — render QR
- `easyslip.com` API — verify slip
- Supabase Storage bucket `payment-slips`
- Table `skc_payments`

### State machine
```
PENDING → SLIP_UPLOADED → VERIFIED → CONFIRMED ✅
                                  ↓
                               FAILED ❌
   ↓ (24h)
EXPIRED ⏰
```

### Routes
- `POST /api/payments` — create + gen QR (public)
- `POST /api/payments/[id]/slip` — upload + auto easyslip verify
- `POST /api/payments/[id]/confirm` — admin CONFIRM or REJECT → mint TRPB
- `GET /api/payments` — admin queue

### UI
- `/donate` (public) — form
- `/donate/[id]` (public) — QR + status + upload slip
- `/admin/payments` — admin queue + filter + slip preview

### Config (env)
```
PROMPTPAY_RECIPIENT_ID=0896311424
PROMPTPAY_RECIPIENT_NAME=SkillChain RMUTL
EASYSLIP_API_KEY=b1976393-79e3-4781-a3ee-d7d9e770865b
```

## Phase 2: Employer Top-up

- Employer มี TRPB balance ใน wallet
- ตอนนี้ admin mint TRPB ให้
- Phase 2: employer self-service top-up via PromptPay
- Route: `POST /api/payments?purpose=employer_topup`
- Reuse existing donation flow

## Phase 3: Direct Payment ผ่าน PromptPay

- ปกติ release-escrow → mint TRPB เข้า wallet นศ.
- Phase 3: ปล่อย THB จริงผ่าน PromptPay (เพิ่มเติม)
- ต้องการ:
  - นศ. ระบุ PromptPay ID ของตัวเอง
  - System gen QR สำหรับโอนให้ นศ.
  - Admin ยืนยันโอน + อัปโหลด slip ของฝั่ง outgoing

## Phase 4: Bank Webhook

- KBank Merchant Payment API · SCB Easy
- Webhook → auto-confirm payment
- ลด admin workload
- Pre-requisite: ต้องใช้บัญชีนิติบุคคล (มทร./ใต้ร่มฯ)

## Cost Analysis (ตอนเริ่ม)

| Item | Cost | Notes |
|---|---|---|
| `promptpay-qr` | ฟรี | npm package |
| `qrcode.react` | ฟรี | npm package |
| Supabase Storage | ฟรี | อยู่ใน plan เดิม |
| easyslip Free Tier | ฟรี | ~50 verifies/เดือน |
| easyslip Lite | ~500-1,000 บาท/เดือน | 3,000 verifies (ถ้าใช้เกิน free) |
| Total Phase 1 | < 1,000 บาท/เดือน | depending on volume |

## ⚠️ Risks

### Account limits (บัญชีบุคคล)
- รับเข้าบัญชี: ไม่จำกัด
- **แต่:** > 400 transactions/ปี OR > 2M บาท/ปี → ต้องรายงาน สรรพากร (e-payment law)
- Solution: switch ไป Merchant account นิติบุคคลเมื่อ scale

### Fake slips
- easyslip ตรวจได้ ~95%
- Admin ควร double-check ยอด > 5,000 บาท
- Future: เพิ่ม 2-factor (slip + bank tracker)

### PDPA
- Slip มี private data
- Storage private (signed URL access เท่านั้น)
- ระยะเวลาเก็บ: TBD (อาจจะ 5 ปี ตามกฎภาษี)

## Links

- [[SkillChain-RMUTL-Dashboard-Brief]] — โครงการหลัก
- [[SkillChain-Decision-Log]] — log การตัดสินใจ
- [[SkillChain-Architecture-Overview]] — Stack details
