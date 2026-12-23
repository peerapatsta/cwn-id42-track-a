# E2E · แทร็ก A · 10 รายการผ่านระบบเสิร์ฟจริงบน GPU (รอบที่ 2)

> **วิธีส่ง:** 10 รายการแรกตามลำดับ `ORDER` ของชุดวัดผลลับ ส่งด้วยสคริปต์วัดผล
> (`gpu2/common/evalrun.py`) ไปที่ `http://127.0.0.1:8080` บนเครื่องที่เช่า ซึ่งเป็น NGINX
> `least_conn` ตัวเดียวกับที่ใช้วัดทั้งหมด · `request_id` และ `x_upstream` **อ่านจาก response header
> `X-Request-Id` / `X-Upstream` ที่ NGINX ส่งกลับ ไม่ได้สร้างเอง**
>
> ตรงไปตรงมา: รายการชุดนี้ **ไม่ได้ส่งผ่านหน้าเว็บ** เพราะเว็บฝั่งเครื่องเราส่งเฉพาะ metadata
> (ดู `web/lib/dispatcher.ts` ฟังก์ชัน `callAi`) ยังไม่ได้ทำทางส่งไฟล์ภาพจริงไปเครื่อง GPU
> จึงไม่มี `evidence/gif/gpu-e2e.gif` ของฉากหน้าเว็บ — บันทึกไว้ใน `DELIVERY.md` แล้ว

| # | id | request_id | x_upstream | กลุ่ม | HTTP | อยู่ใน `nginx_access.log` | `$msec` | answer |
|---:|---|---|---|---|---:|---|---|---|
| 1 | `7f8624bf` | `505c31fa1a926293bf9d667de0df79ec` | `127.0.0.1:8202` | GPU 1 | 200 | พบ | 1798026124.204 | {"cola": 5, "fanta": 4, "sprite": 5} |
| 2 | `3d86c5cf` | `384a40881e9f120cf324204f178469d9` | `127.0.0.1:8103` | GPU 0 | 200 | พบ | 1798026122.998 | {"cola": 3, "fanta": 4, "sprite": 4} |
| 3 | `9996e040` | `ba0dc2a3e42ae5e4678ac5acc7644dbb` | `127.0.0.1:8201` | GPU 1 | 200 | พบ | 1798026124.217 | {"cola": 3, "fanta": 5, "sprite": 5} |
| 4 | `e4b4be9a` | `e8cf748041e693843daa0d5eaa809b0c` | `127.0.0.1:8104` | GPU 0 | 200 | พบ | 1798026123.080 | {"cola": 3, "fanta": 3, "sprite": 3} |
| 5 | `6f1180cd` | `c86b644bab4fca8e359b754f3a658a1e` | `127.0.0.1:8203` | GPU 1 | 200 | พบ | 1798026126.922 | {"cola": 4, "fanta": 4, "sprite": 3} |
| 6 | `d75b41f3` | `7929a3e19cf4b26a42aa30c9c2c46cfc` | `127.0.0.1:8204` | GPU 1 | 200 | พบ | 1798026126.959 | {"cola": 4, "fanta": 4, "sprite": 4} |
| 7 | `fa3d1f32` | `b70abf5ccc7087f48ed130bcdce32e92` | `127.0.0.1:8202` | GPU 1 | 200 | พบ | 1798026124.296 | {"cola": 3, "fanta": 3, "sprite": 3} |
| 8 | `e265af68` | `afbc26dd277e96a1a8499c4ca42e7b2e` | `127.0.0.1:8101` | GPU 0 | 200 | พบ | 1798026125.329 | {"cola": 3, "fanta": 4, "sprite": 4} |
| 9 | `e4feceb6` | `6dbbdfe729ff2fb44e2b3aea177e64b9` | `127.0.0.1:8102` | GPU 0 | 200 | พบ | 1798026125.381 | {"cola": 5, "fanta": 4, "sprite": 5} |
| 10 | `bc2f3c09` | `f5c0869128aaf1fae28a398e93025de8` | `127.0.0.1:8104` | GPU 0 | 200 | พบ | 1798026125.390 | {"cola": 3, "fanta": 2, "sprite": 2} |

## สรุปการตรวจซ้ำ

| | |
|---|---|
| จำนวนรายการ | 10 |
| `request_id` ที่หาไม่เจอใน `nginx_access.log` | **0** |
| จาก upstream กลุ่ม GPU 0 | 5 |
| จาก upstream กลุ่ม GPU 1 | 5 |
| ครบทั้ง 2 กลุ่ม GPU | ใช่ |
| ป้ายเครื่องในล็อก | `hw-42a-gakesk` (ช่องสุดท้ายของทุกบรรทัดใน `nginx_access.log`) |

คำสั่งตรวจซ้ำเอง:

```bash
python3 - <<'PY'
import json
acc = {l.split('|')[0] for l in open('hw/results/serving/nginx_access.log', encoding='utf-8') if l.strip()}
rows = [json.loads(l) for l in open('hw/results/quality/predictions.jsonl', encoding='utf-8') if l.strip()]
print('พบใน access log', sum(1 for r in rows if r['request_id'] in acc), '/', len(rows))
PY
```
