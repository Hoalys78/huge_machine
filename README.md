[Readme.md](https://github.com/user-attachments/files/37063347/Readme.md)
# 🚜 Operational Monitoring & Production Pace Dashboard

An **Operations Support & Business Intelligence** portfolio project designed to track production pace, operation sign-offs, line balancing, and headcount sizing across two shifts.

> **Period Analyzed:** March 11, 2026 – April 10, 2026 (22 operating days)

![Operational Monitoring Dashboard](assets/dashboard_preview.jpg)
*(Place your dashboard screenshot in `assets/dashboard_preview.jpg` or update the path above)*

---

## 📋 Project Overview & Business Context

The objective was to consolidate shop-floor data into a single management view to monitor a daily production target of **22 units/day** across two shifts:
* **Shift 1:** 07:00 – 16:48
* **Shift 2:** 16:48 – 02:02  
*(Accounting for alignment briefings and meal breaks)*

### Data Model Consolidation
The dashboard integrates four core tables:
* `TEMPO_DE_PROCESSO` (Standard engineering process times per cell)
* `BAIXA_DE_OPERACOES` (Actual operation sign-offs and timestamps)
* `SUPERVISOR` (Leadership and cell ownership mapping)
* `STEPS` (Process flow stages: `ENTRADA`, `INTERMEDIARIA_1`, `INTERMEDIARIA_2`, `SAIDA`)

---

## 📊 Dashboard Features

* **Pace vs. Execution:** A minute-level comparison of standard process time (`Tempo Processo`) against average actual execution time (`Tempo Realizado Médio`) per work cell (`C01`–`C08`), benchmarked against an active **TAKT Time** reference line.
* **Sizing & TAKT Simulation:** Dynamic staffing table (`Staffing per Cell`) calculating exact (`Pessoas (Exato)`) and rounded-up (`Pessoas (Teto)`) headcount requirements. Includes an interactive **Simulated TAKT** slicer (`≤ 10 min` for the baseline scenario; `> 10 min` for alternative simulations), automatically updating estimated daily capacity and the Active TAKT KPI.
* **Leadership View:** Tracks the simple average percentage of sign-offs exceeding **80% of standard process time** across each supervisor's cells (`Mateus`, `Lucas`, `Luiz`, `Pedro`, `Leonardo`).
* **Production Tracking & Model Breakdown:** Monitors daily completed machines split by shift against the 22 units/day target, alongside average execution times across machine models (`A`, `B`, `C`, and `D`).

---

## 📈 Key Operational Findings

| Metric | Value |
| :--- | :--- |
| **Active TAKT Time** | 45.00 min/machine |
| **Daily Capacity (at Active TAKT)** | 22.00 machines/day |
| **Completed Machines** | 469 units (21.3 units/day avg.) |
| **Total Logged Time** | 103K min |
| **Required Headcount (Exact / Ceiling)** | 7.16 / 8.00 operators |

### 1. Output Stability
* Total output reached **469 completed machines** (21.3 units/day average) — close to target, yet marked by noticeable daily swings (notably on days 2, 5, 11, 14, 15, and 22).

### 2. Bottlenecks & Line Balancing
* **C07 (`SAIDA` – 84 min)** and **C05 (`INTERMEDIARIA_2` – 49 min)** have standard process times running above the **45-minute TAKT**.
* Average execution times are nearly identical across models **D (29 min)**, **C (29 min)**, **B (28 min)**, and **A (27 min)**, indicating a **line balancing and flow issue** rather than a model-specific complexity problem.

### 3. Data Reliability Gaps
* **C05** recorded an average actual execution time of **0 min**, indicating missing or unlogged sign-offs.
* **C01** (43 min actual vs. 24 min standard) and **C02** (34 min actual vs. 20 min standard) significantly exceeded standard engineering times.
* Team-level utilization gaps appeared between supervisors (ranging from **16.67%** to **46.39%** above the 80% threshold).

---

## 🚀 Recommended Next Steps

Before making structural changes to headcount or daily targets:
1. **Audit Data Logs:** Prioritize investigating timestamp capture and sign-off discipline in **C05**, **C01**, and **C02**.
2. **Rebalance Bottlenecks:** Redistribute workload in **C07** (84 min) and **C05** (49 min) to align with the 45-minute TAKT.
3. **Run TAKT Simulations:** Use the dashboard's interactive TAKT control to stress-test more predictable capacity and staffing scenarios.

---

## 🛠️ How to Use
1. Clone this repository.
2. Save your dashboard image as `assets/dashboard_preview.jpg` (or update the image link at the top of this file).
3. Use the **Date**, **Work Shift**, **Model**, and **Simulated TAKT** filters to explore operational scenarios.

---

*How do you prioritize log sanitation versus capacity adjustments when shop-floor timestamps diverge from engineering standards?*

`#Analytics` `#BusinessIntelligence` `#Operations` `#ContinuousImprovement` `#LeanManufacturing` `#DataDriven`
