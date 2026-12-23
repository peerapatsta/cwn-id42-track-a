# 05 · diff รายรหัส TC ระหว่าง BUG_MODE=0 กับ BUG_MODE=1 — แทร็ก A
| ช่วงเวลา | BUG_MODE=0 2026-12-23T13:47:18.557Z · BUG_MODE=1 2026-12-23T13:48:53.432Z · คืนค่า 2026-12-23T13:50:01.386Z |
|---|---|
| ฐาน URL | http://127.0.0.1:3451 |
## ค่าขอบ R1–R4 · G7 (ยิงครบทุกจุดในชุดเดียว)
| รหัส TC | ไฟล์ | ผลที่ถูกต้อง | BUG_MODE=0 | BUG_MODE=1 | ต่าง |
|---|---|---|---|---|---|
| TC-R1-1 | `a3_f3_s3.png` | ALERT | ALERT | **ALERT** | — |
| TC-R1-2 | `a4_f3_s3.png` | WARN | WARN | **WARN** | — |
| TC-R1-3 | `a5_f3_s3.png` | WARN | WARN | **WARN** | — |
| TC-R1-4 | `a7_f6_s6.png` | WARN | WARN | **WARN** | — |
| TC-R1-5 | `a8_f6_s6.png` | OK | OK | **WARN** | **ต่าง** |
| TC-R1-6 | `a9_f6_s6.png` | OK | OK | **OK** | — |
| TC-R2-1 | `a12_f12_s0.png` | ALERT | ALERT | **ALERT** | — |
| TC-R3-1 | `a12_f12_s1.png` | WARN | WARN | **WARN** | — |
| TC-R3-2 | `a12_f12_s2.png` | WARN | WARN | **WARN** | — |
| TC-R3-3 | `a12_f12_s3.png` | OK | OK | **OK** | — |
| TC-R3-4 | `a12_f12_s4.png` | OK | OK | **OK** | — |
| TC-R4-1 | `a0_f0_s0_r41.png` | INVALID | INVALID | **INVALID** | — |
| TC-R4-2 | `a1_f0_s0.png` | ALERT | ALERT | **ALERT** | — |
| TC-R4-3 | `a1_f1_s0.png` | ALERT | ALERT | **ALERT** | — |
| TC-R4-4 | `a20_f18_s6.png` | OK | OK | **OK** | — |
| TC-R4-5 | `a20_f19_s6.png` | OK | OK | **OK** | — |
| TC-R4-6 | `a20_f20_s6.png` | INVALID | INVALID | **INVALID** | — |
| TC-PRI-2 | `a30_f15_s1.png` | INVALID | INVALID | **INVALID** | — |
| TC-MOCK-1 | `cooler.jpg` | OK | OK | **OK** | — |
## กติกาเพดานและคิว G3–G6
| กติกา | จุดที่ยิง | BUG_MODE=0 | BUG_MODE=1 | ต่าง |
|---|---|---|---|---|
| G3 | ชุดด่วน 6 รายการ | HTTP 400 · 0 แถว | **HTTP 201 · 6 แถว** | **ต่าง** |
| G3 | ชุดด่วน 5 รายการ | HTTP 201 · 5 แถว | HTTP 201 · 5 แถว | — |
| G4 | ปกติ 10 + ด่วน 5 + 5 → 5 ลำดับแรก | true,true,true,true,false | true,true,true,true,false | — |
| G5 | fail2 · poison | ERROR/3 · OK/3 | ERROR/3 · OK/3 | — |
| G6 | รายการที่ 200 | HTTP 201 · 200 แถว | HTTP 201 · 200 แถว | — |
| G6 | รายการที่ 201 | HTTP 429 · Retry-After 60 · 200 แถว | **HTTP 201 · Retry-After - · 201 แถว** | **ต่าง** |
| G6 | ชุด 9 รายการขณะคิวเต็ม | HTTP 429 · Retry-After 120 | HTTP 429 · Retry-After 120 | — |
## สรุป: พบกติกาที่ให้ผลต่าง **3 กติกา** → R1 · G3 · G6
- **TC-R1-5** `a8_f6_s6.png` คาด `OK` · BUG_MODE=0 ได้ `OK` · BUG_MODE=1 ได้ `WARN`
- **G3** ชุดด่วน 6 รายการ: BUG_MODE=0 ปฏิเสธ (HTTP 400) · BUG_MODE=1 รับ (HTTP 201 · 6 แถว)
- **G6** รายการที่ 201: BUG_MODE=0 ได้ 429 + Retry-After 60 · BUG_MODE=1 รับ (HTTP 201 · 201 แถว)
## กติกาที่ยิงแล้วไม่พบความต่าง
- TC-R1-1 `a3_f3_s3.png` → `ALERT` เหมือนกันทั้งสองโหมด
- TC-R1-2 `a4_f3_s3.png` → `WARN` เหมือนกันทั้งสองโหมด
- TC-R1-3 `a5_f3_s3.png` → `WARN` เหมือนกันทั้งสองโหมด
- TC-R1-4 `a7_f6_s6.png` → `WARN` เหมือนกันทั้งสองโหมด
- TC-R1-6 `a9_f6_s6.png` → `OK` เหมือนกันทั้งสองโหมด
- TC-R2-1 `a12_f12_s0.png` → `ALERT` เหมือนกันทั้งสองโหมด
- TC-R3-1 `a12_f12_s1.png` → `WARN` เหมือนกันทั้งสองโหมด
- TC-R3-2 `a12_f12_s2.png` → `WARN` เหมือนกันทั้งสองโหมด
- TC-R3-3 `a12_f12_s3.png` → `OK` เหมือนกันทั้งสองโหมด
- TC-R3-4 `a12_f12_s4.png` → `OK` เหมือนกันทั้งสองโหมด
- TC-R4-1 `a0_f0_s0_r41.png` → `INVALID` เหมือนกันทั้งสองโหมด
- TC-R4-2 `a1_f0_s0.png` → `ALERT` เหมือนกันทั้งสองโหมด
- TC-R4-3 `a1_f1_s0.png` → `ALERT` เหมือนกันทั้งสองโหมด
- TC-R4-4 `a20_f18_s6.png` → `OK` เหมือนกันทั้งสองโหมด
- TC-R4-5 `a20_f19_s6.png` → `OK` เหมือนกันทั้งสองโหมด
- TC-R4-6 `a20_f20_s6.png` → `INVALID` เหมือนกันทั้งสองโหมด
- TC-PRI-2 `a30_f15_s1.png` → `INVALID` เหมือนกันทั้งสองโหมด
- TC-MOCK-1 `cooler.jpg` → `OK` เหมือนกันทั้งสองโหมด
- G4 ลำดับ 4 : 1 เหมือนกันทั้งสองโหมด
- G5 ลองซ้ำ 3 ครั้ง เหมือนกันทั้งสองโหมด