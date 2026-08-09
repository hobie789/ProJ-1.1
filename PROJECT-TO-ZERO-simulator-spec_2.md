# PROJECT TO ZERO — Input-Form Simulator Specification

**เอกสาร:** พิมพ์เขียวระบบจำลองและคำนวณ (Simulator Spec v2)
**สถานะ:** สำหรับส่งมอบให้ทีมพัฒนาเว็บไซต์
**ขอบเขต:** ฟอร์มรับข้อมูล → ตรรกะคำนวณหลังบ้าน → แดชบอร์ดแสดงผล → ฟีเจอร์เสริมความน่าเชื่อถือ

---

## 1. ฟอร์มรับข้อมูลผู้ใช้ (User Input Form)

| ช่อง | ชนิด | ค่าเริ่มต้น | หมายเหตุ |
|---|---|---|---|
| พื้นที่ติดตั้งผนังทึบ Project 1.1 (`wall_m2`) | Number input | — | ตร.ม. ของผนังภายนอกที่จะติด Solar Cladding |
| พื้นที่ติดตั้งกระจกใส Project 1.2 (`glass_m2`) | Number input | — | ตร.ม. ของหน้าต่าง/กระจกที่จะใช้ Solar Glass |
| ค่าไฟฟ้าปัจจุบัน (`elec_rate`) | Number input | 4.5 บาท/หน่วย | |
| ชั่วโมงแดดเฉลี่ยต่อวัน (`sun_hours`) | Number input | 4.5 ชม./วัน | |
| โหมดสถานการณ์ (`scenario`) | Selector (3 ปุ่ม) | Realistic | ดูตารางด้านล่าง |

### Scenario Selector

| โหมด | Performance Ratio (PR) | ความหมาย |
|---|---|---|
| Conservative | 0.75 | คิดความสูญเสียในระบบ 25% |
| **Realistic (Default)** | **0.80** | คิดความสูญเสียในระบบ 20% |
| Theoretical Max | 1.00 | สเปกห้องแล็บสูงสุด ไม่คิดความสูญเสีย |

---

## 2. ชุดตัวแปรและสูตรคำนวณหลังบ้าน (Core Variables & Formulas)

```javascript
// --- Fixed Variables ---
const SOLID_DAY_RATE   = 0.35;  // kWh/m²/ชม.แดด
const SOLID_NIGHT_RATE = 0.10;  // kWh/m²/คืน (PCM+TEG 8 ชม.)
const GLASS_DAY_RATE   = 0.15;  // kWh/m²/ชม.แดด
const GLASS_AC_SAVINGS = 0.50;  // kWh/m²/วัน (ลดโหลดแอร์จากการบล็อก IR)

const COST_SOLID_M2  = 4250;    // บาท/m²
const COST_GLASS_M2  = 3500;    // บาท/m²
const CARBON_FACTOR  = 0.4;     // kgCO2e/kWh
const DEGRADATION_RATE = 0.005; // 0.5% ต่อปี (ใช้ในกราฟ 25 ปี)
const TREE_ABSORB_KG = 9.5;     // kgCO2/ต้น/ปี

// --- Core Calculation Logic ---

// 1. พลังงานผลิตได้ต่อวัน (คิดค่า PR Loss)
let daily_solid_day   = wall_m2 * SOLID_DAY_RATE * sun_hours * PR;
let daily_solid_night = wall_m2 * SOLID_NIGHT_RATE * PR; // จุดขายผลิตไฟ 24 ชม.
let daily_glass_day   = glass_m2 * GLASS_DAY_RATE * sun_hours * PR;
let total_daily_kwh   = daily_solid_day + daily_solid_night + daily_glass_day;

// 2. การประหยัดเงินและคืนทุน
let yearly_direct_savings = total_daily_kwh * 365 * elec_rate;
let yearly_ac_savings     = glass_m2 * GLASS_AC_SAVINGS * 365 * elec_rate;
let total_yearly_savings  = yearly_direct_savings + yearly_ac_savings;

let capex = (wall_m2 * COST_SOLID_M2) + (glass_m2 * COST_GLASS_M2);
let payback_years = capex / total_yearly_savings;

// 3. ผลกระทบสิ่งแวดล้อม
let yearly_co2_tons  = (total_daily_kwh * 365 * CARBON_FACTOR) / 1000;
let equivalent_trees = (yearly_co2_tons * 1000) / TREE_ABSORB_KG;

// 4. กราฟ 25 ปี (คิดค่าเสื่อมสภาพวัสดุ)
// cumulative[0] = -capex
// cumulative[year] = cumulative[year-1] + total_yearly_savings * (1 - DEGRADATION_RATE) ** (year - 1)
```

---

## 3. ตารางแสดงผลลัพธ์ (Output Dashboard Cards)

### 3.1 พลังงานที่ผลิตได้ (Energy Yield)
- พลังงานผลิตรวมต่อปี (kWh/ปี)
- แยกสัดส่วน: ไฟกลางวัน (Solid) / ไฟกลางคืน (Solid PCM+TEG) / ไฟกระจกใส (Glass)

### 3.2 ผลตอบแทนทางการเงิน (Financial ROI)
- ยอดประหยัดเงินรวมต่อปี (บาท/ปี) — แยกแสดง: มูลค่าไฟที่ผลิตได้ + ค่าแอร์ที่ลดลง
- ประมาณการงบลงทุนรวม (CAPEX) (บาท)
- ระยะเวลาคืนทุน (Payback Period) — แสดงเป็นจำนวนปี เช่น 5.8 ปี

### 3.3 กราฟประมาณการ 25 ปี (25-Year Projection Chart)
- กราฟเส้นผลตอบแทนสะสมตลอด 25 ปี
- คำนวณอัตราเสื่อมสภาพวัสดุ (Degradation Rate) 0.5%/ปี
- ควรมี marker จุดคืนทุน (จุดที่เส้นตัดศูนย์)

### 3.4 ผลกระทบสิ่งแวดล้อม (ESG Impact)
- ปริมาณลดก๊าซเรือนกระจก (tCO₂e/ปี)
- เทียบเท่าจำนวนต้นไม้ที่ปลูก

---

## 4. ฟีเจอร์ยกระดับความน่าเชื่อถือทางวิชาการ (Credibility Features)

| ฟีเจอร์ | รายละเอียด |
|---|---|
| **Show Methodology & References Toggle** | ปุ่มกดเปิด/ปิดแสดงที่มาของสูตร อ้างอิงแนวทางวิจัยสากลด้าน PCM (Phase Change Material) และ TEG (Thermoelectric Generator) — พร้อมระบุกลไกป้องกันการเสื่อมสภาพของวัสดุ (เช่น AgI) ด้วยชั้นกันซึม SnO₂ แบบ ALD (Atomic Layer Deposition) โดยระบุชัดเจนว่าเป็น **แนวทางออกแบบที่ทีมเสนอ** ไม่ใช่ผลการทดสอบในผลิตภัณฑ์จริง เพื่อไม่ให้เข้าใจผิดว่ามีการอ้างอิงงานวิจัยเฉพาะเจาะจงที่ยืนยันได้ |
| **Target Industry Standards Badge** | แสดงป้าย "มาตรฐานเป้าหมายในการออกแบบ" — IEC 61215 (คุณสมบัติ PV ผลึกซิลิคอน), IEC 61730 (ความปลอดภัยของแผง PV), NFPA 285 Class A (การทดสอบไฟลามผนังภายนอก) — ระบุว่าเป็น "เป้าหมาย" ไม่ใช่ "ได้รับการรับรองแล้ว" |
| **Methodology Disclaimer** | ข้อความคงที่: *"การคำนวณนี้เป็นแบบจำลองทางวิศวกรรม (Engineering Simulation Model) ผลการใช้งานจริงขึ้นอยู่กับทิศทางอาคารและเงาตกกระทบ"* |
| **Export Summary PDF** | ปุ่มดาวน์โหลด/พิมพ์ตารางสรุปผลลัพธ์ (ผ่าน print stylesheet หรือไลบรารีสร้าง PDF) เพื่อแนบเล่มรายงาน |

---

## หมายเหตุสำหรับทีมพัฒนา

- ตัวเลขค่าคงที่ทั้งหมด (`SOLID_DAY_RATE`, `COST_SOLID_M2` ฯลฯ) เป็นค่าประมาณการเพื่อสาธิตแนวคิดโปรเจกต์ ยังไม่ผ่านการทดสอบจริงในห้องแล็บหรืออ้างอิงสเปกผลิตภัณฑ์ที่วางขายจริง ควรใส่ disclaimer ให้ผู้ใช้เห็นชัดเจนในทุกหน้าที่แสดงผลลัพธ์
- อัตราค่าไฟ (`elec_rate`) ในโมเดลนี้คงที่ตลอด 25 ปี ไม่ได้คิดอัตราเงินเฟ้อ/การขึ้นราคาค่าไฟ — ถ้าต้องการความแม่นยำมากขึ้นสามารถเพิ่มตัวแปร escalation rate ในเวอร์ชันถัดไป
- Degradation Rate 0.5%/ปี ใช้กับพลังงานที่ผลิตได้ (จึงกระทบทั้งรายได้จากไฟที่ผลิตและค่าแอร์ที่ประหยัดในสัดส่วนเดียวกัน)

---

## ภาคผนวก: ที่มางานวิจัยอ้างอิง (ค้นเพิ่มเติม)

### PCM (Phase Change Material) + TEG (Thermoelectric Generator) — แนวคิดผนังผลิตไฟกลางคืน

การรวม PCM เข้ากับ TEG เพื่อเก็บเกี่ยวพลังงานความร้อนจากผนังอาคารเป็นทิศทางการวิจัยที่มีอยู่จริงและตีพิมพ์ต่อเนื่อง งานทบทวนวรรณกรรมเรื่อง thermoelectric generator ในอาคารชี้ว่าระบบผนังแบบ TEG ให้กำลังผลิตสูงสุดราว 100 มิลลิวัตต์ต่อตารางเมตร ขณะที่ระบบผสม LCPV/T-TEG ทำประสิทธิภาพรวมได้ถึงราว 57% งานวิจัยอีกชิ้นที่ทดสอบ TEG ติดกับแผ่น PCM ขนาด 2.5 ซม. รายงานว่าให้พลังงานเพียงประมาณ 0.1 วัตต์-ชั่วโมงต่อวันต่อบล็อกทดสอบหนึ่งชุด และมีงานวิจัยล่าสุด (ต้นปี 2026) ที่พัฒนาผนังพลวัต (self-powered dynamic façade) ผสาน TEG กับ BioPCM ซึ่งวัดผลต่างอุณหภูมิระหว่างด้านรับแดดกับ PCM ได้ราว 24°C ที่ความเข้มแสง 800 W/ตร.ม. ในห้องทดลอง

**นัยสำคัญต่อโมเดลนี้:** ค่า `SOLID_NIGHT_RATE = 0.10 kWh/m²/คืน` ที่ใช้ในสูตร เทียบเท่ากับ 100 Wh/ตร.ม. ซึ่ง**สูงกว่า**ตัวเลขที่งานวิจัยตีพิมพ์จริงรายงานไว้อย่างมาก (งานวิจัยอยู่ในหลักมิลลิวัตต์ถึงร้อยมิลลิวัตต์ต่อ ตร.ม. ไม่ใช่ร้อยวัตต์) จึงควรระบุให้ผู้ใช้เว็บไซต์เห็นชัดว่านี่คือ **เป้าหมายการออกแบบเชิงวิศวกรรมของทีม (design target)** ที่ตั้งไว้สูงกว่าสถานะเทคโนโลยีปัจจุบัน ไม่ใช่ค่าที่มีการพิสูจน์แล้วในระดับผลิตภัณฑ์ — ควรเก็บช่องว่างนี้ไว้ในเอกสารประกอบทุกฉบับ เพื่อความน่าเชื่อถือทางวิชาการ

แหล่งอ้างอิง (ชื่อบทความ/วารสาร โดยไม่ระบุ URL เฉพาะเจาะจงเพื่อความถูกต้อง ให้ทีมค้นชื่อเรื่องต่อได้):
- "Thermoelectric Generator Applications in Buildings: A Review" — งานทบทวนวรรณกรรมกลุ่ม ScienceDirect/ResearchGate
- "Design of a thermoelectric generator-assisted energy harvesting block considering melting temperature of phase change materials" — ScienceDirect
- "Self-Powered dynamic Façades using thermoelectric generators and phase change materials" — ScienceDirect (2026)
- "Thermoelectric brick with solid–solid phase change materials for building-integrated energy harvesting" — ScienceDirect (2025)

### SnO₂ ALD Buffer Layer — การป้องกันการเสื่อมสภาพของเซลล์เพอรอฟสไกต์

งานวิจัยด้านเซลล์แสงอาทิตย์เพอรอฟสไกต์ (perovskite solar cells) ยืนยันว่าการเคลือบชั้นดีบุกออกไซด์ (SnO₂) ด้วยเทคนิค Atomic Layer Deposition (ALD) เป็นเทคนิคที่ใช้จริงในการปรับปรุงเสถียรภาพและประสิทธิภาพของเซลล์ งานตีพิมพ์ใน ACS Applied Materials & Interfaces (2024) รายงานว่าชั้น ALD-SnO₂ หนา 15 นาโนเมตรช่วยเพิ่มประสิทธิภาพการแปลงพลังงาน (PCE) ของเซลล์ทดลองขึ้นถึงราว 23.85% เมื่อเทียบกับชั้นกันชนแบบเดิม และงานวิจัยอื่นในกลุ่มเดียวกันรายงาน PCE สูงถึงเกือบ 25% ในโมดูลทดลองขนาด 30x30 ซม.

**นัยสำคัญต่อโมเดลนี้:** เทคนิคนี้เป็นของจริงและมีการตีพิมพ์ยืนยัน แต่ทดสอบในระดับเซลล์/โมดูลทดลองขนาดเล็กในห้องแล็บเท่านั้น ยังไม่มีการยืนยันว่านำไปใช้กับผนัง/กระจกอาคารขนาดใหญ่เชิงพาณิชย์ได้ผลเช่นเดียวกัน การอ้างถึงเทคนิคนี้ในเว็บไซต์ควรระบุว่าเป็น "แนวทางออกแบบที่ได้แรงบันดาลใจจากงานวิจัย" ไม่ใช่คุณสมบัติที่ผลิตภัณฑ์จริงของ Project 1.1/1.2 มีอยู่แล้ว

แหล่งอ้างอิง:
- Lan, A. และคณะ "Toward Commercial-Scale Perovskite Solar Cells: The Role of ALD-SnO2 Buffer Layers in Performance and Stability" — ACS Applied Materials & Interfaces, 2024
- "Progress in Surface Modification of SnO2 Electron Transport Layers for Stable Perovskite Solar Cells" — บทความทบทวนวรรณกรรม (PMC)

### มาตรฐานอุตสาหกรรมที่เกี่ยวข้อง

- **IEC 61215** — มาตรฐานคุณสมบัติการออกแบบและการรับรองประเภทสำหรับแผง PV ผลึกซิลิคอนสำหรับใช้งานภาคพื้นดิน
- **IEC 61730** — มาตรฐานความปลอดภัยของแผง PV (โครงสร้างและการทดสอบ)
- **NFPA 285** — มาตรฐานวิธีทดสอบไฟลามบนผนังภายนอกอาคารของสหรัฐฯ ที่ใช้วัสดุติดไฟได้เป็นส่วนประกอบ

ทั้งสามมาตรฐานนี้เป็นมาตรฐานจริงที่ใช้กันทั่วไปในอุตสาหกรรม BIPV — ในเว็บไซต์ควรระบุว่าเป็น **"เป้าหมายมาตรฐานในการออกแบบ"** เท่านั้น ไม่ใช่ "ได้รับการรับรองแล้ว" เว้นแต่ผลิตภัณฑ์จะผ่านการทดสอบและได้ใบรับรองจริงจากหน่วยงานที่เกี่ยวข้อง

