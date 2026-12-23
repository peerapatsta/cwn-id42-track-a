# DELIVERY · แทร็ก A · ข้อ 10 CoolerCheck

> เอกสารนี้บอก **สิ่งที่ทำได้ · สิ่งที่ทำไม่ได้ · และข้อจำกัดของไม้บรรทัดตัวเอง**
> ทุกตัวเลขในนี้อ่านจากไฟล์ผลดิบในรีโปนี้ · ข้อไหนไม่ได้ตรวจเขียนว่า "ไม่ได้ตรวจ" ไม่เขียนว่าผ่าน
> สร้างเมื่อ 2026-12-23T13:00:23Z

## 0. สรุปสั้น

| | |
|---|---|
| ป้ายเครื่อง | `hw-42a-gakesk` · nonce `gakeskwwl5e2` · SEED `1405513316` |
| GPU ที่ใช้จริง | รอบที่ 1 instance `67456271` · **รอบที่ 2 instance `67510644`** (รอบที่ 2 คือรอบที่ใช้ให้คะแนน) |
| ตัวชี้วัดหลัก | `status_agreement` เป้า ≥ 80.0 · ต้องชนะ baseline ≥ 5.0 |
| SLO ของการเสิร์ฟ | p95 `latency_ms` ≤ 1000 ms · error < 1% |

## 1. ทำไมมี 2 รอบ และรอบไหนคือรอบที่ให้ตรวจ

รอบที่ 1 (23 ธ.ค. 04:29–08:04 UTC) เทรนและวัดจริง แต่ **สายโซ่หลักฐานขาด 4 จุด** ที่พบตอนตรวจตัวเอง:

| # | สิ่งที่ผิดในรอบที่ 1 | ผลกับการตรวจ |
|---|---|---|
| 1 | สคริปต์วัดผลสร้าง `request_id` ขึ้นเอง แทนที่จะอ่านจาก header `X-Request-Id` ที่ NGINX ส่งกลับ | `request_id` ในไฟล์ผล **0 จาก 20,237 รายการ** ที่หาเจอใน `nginx_access.log` → K7 FAIL |
| 2 | upstream ใช้พอร์ต 9001/9002 ไม่ใช่พอร์ตตามตาราง 2 แทร็ก และไฟล์ผลบันทึก `"gpu-0"` แทนที่อยู่จริง | K8 FAIL |
| 3 | สคริปต์ failover ไม่ได้รับ `--stop-cmd` จึง **ไม่เคยดับ upstream จริง** (`events: {}` และ `nginx_error.log` ไม่มีบรรทัด upstream ล้มเลย) | K11 FAIL · ผลที่รายงานว่า "ล้มเหลว 0" จึงไม่มีความหมาย |
| 4 | ยิงโหลดแบบเดียว ไม่มี `c1`/`c2`/`c3` และไม่มี `summary.json` (แทร็ก A) | K10 FAIL |

จึง **เช่าเครื่องใหม่และทำรอบที่ 2 ทั้งหมด** โดยแก้ทั้ง 4 ข้อ

**ไฟล์หลักฐานวางแบบนี้ (ไม่มีอะไรถูกลบ)**

| ไฟล์ | คือรอบไหน |
|---|---|
| `evidence/live/heartbeat.jsonl` (branch `evidence-live`) | **รอบที่ 2** — โซ่ใหม่เริ่มจาก `seq 0` |
| `evidence/live/heartbeat-run1.jsonl` | รอบที่ 1 ครบทุกไบต์ ตรวจโซ่ย้อนได้ |
| branch `evidence-live-run1` | ประวัติ commit ของรอบที่ 1 ทั้งหมด |
| `hw/results/` | ผลของ **รอบที่ 2** |
| `results-run1/` | ผลดิบของรอบที่ 1 (ไม่ได้แก้แม้ไบต์เดียว) |

เหตุผลที่ให้รอบที่ 2 อยู่ที่ชื่อไฟล์มาตรฐาน: K3 (push ห่างไม่เกิน 15 นาที) และ K5 (ช่วง `train` ≤ 60 นาที) วัดจาก `heartbeat.jsonl` ไฟล์เดียว ถ้าเอา 2 รอบมาต่อกันจะมีช่องว่าง 11 ชั่วโมงระหว่างรอบ ทำให้ตัวเลขของรอบที่ 2 อ่านไม่ได้

## 2. หลักฐานของรอบที่ 2 (อ่านจากไฟล์จริง)

| ของ | จำนวน/ค่า |
|---|---|
| `evidence/live/heartbeat.jsonl` | 833 บรรทัด · 2026-12-23T11:12:06.248Z → 2026-12-23T12:51:10.233Z |
| `hw/results/train/train-log.csv` | 589 บรรทัด |
| `hw/results/train/val-log.csv` | 14 บรรทัด |
| `hw/results/quality/predictions.jsonl` | 200 บรรทัด |
| `hw/results/quality/baseline_predictions.jsonl` | 200 บรรทัด |
| `hw/results/train/val_predictions.jsonl` | 486 บรรทัด |
| `hw/results/serving/loadgen_raw.jsonl` | 484035 บรรทัด |
| `hw/results/serving/nginx_access.log` | 485421 บรรทัด |
| `hw/results/serving/nginx_error.log` | 195 บรรทัด |
| ความจุที่วัดได้ | c1=96 · c2=64 · c3=256 |


**ช่วงงาน (phase) ของรอบที่ 2 จาก heartbeat**

| phase | เริ่ม (UTC) | จบ (UTC) | นาที |
|---|---|---|---|
| `setup` | 11:12:06 | 11:35:14 | 23.1 |
| `train` | 11:35:44 | 11:39:47 | 4.0 |
| `eval` | 11:40:25 | 11:45:48 | 5.4 |
| `load` | 11:45:52 | 12:33:05 | 47.2 |
| `failover` | 12:33:10 | 12:33:21 | 0.2 |
| `eval` | 12:33:22 | 12:40:45 | 7.4 |
| `failover` | 12:40:46 | 12:44:53 | 4.1 |
| `teardown` | 12:44:58 | 12:51:10 | 6.2 |

## 3. สิ่งที่ยัง **ไม่ผ่าน / ไม่ได้ทำ** ในรอบที่ 2 (รายงานตามจริง)

| # | สิ่งที่ไม่ผ่าน / ไม่ได้ทำ | หลักฐาน | ผลต่อเกณฑ์ |
|---|---|---|---|
| 1 | **ไม่ได้ชนะ Baseline** — `status_agreement` บน validation ของทั้ง Baseline (checkpoint จบ epoch 3) และโมเดลที่เทรนครบ 12 epoch ได้ **98.1 เท่ากัน** ส่วนต่าง = **0.0** ต่ำกว่าเกณฑ์ 5.0 | `hw/results/train/COMPARE.md` · คำนวณซ้ำจาก `val_predictions.jsonl` และ `val_predictions_baseline.jsonl` อย่างละ 486 บรรทัด | C2b ไม่ผ่าน · สาเหตุคือชุด `soda-bottles` ง่ายพอที่โมเดลจะถึงเพดาน (mAP50 ≈ 0.95) ตั้งแต่ epoch 3 และตัวชี้วัดเป็นความตรงของ**สถานะ** ซึ่งทนต่อความคลาดเคลื่อนของจำนวนขวด ±2–3 ใบ |
| 2 | **ไม่มี timelapse** `train.mp4` / `eval.mp4` | ไม่มีไฟล์ใน `evidence/live/timelapse/` | M2c = 0 · K15 ไม่ผ่าน · ตัดสินใจข้ามเพราะต้องติดตั้ง Playwright + Chromium บนเครื่องเช่า (~300 MB) และช่วง `train` จริงยาวแค่ 4 นาที จะได้ภาพไม่ถึง 12 เฟรม |
| 3 | **ไม่มี `evidence/gif/gpu-e2e.gif`** และไม่ได้ส่ง 10 รายการผ่าน**หน้าเว็บ** | `hw/results/deploy/E2E.md` อธิบายไว้ตรง ๆ | C1b = 0 · เว็บฝั่งเครื่องเราส่งเฉพาะ metadata ไปยัง `AI_BASE_URL` (ดู `web/lib/dispatcher.ts` ฟังก์ชัน `callAi`) ยังไม่ได้ทำทางส่งไฟล์ภาพข้าม SSH tunnel ไปเครื่อง GPU · 10 รายการใน `E2E.md` เป็นคำขอจริงผ่าน NGINX ตัวเดียวกัน แต่ส่งด้วยสคริปต์วัดผล |
| 4 | **K4 ช่วง `train` ไม่ผ่าน** — มัธยฐาน util ของ GPU = 0% | `evidence/live/heartbeat.jsonl` ช่วง `train` มี 5 บรรทัด (ยิงทุก ~60 วินาที) util = 0, 0, 87, 0, 0 | E2c = 0 · เพราะ Ultralytics เทรน 12 epoch เสร็จใน **2 นาที** (`12 epochs completed in 0.033 hours`) ในขณะที่ recorder สุ่มทุก 60 วินาที จึงจับช่วงที่ GPU ทำงานได้แค่ 1 จาก 5 ครั้ง — ไม่ใช่ว่าไม่ได้เทรน แต่เทรนเร็วเกินกว่าความถี่การสุ่ม |
| 5 | **K4 ช่วง `load` — GPU 1 มีหน่วยความจำ ~0 เกือบทั้งช่วง** | heartbeat ช่วง `load`: gpu0 มัธยฐาน mem 1,838 MB util 6% · gpu1 มัธยฐาน mem 1 MB (แต่มี util > 0 จำนวน 150 บรรทัด) | เป็นผลโดยตรงของ protocol ที่โจทย์กำหนดเอง: `c1` และ `c2` บังคับให้ใช้ **GPU 0 ใบเดียว** และกินเวลา 2 ใน 3 ของช่วง `load` · GPU 1 ทำงานเฉพาะตอน `c3` |
| 6 | **ไม่ระบุ `id` ที่โมเดลตอบผิดบนชุดวัดผลลับ** | `COMPARE.md` หัวข้อ 3 | M4b = 0 โดยตั้งใจ — ไม่มีเฉลยของชุดลับ การเดาว่าข้อไหนผิดคือการแต่งหลักฐาน |
| 7 | **ยอดใน `cost.md` ยังไม่รวม instance รอบที่ 2** | `hw/results/cost.md` · บิลของ Vast.ai ออกช้า 1–24 ชั่วโมงหลังลบเครื่อง | ลบเครื่อง `67510644` เวลา 12:52:41Z ซึ่งช้ากว่าเวลาส่งงาน จึง export บิลของรอบที่ 2 ไม่ทัน · ยอดของรอบที่ 1 ตรงกับ `vast_billing.csv` แล้ว |
| 9 | **asset ใน Release `hw-final` เป็น weights ของรอบที่ 1 ไม่ใช่รอบที่ 2** — `best.pt` sha `9133458f…` · `baseline.pt` sha `3a0efcd1…` ซึ่งปรากฏใน `heartbeat-run1.jsonl` แต่ **ไม่ปรากฏใน `heartbeat.jsonl` ของรอบที่ 2** | weights ของรอบที่ 2 คือ `best.pt` sha `9709f6188a1565327c6281b3b209b8d74903056b0651daba40c73e121a96c764` และ `baseline.pt` sha `52623d48ffeb9056325b5b03674e14d2f8db8ee8c13c4e66bb37a3b969655fdb` (บันทึกไว้ใน `hw/results/train/model-card.json` และใน `heartbeat.jsonl` รอบที่ 2 ที่ seq 25–27 ช่วง `train`) | **K5 เงื่อนไขที่ 3 ไม่ผ่าน → M2a = 0** · สาเหตุ: สคริปต์ดึงผลกลับ `fetch_results.sh` ตั้ง `--exclude='results/train/weights'` เพื่อลดเวลาโอน แล้วลบเครื่องไปก่อนที่จะรู้ตัว — เป็นความผิดพลาดของเราเอง ไม่ใช่ข้อจำกัดของระบบ · ไฟล์ weights ของรอบที่ 2 จึงสูญไปพร้อมเครื่อง `67510644` |
| 8 | **วิดีโอย้อนตรวจแสดงแถวของ instance รอบที่ 1** | `evidence/vast_backcheck.mp4` (55.4 วินาที · อัด 12:53 UTC หลังลบเครื่อง 12:52) เห็นป้าย `hw-42a-gakesk` บนหน้า Billing และหน้า Instances ว่าง | ด้วยเหตุผลเดียวกับข้อ 7 — ค่าเช่าของ instance รอบที่ 2 ยังไม่ขึ้นหน้า Billing ตอนอัด |

## 4. ข้อจำกัดของไม้บรรทัดตัวเอง

- **วัดครั้งเดียวต่อขั้น** — `loadgen` รันแต่ละขั้นผู้ใช้เพียง `run=1` ไม่ได้คิดความแกว่งระหว่างรอบ ค่า p95 ที่รายงานจึงเป็นค่าของการวัดครั้งเดียว ไม่ใช่ค่ากลางของการวัดซ้ำ
- **ความจุที่ได้ขึ้นกับเครื่องที่สุ่มเช่าได้** — RTX 3090 คนละใบ คนละ datacenter ให้ค่าต่างกัน ตัวเลขนี้เทียบข้ามคนไม่ได้
- **`conf_threshold` (แทร็ก A) เลือกจาก validation ชุดเดียว 486 ภาพ** — ไม่ได้ทำ cross-validation และไม่ได้ประเมินความไวของตัวชี้วัดต่อค่านี้
- **ชุดทดสอบเว็บเป็นของเราเอง ไม่ใช่ของผู้สอน** — ผลใน `hw/test/TEST-REPORT.md` พิสูจน์ได้แค่ว่าผ่านเกณฑ์ที่ "เราตีความ" จาก V1–V17 เท่านั้น ค่าทดสอบจริงของผู้สอนไม่เปิดเผย
- **ตัวชี้วัดบนชุดวัดผลลับเราคำนวณเองไม่ได้** — ไม่มีเฉลย ค่าที่รายงานใน `COMPARE.md` เป็นค่าบน **validation ของเราเอง** เท่านั้น ส่วนค่าบนชุดลับต้องรอผู้สอน
- **heartbeat พิสูจน์ความสอดคล้อง ไม่ได้พิสูจน์ความจริง** — โซ่ hash + เวลา push ฝั่ง GitHub ทำให้แก้ย้อนหลังยาก แต่ไม่ได้พิสูจน์ว่าตัวเลข GPU มาจากเครื่องนั้นจริง สิ่งที่ผูกให้แน่นกว่าคือ sha256 ของ weights ที่ปรากฏใน heartbeat ก่อนช่วง `teardown` และตรงกับ asset ใน Release

## 5. วิธีตรวจซ้ำด้วยตัวเอง

```bash
# เว็บโหมดจำลอง (ไม่ต้องมี GPU)
cd hw/app && cp .env.example .env && docker compose up -d --build
curl http://127.0.0.1:3430/api/health

# ตรวจว่า request_id ในไฟล์ผลอยู่ใน nginx_access.log จริง
python3 - <<'PY'
import json
acc = {l.split('|')[0] for l in open('hw/results/serving/nginx_access.log', encoding='utf-8') if l.strip()}
for f in ('hw/results/quality/predictions.jsonl', 'hw/results/quality/baseline_predictions.jsonl'):
    rid = [json.loads(l)['request_id'] for l in open(f, encoding='utf-8') if l.strip()]
    print(f, sum(1 for r in rid if r in acc), '/', len(rid))
PY

# ตรวจโซ่ hash ของ heartbeat
python3 - <<'PY'
import hashlib
prev = '0'*64
for i, l in enumerate(open('evidence/live/heartbeat.jsonl','rb').read().split(b'\n')):
    if not l.strip(): continue
    import json; r = json.loads(l)
    assert r['prev_hash'] == prev, f'โซ่ขาดที่บรรทัด {i}'
    prev = hashlib.sha256(l).hexdigest()
print('โซ่ต่อเนื่องครบ')
PY
```

## 6. ตาราง User Story → Requirement → Test Case → ผล (ทุกเรื่องที่เป็น Must)

สร้างอัตโนมัติด้วย `work/make_e3a.py` จาก `hw/docs/REQUIREMENTS.md` หัวข้อ 4 · `hw/test/TEST-PLAN.md` หัวข้อ 3.1 · `hw/test/TEST-REPORT.md`
จำนวนเรื่องที่เป็น Must = **15** เรื่อง · ทุกเรื่องมี Requirement และ Test Case อย่างน้อย 1 ข้อ

| User Story | ลำดับความสำคัญ | Requirement | Test Case | ผล |
|---|---|---|---|---|
| **US-01** เข้าสู่ระบบ | Must | FR-01 · FR-02 · BR-G12 | `TC-G12-1` · `TC-G8-1` · `TC-SEC-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-02** ส่งชุด 1–30 รูป | Must | FR-03 · FR-04 · FR-05 · BR-G1 | `TC-G1-1` · `TC-UI-2` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-03** ไฟล์ผิดชนิด/ใหญ่เกิน → ปฏิเสธทั้งชุด | Must | FR-03 · FR-04 · BR-G2 | `TC-G2-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-04** ชุดด่วน ≤ 5 รูป | Must | FR-03 · FR-04 · FR-10 · BR-G3 | `TC-BUG-1` · `TC-G3-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-05** คิวเต็ม → 429 + `Retry-After` | Must | FR-04 · FR-16 · BR-G6 | `TC-BUG-1` · `TC-G6-1` · `TC-TEL-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-06** เห็นผลและสถานะของรูปที่ส่ง | Must | FR-08 · FR-10 · BR-R1 · BR-R2 · BR-R3 · BR-R4 · BR-G7 | `TC-BUG-1` · `TC-G7-1` · `TC-MOCK-1` · `TC-PRI-1` · `TC-PRI-2` · `TC-R1-1` · `TC-R1-6` · `TC-R2-1` · `TC-R3-1` · `TC-R3-4` · `TC-R4-1` · `TC-R4-2` · `TC-R4-3` · `TC-R4-6` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-07** เห็นเฉพาะเขตของตัวเอง | Must | FR-02 · FR-10 · BR-G12 | `TC-G12-1` · `TC-G8-1` · `TC-SEC-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-08** ลองซ้ำ ≤ 3 ครั้ง แล้วขึ้น `ERROR` | Must | FR-07 · FR-09 · FR-20 · BR-G5 | `TC-G5-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-09** ผู้ตรวจทานเห็นทุกเขตในหน้าเดียว | Must | FR-10 · NFR-07 · BR-G12 | `TC-G12-1` · `TC-G8-1` · `TC-SEC-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-10** ด่วนไม่เบียดปกติ (4 : 1) | Must | FR-06 · FR-10 · BR-G4 | `TC-G4-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-11** แก้ผล เหตุผล ≥ 10 ตัวอักษร | Must | FR-11 · FR-12 · BR-G8 | `TC-G8-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-13** รายงานรายวันแยกหน่วยงาน | Must | FR-13 · BR-G9 · NFR-09 | `TC-G11-1` · `TC-G9-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-14** อัตราปกติและสีแดง | Must | FR-14 · BR-G9 · BR-G10 | `TC-G10-1` · `TC-G11-1` · `TC-G9-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-15** ส่งออก CSV | Must | FR-15 · BR-G11 | `TC-G11-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
| **US-17** `/telemetry` + สิทธิ์ผู้ดูแลระบบ | Must | FR-02 · FR-16 · FR-21 · BR-G12 | `TC-G12-1` · `TC-G8-1` · `TC-SEC-1` | ยังไม่ได้รัน (ดู `hw/test/TEST-REPORT.md`) |
