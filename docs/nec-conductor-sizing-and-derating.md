# NEC Conductor Sizing, Derating & Overcurrent Protection Reference (NFPA 70)

Interactive calculator for verifying every step below:
**[NEC Conductor Ampacity, 125% Continuous Load & OCPD Sizing Calculator →](https://tradepassexams.com/tools/nec-ampacity-and-load-calculator)**

---

## Step-by-Step Proctored Exam Workflow

On PSI, ICC, and state Journeyman/Master Electrician exams, conductor sizing questions test **two independent code paths** and require choosing the **larger** wire size:

### Path A — Terminal Temperature Limit (`NEC 110.14(C)`, `210.19(A)(1)`, `215.2(A)(1)`)

1. Calculate minimum circuit ampacity before derating:
   `Required Terminal Amps = (1.25 × Continuous Load) + (1.00 × Noncontinuous Load)`
2. Under `NEC 110.14(C)(1)`:
   - Circuits rated `100 A` or less (or `#14 AWG` through `#1 AWG`) default to **`60°C`** column ampacity unless equipment terminals are explicitly listed and marked for **`75°C`**.
   - Circuits over `100 A` (or `#1/0 AWG` and larger) default to **`75°C`** column ampacity.
   - **`90°C` insulation (`THHN` / `XHHW-2`) may NEVER be landed directly at its `90°C` ampacity** unless terminals are explicitly listed for `90°C`—the `90°C` column is used strictly as the starting value for ambient/bundling derating in Path B.

### Path B — Conditions of Use Derating (`Table 310.15(B)(1)` & `Table 310.15(C)(1)`)

1. Start from the conductor insulation's actual temperature column (e.g., `90°C` for `THHN` / `THWN-2` / `XHHW-2`).
2. Multiply by:
   - **Ambient Temperature Correction Factor** (`Table 310.15(B)(1)` based on `30°C / 86°F` ambient)
   - **Raceway / Bundling Adjustment Factor** (`Table 310.15(C)(1)` for more than `3` current-carrying conductors in a raceway or cable)
3. The derated ampacity must meet or exceed the actual connected load (`Continuous + Noncontinuous`), AND if the conductor feeds a standard OCPD under `240.4(B)` next-size-up rules (`800 A` or less), the derated ampacity must coordinate with the selected breaker.

### Final Check — Small Conductor Overcurrent Caps (`NEC 240.4(D)`)

Unless specifically permitted in `240.4(E)` or `240.4(G)` (such as Article 430 motors or Article 440 hermetic HVAC compressors), overcurrent protection shall not exceed:
- **`#14 AWG` Copper:** `15 A`
- **`#12 AWG` Copper:** `20 A` (`#12 AWG` Aluminum: `15 A`)
- **`#10 AWG` Copper:** `30 A` (`#10 AWG` Aluminum: `25 A`)

---

## NEC Table 310.16 Quick Reference (Not More Than 3 Current-Carrying Conductors, 30°C Ambient)

| Size (AWG / kcmil) | Copper 60°C (TW, UF) | Copper 75°C (THW, THWN, XHHW) | Copper 90°C (THHN, THWN-2, XHHW-2) | Aluminum 60°C | Aluminum 75°C | Aluminum 90°C |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **14** | 15 A | 20 A | 25 A | — | — | — |
| **12** | 20 A | 25 A | 30 A | 15 A | 20 A | 25 A |
| **10** | 30 A | 35 A | 40 A | 25 A | 30 A | 35 A |
| **8** | 40 A | 50 A | 55 A | 35 A | 40 A | 45 A |
| **6** | 55 A | 65 A | 75 A | 40 A | 50 A | 55 A |
| **4** | 70 A | 85 A | 95 A | 55 A | 65 A | 75 A |
| **3** | 85 A | 100 A | 115 A | 65 A | 75 A | 85 A |
| **2** | 95 A | 115 A | 130 A | 75 A | 90 A | 100 A |
| **1** | 110 A | 130 A | 145 A | 85 A | 100 A | 115 A |
| **1/0** | 125 A | 150 A | 170 A | 100 A | 120 A | 135 A |
| **2/0** | 145 A | 175 A | 195 A | 115 A | 135 A | 150 A |
| **3/0** | 165 A | 200 A | 225 A | 130 A | 155 A | 175 A |
| **4/0** | 195 A | 230 A | 260 A | 150 A | 180 A | 205 A |
| **250** | 215 A | 255 A | 290 A | 170 A | 205 A | 230 A |
| **300** | 240 A | 285 A | 320 A | 195 A | 230 A | 260 A |
| **350** | 260 A | 310 A | 350 A | 210 A | 250 A | 280 A |
| **400** | 280 A | 335 A | 380 A | 225 A | 270 A | 305 A |
| **500** | 320 A | 380 A | 430 A | 260 A | 310 A | 350 A |

---

## Table 310.15(C)(1) Conduit Bundling Adjustment Factors

| Current-Carrying Conductors in Raceway | Adjustment Factor |
| --- | ---: |
| **1 – 3** | `1.00` (100%) |
| **4 – 6** | `0.80` (80%) |
| **7 – 9** | `0.70` (70%) |
| **10 – 20** | `0.50` (50%) |
| **21 – 30** | `0.45` (45%) |
| **31 – 40** | `0.40` (40%) |
| **41 and above** | `0.35` (35%) |

---

## Practice Diagnostics

- **[Take the Free 10-Question NEC Journeyman Diagnostic →](https://tradepassexams.com/exams/nec-journeyman-electrician/free-quiz)**
- **[Take the Free 10-Question NEC Master Electrician Diagnostic →](https://tradepassexams.com/exams/nec-master-electrician/free-quiz)**
- **[Download Printable NEC Open-Book Tabbing & Formula Workbook →](https://tradepassexams.com/shop)**
