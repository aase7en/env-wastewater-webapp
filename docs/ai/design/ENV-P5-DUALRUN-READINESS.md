# ENV-P5 — โปรโตคอล Dual-Run และ SQL คิวรีตรวจ Parity ประจำวัน

สถานะ: **READINESS DELIVERABLE** — เอกสารเตรียมความพร้อมสำหรับเจ้าของ
ไม่ใช่การเริ่ม dual-run (การเริ่ม = สัญญาณจากเจ้าของเท่านั้น)
วันที่เตรียม: 30 พฤศจิกายน 2569 (2026-11-30)

---

## 1. ภาพรวม

เอกสารนี้คือ **ชุดเครื่องมือพร้อมใช้** สำหรับช่วง dual-run (P5.1) ตามแผน
`docs/ai/APPSHEET-PARITY-PLAN.md` §6 Phase 5:

- โปรโตคอลการบันทึกคู่ขนาน ≥14 วัน
- **SQL สำเร็จรูป** ที่เจ้าของรันทุกวันเพื่อตรวจ parity (จำนวนแถว/วัน + วันที่)
- วิธีสุ่มตรวจรายการ ≥98%
- ตารางบันทึกผล 14 วัน

**เงื่อนไขการใช้:** เจ้าของเริ่มบันทึกข้อมูลคู่ขนานทั้ง AppSheet และ ENV
ทุกวัน (ทั้งสองระบบพร้อมใช้คู่ขนานแล้วตั้งแต่ v1.4.1)

**หมายเหตุ:** ในช่วง dual-run แถว "ใหม่" ที่เจ้าของบันทึกจะปนกับแถว backfill
(ข้อมูลประวัติศาสตร์ที่ย้ายมาแล้ว) — ให้เทียบเฉพาะ **วันที่ในช่วง dual-run**
(ตั้งแต่วันที่เริ่ม ไม่ใช่ทั้งประวัติ)

---

## 2. โปรโตคอล Dual-Run

### 2.1 ขั้นตอนประจำวัน (5-10 นาที)

| ขั้น | สิ่งที่ทำ | เวลาโดยประมาณ |
|---|---|---|
| 1 | บันทึกข้อมูลประจำวันใน **AppSheet** (ตามปกติ) | ตาม routine เดิม |
| 2 | บันทึกข้อมูลเดียวกันใน **ENV** (https://aase7en.github.io/env-wastewater-webapp) | ~2-3 นาทีเพิ่ม |
| 3 | รัน SQL ตรวจ parity (ด้านล่าง) | ~1 นาที |
| 4 | เทียบจำนวนแถว/วันที่ กับ AppSheet | ~1 นาที |
| 5 | สุ่มตรวจ 1-2 รายการ (≥98% ช่องตรง) | ~2 นาที |

### 2.2 เกณฑ์ผ่าน (DoD ตามแผน §6 P5.1)

- (1) จำนวนบันทึก/วันของ ENV = AppSheet **ทุกวัน** ในช่วง dual-run
- (2) สุ่มตรวจรายวัน ≥98% ตรง (ทุกช่องที่ ENV ครอบ)
- (3) หากไม่ผ่านวันใด → บันทึกสาเหตุ + แก้ไข + นับวันใหม่

### 2.3 ระยะเวลา

- **ขั้นต่ำ 14 วันติดต่อกัน** (นับเฉพาะวันที่ผ่านเกณฑ์)
- หากมีวันที่ไม่ผ่าน → รีสตาร์ทนับ 14 วันใหม่จากวันที่แก้ไขสำเร็จ

---

## 3. SQL คิวรีตรวจ Parity ประจำวัน

> แทนที่ `:start_date` ด้วยวันที่เริ่ม dual-run จริง (เช่น `DATE '2026-12-01'`)

### คิวรีที่ 1 — สรุปจำนวนแถว/วัน (ตารางหลักที่เกี่ยวกับการบันทึกประจำวัน)

```sql
-- ENV daily row counts (dual-run parity check)
-- รันใน Supabase Dashboard > SQL Editor
WITH start AS (SELECT DATE '2026-12-01' AS dual_run_start)  -- ← แก้เป็นวันที่เริ่มจริง
SELECT 'wastewater.reading' AS ตาราง,
       r.reading_date::date AS วันที่,
       COUNT(*) AS จำนวนแถว
FROM wastewater.reading r, start s
WHERE r.reading_date >= s.dual_run_start
  AND r.reading_date <= CURRENT_DATE
GROUP BY r.reading_date::date

UNION ALL

SELECT 'water_supply.daily_check',
       dc.check_date::date,
       COUNT(*)
FROM water_supply.daily_check dc, start s
WHERE dc.check_date >= s.dual_run_start
  AND dc.check_date <= CURRENT_DATE
GROUP BY dc.check_date::date

UNION ALL

SELECT 'building.inspection_round',
       ir.round_date::date,
       COUNT(*)
FROM building.inspection_round ir, start s
WHERE ir.round_date >= s.dual_run_start
  AND ir.round_date <= CURRENT_DATE
GROUP BY ir.round_date::date

ORDER BY วันที่ DESC, ตาราง;
```

### คิวรีที่ 2 — ตรวจวันที่ขาด (missing dates ในช่วง dual-run)

```sql
-- Missing dates in the dual-run window (should return 0 rows)
-- แก้ '2026-12-01' เป็นวันที่เริ่ม dual-run จริง
WITH date_series AS (
    SELECT (DATE '2026-12-01' + (n || ' days')::interval)::date AS d
    FROM generate_series(0,
        (CURRENT_DATE - DATE '2026-12-01')) AS n
)
SELECT d AS วันที่ที่ขาด
FROM date_series
WHERE NOT EXISTS (
    SELECT 1 FROM wastewater.reading r
    WHERE r.reading_date::date = d
)
ORDER BY d DESC;
```

### คิวรีที่ 3 — สุ่มตรวจรายการ (spot-check วันล่าสุด — ข้อมูลคุณภาพน้ำ)

```sql
-- Spot-check: latest wastewater reading
-- เทียบกับ AppSheet ทุกช่องที่ ENV ครอบ
SELECT r.id,
       r.reading_date,
       r.ph,
       r.tds_aeration,
       r.do_aeration,
       r.do_sedimentation,
       r.do_before_discharge,
       r.temp_aeration,
       r.sv30,
       r.free_chlorine,
       r.chlorine_used,
       r.chlorine_mix_ratio,
       r.pump1_meter,
       r.pump2_meter,
       r.water_used_total,
       r.wastewater_in,
       r.wastewater_discharged,
       r.excess_sludge_removed,
       r.note
FROM wastewater.reading r
WHERE r.reading_date = (SELECT MAX(reading_date) FROM wastewater.reading)
ORDER BY r.created_at DESC
LIMIT 1;
```

**เทียบกับ AppSheet (ชื่อช่อง → คอลัมน์ ENV):**

| AppSheet | ENV column | หมายเหตุ |
|---|---|---|
| pH | `ph` | |
| TDS บ่อเติมอากาศ | `tds_aeration` | |
| DO บ่อเติมอากาศ | `do_aeration` | |
| DO บ่อตกตะกอน | `do_sedimentation` | |
| DO ก่อนระบาย | `do_before_discharge` | |
| อุณหภูมิบ่อเติมอากาศ | `temp_aeration` | |
| SV30 | `sv30` | |
| Free Chlorine | `free_chlorine` | |
| คลอรีนน้ำที่ใช้จริง | `chlorine_used` | |
| อัตราส่วนผสม | `chlorine_mix_ratio` | |
| มิเตอร์สูบ 1 | `pump1_meter` | |
| มิเตอร์สูบ 2 | `pump2_meter` | |
| น้ำใช้รวม | `water_used_total` | |
| น้ำเสียเข้า | `wastewater_in` | |
| การระบายน้ำทิ้ง | `wastewater_discharged` | boolean |
| ตะกอนส่วนเกิน | `excess_sludge_removed` | |
| หมายเหตุ | `note` | |

### คิวรีที่ 4 — สุ่มตรวจน้ำประปา (วันล่าสุด)

```sql
-- Spot-check: latest water_supply entry
SELECT dc.check_date,
       dc.activity,
       dc.hour_meter,
       dc.water_in,
       dc.chlorine_usage,
       dc.ph,
       dc.tds,
       dc.free_chlorine_residual
FROM water_supply.daily_check dc
WHERE dc.check_date = (SELECT MAX(check_date) FROM water_supply.daily_check)
ORDER BY dc.created_at DESC
LIMIT 1;
```

### คิวรีที่ 5 — สรุปสถานะ dual-run (ช่วง 14 วันล่าสุดจากวันนี้)

```sql
-- Dual-run summary (last 14 days from today)
-- แก้ '2026-12-01' เป็นวันที่เริ่ม dual-run จริง
SELECT
    (SELECT COUNT(DISTINCT r.reading_date::date)
     FROM wastewater.reading r
     WHERE r.reading_date >= DATE '2026-12-01'
       AND r.reading_date <= CURRENT_DATE) AS วันที่มีข้อมูลคุณภาพน้ำ,

    (SELECT COUNT(DISTINCT dc.check_date::date)
     FROM water_supply.daily_check dc
     WHERE dc.check_date >= DATE '2026-12-01'
       AND dc.check_date <= CURRENT_DATE) AS วันที่มีข้อมูลน้ำประปา,

    (SELECT COUNT(*)
     FROM wastewater.reading r
     WHERE r.reading_date >= DATE '2026-12-01'
       AND r.reading_date <= CURRENT_DATE) AS แถวคุณภาพน้ำ_ช่วงdualrun,

    (SELECT COUNT(*)
     FROM water_supply.daily_check dc
     WHERE dc.check_date >= DATE '2026-12-01'
       AND dc.check_date <= CURRENT_DATE) AS แถวน้ำประปา_ช่วงdualrun;
```

---

## 4. วิธีเทียบกับ AppSheet

### 4.1 นับแถวใน AppSheet

1. เปิด AppSheet > ตารางเป้าหมาย (เช่น ข้อมูลคุณภาพน้ำ)
2. ใช้ฟีเจอร์ **Filter/Group by วันที่** (ถ้ามี)
3. ดูจำนวนแถวของวันนั้น
4. เทียบกับ ENV (จากคิวรีที่ 1 — **เฉพาะวันที่ในช่วง dual-run**)

### 4.2 สุ่มตรวจ (Spot-Check)

1. จากคิวรีที่ 3/4 เลือกรายการล่าสุด
2. เปิด AppSheet > หารายการวันเดียวกัน
3. เทียบค่าทุกช่องที่ ENV รองรับ (ดูตาราง mapping ในคิวรีที่ 3)
4. นับ: ช่องที่ตรง / ช่องรวม ≥ 98%?

---

## 5. ตารางบันทึกผล Dual-Run

| วันที่ | แถวคุณภาพน้ำ ENV / AppSheet | แถวน้ำประปา ENV / AppSheet | ตรง? | Spot-check % | หมายเหตุ |
|---|---|---|---|---|---|
| วันที่ 1 | / | / | | | |
| วันที่ 2 | / | / | | | |
| วันที่ 3 | / | / | | | |
| วันที่ 4 | / | / | | | |
| วันที่ 5 | / | / | | | |
| วันที่ 6 | / | / | | | |
| วันที่ 7 | / | / | | | |
| วันที่ 8 | / | / | | | |
| วันที่ 9 | / | / | | | |
| วันที่ 10 | / | / | | | |
| วันที่ 11 | / | / | | | |
| วันที่ 12 | / | / | | | |
| วันที่ 13 | / | / | | | |
| วันที่ 14 | / | / | | | |

**ผ่านเมื่อ:** 14 วันติดต่อกัน ผ่านทุกเกณฑ์ (1)+(2) → เจ้าของยืนยันเป็นลายลักษณ์อักษร

---

## 6. การรัน SQL

### วิธีที่ 1 — Supabase Dashboard (แนะนำ)

1. ไปที่ https://supabase.com/dashboard
2. เลือกโปรเจกต์ `gllqtbyofrcjzmbnfoeh`
3. คลิก **SQL Editor**
4. วาง SQL แล้วกด **Run**
5. ดูผลลัพธ์ในตารางด้านล่าง

---

## 7. สิ่งที่ต้องทำก่อนเริ่ม dual-run

- [ ] ยืนยันว่า ENV (v1.15.1+) ใช้งานได้ปกติ
- [ ] ทดลองบันทึก 1 วันใน ENV เพื่อคุ้นเคย UI
- [ ] แก้วันที่เริ่ม dual-run ใน SQL ทั้ง 5 คิวรี (`2026-12-01` → วันที่จริง)
- [ ] บันทึกวันที่เริ่ม dual-run ในตาราง (หัวข้อ 5)
- [ ] ตั้งเตือนประจำวัน (เช่น 09:00 ทุกเช้า)

---

*เอกสารนี้เป็น READINESS infrastructure — การเริ่ม dual-run จริงคือการตัดสินใจของเจ้าของ*
