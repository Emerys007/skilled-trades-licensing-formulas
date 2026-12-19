# IPC / UPC Plumbing Sizing, Water Treatment CT Math & High-Pressure Boiler Formulas

Open-source hydraulic, drainage, water-treatment dosage, and steam-boiler engineering reference tables for U.S. licensing candidates.

- **IPC / UPC Master & Journeyman Plumber Hub & Free Quiz:** [https://tradepassexams.com/exams/ipc-master-plumber](https://tradepassexams.com/exams/ipc-master-plumber) · [Free Diagnostic](https://tradepassexams.com/exams/ipc-master-plumber/free-quiz)
- **Water Treatment Operator Grade 2 Hub & Free Quiz:** [https://tradepassexams.com/exams/water-treatment-operator-grade-2](https://tradepassexams.com/exams/water-treatment-operator-grade-2) · [Free Diagnostic](https://tradepassexams.com/exams/water-treatment-operator-grade-2/free-quiz)
- **High-Pressure Steam Boiler Operator Hub & Free Quiz:** [https://tradepassexams.com/exams/boiler-operator-high-pressure](https://tradepassexams.com/exams/boiler-operator-high-pressure) · [Free Diagnostic](https://tradepassexams.com/exams/boiler-operator-high-pressure/free-quiz)

---

## 1. Sanitary Drainage Slope, Static Head & DFU Benchmarks (IPC Chapter 7 / UPC Chapter 7)

- **Minimum Horizontal Drainage Slope:**
  - Pipe diameter `<= 2-1/2 in.`: **1/4 inch per foot** (`2.08%` grade)
  - Pipe diameter `3 in. to 6 in.`: **1/8 inch per foot** (`1.04%` grade)
  - Pipe diameter `>= 8 in.`: **1/16 inch per foot** (`0.52%` grade, where approved velocity `>= 2 fps` is maintained)
- **Total Fall Over Run:**
  ```
  Total Fall (inches) = Run_ft × Slope_(in_per_ft)
  ```
- **Hydrostatic Pressure & Head Conversion:**
  ```
  PSI = Vertical Head_ft × 0.433
  Vertical Head_ft = PSI × 2.31
  ```
  *(Standard 10-ft DWV water test exerts `10 × 0.433 = 4.33 psi` at the base of the stack.)*

## 2. Municipal Water Treatment Dosage ("Pounds Formula") & CT Disinfection

- **Universal Pounds-Per-Day Chemical Feed Formula:**
  ```
  Feed (lb/day) = Flow_MGD × Dosage_(mg/L) × 8.34 / Purity_decimal
  ```
  Example: Treating `2.5 MGD` at `2.0 mg/L` chlorine using `65%` calcium hypochlorite (HTH):
  `lb/day = (2.5 × 2.0 × 8.34) / 0.65 = 41.7 / 0.65 = 64.15 lb/day`.
- **Detention Time (`DT`):**
  ```
  DT (hours) = (Basin Volume_gallons × 24) / Flow_GPD
  ```
- **Disinfection `CT` Value:**
  ```
  CT (mg·min/L) = Disinfectant Residual_(mg/L) × T10_Contact_Time_(min)
  ```

## 3. High-Pressure Steam Boiler Horsepower, Blowdown & ASME Safety Relief

- **Boiler Horsepower (`BHP`):**
  - `1 BHP = 34.5 lb/hr` of steam evaporated from and at `212°F` (`33,475 BTU/hr`).
- **Cycles of Concentration & Percent Blowdown:**
  ```
  Cycles = Blowdown_Conductivity / Makeup_Conductivity
  Blowdown_% = (1 / Cycles) × 100
  ```
- **Total Force on a Flat Boiler Surface or Manhole Cover:**
  ```
  Total Force (lbf) = Gauge Pressure_psig × Area_sq_in
  ```
- **High-Pressure Steam Cutoff Definition (ASME Section I):** Steam boilers operating above **15 psig** (or hot-water boilers exceeding **160 psig** or **250°F**).
