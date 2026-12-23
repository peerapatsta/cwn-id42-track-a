# DATA-CARD · แทร็ก A ข้อ 10 CoolerCheck

- tag: `hw-42a-gakesk` · seed: `1405513316` · nonce: `gakeskwwl5e2`
- Dataset: `soda-bottles` รุ่น 4 (Roboflow 100) · CC BY 4.0 · รูปแบบ YOLO
- ชื่อคลาสใน `data.yaml`: {"0": "coca-cola", "1": "fanta", "2": "sprite"} (ยึดชื่อคลาส ไม่ยึดเลข)
- ใช้ Training Set ทั้งหมดเป็น train และ Validation Set ทั้งหมดเป็น validation
- **ไม่แตะ Test Set (216 ภาพ)** ทั้งในการเทรน เลือก checkpoint และเลือก `conf_threshold`

| split | ภาพ | กรอบ cola | fanta | sprite | OK | WARN | ALERT | INVALID |
|---|---|---|---|---|---|---|---|---|
| train | 1547 | 14556 | 13535 | 14665 | 1253 | 191 | 103 | 0 |
| val | 486 | 3144 | 2993 | 3207 | 217 | 120 | 149 | 0 |

สถานะคิดจากเฉลยด้วยกติกา R1–R4 + G7 ของข้อ 10

`split.json` เก็บ sha256 ของ **ไฟล์ภาพจริง** ทุกใบ (K6 ใช้ค่านี้เทียบกับชุดวัดผลลับ)
