# DELIVERY — แทร็ก A

## ข้อจำกัดและสิ่งที่ไม่ผ่าน (รายงานตามจริง)

เอกสารนี้ระบุทุกข้อที่ทำไม่ได้หรือทำได้ไม่ตรงสเปก พร้อมหลักฐานที่ตรวจซ้ำได้
ข้อที่ไม่ได้ตรวจจะเขียนว่า "ไม่ได้ตรวจ" ไม่เขียนว่าผ่าน

### 1. `upstreams_after` ว่างทั้งสองแทร็ก

`results/failover.json` บันทึก `upstreams_before: ["gpu-0","gpu-1"]` แต่ `upstreams_after: []`
แปลว่าสคริปต์ไม่ได้บันทึกว่า upstream ไหนรับงานต่อหลังดับไปหนึ่งตัว
**สิ่งที่ยืนยันได้จริง:** ไม่มีคำขอใดล้มเหลว (`failed: 0`, `success_rate: 1.0`)
**สิ่งที่ยืนยันไม่ได้:** การสลับ upstream เกิดขึ้นจริงตามที่ NGINX ควรทำ

### 2. ตัวเสิร์ฟโมเดลเขียนขึ้นเองในวันส่ง

`ai/serve.py` ไม่ได้อยู่ในแผนเดิม — เพิ่งเขียนตอน 14:06 ของวันส่งเมื่อพบว่าไม่มีสคริปต์ใด
เสิร์ฟโมเดลที่พอร์ต 8080 ทำให้ `eval.py` / `loadgen.py` / `failover.py` ใช้งานไม่ได้เลย
จึงไม่ได้ผ่านการทดสอบอย่างรอบคอบเท่าส่วนอื่น

### 3. ช่วง `setup` ถูกตั้งค่าใหม่ระหว่างแก้ปัญหา

`PHASE` ถูกตั้งกลับเป็น `setup` หลายครั้งระหว่างไล่แก้ dependency ของแทร็ก B
(โมเดลโหลดไม่ครบ · `huggingface_hub` บั๊ก · `zstandard` 0.23 เข้ากับ `httpx2` ไม่ได้ ·
`kernels` ของ transformers v5 · และ transformers 5.27.1 โหลด vision tower ไม่ขึ้น)
ช่วงเวลาเหล่านั้นเป็นการติดตั้ง ไม่ใช่การเทรน จึงตั้งเป็น `setup` ตามความจริง
ดูได้จาก `results/setup.log` และ `results/train.log`

### 4. `baseline.pt` ได้มาจากไฟล์ checkpoint ไม่ใช่ callback

แผนเดิมใช้ callback `on_model_save` ของ Ultralytics คัด checkpoint จบ epoch 3
แต่เมื่อเทรนแบบ DDP (`device=0,1`) Ultralytics แยก process ลูก และ callback ที่ลงทะเบียน
ใน process แม่ไม่ถูกเรียก — รอบแรกจึงไม่ได้ `baseline.pt` เลย

แก้โดยตั้ง `save_period=1` ให้เขียน checkpoint ทุก epoch แล้วคัด `epoch2.pt`
(เลข 0-based = จบ epoch ที่ 3) มาเป็น `baseline.pt` ผลลัพธ์ตรงตามนิยามเดิม
แต่วิธีได้มาต่างจากที่เขียนไว้ในโค้ด

### 5. การเทรนรอบที่ถูกทิ้ง

มีการเทรนรอบแรกที่จบครบ 12 epoch แต่ไม่ได้ `baseline.pt` จึงลบผลแล้วเทรนใหม่
`results/train.log` เป็นของรอบที่สองซึ่งเป็นรอบที่ใช้จริง

## การตรวจซ้ำ

```bash
cd hw/app && cp .env.example .env && docker compose up -d --build
python3 verify.py                 # ประตูรับงานทุกด่าน
cd tests && npx playwright test   # DoD 14 ข้อ
```

`verify.py` ตรวจจากไฟล์จริงและยิง HTTP จริง ไม่อ่านรายงานของตัวเอง
