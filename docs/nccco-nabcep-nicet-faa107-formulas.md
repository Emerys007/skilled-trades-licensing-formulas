# NCCCO Crane Load Charts, NABCEP Solar PV String Sizing & FAA Part 107 / NICET Reference

Open-source technical formulas and federal regulatory thresholds for crane operators, solar PV installers, commercial UAS pilots, and fire-alarm technicians.

- **NCCCO Mobile Crane Operator Core:** [https://tradepassexams.com/exams/nccco-mobile-crane-core](https://tradepassexams.com/exams/nccco-mobile-crane-core) · [Free Diagnostic](https://tradepassexams.com/exams/nccco-mobile-crane-core/free-quiz)
- **NABCEP PV Associate (NEC Article 690/705):** [https://tradepassexams.com/exams/nabcep-pv-associate](https://tradepassexams.com/exams/nabcep-pv-associate) · [Free Diagnostic](https://tradepassexams.com/exams/nabcep-pv-associate/free-quiz)
- **NICET Fire Alarm Systems Level II (NFPA 72):** [https://tradepassexams.com/exams/nicet-fire-alarm-level-2](https://tradepassexams.com/exams/nicet-fire-alarm-level-2) · [Free Diagnostic](https://tradepassexams.com/exams/nicet-fire-alarm-level-2/free-quiz)
- **FAA Part 107 Remote Pilot:** [https://tradepassexams.com/exams/faa-part-107-remote-pilot](https://tradepassexams.com/exams/faa-part-107-remote-pilot) · [Free Diagnostic](https://tradepassexams.com/exams/faa-part-107-remote-pilot/free-quiz)

---

## 1. NCCCO Mobile Crane Gross Capacity Deductions & OSHA 29 CFR 1926.1408 Power-Line Clearance

- **Net Hook Capacity:**
  ```
  Net Capacity = Gross Chart Capacity - (Main Hook Block + Headache Ball + Rigging/Slings + Stowed/Erected Jib Effective Weight + Load-Line Weight)
  ```
  *(Note: When lifting from the main boom with an erected jib, ALWAYS deduct the manufacturer's listed erected-jib effective weight.)*
- **OSHA 29 CFR 1926.1408 Table A Minimum Power-Line Clearance (In Operation):**
  - Up to `50 kV`: **10 ft**
  - Over `50 kV` to `200 kV`: **15 ft**
  - Over `200 kV` to `350 kV`: **20 ft**
  - Over `350 kV` to `500 kV`: **25 ft**

## 2. NABCEP PV Associate Cold-Temperature Maximum `Voc` String Sizing (NEC 690.7)

- **Temperature-Corrected Open-Circuit Voltage (`Voc_max`):**
  ```
  Voc_max = N_series × Voc_STC × [1 + (Temp_Coeff_Voc_%/°C / 100) × (T_min_°C - 25°C)]
  ```
  Because `Temp_Coeff_Voc` is negative (e.g., `-0.30%/°C`) and `T_min < 25°C` (e.g., `-15°C`), `Voc` **increases** in cold weather.
  ```
  Max Modules in Series = floor(Inverter_Max_Input_V / Module_Voc_max)
  ```

## 3. NICET Fire Alarm Secondary Battery Standby Calculation (NFPA 72 §10.6.7.2)

- **24-Hour Standby + 5-Minute Alarm Battery Capacity (with 20% Aging Safety Factor):**
  ```
  Required Ah = 1.20 × [ (I_standby_A × 24 hr) + (I_alarm_A × (5 / 60) hr) ]
  ```
  *(For emergency voice/alarm communications EVACS systems, alarm duration is **15 minutes** = `0.25 hr` instead of `5 minutes`.)*

## 4. FAA Part 107 Core Operating Thresholds (14 CFR Part 107)

- **Maximum Gross Takeoff Weight:** Less than **55 lbs** (`< 55.0 lbs` including payload).
- **Maximum Groundspeed & Altitude:** **87 knots (100 mph)** groundspeed; **400 ft AGL** (or within **400 ft** of a structure).
- **Minimum Weather Visibility & Cloud Clearance:** **3 statute miles** flight visibility; **500 ft below** and **2,000 ft horizontally** from clouds.
- **Accident Reporting to FAA:** Within **10 calendar days** for serious injury (any hospitalization / loss of consciousness) or property damage (excluding the sUAS) exceeding **\$500**.
