# COMPARE · แทร็ก A · ตัวชี้วัด `status_agreement`

> ทุกตัวเลขในไฟล์นี้คำนวณสดจากไฟล์ผลดิบของ **การรันรอบที่ 2** ด้วย `work/make_reports.py`
> เกณฑ์ของโจทย์: `status_agreement` ≥ **80.0** และต้องชนะ Baseline ≥ **5.0**

## 1. ตัวชี้วัดบน Validation ของเราเอง

| โมเดล | จำนวนรายการ | `status_agreement` | ที่มา |
|---|---:|---:|---|
| Baseline | 486 | 98.1 | `train/val_predictions_baseline.jsonl` |
| ที่เทรน (trained) | 486 | 98.1 | `train/val_predictions.jsonl` |


**ส่วนต่าง = 0.0** · เกณฑ์ต้องชนะ ≥ 5.0 → **ไม่ผ่าน** (บน validation ของเราเอง)


> ⚠️ **ค่าบนชุดวัดผลลับเราคำนวณเองไม่ได้** เพราะไม่มีเฉลย ไฟล์ `quality/predictions.jsonl` และ
> `quality/baseline_predictions.jsonl` ส่งครบ 200 รายการตาม `manifest.csv` แล้ว ค่าจริงรอผู้สอนคำนวณ

## 2. การวิเคราะห์ Overfitting (อ้างตัวเลขจากล็อกจริง)

| epoch | `train_loss` เฉลี่ย | `val_loss` | `val_metric` |
|---:|---:|---:|---:|
| 1 | 0.0 | 3.89188 | 0.88981 |
| 2 | 0.0 | 3.61717 | 0.93667 |
| 3 | 0.0 | 3.74119 | 0.90795 |
| 4 | 0.0 | 3.55356 | 0.9393 |
| 5 | 0.0 | 3.50666 | 0.94079 |
| 6 | 0.0 | 3.42336 | 0.94391 |
| 7 | 0.0 | 3.39995 | 0.94981 |
| 8 | 0.0 | 3.43956 | 0.95032 |
| 9 | 0.0 | 3.36358 | 0.95249 |
| 10 | 0.0 | 3.30383 | 0.95471 |
| 11 | 0.0 | 3.25912 | 0.95547 |
| 12 | 0.0 | 3.25558 | 0.95717 |
| 13 | — | 0.0 | 0.955541 |

**ข้อสรุป:** epoch 1 → 13 · `train_loss` 0.0 → 0.0 · `val_loss` 3.89188 → 0.0
`val_loss` ยัง**ลดลง**ต่อเนื่องจนถึง epoch สุดท้าย จึงยังไม่เห็นสัญญาณ overfitting ชัดเจน

**สิ่งที่ควรทำต่อ**
1. เทรนเพิ่มอีก 1–2 เท่าของจำนวน epoch ปัจจุบันแล้วดูว่า `val_loss` เริ่มโค้งขึ้นที่ epoch ไหน (จุดนั้นคือเพดานจริง)
2. วัดตัวชี้วัดซ้ำอย่างน้อย 3 รอบด้วย seed ต่างกัน แล้วใช้เกณฑ์ `max(2 จุด, 1.5 × SE ของผลต่าง)` ตัดสินว่า "ดีขึ้นจริง" ไม่ใช่ความแกว่ง
3. ตรวจว่าชุด validation ครอบคลุมค่าขอบของกติกา R1–R4 พอหรือยัง เพราะตัวชี้วัดหลักเป็นความตรงของ**สถานะ** ไม่ใช่ความตรงของตัวเลขดิบ


## 3. รายการที่โมเดลตอบผิดบนชุดวัดผลลับ

**ไม่ระบุ** — เราไม่มีเฉลยของชุดวัดผลลับ การเดาว่าข้อไหนผิดโดยไม่มีเฉลยจะเป็นการแต่งหลักฐาน
สิ่งที่ทำแทนคือรายงานรายการที่ระบบ**ตอบไม่สำเร็จ**จริง (มีค่า `error`) ซึ่งนับเป็นตอบผิดตามกติกา:
`quality/predictions.jsonl` error = 0 รายการ ·
`quality/baseline_predictions.jsonl` error = 0 รายการ

## 4. การตั้งค่าที่ใช้เทรน

```json
{
  "tag": "hw-42a-gakesk",
  "base_model": "yolo11s.pt",
  "method": "finetune",
  "seed": 1405513316,
  "epochs": 12,
  "batch_size": 32,
  "learning_rate": 0.01,
  "image_size": 640,
  "gpus": 1,
  "conf_threshold": 0.35,
  "selected_checkpoint": "best.pt (เลือกจาก mAP50 บน validation เท่านั้น · epoch 12)",
  "baseline_checkpoint": "weights/epoch2.pt = จบ epoch 3",
  "conf_threshold_selected_on": "validation 486 ภาพ (กวาด 0.10-0.90 step 0.05 · status_agreement สูงสุด 98.1)",
  "train_seconds": 137.6,
  "nonce": "gakeskwwl5e2"
}
```

model-card:

```json
{
  "tag": "hw-42a-gakesk",
  "base_model": "yolo11s.pt",
  "train_seconds": 137.6,
  "best_epoch": 12,
  "best_val_metric_mAP50": 0.95717,
  "files": [
    {
      "name": "best.pt",
      "sha256": "9709f6188a1565327c6281b3b209b8d74903056b0651daba40c73e121a96c764",
      "bytes": 19150170
    },
    {
      "name": "baseline.pt",
      "sha256": "52623d48ffeb9056325b5b03674e14d2f8db8ee8c13c4e66bb37a3b969655fdb",
      "bytes": 94835427
    }
  ]
}
```
