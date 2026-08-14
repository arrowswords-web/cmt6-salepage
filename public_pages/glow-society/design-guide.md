# Design Guide — หน้า `glow-society`

> **ทุกค่าในไฟล์นี้มาจาก `context/brand-identity/visual-guideline.md` ที่ผ่าน gate A**
> ไม่มีสีหรือฟอนต์ตัวไหนถูกคิดขึ้นใหม่ที่ stop นี้ · ข้อที่เป็นการตีความจาก guideline
> ถูกทำเครื่องหมาย **[อนุมาน]** ไว้ทุกข้อ

## Tone & theme (ล็อกจาก gate A — ไม่เปลี่ยน)

- **Tone: `Editorial / magazine`** เป็นหลัก + **`Maximalist`** เป็น accent
- **Theme: light บนกระดาษโทนอุ่น** — พื้นหลักคือ `#E8E5E0` ไม่ใช่ขาว
- ทุ่มสุดตัวทางเดียว: layout ไม่สมมาตร · ลำดับ typography ชัด · รูปซ้อนขอบฉีก · ลายมือแทรก
  **ห้ามผสมความมนแบบ playful เข้ามา** จะกลายเป็นครึ่งๆ กลางๆ ทันที

## Color tokens

```css
:root {
  --paper:        #E8E5E0;  /* พื้นหลักทั้งหน้า */
  --surface:      #F8F7F7;  /* การ์ด ฟอร์ม กระดาษที่รูปแปะอยู่ */
  --surface-tint: #E0E9F8;  /* พื้น section สลับ (ฟ้าจาง) */
  --primary:      #0137B4;  /* หัวข้อ · ปุ่ม CTA · ลายมือ */
  --primary-deep: #0041C5;  /* hover ของปุ่ม */
  --accent-hot:   #ED441E;  /* badge · ไอคอน Moving/sauna */
  --accent-glow:  #F5CA3D;  /* underline marker · highlight */
  --ink:          #0F1011;  /* body copy */
  --ink-muted:    rgba(15,16,17,.70);   /* [อนุมาน] ข้อความรอง */
}
```

| บทบาท | token | contrast บน `--paper` | ใช้ได้กับ |
|---|---|---|---|
| หัวข้อ / ปุ่ม | `--primary` | **7.6:1** | ทุกขนาด ✅ |
| body copy | `--ink` | **15.2:1** | ทุกขนาด ✅ |
| ข้อความรอง | `--ink-muted` | **~6.4:1** | ทุกขนาด ✅ |
| badge / หัวข้อใหญ่ | `--accent-hot` | **3.1:1** | ⚠️ **ตัวใหญ่เท่านั้น ห้ามใช้กับ body** |

**ปุ่ม**: พื้น `--primary` + ตัวหนังสือ **ขาว** = 9.5:1 ✅ (นี่คือคู่ที่ใช้ทั้งหน้า)
**ปุ่มรอง/badge ส้ม**: พื้น `--accent-hot` + ตัวหนังสือ `--ink` = 4.9:1 ✅
❌ **ห้ามใช้ตัวหนังสือขาวบนพื้นส้ม** — 3.9:1 ตก AA

> **จุดที่ผมเบี่ยงจาก guideline อย่างตั้งใจ**: guideline บอกว่า "ตัวหนังสือบนบอร์ดเป็นสีน้ำเงิน
> เกือบทั้งหมด" แต่บนบอร์ดไม่มี body copy ภาษาไทยยาวๆ ให้ดูเลยสักบรรทัด
> การเอาน้ำเงินไปใช้กับย่อหน้ายาวเป็นการขยายความเกินกว่าที่ภาพรองรับ และอ่านล้าตากว่า
> → **หัวข้อ/ปุ่ม/eyebrow = น้ำเงิน · ย่อหน้า = `--ink`** (ซึ่งเป็น token ที่ guideline มีอยู่แล้ว)

## Typography

```
Headline   Bai Jamjuree  700   letter-spacing -0.02em  line-height 1.05
Body       Anuphan       400/500                       line-height 1.6
Eyebrow    IBM Plex Mono 500   letter-spacing .14em    uppercase
```

- **eyebrow ภาษาไทย** ใช้ `Bai Jamjuree` 600 + `letter-spacing .06em` แทน (ไทยไม่มี mono ที่ใช้ได้จริง)
- **Scale 1.333x**: `9 · 12 · 16 · 21 · 28 · 38 · 51 · 67 · 90` px
- responsive: `h1 { font-size: clamp(2.4rem, 7vw, 4.6rem) }` · `h2 { clamp(1.6rem, 4vw, 2.6rem) }`
- บรรทัด body ยาว 45–75 ตัวอักษร
- ❌ ห้ามใช้เป็นฟอนต์หลัก: Inter · Roboto · Arial · Helvetica · system-ui · Sarabun

Google Fonts (subset ไทย):
`Bai+Jamjuree:wght@600;700` · `Anuphan:wght@400;500` · `IBM+Plex+Mono:wght@500`

## Spacing & layout

- base 4px → `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128`
- container 1200px · gutter 16 / 24 / 32
- section padding **64px มือถือ → 112px เดสก์ท็อป**
- breakpoints: `<640` 1 คอลัมน์ · `640–1024` 2 คอลัมน์ · `>1024` เต็ม layout

⚠️ **layout ต้องอยู่ใน class เท่านั้น ห้ามเขียนใน `style=""`** — inline ชนะ media query เสมอ
แล้ว grid จะค้างคอลัมน์เดียวทุกความกว้างจอ (กับดักข้อ 5b ใน `design-standards.md`)

## Components

| ชิ้น | สเปก |
|---|---|
| **CTA หลัก** | สูง 52px · padding 0 32px · radius **8px** [อนุมาน] · พื้น `--primary` ตัวขาว · hover `--primary-deep` · active `scale(.98)` · focus ring 3px `--accent-glow` |
| **การ์ด** | พื้น `--surface` · radius **12px** [อนุมาน] · เงา `0 10px 28px rgba(15,16,17,.16)` |
| **การ์ดราคา** | ใบเดียว · เส้นขอบ 2px `--primary` · badge ส้ม `--accent-hot` มุมบน · ปุ่มอยู่ในการ์ด |
| **Testimonial** | รูป 1:1 radius 12px · ชื่อ + อาชีพ + ผลลัพธ์ · พื้น `--surface` เอียง ±1.5° |
| **FAQ** | accordion กดได้ทั้งแถบ · 240ms · `<button aria-expanded>` |
| **ฟอร์ม** | input สูง 52px · font-size 16px (กัน iOS zoom) · label อยู่บน input · คอลัมน์เดียว |
| **eyebrow** | mono ตัวใหญ่ สี `--primary` เว้นระยะ .14em อยู่เหนือ h2 ทุก section |

## Section treatment — ห้ามซ้ำกันเป็นบล็อกเดิม

| # | Section | พื้น | ลูกเล่นเฉพาะตัว |
|---|---|---|---|
| 1 | Hero | `--paper` | รูปใหญ่ขอบฉีก + เส้นใต้ marker เหลืองใต้ headline |
| 2 | Social proof bar | `--primary` | แถบน้ำเงินเต็มความกว้าง ตัวเลขขาวตัวโต mono |
| 3 | Problem | `--paper` | bullet เป็นข้อความในกรอบเอียงเล็กน้อย เหมือน sticky note |
| 4 | Solution / USP | `--surface-tint` | 4 การ์ดสลับฟันปลา + รูป community ขอบฉีก |
| 5 | Services | `--paper` | 2 คอลัมน์ · การ์ด Grounding ขอบน้ำเงิน / Moving ขอบส้ม |
| 6 | How it works | `--surface` | 4 ขั้น เลขตัวโต mono ลากเส้นลายมือเชื่อม |
| 7 | Pricing | `--surface-tint` | การ์ดเดียวกลางจอ + วงกลมลายมือรอบราคา |
| 8 | Testimonials | `--paper` | 3 การ์ดเอียงสลับ ±1.5° เหมือนรูปแปะกระดาษ |
| 9 | Locations / ตารางรอบ | `--surface` | ตาราง 2 คอลัมน์ + แถว women & queer-only ไฮไลต์ `--accent-glow` |
| 10 | FAQ | `--paper` | accordion เส้นคั่นบาง |
| 11 | Lead form | `--primary` | พื้นน้ำเงินเข้ม การ์ดฟอร์มขาวลอยอยู่กลาง |
| 12 | Final CTA | `--paper` | headline ใหญ่สุดในหน้า + ปุ่มใหญ่ + guarantee ใต้ปุ่ม |

**Section divider**: ขอบกระดาษฉีก (inline SVG) คั่นทุกครั้งที่พื้นเปลี่ยนสี — **ห้ามใช้ `<hr>` เส้นตรง**

## Texture & depth

- noise/grain **4%** ทับทั้งหน้า (SVG `feTurbulence` เป็น data-URI ไม่ต้องโหลดไฟล์)
- รูปเอียง **±1–3°** เฉพาะ testimonial และการ์ด USP ไม่ใช่ทุกใบ
- ลายมือ (วงกลม · ลูกศร · เส้นใต้) **สูงสุด 2 จุดต่อหน้า** — ที่ hero และที่ราคา
- ❌ ห้าม glass morphism · ห้าม gradient ม่วง-ชมพู · ห้าม glow orb เบลอ

## Motion

- transition 200–400ms · easing `cubic-bezier(.4,0,.2,1)`
- scroll reveal: fade-in-up 24px · stagger 60ms · เฉพาะหัวข้อ section ไม่ใส่ทุกชิ้น
- เคารพ `prefers-reduced-motion: reduce` → ปิด reveal ทั้งหมด

## Accessibility

- contrast ผ่านทุกคู่ตามตารางข้างบน · touch target ≥44×44px
- heading เรียง h1 → h2 → h3 ไม่ข้ามระดับ
- `<label for>` ผูกทุก input · error ใช้ `aria-describedby` + `aria-invalid` ไม่สื่อด้วยสีอย่างเดียว
- focus ring มองเห็นได้ทุกชิ้นที่กดได้
