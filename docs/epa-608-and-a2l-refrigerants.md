# EPA Section 608 & A2L Mildly Flammable Refrigerants Reference

Interactive calculator for verifying leak rates, evacuation levels, and A2L classifications:
**[EPA Section 608 Leak-Rate, Recovery Vacuum & A2L Safety Checker →](https://tradepassexams.com/tools/epa-608-refrigerant-and-leak-calculator)**

---

## 1. Annualized Leak-Rate Formula & Mandatory Repair Triggers (`40 CFR 82.157` & AIM Act)

### Rolling / Annualized Method

```text
Annualized Leak Rate (%) = (Pounds Added / Full System Charge) × (365 / Days Since Last Addition) × 100
```
*(Note: If `Days Since Last Addition > 365`, the multiplier caps at `1.0` so `365 / min(Days, 365)` is used under the rolling method.)*

### EPA Trigger Thresholds

| Appliance Sector | Max Annualized Leak Rate Threshold | Applicability |
| --- | ---: | --- |
| **Comfort Cooling** (chillers, commercial AC) | **`10%`** | `50+ lb` ODS/substitute under Subpart F; `15+ lb` HFC/substitutes under EPA AIM Act Subsection (h) |
| **Commercial Refrigeration** (supermarket racks, walk-ins) | **`20%`** | `50+ lb` Subpart F / `15+ lb` AIM Act HFCs |
| **Industrial Process Refrigeration (IPR)** | **`30%`** | `50+ lb` Subpart F / `15+ lb` AIM Act HFCs |

- Standard repair window once threshold is exceeded: **`30 days`** (`120 days` only if an industrial process shutdown is required), followed by initial + follow-up verification tests.

---

## 2. Required Recovery Vacuum Levels (`40 CFR 82.156`)

*(Inches of mercury vacuum `in. Hg` relative to standard atmospheric pressure `29.92 in. Hg`, except Type III low-pressure appliances which use absolute pressure in `mm Hg`.)*

| Appliance Category | Recovery Equipment Mfg BEFORE Nov 15, 1993 | Recovery Equipment Mfg ON/AFTER Nov 15, 1993 |
| --- | --- | --- |
| **Type I** — Small appliance (`<= 5 lb`), working compressor | `80%` of nameplate (`4 in. Hg`) | `90%` of nameplate (`4 in. Hg`) |
| **Type I** — Small appliance (`<= 5 lb`), non-operating compressor | `80%` of nameplate (`4 in. Hg`) | `80%` of nameplate (`4 in. Hg`) |
| **Type II** — High/Very-High Pressure, `< 200 lb` charge | `0 psig` | `0 psig` (`4 in. Hg` for R-22 ≥ 200 lb see row below) |
| **Type II** — High-Pressure (e.g., R-22, R-134a), `>= 200 lb` charge | `4 in. Hg` | `10 in. Hg` |
| **Type II** — Very-High-Pressure (e.g., R-410A, R-32, R-454B), `< 200 lb` | `0 psig` | `0 psig` |
| **Type II** — Very-High-Pressure (e.g., R-410A, R-454B), `>= 200 lb` | `0 psig` | `0 psig` *(Note: R-22 medium/high-pressure `>= 200 lb` is `10 in. Hg`; very-high-pressure R-410A/R-502/R-13/R-23 remains `0 psig`, while R-500/R-22 `>= 200 lb` requires `10 in. Hg` / `15 in. Hg` per EPA table)* |
| **Type III** — Low-Pressure Chillers (e.g., R-123, R-11) | `25 in. Hg` vacuum | **`25 mm Hg` absolute** |

---

## 3. ASHRAE Standard 34 Refrigerant Safety Classifications

- **Letter (`A` vs. `B`) = Toxicity:**
  - `A`: Lower toxicity (OEL `>= 400 ppm`)
  - `B`: Higher toxicity (OEL `< 400 ppm`, e.g., `R-717` Ammonia = `B2L`, `R-123` = `B1`)
- **Number/Suffix (`1`, `2L`, `2`, `3`) = Flammability:**
  - `1`: No flame propagation (`R-410A`, `R-134a`, `R-22`)
  - `2L`: Lower flammability + burning velocity `<= 10 cm/s` (**`R-454B`**, **`R-32`**, **`R-1234yf`**) — cylinders carry a **red band/shoulder** and **left-hand (reverse) CGA 164 threads** + pressure-relief valve (instead of a rupture disc). Must only be recovered using **A2L-rated spark-free recovery machines**.
  - `2`: Flammable
  - `3`: Higher flammability (`R-290` Propane, `R-600a` Isobutane — hydrocarbon small-appliance charge limits, never retrofit into non-A3 systems)

---

## 4. Superheat & Subcooling Charging Diagnostics

- **`Superheat = Suction Line Temp − Evaporator Saturation Temp`** (at suction pressure)
- **`Subcooling = Condenser Saturation Temp − Liquid Line Temp`** (at head/liquid pressure)

| Condition | Superheat | Subcooling | Typical Root Cause |
| --- | --- | --- | --- |
| **Undercharge (TXV or Fixed Orifice)** | High | Low | Insufficient liquid seal in condenser & starved evaporator |
| **Overcharge (TXV)** | Normal (TXV controls SH) | High | Liquid backed up in condenser coils |
| **Liquid Line Restriction (clogged filter-drier)** | High | Normal-to-High | Flash gas downstream of restriction; temperature drop across drier |
| **Low Indoor Airflow (dirty filter / blower)** | Low | Normal-to-Low | Insufficient heat load boiling refrigerant in evaporator |

---

## Practice Diagnostics

- **[Take the Free 10-Question EPA 608 Universal Diagnostic →](https://tradepassexams.com/exams/epa-608-universal/free-quiz)**
- **[Take the Free 10-Question NATE Core HVACR Diagnostic →](https://tradepassexams.com/exams/nate-core-hvac/free-quiz)**
