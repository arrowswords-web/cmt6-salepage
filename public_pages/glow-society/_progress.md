# Progress — หน้า `glow-society`

URL ปลายทาง: `[domain]/glow-society` · แบรนด์สมมติ GLOW SOCIETY (workshop)

## Context ที่หน้านี้ใช้

| ไฟล์ | สถานะ |
|---|---|
| `context/company.md` · `clients.md` · `offers.md` | ✅ ตัวอย่าง GLOW SOCIETY (copy จาก `context_example/`) |
| `context/voice.md` | ✅ ผ่าน gate A แล้ว — ปรับให้ตรง moodboard |
| `context/brand-identity/moodboard.png` | ✅ generate แล้ว (gitignored — อยู่แค่ในคอนเทนเนอร์) |
| `context/brand-identity/visual-guideline.md` | ✅ เขียนใหม่จากภาพจริง ผ่าน gate A |
| `public_pages/glow-society/catalog.json` | ✅ sync HubSpot + Stripe แล้ว (ขั้น 3) |

## สถานะราย Stop

| Stop | งาน | สถานะ | Gate |
|---|---|---|---|
| — | ขั้น 3 setup-crm | ✅ `51a0260` | ไม่ต้องตรวจ |
| — | ขั้น 4 moodboard + brand identity | ✅ ผ่าน | **A ผ่านแล้ว** |
| 0 | page folder + `salepage-brief.md` | ✅ ผู้ใช้ตอบครบ 4 ข้อ | ไม่ต้องตรวจ |
| 1 | `offer-building.md` | ✅ เขียนแล้ว | **B — รอตรวจ** |
| 2 | `design-guide.md` + wireframe | ⬜ | — |
| 3 | copywriting | ⬜ | **C** |
| 4 | assets prep | ⬜ | ต้องอนุมัติค่าใช้จ่าย |
| 5a | build + wire | ⬜ | — |
| 5b | deploy preview + CRO | ⬜ | **D** |
| 5c | production | ⬜ | **E** |

## สรุป brief ของหน้านี้ (ผู้ใช้ตอบเอง 2026-08-14)

- **ขาย**: `GLOW-TRIAL` ตัวเดียว (390 บาท one_time)
- **เป้าหมาย**: เก็บ lead → จ่ายเงินทันที
- **traffic**: FB/IG ad — คนยังไม่รู้จักแบรนด์ (problem-aware / solution-unaware)
- **angle**: "มาคนเดียวก็ไม่เหงา" — ขายการได้เจอคน ไม่ได้ขาย ice bath

## ของที่ยังใช้ไม่ได้ (อย่าเข้าใจว่าเสร็จ)

- `api/` + `lib/` ยังไม่มีในรีโป — สร้างที่ Stop 5a
- env ใน Vercel ยังว่าง 3 ตัว (`HUBSPOT_PRIVATE_APP_TOKEN` · `STRIPE_SECRET_KEY` ·
  `STRIPE_WEBHOOK_SECRET`) → ผู้ใช้ต้องกรอกเอง ก่อนถึง Stop 5c
- Stripe webhook endpoint ยังไม่ได้ตั้ง — ต้องมี production URL ก่อน
