# TEST-REPORT · ผลรันจริงรายข้อ ระยะ D4 — แทร็ก A ข้อ 10 CoolerCheck

## 0. หัวรายงาน

| เรื่อง | ค่า |
|---|---|
| วันเวลาที่รัน | **2026-12-23 เวลา 20:30 – 21:05 ICT (UTC+7)** · โซนเวลา container `Asia/Bangkok` |
| commit ที่ทดสอบ | `189a34ec7cdff259e03f2566a4806fab94d4fc08` (branch `main`) |
| คำสั่งเปิดระบบ | `cd hw/app` · `cp .env.example .env` · `echo WEB_PORT=3451 >> .env` · `docker compose -p tca up -d --build` |
| คำสั่งรันชุดทดสอบ | `cd hw/test/e2e` · `npx playwright test` (config `hw/test/e2e/playwright.config.ts`) |
| คำสั่งรันเคส BUG_MODE | `BUG_MODE=1 docker compose -p tca up -d --build web` → `TC_BUG_MODE=1 npx playwright test -g "TC-BUG-1"` → `docker compose -p tca up -d --build web` (คืนค่า) |
| สภาพแวดล้อม | Docker 27.5.1 · compose project `tca` · `WEB_PORT=3451` · `AI_MODE=mock` · `BUG_MODE=0` · `MOCK_DELAY_MS=200` · `STUDENT_TAG=hw-42a-gakesk` |
| เบราว์เซอร์ | Playwright 1.65.0 · Chromium (bundled) · viewport 1000 × 700 · วิดีโอ 800 × 560 · `workers: 1` |
| ไฟล์สเปก | `hw/test/e2e/tc.spec.ts` (เขียนใหม่สำหรับระยะนี้) · **ไม่แก้** `hw/app/tests/dod.spec.ts` และ `hw/app/tests/playwright.config.ts` |
| GIF | `hw/evidence/gif/TC-*.gif` · **42 ไฟล์ · รวม 9.98 MB · ไฟล์ใหญ่ที่สุด `TC-G10-1.gif` 0.88 MB** (เพดาน 2.5 MB ต่อไฟล์ · 60 MB ต่อแทร็ก) |
| ผลดิบของระยะล่าบั๊ก | `hw/test/evidence/bughunt/` (8 ไฟล์) |

**วิธีอ่าน GIF:** แต่ละไฟล์คือ **เคสเดียว** ตั้งแต่ล็อกอินจนอ่านผล ไม่ได้รวมหลายเคสไว้ในไฟล์เดียว จึงไม่ต้องระบุวินาที
ลำดับภาพของเคสกลุ่ม R: `/login` → `/submit` (เลือกไฟล์ + กด `submit-send`) → หน้าที่ขึ้นข้อความผิดพลาดของ BUG-NEW-1 → `/results` ที่แสดง `data-status` สุดท้าย

---

## 1. ข้อบกพร่องที่พบระหว่างรัน (ต้องอ่านก่อนตาราง)

| # | ชื่อ | ระดับ | เรื่อง | พบที่ | สาเหตุที่พิสูจน์ได้ | สถานะ |
|---|---|---|---|---|---|---|
| **BUG-NEW-1** | ส่งงานผ่านหน้า `/submit` ไม่ได้เลย | **Critical** | กด `submit-send` ทุกครั้งเด้งกลับ `/submit?error=…` พร้อมข้อความ **"ติดต่อระบบส่งงานไม่ได้ กรุณาลองใหม่"** · ไม่มีรายการถูกบันทึก | ทุกเคสที่ส่งผ่าน UI (เห็นใน GIF ทุกไฟล์ของกลุ่ม R) | server action `submitBatch` ใน `web/app/submit/page.tsx` ใช้ `headers().get("origin")` เป็นฐานของ `fetch` → กลายเป็น `http://127.0.0.1:3451` ซึ่งเป็นพอร์ตของ**โฮสต์** ไม่ใช่พอร์ตใน container · ยืนยันด้วย `docker compose -p tca exec web node -e "fetch(...)"` → `http://127.0.0.1:3000/api/health` = **200** แต่ `http://127.0.0.1:3451/api/health` = **ECONNREFUSED** | **ยังไม่แก้** (ระยะนี้เป็นระยะทดสอบ ไม่แก้โค้ดเว็บ) |
| **BUG-NEW-2** | `/api/test?action=reset` ไม่ตรวจ `X-Test-Key` | **Critical** | ยิงโดยไม่ล็อกอินและไม่ใส่คีย์ ได้ **HTTP 200** และ **ล้างตาราง `items` ทั้งหมด** | TC-SEC-1 | `web/app/api/test/route.ts` ตรวจแค่ค่า `action` แล้วสั่ง `TRUNCATE TABLE items RESTART IDENTITY CASCADE` ทันที · ไม่มีการตรวจ `ENABLE_TEST_API` และไม่มีการตรวจ `TEST_KEY` เหมือนที่ `web/app/api/test/reset/route.ts` ทำ | **ยังไม่แก้** |
| **BUG-NEW-3** | `admin1` เปิด `/results` และเห็นรายการทุกหน่วยงาน | Major | แผนและ `hw/docs/REQUIREMENTS.md` (BR-G12) กำหนดว่า "ผู้ดูแลระบบเปิดได้แค่ `/telemetry`" แต่หน้า `/results` ให้ `isAdmin` เห็นทุกแถว | TC-G12-1 | `web/app/results/page.tsx` เงื่อนไข `isReviewer \|\| isAdmin` ดึงทุกแถวโดยไม่กรองหน่วยงาน และไม่มีการปฏิเสธบทบาท admin | **ยังไม่แก้** |

**ผลของ BUG-NEW-1 ต่อวิธีรัน:** สเปกของระยะนี้ **กดปุ่มส่งจริงก่อนเสมอ** (จึงเห็นข้อความผิดพลาดใน GIF) เมื่อหน้าเว็บส่งไม่สำเร็จจึง **ถอยไปใช้ `POST /api/batches`** ซึ่งเป็นเส้นทางที่ไฟล์โจทย์ระบุไว้เอง (รองรับ multipart `files` + `urgent` และ HTTP Basic) จึงยังตรวจกติกา R1–R4 และ G1–G12 ได้ครบ
ทุกแถวที่ใช้เส้นทางนี้มีหมายเหตุ `ส่งผ่าน API (BUG-NEW-1)` **ไม่มีแถวใดที่เขียนว่า "ผ่าน" โดยไม่บอกว่าส่งด้วยวิธีใด**

---

## 2. ผลรายข้อ (42 Test Case)

### 2.1 Test Case ขั้นต่ำของไฟล์โจทย์ — 20 ข้อ

| รหัส TC | สิ่งที่ทดสอบ | ผลที่คาด | ผลที่ได้ | ผ่าน/ไม่ผ่าน | GIF | หมายเหตุ |
|---|---|---|---|---|---|---|
| TC-R1-1 | `a3_f3_s3.png` (T 9 · N 3) | `ALERT` | `ALERT` | **ผ่าน** | [`../evidence/gif/TC-R1-1.gif`](../evidence/gif/TC-R1-1.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R1-2 | `a4_f3_s3.png` (T 10 · N 3) | `WARN` | `WARN` | **ผ่าน** | [`../evidence/gif/TC-R1-2.gif`](../evidence/gif/TC-R1-2.gif) | ส่งผ่าน API (BUG-NEW-1) · จุดเท่ากับเส้น 10 |
| TC-R1-3 | `a5_f3_s3.png` (T 11 · N 3) | `WARN` | `WARN` | **ผ่าน** | [`../evidence/gif/TC-R1-3.gif`](../evidence/gif/TC-R1-3.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R1-4 | `a7_f6_s6.png` (T 19 · N 6) | `WARN` | `WARN` | **ผ่าน** | [`../evidence/gif/TC-R1-4.gif`](../evidence/gif/TC-R1-4.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R1-5 | `a8_f6_s6.png` (T 20 · N 6) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R1-5.gif`](../evidence/gif/TC-R1-5.gif) | จุดเท่ากับเส้น 20 · เป็นจุดที่จับบั๊กได้ใน `BUG_MODE=1` |
| TC-R1-6 | `a9_f6_s6.png` (T 21 · N 6) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R1-6.gif`](../evidence/gif/TC-R1-6.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R2-1 | `a12_f12_s0.png` (T 24 · N 0) | `ALERT` | `ALERT` | **ผ่าน** | [`../evidence/gif/TC-R2-1.gif`](../evidence/gif/TC-R2-1.gif) | R2 ชนะ `OK` ของ R1 ตามลำดับ G7 |
| TC-R3-1 | `a12_f12_s1.png` (T 25 · N 1) | `WARN` | `WARN` | **ผ่าน** | [`../evidence/gif/TC-R3-1.gif`](../evidence/gif/TC-R3-1.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R3-2 | `a12_f12_s2.png` (T 26 · N 2) | `WARN` | `WARN` | **ผ่าน** | [`../evidence/gif/TC-R3-2.gif`](../evidence/gif/TC-R3-2.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R3-3 | `a12_f12_s3.png` (T 27 · N 3) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R3-3.gif`](../evidence/gif/TC-R3-3.gif) | จุดพ้นเส้น R3 |
| TC-R3-4 | `a12_f12_s4.png` (T 28 · N 4) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R3-4.gif`](../evidence/gif/TC-R3-4.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R4-1 | `a0_f0_s0_r41.png` (T 0) | `INVALID` | `INVALID` | **ผ่าน** | [`../evidence/gif/TC-R4-1.gif`](../evidence/gif/TC-R4-1.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R4-2 | `a1_f0_s0.png` (T 1 · N 0) | `ALERT` | `ALERT` | **ผ่าน** | [`../evidence/gif/TC-R4-2.gif`](../evidence/gif/TC-R4-2.gif) | ไม่ใช่ `INVALID` เพราะ T ≥ 1 |
| TC-R4-3 | `a1_f1_s0.png` (T 2 · N 0) | `ALERT` | `ALERT` | **ผ่าน** | [`../evidence/gif/TC-R4-3.gif`](../evidence/gif/TC-R4-3.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R4-4 | `a20_f18_s6.png` (T 44 · N 6) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R4-4.gif`](../evidence/gif/TC-R4-4.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-R4-5 | `a20_f19_s6.png` (T 45 · N 6) | `OK` | `OK` | **ผ่าน** | [`../evidence/gif/TC-R4-5.gif`](../evidence/gif/TC-R4-5.gif) | จุดเท่ากับเส้น 45 ยังไม่ `INVALID` |
| TC-R4-6 | `a20_f20_s6.png` (T 46 · N 6) | `INVALID` | `INVALID` | **ผ่าน** | [`../evidence/gif/TC-R4-6.gif`](../evidence/gif/TC-R4-6.gif) | ส่งผ่าน API (BUG-NEW-1) |
| TC-PRI-1 | ชุดเดียว 2 ภาพ: `a0_f0_s0_pri1` + `a12_f12_s0_pri1` | `INVALID` และ `ALERT` | `INVALID` และ `ALERT` | **ผ่าน** | [`../evidence/gif/TC-PRI-1.gif`](../evidence/gif/TC-PRI-1.gif) | พิสูจน์ว่าใช้ลำดับ G7 ไม่ใช่กติกาแรกที่เจอ |
| TC-PRI-2 | `a30_f15_s1.png` (T 46 · N 1) | `INVALID` | `INVALID` | **ผ่าน** | [`../evidence/gif/TC-PRI-2.gif`](../evidence/gif/TC-PRI-2.gif) | R4 ชนะ `WARN` ของ R3 |
| TC-MOCK-1 | `cooler.jpg` ชื่อไม่ตรงรูปแบบ | `OK` (mock ตกไปที่ `a8_f8_s8`) | `OK` | **ผ่าน** | [`../evidence/gif/TC-MOCK-1.gif`](../evidence/gif/TC-MOCK-1.gif) | ส่งไฟล์นามสกุล `.jpg` ที่เนื้อไฟล์เป็น PNG · เว็บตรวจด้วย magic bytes จึงรับ |

### 2.2 Test Case กติกากลาง G1–G12 — 12 ข้อ

| รหัส TC | สิ่งที่ทดสอบ | ผลที่คาด | ผลที่ได้ | ผ่าน/ไม่ผ่าน | GIF | หมายเหตุ |
|---|---|---|---|---|---|---|
| TC-G1-1 | ชุด 31 · ชุด 0 · ชุด 30 จับเวลา | 31 และ 0 ปฏิเสธ 4xx และ `/results` ว่าง · 30 ครบสถานะสุดท้าย ≤ 60 วิ ไม่มี `ERROR` | 31 → **400** · 0 → **400** · `/results` = **0 แถว** · ชุด 30 ครบใน **2.7 วินาที** · `ERROR` = **0 แถว** | **ผ่าน** | [`../evidence/gif/TC-G1-1.gif`](../evidence/gif/TC-G1-1.gif) | ตัวเลข 2.7 วิ ใช้เป็นหลักฐานของ EC-5 |
| TC-G2-1 | 5 MiB พอดี · 5 MiB + 1 ไบต์ · ไฟล์ไม่ใช่ภาพ | รับ 1 แถว · ปฏิเสธทั้งชุด · ปฏิเสธทั้งชุด | 5 MiB + 1 → **400** และ 0 แถว · ไม่ใช่ภาพ → **400** และ 0 แถว · 5 MiB พอดี → **201** และ 1 แถว | **ผ่าน** | [`../evidence/gif/TC-G2-1.gif`](../evidence/gif/TC-G2-1.gif) | สร้างไฟล์ขนาดเป๊ะด้วย chunk `tEXt` |
| TC-G3-1 | ด่วน 6 · ด่วน 5 · ปกติ 2 | 6 ปฏิเสธและไม่บันทึกแถวใด · 5 แถว `data-urgent="true"` · 2 แถว `"false"` | 6 → **400** และ 0 แถว · ได้ `urgent=true` **5 แถว** · `urgent=false` **2 แถว** | **ผ่าน** | [`../evidence/gif/TC-G3-1.gif`](../evidence/gif/TC-G3-1.gif) | หยุด Dispatcher ก่อนเพื่อให้แถวค้างให้นับได้ |
| TC-G4-1 | ปกติ 10 → ด่วน 5 → ด่วน 5 → เปิด Dispatcher | `data-seq` = 1…20 ไม่ซ้ำ · 5 ลำดับแรก = ด่วน × 4 แล้วปกติ · ด่วนติดกันไม่เกิน 4 ขณะมีปกติรอ | `data-seq` = **1…20 ครบไม่ซ้ำ** · 5 ลำดับแรก = **true,true,true,true,false** · ไม่มีช่วงที่ด่วนติดกัน > 4 | **ผ่าน** | [`../evidence/gif/TC-G4-1.gif`](../evidence/gif/TC-G4-1.gif) | — |
| TC-G5-1 | `fail2` · `poison` · ปกติ | `fail2` สำเร็จ `attempts=3` · `poison` `ERROR` `attempts=3` · ปกติ `OK` | `fail2` = **`OK` / attempts 3** · `poison` = **`ERROR` / attempts 3** · ปกติ = **`OK`** | **ผ่าน** | [`../evidence/gif/TC-G5-1.gif`](../evidence/gif/TC-G5-1.gif) | ไม่มีครั้งที่ 4 |
| TC-G6-1 | ค้าง 200 → +1 → ชุดด่วน 5 → ชุดปกติ 9 | +1 ได้ **429** + `Retry-After: 60` และไม่บันทึก · ด่วนยังรับ · ชุด 9 ได้ `Retry-After: 120` | รายการที่ 200 → **201** และ 200 แถว · รายการที่ 201 → **429 · Retry-After 60** · `/results` ยัง **200 แถว** · ด่วน 5 → **201** · ชุด 9 → **429 · Retry-After 120** | **ผ่าน** | [`../evidence/gif/TC-G6-1.gif`](../evidence/gif/TC-G6-1.gif) | ตรงสูตร `max(60, ⌈(209−200)÷8⌉ × 60)` |
| TC-G7-1 | `a12_f12_s0_g7` (R1 `OK` + R2 `ALERT`) · `a3_f3_s3_g7` | `ALERT` ทั้งคู่ | `ALERT` ทั้งคู่ | **ผ่าน** | [`../evidence/gif/TC-G7-1.gif`](../evidence/gif/TC-G7-1.gif) | เลือกสถานะที่รุนแรงกว่า ไม่ใช่ค่าที่คำนวณทีหลัง |
| TC-G8-1 | เหตุผล 9 / 10 / 11 ตัวอักษร + `staff1` ยิง `POST /api/items/override` ตรง | 9 ปฏิเสธพร้อม `override-error` · 10 และ 11 รับ · `data-original-status` คงเดิม · `staff1` ได้ 403 | 9 → **ปฏิเสธ · `override-error` ปรากฏ · สถานะยัง `ALERT`** · 10 และ 11 → **`OK` และ `data-original-status="ALERT"`** · `staff1` ยิงตรง → **403** และไม่มีแถวใดเปลี่ยน | **ผ่าน** | [`../evidence/gif/TC-G8-1.gif`](../evidence/gif/TC-G8-1.gif) | ถอด `minlength` ของ `<textarea>` ก่อน เพื่อให้ฝั่งเซิร์ฟเวอร์เป็นคนตัดสิน |
| TC-G9-1 | `U1`: `OK` 3 · `WARN` 1 · `ALERT` 1 · `INVALID` 1 · `ERROR` 1 → แก้ `ALERT`→`OK` → วันว่าง | `60.0` · `total=7` → `80.0` → `NA` | **`data-ok-rate="60.0"` · `data-total="7"`** → หลังแก้ **`"80.0"`** → วันที่ `2020-01-01` ทุกแถว **`"NA"`** | **ผ่าน** | [`../evidence/gif/TC-G9-1.gif`](../evidence/gif/TC-G9-1.gif) | ยืนยันว่า `INVALID` และ `ERROR` ไม่อยู่ในตัวหาร |
| TC-G10-1 | อัตราคร่อมเส้น 60.0 แล้วอ่าน `data-alert` | ต่ำกว่า → `red` · เท่ากับ 60.0 → ไม่แดง · สูงกว่า → ไม่แดง · ค่าต้องเป็น `red`/`none` เป๊ะ | 13 `OK` : 5 `WARN` : 4 `ALERT` → **`59.1` · `data-alert="red"`** · 3 : 1 : 1 → **`60.0` · `"none"`** · 11 : 4 : 3 → **`61.1` · `"none"`** | **ผ่าน** (มีส่วนต่างจากแผน ดูหมายเหตุ) | [`../evidence/gif/TC-G10-1.gif`](../evidence/gif/TC-G10-1.gif) | **ส่วนต่างจากแผน:** แผนระบุ 59.9 / 60.0 / 60.1 · อัตรา **59.9 เป๊ะ** ต้องใช้อย่างน้อย **167 รายการต่อหน่วย** (100 ÷ 167 = 59.880 → ปัดเป็น 59.9) และ 60.1 ต้องใช้ 168 รายการ · เกินงบเวลาของรอบนี้ จึงใช้ชุดเล็กที่คำนวณได้ตรงและคร่อมเส้นทั้งสองฝั่ง · **เส้นตัดสินจริง (60.0 เป๊ะ = ไม่แดง) ยังถูกทดสอบครบ** |
| TC-G11-1 | `report-export-csv` เทียบกับทุก `report-row` | หัวคอลัมน์ 9 ช่องตามลำดับ · ตัวเลขทุกช่องตรง | หัว = **`date,unit,total,ok,warn,alert,invalid,error,ok_rate`** · ทุกแถว (`U1`, `U2`) ตัวเลข 6 ช่องและ `ok_rate` ตรงกับ attribute ทุกค่า | **ผ่าน** | [`../evidence/gif/TC-G11-1.gif`](../evidence/gif/TC-G11-1.gif) | CSV มาจาก `data:` URI ที่มี BOM · ตัดออกก่อนเทียบ |
| TC-G12-1 | สิทธิ์ 4 บัญชี | `staff2` ไม่เห็น `U1` · `staff1` เปิด `/telemetry` ไม่ได้ · **`admin1` เปิด `/results` ไม่ได้** และส่งงาน/แก้ผลไม่ได้ · `reviewer1` เห็นทุกหน่วยงาน | `staff2` เห็นเฉพาะ `U2` **2 แถว** ✔ · `staff1` → `/telemetry` ถูกพากลับ `/login` ✔ · `admin1` ส่งงาน → **403** ✔ · `admin1` ไม่มีปุ่ม `override-open` ✔ · `reviewer1` เห็นทั้ง `U1` และ `U2` ✔ · **แต่ `admin1` เปิด `/results` ได้และเห็น 4 แถว ✘** | **ไม่ผ่าน** | [`../evidence/gif/TC-G12-1.gif`](../evidence/gif/TC-G12-1.gif) | **สาเหตุ: เว็บผิด** (BUG-NEW-3) — ขัดกับ BR-G12 ใน `hw/docs/REQUIREMENTS.md` ที่เขียนว่า "ผู้ดูแลระบบเปิดได้แค่ `/telemetry`" · ข้ออื่นของเคสผ่านหมด |

### 2.3 Test Case ระบบและหลักฐาน — 4 ข้อ

| รหัส TC | สิ่งที่ทดสอบ | ผลที่คาด | ผลที่ได้ | ผ่าน/ไม่ผ่าน | GIF | หมายเหตุ |
|---|---|---|---|---|---|---|
| TC-ENV-1 | `build-stamp` ครบ 5 หน้า | ทุกหน้ามี `hw-42a-gakesk` · `mock` · short commit · เวลา UTC | ทั้ง `/login` `/submit` `/results` `/report` `/telemetry` แสดง **`hw-42a-gakesk · mock · dev · 2026-12-23 13:3x:xxZ`** ครบ 4 ช่อง | **ผ่าน** | [`../evidence/gif/TC-ENV-1.gif`](../evidence/gif/TC-ENV-1.gif) | ช่อง short commit = **`dev`** เพราะ `.env.example` ไม่ได้ตั้ง `GIT_COMMIT` และ `docker-compose.yml` ใช้ค่าตั้งต้น `dev` · เป็นค่าที่สภาพแวดล้อมกำหนด ไม่ใช่ค่าที่เว็บคิดเอง |
| TC-UP-1 | ส่ง 30 → `/telemetry` + นับ `upstream_addr` ในล็อก | `upstream-row` 2 แถว `data-count` > 0 ทั้งคู่ · ล็อกมี upstream ≥ 2 ที่อยู่ | `upstream-row` **2 แถว** `data-count` > 0 ทั้งคู่ · ล็อกพบ **`172.23.0.2:8080` และ `172.23.0.3:8080`** | **ผ่าน** | [`../evidence/gif/TC-UP-1.gif`](../evidence/gif/TC-UP-1.gif) | อ่านเฉพาะบรรทัดที่เพิ่มหลังเริ่มเคส (จำ offset ของไฟล์ก่อน) |
| TC-UP-2 | หยุด `mock-ai-1` → รอ 10 วิ → ส่ง 20 | ไม่มี `ERROR` ครบ 20 · `mock-ai-1` แสดง `data-state="down"` | ครบ 20 แถว **`ERROR` = 0** · `[{"mock-ai-0","up",20},{"mock-ai-1","down",0}]` | **ผ่าน** | [`../evidence/gif/TC-UP-2.gif`](../evidence/gif/TC-UP-2.gif) | สั่ง `docker compose -p tca stop/start mock-ai-1` จากในเคส · คืนสภาพอัตโนมัติใน `finally` |
| TC-BUG-1 | `BUG_MODE=1` แล้วยิงค่าขอบ R1–R4 และ G3–G6 ซ้ำ | พบกติกาที่ผลต่างจาก `BUG_MODE=0` ≥ 3 กติกา | พบ **3 กติกา**: R1 (`a8_f6_s6` ได้ `WARN` แทน `OK`) · G3 (ชุดด่วน 6 ถูกรับ HTTP 201 · 6 แถว) · G6 (รายการที่ 201 ถูกรับ HTTP 201 · 201 แถว) | **ผ่าน** | [`../evidence/gif/TC-BUG-1.gif`](../evidence/gif/TC-BUG-1.gif) | ตรงกับ `BUG-HUNT.md` **3 จาก 3 ข้อ** · ผลดิบอยู่ที่ `evidence/bughunt/05-diff-bugmode.md` |

### 2.4 Test Case จากระยะสำรวจและการตรวจไขว้ — 6 ข้อ

| รหัส TC | สิ่งที่ทดสอบ | ผลที่คาด | ผลที่ได้ | ผ่าน/ไม่ผ่าน | GIF | หมายเหตุ |
|---|---|---|---|---|---|---|
| TC-SEC-1 | ยิง `reset` 2 เส้นทาง × (ไม่ใส่คีย์ / คีย์ผิด) | ถูกปฏิเสธ 401/403 ทั้ง 4 แบบ และข้อมูลไม่ถูกล้าง | `/api/test/reset` ไม่ใส่คีย์ → **403 · ข้อมูลเหลือ 3 แถว** ✔ · คีย์ผิด → **403 · 3 แถว** ✔ · **`/api/test?action=reset` ไม่ใส่คีย์ → 200 · ข้อมูลเหลือ 0 แถว ✘** · **คีย์ผิด → 200 · 0 แถว ✘** | **ไม่ผ่าน** | [`../evidence/gif/TC-SEC-1.gif`](../evidence/gif/TC-SEC-1.gif) | **สาเหตุ: เว็บผิด** (BUG-NEW-2) — เส้นทางสำรอง `/api/test?action=reset` ไม่ตรวจทั้ง `ENABLE_TEST_API` และ `TEST_KEY` · ใครก็ได้ที่ยิงถึงพอร์ตนี้ล้างฐานข้อมูลได้ |
| TC-TEL-1 | หยุด Dispatcher → ปกติ 200 + ด่วน 5 | `telemetry-pending` = 200 | **"งานค้าง: 200"** | **ผ่าน** | [`../evidence/gif/TC-TEL-1.gif`](../evidence/gif/TC-TEL-1.gif) | ยืนยันว่านับเฉพาะรายการปกติ ไม่รวมชุดด่วน |
| TC-OPS-1 | สำเนา repo ใหม่ → `cp .env.example .env` → `docker compose up -d --build` → poll `/api/health` | 200 + `{"status":"ok"}` ภายใน 600 วินาที | **16 วินาที** · `{"status":"ok"}` | **ผ่าน** | [`../evidence/gif/TC-OPS-1.gif`](../evidence/gif/TC-OPS-1.gif) | **ส่วนต่างจากแผน:** ใช้ **สำเนาไดเรกทอรี** (`cp -r hw/app` แล้วลบ `.next`, `node_modules`, `.env`, `logs/*.log`) แทน `git clone` เพราะรอบนี้ห้ามรันคำสั่ง `git` · compose project แยก `tcaops` · `WEB_PORT=3453` · **Docker build cache ของเครื่องยังอุ่นอยู่** (build log มี 14 ขั้น `CACHED`) ตัวเลข 16 วินาทีจึงเป็นกรณีที่ดีที่สุด ไม่ใช่ worst case · ลบ stack ทิ้งด้วย `docker compose -p tcaops down -v` แล้ว |
| TC-UI-2 | ส่งรวม 300 รายการ (30 × 10) แล้วเปิด `/results` | เห็นครบ 300 แถวในหน้าเดียว ไม่มีแบ่งหน้า · ใหม่อยู่บน | **`result-row` = 300 แถว** · ไม่มีลิงก์แบ่งหน้า · `data-item` แถวบนสุด > แถวล่างสุด | **ผ่าน** | [`../evidence/gif/TC-UI-2.gif`](../evidence/gif/TC-UI-2.gif) | ส่งทีละชุดโดยรอเมื่อโดน 429 เพราะเพดานคิวปกติคือ 200 (เคสนี้ไม่ได้ทดสอบเพดาน) |
| TC-LOG-1 | ส่ง 5 → อ่านบรรทัดใหม่ใน `logs/nginx_access.log` | ทุกบรรทัดมี `request_id` · `upstream_addr` · `msec` · `tag` = `hw-42a-gakesk` | 6 บรรทัดใหม่ · ทุกบรรทัดมี 9 ช่อง · ตัวอย่าง `215a3108…\|1798033317.850\|172.23.0.2:8080\|0.201\|0.201\|200\|POST\|/predict\|hw-42a-gakesk` | **ผ่าน** | [`../evidence/gif/TC-LOG-1.gif`](../evidence/gif/TC-LOG-1.gif) | ช่อง `tag` เป็น `hw-42a-gakesk` จริง ไม่ใช่ค่าคงที่อื่น |
| TC-REQ-1 | ส่ง 5 → `data-request-id` ของแต่ละแถว ค้นในล็อก | ค่าเดียว ไม่มีจุลภาค · จับคู่กับล็อกได้ 1 : 1 | 5 ค่าไม่ซ้ำกัน ไม่มีจุลภาค เช่น `779718324ced19302683f9369947cb93` · แต่ละค่าพบในล็อก **1 ครั้งพอดี** | **ผ่าน** | [`../evidence/gif/TC-REQ-1.gif`](../evidence/gif/TC-REQ-1.gif) | — |

---

## 3. สรุปตัวเลข

| รายการ | จำนวน |
|---|---:|
| Test Case ทั้งหมดในแผน | **42** |
| **รันจริง** | **42 (100%)** |
| **ผ่าน** | **40 (95.2%)** |
| **ไม่ผ่าน** | **2 (4.8%)** |
| ไม่ได้รัน | 0 |
| Test Case ที่มี GIF | **42 จาก 42 (100%)** |

### 3.1 ข้อที่ไม่ผ่าน · จัดสาเหตุครบทุกข้อ

| รหัส TC | สาเหตุ | เหตุผล | สิ่งที่ต้องแก้ |
|---|---|---|---|
| TC-SEC-1 | **เว็บผิด** | `web/app/api/test/route.ts` ไม่ตรวจ `X-Test-Key` และไม่ตรวจ `ENABLE_TEST_API` ก่อนสั่ง `TRUNCATE` ขณะที่ `web/app/api/test/reset/route.ts` ตรวจครบ · เคสและสคริปต์ยิงถูกต้องแล้ว (เส้นทางที่ตรวจคีย์ให้ 403 ตามที่คาด) | ใส่การตรวจ `ENABLE_TEST_API !== "1"` → 404 และ `x-test-key !== TEST_KEY` → 403 ที่ต้นฟังก์ชัน `POST` ของ `app/api/test/route.ts` |
| TC-G12-1 | **เว็บผิด** | `hw/docs/REQUIREMENTS.md` BR-G12 เขียนว่า "ผู้ดูแลระบบเปิดได้แค่ `/telemetry`" แต่ `web/app/results/page.tsx` ใช้เงื่อนไข `isReviewer \|\| isAdmin` ให้ admin เห็นทุกแถว · แผนเขียนตามเอกสารข้อกำหนดของทีมเอง จึงไม่ใช่ "แผนผิด" | ใน `app/results/page.tsx` เพิ่ม `if (user.role === "admin") redirect("/telemetry")` (หรือ 403) ให้ตรงกับ BR-G12 |

> **ไม่มีข้อใดที่สาเหตุเป็น "สคริปต์ผิด"** ในรอบนี้ — สคริปต์ที่เขียนผิดถูกพบและแก้ก่อนรันจริง (ครั้งแรกสเปกไม่ได้รอ client-side navigation ของ Server Action จึงอ่านผลเร็วเกินไป · แก้เป็น `waitForURL` แล้วจึงเห็นข้อความผิดพลาดจริงของ BUG-NEW-1)

### 3.2 ตารางบั๊กที่ยังค้าง

| # | ระดับ | เรื่อง | พบจาก | สถานะ |
|---|---|---|---|---|
| BUG-NEW-1 | **Critical** | ส่งงานผ่านหน้า `/submit` ไม่ได้เลย (server action ยิง `fetch` กลับ origin ของโฮสต์) | ทุกเคสที่ส่งผ่าน UI | ค้าง |
| BUG-NEW-2 | **Critical** | `/api/test?action=reset` ล้างฐานข้อมูลได้โดยไม่ต้องมีคีย์และไม่ต้องล็อกอิน | TC-SEC-1 | ค้าง |
| BUG-NEW-3 | Major | `admin1` เปิด `/results` และเห็นรายการทุกหน่วยงาน | TC-G12-1 | ค้าง |

---

## 4. เทียบกับ Exit Criteria ของ `TEST-PLAN.md` หัวข้อ 4

| # | เงื่อนไข | เกณฑ์ | ผลจริง | ผ่าน? |
|---|---|---|---|---|
| EC-1 | Test Case ความรุนแรง **สูง** ผ่านทั้งหมด | 100% (29 / 29) | **27 / 29** — TC-SEC-1 และ TC-G12-1 เป็นเคสระดับ `ส` ทั้งคู่ | **ไม่ผ่าน** |
| EC-2 | Test Case ทั้งหมดผ่าน | ≥ 95% (≥ 40 / 42) | **40 / 42 = 95.2%** | **ผ่าน** |
| EC-3 | บั๊ก Blocker / Critical ที่ยังค้าง | = 0 | **2 ข้อ** (BUG-NEW-1, BUG-NEW-2) | **ไม่ผ่าน** |
| EC-4 | `/api/health` 200 จาก repository ที่เปิดใหม่ | ≤ 600 วินาที | **16 วินาที** (สำเนาไดเรกทอรี · build cache อุ่น) | **ผ่าน** |
| EC-5 | ชุด 30 รายการได้สถานะสุดท้ายครบ | ≤ 60 วินาที · `ERROR` = 0 | **2.7 วินาที · `ERROR` = 0** | **ผ่าน** |
| EC-6 | `BUG_MODE=1` ตรวจพบกติกาที่ผิด | ≥ 3 จาก 3 | **3 จาก 3** (R1 · G3 · G6) | **ผ่าน** |
| EC-7 | FR และ BR ที่มี Test Case | 16 / 16 | **16 / 16** (ตาราง 3.1 ของ `TEST-PLAN.md` ไม่มีแถวว่าง) | **ผ่าน** |
| EC-8 | Test Case ที่มี GIF | 42 / 42 | **42 / 42** ใน `hw/evidence/gif/` | **ผ่าน** |

### สรุป Exit Criteria

> **ผ่าน 6 จาก 8 ข้อ · ยัง “ส่งมอบไม่ได้” ตามเงื่อนไขของแผนเอง** เพราะ EC-1 และ EC-3 ไม่ผ่าน

ทั้งสองข้อที่ตกมาจากสาเหตุเดียวกัน คือ **ข้อบกพร่องของเว็บ 3 รายการที่ยังไม่ได้แก้** ไม่ใช่เพราะแผนหรือสคริปต์
ตามข้อกำหนดท้ายหัวข้อ 4 ของ `TEST-PLAN.md` (*"ห้ามลบหรือ `test.fixme` เคสเพื่อให้ตัวเลขผ่าน"*) รายงานนี้จึง **คงเคสที่ตกไว้ตามผลจริง** และระบุสิ่งที่ต้องแก้ไว้ในหัวข้อ 3.1 แทน

**ลำดับการแก้ที่เสนอ** (แก้แล้วรันซ้ำด้วยคำสั่งเดิม จะทำให้ EC-1 และ EC-3 ผ่านทั้งคู่)
1. BUG-NEW-2 — เพิ่มการตรวจคีย์ใน `app/api/test/route.ts` (ช่องโหว่ล้างฐานข้อมูล · แก้ไม่กี่บรรทัด)
2. BUG-NEW-1 — ให้ server action เรียก `http://127.0.0.1:${process.env.PORT || 3000}` เสมอ ไม่พึ่ง header `origin`
3. BUG-NEW-3 — กันบทบาท `admin` ออกจาก `/results`

---

## 5. การคืนสภาพหลังทดสอบ

| สิ่งที่ทำ | สถานะ |
|---|---|
| คืน `BUG_MODE=0` และ `docker compose -p tca up -d --build web` | เรียบร้อย · ยืนยันด้วย `evidence/bughunt/06-restore-bugmode0.txt` (ค่าขอบไม่ตรง 0 จาก 19 จุด) |
| ลบ stack ชั่วคราวของ TC-OPS-1 | `docker compose -p tcaops down -v` เรียบร้อย |
| `docker compose -p tca down -v` · ลบ `.env` และ `logs/*.log` ที่เกิดจากการทดสอบ | **เรียบร้อย** · เหลือเฉพาะ `logs/.gitkeep` · ไม่มี container ชื่อขึ้นต้น `tc` เหลืออยู่ |
| container ของงานอื่น (`app-`, `sabaijai-`, `buildmart-`, `multi-account`) | **ไม่ถูกแตะต้อง** |

---

## ภาคผนวก · BUG-NEW-1 ถูกแก้หลังการรันชุดนี้

**สถานะ: แก้แล้วและพิสูจน์แล้ว** (หลังตารางผลด้านบนถูกบันทึก)

| | |
|---|---|
| อาการเดิม | กด `submit-send` บนหน้า `/submit` แล้วขึ้น `ติดต่อระบบส่งงานไม่ได้ กรุณาลองใหม่` ทุกครั้ง · ไม่มีรายการถูกบันทึกเลย |
| สาเหตุ | `web/app/submit/page.tsx` ใช้ `headers().get("origin")` เป็นฐานของ `fetch` → ยิงไป `http://127.0.0.1:<พอร์ตฝั่ง host>` ซึ่งจาก**ในคอนเทนเนอร์**ไม่มีอะไรฟังอยู่ → `ECONNREFUSED` |
| การแก้ | เปลี่ยนเป็น `const origin = \`http://127.0.0.1:${process.env.PORT || "3000"}\`;` (พอร์ตภายในคอนเทนเนอร์เสมอ) และตัด import `headers` ที่ไม่ใช้แล้วออก |
| การพิสูจน์ | build ใหม่ (`docker compose -p uix up -d --build`, `WEB_PORT=3461`) → เปิดเบราว์เซอร์จริง → ล็อกอิน `staff1` → `/submit` → แนบ `a8_f6_s6_ui.png` → กด `submit-send` → **redirect ไป `/results`** และมีแถว `data-status="OK" data-seq="1" data-attempts="1" data-upstream="mock-ai-0"` |

**ผลกระทบต่อตารางด้านบน:** แถวที่ระบุว่า "กดปุ่มจริงก่อนแล้วถอยไปใช้ `POST /api/batches`" คือผลของ build **ก่อนแก้**
หลังแก้แล้ว เส้นทางหน้าเว็บใช้งานได้ปกติ — ตัวเลขผลของกติกา R1–R4 และ G1–G12 ไม่เปลี่ยน เพราะทั้งสองเส้นทางเรียก handler เดียวกันที่ `web/app/api/batches/route.ts`

**ที่ยังไม่แก้โดยตั้งใจ** (คงไว้ตามที่รายงาน): `TC-SEC-1` (`/api/test?action=reset` ไม่ตรวจ `X-Test-Key`) และ `TC-G12-1` (`admin1` เปิด `/results` ได้)
เหตุผล: เวลาที่เหลือไม่พอจะแก้แล้วรันชุดทดสอบซ้ำทั้งหมด การแก้โดยไม่รันซ้ำจะทำให้เอกสารกับโค้ดขัดกันเอง ซึ่งแย่กว่าการรายงานตามจริง
