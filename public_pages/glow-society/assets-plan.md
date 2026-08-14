# Assets Plan — `glow-society`

> ทุก prompt ยกกฎมาจาก `context/brand-identity/visual-guideline.md` และ**สิ่งที่เห็นจริงใน
> `moodboard.png`** ที่ผ่าน gate A — ไม่ใช่จากตัวหนังสือใน guideline อย่างเดียว
> ตารางรูปมาจาก Image Requirements ใน `wireframe-copywriting.md` (8 แถว = 8 รูป)

## 1. สรุปงบและจำนวน

| Priority | คืออะไร | จำนวน | หมายเหตุ |
|---|---|---|---|
| **P0** | ขาดไม่ได้ | **8 รูป** | hero · community · services ×2 · testimonial ×3 · og-image |
| P1 | — | 0 | ไม่มี |
| P2 | — | 0 | ไม่มี |
| Pixabay | — | 0 | ไม่ใช้ — ทุกรูปต้องเป็นคนไทย/SEA ตาม direction ซึ่ง stock หาไม่ตรง |

**resolution**: `hero-01` และ `og-image` = 2K (ต้องคมบนจอใหญ่และบน social card) · ที่เหลือ 1K
**favicon.png** 32×32 ครอปจาก `hero-01` ตอน optimize — ไม่ต้อง generate เพิ่ม

## 2. กฎที่ใช้กับทุกรูป

**Photography direction (จาก `visual-guideline.md` + สิ่งที่เห็นในบอร์ด):**

- **ใคร**: คนไทย/เอเชียตะวันออกเฉียงใต้ อายุ 22–32 · ผู้หญิงและ LGBTQ+ เป็นหลัก
  (ในบอร์ดมีทั้งผมยาวมัดจุก ผมสั้นทอมบอย และรอยสัก — เก็บความหลากหลายนี้ไว้)
- **จำนวนคนต่อรูป**: **2–5 คน ห้ามรูปเดี่ยวเด็ดขาด** — ทั้งบอร์ดไม่มีรูปเดี่ยวเลยสักใบ
  (รวมถึงรูป testimonial ด้วย — ต้องมีคนที่สองในเฟรมเสมอ แล้วค่อยครอปให้คนหลักเด่น)
- **อารมณ์**: หัวเราะจริงจนหลับตา · หันหน้าคุยกัน · **ไม่มองกล้อง**
- **แสง**: กลางวันธรรมชาติสว่าง มี highlight ที่ผิวเปียก · sauna แสงอุ่นจากไม้ ·
  ice bath แสงเย็นสว่าง
- **ระยะภาพ**: mid-shot ระดับอก–หัว เห็นความสัมพันธ์ระหว่างคน ไม่ใช่ภาพกว้างเห็นแต่สถานที่
- **color grade**: filmic อ่อนๆ ผิวโทนธรรมชาติ ไม่ใช่ HDR จัดจ้าน (ตามที่บอร์ดเป็น)

**ห้ามมีในรูป (ยกจาก "ลักษณะรูปที่ห้ามใช้" ตรงๆ):**
stock ฝรั่งยิ้มค้างเข้ากล้อง · นายแบบนางแบบฟิตเนสกล้ามชัด · ภาพมืดแนวเทียน หินซ้อน ดอกไม้ลอยน้ำ ·
**ภาพคนเดียว** · คนนั่งสมาธิหลับตาคนเดียว · watermark · โลโก้แบรนด์อื่น · ตัวหนังสือ (ยกเว้น og-image)

**ตัวหนังสือในภาพ**: ใส่เฉพาะ `og-image` เท่านั้น — ที่เหลือหน้าเพจใช้ HTML text

**เป้าน้ำหนักไฟล์**: hero ≤200KB @1400px · section ≤150KB @800px · avatar ≤30KB @256px ·
**รวมทั้งหน้า ≤3MB**

## 3. ตารางรูป

| # | P | Section | filename | ratio | res | เป้าไฟล์ | source |
|---|---|---|---|---|---|---|---|
| 1 | P0 | 1 Hero | `hero-01.webp` | `3:2` | 2K | 1400px ≤200KB | KIE |
| 2 | P0 | 4 Solution/USP | `community-01.webp` | `3:2` | 1K | 800px ≤150KB | KIE |
| 3 | P0 | 5 Services — Grounding | `services-01.webp` | `4:3` | 1K | 800px ≤150KB | KIE |
| 4 | P0 | 5 Services — Moving | `services-02.webp` | `4:3` | 1K | 800px ≤150KB | KIE |
| 5 | P0 | 8 Testimonial มิ้นท์ | `testimonial-01.webp` | `1:1` | 1K | 256px ≤30KB | KIE |
| 6 | P0 | 8 Testimonial ปาล์ม | `testimonial-02.webp` | `1:1` | 1K | 256px ≤30KB | KIE |
| 7 | P0 | 8 Testimonial ฟ้า | `testimonial-03.webp` | `1:1` | 1K | 256px ≤30KB | KIE |
| 8 | P0 | `<head>` OG card | `og-image.jpg` | `2:1` | 2K | 1200×630 | KIE |

## 4. Prompt ต่อรูป

### `hero-01.webp` — P0 · `3:2` · 2K

> Documentary lifestyle photograph, bright natural daylight, highlights on wet skin.
> Four Thai women in their mid-twenties sitting chest-deep in a stainless steel outdoor ice
> bath filled with floating ice, mid-laugh with eyes squeezed shut, turned toward each other in
> conversation, wet hair pulled up, one with a shoulder tattoo, one with short cropped hair.
> Background: open-air deck with pale timber screens and tropical greenery, soft blown-out sky.
> Shot at chest height, 35mm, shallow depth of field, natural filmic colour grade, true skin tones.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no visible six-pack fitness physiques, no single person alone, no dark spa mood,
> no candles, no stacked stones, no floating flowers.

**Alt (ไทย):** เพื่อนสี่คนหัวเราะด้วยกันในอ่าง ice bath กลางแจ้งของ GLOW SOCIETY

### `community-01.webp` — P0 · `3:2` · 1K

> Documentary lifestyle photograph, warm early-evening light spilling from timber walls.
> Five Thai friends in their twenties sitting close together on a low bench after a session,
> wrapped in towels, holding drinks, mid-conversation and laughing, one leaning in to listen,
> damp hair, relaxed posture.
> Background: warm-lit social lounge with wood slats and soft amber lamps, blurred people behind.
> Shot at seated eye level, 35mm, shallow depth of field, natural filmic grade.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no single person alone, no nightclub strobe lighting, no alcohol bottles.

**Alt (ไทย):** สมาชิก GLOW SOCIETY นั่งคุยกันหลังจบรอบในคืน Social Night

### `services-01.webp` — P0 · `4:3` · 1K

> Documentary lifestyle photograph, warm amber glow from wooden slats.
> Three Thai women in their twenties sitting on a wooden sauna bench wrapped in towels,
> turned toward each other talking and laughing, skin flushed and damp, one resting elbows
> on knees.
> Background: Finnish sauna interior, horizontal timber slats, soft warm light, steam haze.
> Shot at seated eye level, 35mm, shallow depth of field, warm natural grade.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no single person alone, no candles, no stacked stones, no floating flowers,
> no dark moody spa lighting.

**Alt (ไทย):** สมาชิกสามคนนั่งคุยกันบนม้านั่งไม้ในห้อง sauna ของ GLOW SOCIETY

### `services-02.webp` — P0 · `4:3` · 1K

> Documentary lifestyle photograph, bright daylight from floor-to-ceiling windows.
> Five Thai people in their twenties mid-dance-class, arms raised mid-motion, genuinely
> laughing, wearing crop tops and loose track pants, mixed hair styles including one with
> short bleached hair, motion blur in the hands.
> Background: mirrored dance studio, pale wooden floor, city view through the windows.
> Shot from the side at standing height, 28mm, natural filmic grade, true skin tones.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no visible six-pack fitness physiques, no single person alone, no gym equipment
> catalogue look.

**Alt (ไทย):** คลาสเต้นของ GLOW SOCIETY กำลังขยับพร้อมกันในสตูดิโอกระจก

### `testimonial-01.webp` — P0 · `1:1` · 1K

> Documentary lifestyle photograph, bright natural daylight.
> Two Thai women in their mid-twenties standing in a bright reception area, the one in front
> mid-laugh turned three-quarters toward her friend beside her, damp hair tied up, canvas tote
> on her shoulder; the friend partially in frame, slightly out of focus.
> Background: pale concrete and timber reception, soft daylight from the left.
> Shot at chest height, 50mm, shallow depth of field, natural filmic grade.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no single person alone in frame, no studio backdrop, no headshot lighting.

**Alt (ไทย):** มิ้นท์ สมาชิก GLOW SOCIETY กำลังคุยกับเพื่อนในล็อบบี้

### `testimonial-02.webp` — P0 · `1:1` · 1K

> Documentary lifestyle photograph, cool bright daylight.
> Two Thai men in their late twenties sitting on the edge of a stainless steel ice bath,
> towels over shoulders, the one in front mid-conversation looking toward his friend, wet hair
> pushed back, breath still settling; the friend partially in frame behind him.
> Background: open-air deck, pale timber screens, water surface catching light.
> Shot at seated eye level, 50mm, shallow depth of field, natural filmic grade.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no visible six-pack fitness physiques, no single person alone in frame,
> no studio backdrop.

**Alt (ไทย):** ปาล์ม นั่งพักคุยกับเพื่อนข้างอ่าง ice bath

### `testimonial-03.webp` — P0 · `1:1` · 1K

> Documentary lifestyle photograph, warm amber light from wooden slats.
> Two Thai women around thirty sitting side by side on a sauna bench wrapped in towels,
> the one in front turned toward her friend mid-sentence, calm and comfortable, skin flushed;
> the friend partially in frame, softly out of focus.
> Background: timber sauna wall, warm even light, faint steam.
> Shot at seated eye level, 50mm, shallow depth of field, warm natural grade.
> DO NOT: no text, no watermark, no brand logos, NOT posed, NOT smiling at camera, no western
> stock models, no single person alone in frame, no candles, no dark moody spa lighting.

**Alt (ไทย):** ฟ้า กับเพื่อนในห้อง sauna ของ GLOW SOCIETY

### `og-image.jpg` — P0 · `2:1` · 2K → resize 1200×630

> Social share card. Documentary lifestyle photograph as the background: four Thai women in
> their twenties laughing together chest-deep in a stainless steel outdoor ice bath, wet hair,
> bright natural daylight, turned toward each other.
> Over the left half, a bold Thai headline reading "มาคนเดียวก็ไม่เหงา" in a heavy geometric
> Thai sans typeface, deep ultramarine blue #0137B4, on a warm bone paper panel #E8E5E0 with a
> torn paper edge. A small yellow marker underline beneath the headline.
> Text must be spelled exactly as written and be fully legible.
> DO NOT: no watermark, no brand logos, no other text, no western stock models, NOT smiling at
> camera, no single person alone.

**Alt (ไทย):** GLOW SOCIETY — มาคนเดียวก็ไม่เหงา

## 5. Pixabay

**ไม่ใช้** — ทุกรูปต้องเป็นคนไทย/SEA กลุ่ม 2–5 คน แนว documentary ซึ่ง stock ฟรีหาไม่ตรง
direction และ `design-standards.md` ข้อ 5b เตือนไว้ว่าภาพ stock ที่ไม่เข้ากับ direction
ทำให้หน้าพังมากกว่าไม่มีรูป

## 6. Checklist ก่อนไป Stop 5

- [ ] ไฟล์ P0 ครบ 8 ไฟล์อยู่ใน `public/assets/`
- [ ] ชื่อไฟล์ web-safe ทุกไฟล์
- [ ] รัน `optimize-images.mjs` แล้วผ่านเป้าน้ำหนัก
- [ ] `og-image.jpg` = 1200×630 · `favicon.png` = 32×32 (ครอปจาก hero)
- [ ] เขียน `public/assets/manifest.md` ครบ
- [ ] รวมทุกภาพ ≤3MB
- [ ] ไม่มีภาพที่มีตัวหนังสือหลุดมา (นอกจาก og-image)
- [ ] **เปิดดูทุกรูปด้วยตาก่อนเอาขึ้นหน้า** — ใบไหนได้คนเดียว/ยิ้มเข้ากล้อง ให้ gen ซ้ำ
