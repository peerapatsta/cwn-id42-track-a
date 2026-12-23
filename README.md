แบบทดสอบจบการศึกษา Teaching CWN

ชื่อ-นามสกุล: พีระภัทร์ เศรษฐพรนรา
รหัสพนักงาน: 33665
เลขผู้สอบ: 42
repository นี้: แทร็ก A ข้อ 10 CoolerCheck

แทร็ก A: ข้อ 10 CoolerCheck
github.com/peerapatsta/cwn-id42-track-a

แทร็ก B: ข้อ 6 StormEye
github.com/peerapatsta/cwn-id42-track-b

---

# cwn-id42-track-a — แทร็ก A ข้อ 10 CoolerCheck

| | |
|---|---|
| ผู้สอบ | พีระภัทร์ เศรษฐพรนรา · เลขผู้สอบ **42** · รหัสพนักงาน **33665** |
| nonce | `gakeskwwl5e2` |
| ป้ายเครื่อง / `STUDENT_TAG` | `hw-42a-gakesk` |
| `SEED` | `1405513316` (= `int(sha256(nonce)[:8],16)`) |
| ตัวชี้วัดหลัก · เป้า | `status_agreement` ≥ **80.0** · ชนะ baseline ≥ **5.0** |
| SLO ของการเสิร์ฟ | p95 latency_ms <= 1000 ms · error < 1% |
| asset ของ Release `hw-final` | `best.pt` · `baseline.pt` |

## เปิดระบบโหมดจำลอง (3 คำสั่ง)

```bash
cd hw/app
cp .env.example .env
docker compose up -d --build
curl http://127.0.0.1:3430/api/health     # -> 200 {"status":"ok"}
```

บัญชีทดสอบ (รหัสผ่าน `Hw-test-pass`): `staff1`(U1) · `staff2`(U2) · `reviewer1` · `admin1`

## แผนที่เอกสาร

| หมวด | ที่อยู่ |
|---|---|
| Requirement · Design | `hw/docs/` — `USER-STORIES.md` · `REQUIREMENTS.md` · `DESIGN.md` · `TEST-DATA.md` · `BUGS-SECRET.md` |
| Planning · Build | `hw/plan/` — `blocks.json` · `PLAN.md` · `REPORT.md` · `dag.png` · `gantt-plan.png` · `gantt-actual.png` · `hw/agent-team/` |
| Verification | `hw/test/` — `CHARTERS.md` · `EXPLORATION.md` · `TEST-PLAN.md` · `PLAN-REVIEW.md` · `TEST-REPORT.md` · `BUG-HUNT.md` |
| ผลจาก GPU | `hw/results/` — `train/` · `quality/` · `serving/` · `cost.md` · `deploy/E2E.md` |
| หลักฐานสด | branch `evidence-live` · `evidence/` |
| ข้อจำกัดและสิ่งที่ไม่ผ่าน | `DELIVERY.md` ← **อ่านก่อนให้คะแนน** |

> งานนี้รัน GPU **2 รอบ** · รอบที่ 1 (23 ธ.ค. 04:29–08:04 UTC) และรอบที่ 2 (23 ธ.ค. 11:12 UTC เป็นต้นไป) ที่แก้ข้อผิดพลาดของรอบแรก
> `evidence/live/heartbeat.jsonl` คือโซ่ของ **รอบที่ 2** · โซ่ของรอบที่ 1 เก็บครบทุกไบต์ที่ `evidence/live/heartbeat-run1.jsonl` และ branch `evidence-live-run1`
> รายละเอียดว่าอะไรเปลี่ยนและทำไม อยู่ใน `DELIVERY.md`
