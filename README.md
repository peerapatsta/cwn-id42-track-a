# cwn-id42-track-a — แทร็ก A · ข้อ 10 CoolerCheck

| | |
|---|---|
| ผู้สอบ | พีระภัทร์ เศรษฐพรนรา · เลขผู้สอบ **42** |
| รหัสพนักงาน | **33665** |
| nonce | `gakeskwwl5e2` |
| ป้ายเครื่อง | `hw-42a-gakesk` |
| SEED | `1405513316` |
| instance ที่เช่าจริง | `67456271` · RTX 3090 ×2 · ค่าเช่า **$1.461** |

## เปิดระบบ

```bash
cd hw/app
cp .env.example .env
docker compose up -d --build
curl http://127.0.0.1:3430/api/health     # -> 200 {"status":"ok"}
```

บัญชีทดสอบ: `staff1` `staff2` `reviewer1` `admin1` — รหัสผ่าน `Hw-test-pass`

## ผลที่วัดได้จริง

| หัวข้อ | ผล |
|---|---|
| ชุดวัดผลลับ | **200/200** รายการ |
| failover | 5363 คำขอ · ล้มเหลว **0** · success_rate 1.0 |
| heartbeat | 2050 บรรทัด (branch `evidence-live`) |
| SLO ที่กำหนด | p95 latency_ms <= 1000 ms |

### loadgen

| users | n | error | p95 | ผล |
|---|---|---|---|---|
| — | — | — | — | ไม่มีข้อมูล |

## หลักฐาน

| ไฟล์ | ที่อยู่ |
|---|---|
| heartbeat (hash chain) | `evidence/live/heartbeat.jsonl` |
| วิดีโอย้อนตรวจ | `evidence/vast_backcheck.mp4` |
| บิลค่าเช่า | `evidence/vast_billing.csv` |
| ผลวัดดิบ | `results/predictions.jsonl` · `results/loadgen_raw.jsonl` · `results/failover.json` |

อ่าน `DELIVERY.md` สำหรับข้อจำกัดและสิ่งที่ยังไม่ผ่าน
