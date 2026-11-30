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

### คิวรีที่ 1 — สรุปจำนวนแถว/วัน (ตารางหลักทั้งหมด)

> รันทุกเช้า — เทียบกับ AppSheet > Data > นับแถวตามวัน

```sql
-- ENV daily row counts (dual-run parity check)
-- รันใน Supabase Dashboard > SQL Editor หรือผ่าน psql
SELECT 'wastewater.reading' AS ตาราง,
       reading_date::date AS วันที่,
       COUNT(*) AS จำนวนแถว
FROM wastewater.reading
WHERE reading_date >= CURRENT_DATE - INTERVAL '14 days'
GROUP BY reading_date::date

UNION ALL

SELECT 'water_supply.daily_check',
       check_date::date,
       COUNT(*)
FROM water_supply.daily_check
WHERE check_date >= CURRENT_DATE - INTERVAL '14 days'
GROUP BY check_date::date

UNION ALL

SELECT 'building.inspection_round',
       round_date::date,
       COUNT(*)
FROM building.inspection_round
WHERE round_date >= CURRENT_DATE - INTERVAL '14 days'
GROUP BY round_date::date

UNION ALL

SELECT 'carbon.reading',
       reading_date::date,
       COUNT(*)
FROM carbon.reading
WHERE reading_date >= CURRENT_DATE - INTERVAL '14 days'
  AND meter_id IN (SELECT id FROM carbon.meter WHERE source_provenance = 'live')
GROUP BY reading_date::date

ORDER BY วันที่ DESC, ตาราง;
```

### คิวรีที่ 2 — ตรวจวันที่ขาด (missing dates)

> รันทุกวัน — ตรวจว่าไม่มีวันที่ลืมบันทึก

```sql
-- Missing dates in the dual-run window (should return 0 rows)
WITH date_series AS (
    SELECT CURRENT_DATE - INTERVAL 'n days'::date AS d
    FROM generate_series(0, 13) AS n
)
SELECT d AS วันที่ที่ขาด,
       'wastewater.reading' AS ตารางที่ขาด
FROM date_series
WHERE NOT EXISTS (
    SELECT 1 FROM wastewater.reading
    WHERE reading_date::date = d
    AND d >= DATE '2026-01-01'  -- เริ่มนับจากวันที่เริ่ม dual-run
)
ORDER BY d DESC;
```

### คิวรีที่ 3 — สุ่มตรวจรายการ (spot-check วันล่าสุด)

> รันทุกวัน — สุ่มดู 1 รายการแล้วเทียบกับ AppSheet ทุกช่อง

```sql
-- Spot-check: latest wastewater reading (เทียบกับ AppSheet ทุกช่อง)
SELECT r.id,
       r.reading_date,
       r.ph,
       r.tds_aeration,
       r.do_1, r.do_2, r.do_3,
       r.temp_1, r.temp_2, r.temp_3,
       r.sv30,
       r.free_cllorine,  -- AppSheet: Free Chlorine
       r.cl_namtan,      -- AppSheet: คลอรีนน้ำที่ใช้จริง
       r.pump1_meter, r.pump2_meter,
       r.electricity,
       r.water_used_total, r.wastewater_in,
       r.discharged,
       r.excess_sludge_removed,
       r.cl_ratio,        -- AppSheet: อัตราส่วนผสม
       r.note
FROM wastewater.reading r
WHERE r.reading_date = (SELECT MAX(reading_date) FROM wastewater.reading)
ORDER BY r.created_at DESC
LIMIT 1;
```

### คิวรีที่ 4 — สุ่มตรวจน้ำประปา (วันล่าสุด)

```sql
-- Spot-check: latest water_supply entry
SELECT dc.check_date,
       dc.activity,
       dc.hour_meter,
       dc.water_in,
       dc.chlorine_usage,
       dc.ph, dc.tds, dc.temp,
       dc.free_chlorine, dc.total_chlorine
FROM water_supply.daily_check dc
WHERE dc.check_date = (SELECT MAX(check_date) FROM water_supply.daily_check)
ORDER BY dc.created_at DESC
LIMIT 1;
```

### คิวรีที่ 5 — สรุปสถานะ dual-run (14 วัน)

> รันสัปดาห์ละครั้ง — ภาพรวม

```sql
-- Dual-run 14-day summary
SELECT
    (SELECT COUNT(DISTINCT reading_date::date)
     FROM wastewater.reading
     WHERE reading_date >= CURRENT_DATE - 14) AS วันที่มีข้อมูลคุณภาพน้ำ,

    (SELECT COUNT(DISTINCT check_date::date)
     FROM water_supply.daily_check
     WHERE check_date >= CURRENT_DATE - 14) AS วันที่มีข้อมูลน้ำประปา,

    (SELECT COUNT(*)
     FROM wastewater.reading
     WHERE reading_date >= CURRENT_DATE - 14) AS แถวคุณภาพน้ำ_14วัน,

    (SELECT COUNT(*)
     FROM water_supply.daily_check
     WHERE check_date >= CURRENT_DATE - 14) AS แถวน้ำประปา_14วัน;
```

---

## 4. วิธีเทียบกับ AppSheet

### 4.1 นับแถวใน AppSheet

1. เปิด AppSheet > ตารางเป้าหมาย (เช่น ข้อมูลคุณภาพน้ำ)
2. ใช้ฟีเจอร์ **Filter/Group by วันที่** (ถ้ามี)
3. ดูจำนวนแถวของวันนั้น
4. เทียบกับ ENV (จากคิวรีที่ 1)

### 4.2 สุ่มตรวจ (Spot-Check)

1. จากคิวรีที่ 3/4 เลือกรายการล่าสุด
2. เปิด AppSheet > หารายการวันเดียวกัน
3. เทียบค่าทุกช่องที่ ENV รองรับ:
   - pH, TDS, DO, อุณหภูมิ, SV30, Free Chlorine
   - มิเตอร์สูบ 1/2, ค่าไฟ, น้ำใช้, น้ำเข้า, การระบาย
   - ตะกอนส่วนเกิน, อัตราส่วนผสม, หมายเหตุ
4. นับ: ช่องที่ตรง / ช่องรวม ≥ 98%?

---

## 5. ตารางบันทึกผล Dual-Run

| วันที่ | แถว ENV | แถว AppSheet | ตรง? | Spot-check % | หมายเหตุ |
|---|---|---|---|---|---|
| วันที่ 1 | | | | | |
| วันที่ 2 | | | | | |
| วันที่ 3 | | | | | |
| วันที่ 4 | | | | | |
| วันที่ 5 | | | | | |
| วันที่ 6 | | | | | |
| วันที่ 7 | | | | | |
| วันที่ 8 | | | | | |
| วันที่ 9 | | | | | |
| วันที่ 10 | | | | | |
| วันที่ 11 | | | | | |
| วันที่ 12 | | | | | |
| วันที่ 13 | | | | | |
| วันที่ 14 | | | | | |

**ผ่านเมื่อ:** 14 วันติดต่อกัน ผ่านทุกเกณฑ์ (1)+(2) → เจ้าของยืนยันเป็นลายลักษณ์อักษร

---

## 6. การรัน SQL

### วิธีที่ 1 — Supabase Dashboard (แนะนำ)

1. ไปที่ https://supabase.com/dashboard
2. เลือกโปรเจกต์ `gllqtbyofrcjzmbnfoeh`
3. คลิก **SQL Editor**
4. วาง SQL แล้วกด **Run**
5. ดูผลลัพธ์ในตารางด้านล่าง

### วิธีที่ 2 — ผ่าน ENV แอป

หากมี SQL console ในแอป (สำหรับ admin) → ใช้เช่นกัน

---

## 7. สิ่งที่ต้องทำก่อนเริ่ม dual-run

- [ ] ยืนยันว่า ENV (v1.15.1+) ใช้งานได้ปกติ
- [ ] ทดลองบันทึก 1 วันใน ENV เพื่อคุ้นเคย UI
- [ ] บันทึกวันที่เริ่ม dual-run ในตาราง (หัวข้อ 5)
- [ ] ตั้งเตือนประจำวัน (เช่น 09:00 ทุกเช้า)

---

*เอกสารนี้เป็น READINESS infrastructure — การเริ่ม dual-run จริงคือการตัดสินใจของเจ้าของ*
