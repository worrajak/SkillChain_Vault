---
tags: [worklog, ux, production]
date: 2026-08-19
status: ทำต่อได้
related: [[SkillChain-UX-Critique-2569-08]], [[SkillChain-UX-Research-Plan-2569]]
---

# บันทึกงานแก้ UX · 19 ส.ค. 2569

> เริ่มจากคำถาม "หน้าเว็บใช้งานยากไหม" จบที่พบว่า production deploy พังมา
> 2.5 เดือน และข้อมูลสมัครสมาชิกหายทั้งหมดตั้งแต่เปิดระบบ

## ลำดับที่เกิดขึ้น

1. ตรวจ UX จาก live site + สำรวจ codebase → [[SkillChain-UX-Critique-2569-08]]
2. ออกแบบใหม่ Landing + Register → wireframe (artifact)
3. เขียนแผนทดสอบกับผู้ใช้ → [[SkillChain-UX-Research-Plan-2569]]
4. แก้ 3 จุด P0 → พบว่า **build พังบน Vercel**
5. สาเหตุ: `51474da` (4 มิ.ย.) ใส่ `useSearchParams` ใน `admin/jobs` โดยไม่มี
   Suspense → deploy ทุกครั้งหลังจากนั้นล้มเหลว **production ค้างที่ 4 มิ.ย.**
6. แก้ + merge → PromptPay ที่ทำเสร็จ 5 มิ.ย. เพิ่งได้ขึ้น production ครั้งแรก
7. ทำ redesign เต็ม (palette + ฟอนต์ + landing + register 4 ขั้น)
8. ผู้ใช้แจ้งว่าอาจารย์ 2 ท่านลงทะเบียนผิดบทบาท → ขุดต่อ พบบั๊ก DB 2 ตัว
9. แก้ `<SelectValue />` ที่เหลือทั้ง 15 จุด

## Commits (branch `main` ยกเว้นที่ระบุ)

| commit | เรื่อง |
|---|---|
| `994849b` | dropdown บทบาท/วิทยาเขตแสดงชื่อไทย · กรองงานเลยกำหนดออกจากหน้าแรก |
| `c7e15b6` | Suspense ใน `admin/jobs` — **ปลดล็อก deploy ที่พังมา 2.5 เดือน** |
| `9ddb62b` | palette pine/brass · ฟอนต์ไทย Sarabun + Noto Serif Thai · landing ใหม่ |
| `93716da` | register 4 ขั้น + การ์ดเลือกบทบาท |
| `f784933` | ล้าง error ค้างจอเมื่อผู้ใช้แก้ field แล้ว |
| `68ae2d3` | ❌ **ผิด** — เขียนคอลัมน์สิทธิ์ที่ไม่มีจริง |
| `ca619a1` | ถอน `68ae2d3` ออก |
| `b91d184` | trigger เก็บข้อมูลโปรไฟล์ + ล้างไฟล์ SQL ที่ตกรุ่น |
| `d0673e4` | NULLIF fallback ชื่อ · SQL แก้บัญชีอาจารย์ |
| `4b76469` | `<SelectValue />` 15 จุด — merge เข้า main แล้ว |
| `9656286` | ESLint rule ห้าม `<SelectValue />` เปล่า — ดักบั๊กชนิดนี้ถาวร |
| `32a5dd1` | navbar แสดงสถานะ login (เดิมโชว์ปุ่ม "เข้าสู่ระบบ" ตลอด) |

## บทเรียน

**อย่าเชื่อไฟล์ SQL ในรีโป** — `supabase-auth-trigger.sql` ชี้ตาราง `users`
(จริงคือ `skc_users`) และมีคอลัมน์สิทธิ์ที่เลิกใช้แล้ว ทำให้ push commit ผิด
ขึ้น main ไปหนึ่งรอบ ตรวจของจริงด้วย:

```sql
SELECT unnest(string_to_array(pg_get_functiondef(tgfoid), E'\n')) AS line
FROM pg_trigger WHERE tgname = 'on_auth_user_created';
```

**`COALESCE` ไม่กัน empty string** — ต้อง `NULLIF(x, '')` ทุกชั้น ไม่งั้น
fallback ไม่ทำงาน (ทำให้บัญชีอาจารย์ชื่อว่าง)

**Base UI ไม่ใช่ Radix** — ปุ่มใช้ `render={<Link />}` ไม่ใช่ `asChild`

**Dropbox กับ Next.js** — `.next/` โดน sync ทำ build ล้ม (`ENOTEMPTY`) ·
Turbopack เลือก workspace root ผิดเป็น folder แม่ ทำให้ watcher ไล่ทั้ง Dropbox
tree จนเครื่องดับ → **ห้ามรัน dev server บนเครื่องนี้** ใช้ `npm run build`
ตรวจแทน (รันแล้วจบ ไม่ค้าง watcher)

**บั๊กที่ซ่อนอยู่ในช่องว่างระหว่าง component** — navbar ไม่เคยเช็ค auth เลย
แต่ `TrpbBalance` ที่วางอยู่ข้างกันดึง user เอง จึงเกิดภาพขัดกัน: badge รู้ว่า
login แล้ว แต่ปุ่มยังบอก "เข้าสู่ระบบ" · รอดสายตามานานเพราะ navbar ซ่อนตัวใน
หน้า dashboard ทุก role โผล่เฉพาะหน้ากลาง ๆ (`/profile` `/jobs` `/training`
`/verify` `/wallet`) · `UserMenu` ที่ต้องใช้มีอยู่แล้ว แค่ไม่ได้ถูกต่อ

**แก้ instance ไม่พอ ต้องกัน class** — หลังไล่แก้ `<SelectValue />` ครบ 15 จุด
เพิ่ม ESLint `no-restricted-syntax` ห้ามเขียนแบบนั้นอีก การตรวจด้วยตายืนยันได้
แค่จุดที่มีอยู่ตอนนั้น rule ดักจุดที่ 16 ที่ยังไม่เกิด

## ค้างอยู่

| งาน | เหตุผลที่ยังไม่ทำ |
|---|---|
| วิทยาเขต 40 บัญชี | กู้ไม่ได้ · ต้องให้ผู้ใช้ยืนยัน · หน้า `/profile/edit` มีแค่ชื่อกับเบอร์โทร ต้องเพิ่มช่องวิทยาเขตก่อน |
| `teacher_id_card` อาจารย์ 2 ท่าน | ต้องกรอกเอง |
| auto-verify `@rmutl.ac.th` | P0 ยังไม่เริ่ม |
| fake-button chips หน้า employer | P0 ยังไม่เริ่ม |
| teacher hand-off ไม่ส่ง `jobId` | P0 ยังไม่เริ่ม |
| job status label ซ้ำ 6 ไฟล์ | ควรย้ายเข้า `types/database.ts` ตามชุดอื่น |
| ตรวจ PromptPay + admin drill-down | เพิ่งขึ้น production ครั้งแรก ยังไม่มีใครลอง |
