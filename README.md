# ☀️ 129.6 kWp Grid-Connected Rooftop Solar PV System — School Facility (Khartoum, Sudan)

![Software](https://img.shields.io/badge/Software-PV*SOL%20Premium%202027%20(R2)-blue)
![Capacity](https://img.shields.io/badge/Installed%20Capacity-129.6%20kWp%20DC%20%7C%20100%20kW%20AC-orange)
![Location](https://img.shields.io/badge/Location-Khartoum%2C%20Sudan-green)
![Payback](https://img.shields.io/badge/Payback%20Period-5%20Years-brightgreen)

## 📌 Project Overview

This repository documents the complete engineering design, 3D modeling, shading analysis, electrical configuration, and techno-economic simulation of a **129.6 kWp Grid-Connected Rooftop Solar PV System** for a two-building school campus in **Khartoum, Sudan**.

Developed using **PV*SOL Premium 2027 (R2)** with high-resolution **1-minute time-step simulation**, the system is engineered to maximize rooftop utilization around structural obstacles, cover the majority of the school's daytime electrical demand, and remain **battery-ready (BESS)** for future energy storage integration.

* **Author:** Hassan Hatem Mohamedelamin Hassan
* **Course:** E2E4093(1) – Renewable Energy Systems (Fall 2026–2027)
* **Institution:** Karabük University — Department of Electrical and Electronics Engineering (English)
* **Supervisor:** Dr. Öğr. Üyesi Yunus Emre Karasu
* **Project Presentation Video:** *[Add your YouTube or Google Drive video link here]*

![Project Overview Summary](media/project-overview-summary.png)

---

## 🏗️ System Architecture & Design Parameters

### 1. Site, Grid & Load Profile
| Parameter | Value / Specification |
| :--- | :--- |
| **Location** | Khartoum, Sudan (`Khartoum, SDN`) |
| **System Type** | 3D, Grid-Connected PV System with Electrical Appliances |
| **Grid Connection** | 3-Phase AC Mains (`230 V` phase / `400 V` line-to-line) |
| **Simulation Resolution** | `1-minute` time steps (selected for accurate clipping analysis at >115% DC/AC) |
| **Load Profile** | Standard `School 10,000 m²` (daytime peak between 08:00 and 14:00) |
| **Appliances Consumption** | `109,511 kWh/year` (~`300 kWh/day`) |
| **Inverter Standby Consumption** | `307 kWh/year` |
| **Total Annual Demand** | `109,817 kWh/year` (Peak Load: `35.3 kW`) |

### 2. PV Array & 3D Rooftop Layout
The school consists of two distinct buildings connected by a walkway. All rooftop vents and structural protrusions were mapped as **Barred Areas** to maintain obstacle clearance, maintenance walkways, and low shading losses.

| Building / Subsystem | Rows | Modules | Installed Capacity (DC) | Inverter Assignment |
| :--- | :---: | :---: | :---: | :--- |
| **Building 1 (`AC System 1`)** | 13 Rows | 105 | `63.00 kWp` | `INV 1` & `INV 2` |
| **Building 2 (`AC System 2`)** | 6 Rows | 111 | `66.60 kWp` | `INV 3` & `INV 4` |
| **Total System** | **19 Rows** | **216** | **`129.60 kWp`** | **4 Inverters (Balanced)** |

* **PV Module:** `216 × Example - 600 Wp - Si Monocrystalline (1500 V)`
* **Orientation & Tilt:** Due South (`180°` azimuth) at a **`30°` tilt angle**
* **Inverters:** `4 × SMA Solar Technology AG - Sunny Tripower Hybrid X 25` (`25 kW` AC each, 4 independent MPPT trackers per unit)
* **Total AC Capacity:** `100 kW`
* **DC/AC Sizing Ratio:** `129.6%` (`1.296`)
* **Cable Losses:** `2.00%` total estimated DC/AC loss (conservative allowance for dual-building cable runs in a hot climate)

![3D Layout Overview](media/3d-model-south-view.png)

---

## ⚡ Simulation Results & Energy Balance

### Technical Performance Summary
| Metric | Result |
| :--- | :--- |
| **Annual PV Generator Yield (AC Grid)** | **`220,070 kWh/year`** |
| **Specific Annual Yield** | **`~1,698 kWh/kWp/year`** |
| **Performance Ratio (PR)** | **`76.0%`** |
| **Inverter Clipping Losses** | **`0 kWh/year`** |
| **Own Power Consumption (Direct Solar Use)** | **`76,652 kWh/year`** (`34.7%` of generation) |
| **Grid Export (Surplus Feed-in)** | **`143,418 kWh/year`** (`65.2%` of generation) |
| **Grid Import (Night / Off-Peak)** | **`33,165 kWh/year`** |
| **Level of Self-Sufficiency** | **`69.8%`** |
| **CO₂ Emissions Avoided** | **`83,510 kg/year`** (`~83.5 tons/year`) |

### Visual Outputs

#### String & Inverter Configuration
![Module Configuration - System 1](media/module-configuration-system-1.png)
![Module Configuration - System 2](media/module-configuration-system-2.png)

#### Annual Energy Flow
![Energy Flow Diagram](media/results-energy-flow-graph.png)

#### Monthly Production vs. Consumption
![Monthly Production](media/results-production-forecast-with-consumption.png)

---

## 💰 Financial Feasibility Analysis (25-Year Estimated USD Model)

Because Sudan does not have predefined utility tariffs in the default PV*SOL database, custom estimated USD tariffs were created under a **Surplus Feed-in** concept to ensure transparent, inflation-resilient financial modeling.

| Economic Parameter | Value |
| :--- | :--- |
| **Assessment Period** | `25 Years` (Capital Interest: `1%`) |
| **Total Investment Cost (CAPEX)** | `$97,200.00` (`$750.00 / kWp`) |
| **Annual O&M Costs** | `$1,000.00 / year` |
| **From-Grid Tariff (`Sudan School USD` — Corporation)** | `$0.12 / kWh` (`2.0%/yr` price escalation) |
| **Feed-in Tariff (`Sudan Export USD` — 25-yr Payout)** | `$0.08 / kWh` |
| **Electricity Production Cost (LCOE)** | **`$0.0246 / kWh`** |
| **Annual Revenue / Savings** | **`~$20,625 / year`** |
| **Amortization (Payback) Period** | **`5 Years`** |
| **Internal Rate of Return (IRR)** | **`20.86%`** |
| **Accrued Cash Flow (25-Year Cash Balance)** | **`$389,329.25`** |

![Financial Cash Flow](media/financial-cash-flow-table.png)

---

## 🖼️ Additional Simulation & Design Screenshots

<details>
<summary><b>Click to view all additional 3D views, load profiles, string plans, and energy balance charts</b></summary>

### 3D Model Views & Roof Plans
![3D Model Southwest View](media/3d-model-southwest-view.png)
![3D Model Northwest View](media/3d-model-northwest-view.png)
![Roof Surface 02 Dimensioned Plan](media/roof-surface-02-dimensioned-plan.png)

### String Plans & Shading Simulation
![String Plan Surface 01](media/string-plan-surface-01.png)
![String Plan Surface 02](media/string-plan-surface-02.png)
![Shading Losses Simulation Progress](media/shading-losses-simulation-progress.png)

### Load Profile & Monthly Consumption
![Monthly Energy Consumption](media/monthly-energy-consumption.png)
![School Load Profile Winter Weekday 1](media/school-load-profile-winter-weekday-1.png)
![School Load Profile Winter Weekday 2](media/school-load-profile-winter-weekday-2.png)

### Detailed Yield, Coverage & Energy Balance
![Cumulative Energy Generation](media/results-cumulative-energy-generation.png)
![Use of PV Energy](media/results-use-of-pv-energy.png)
![Coverage of Consumption](media/results-coverage-of-consumption.png)
![Production Forecast with Consumption 2](media/results-production-forecast-with-consumption-2.png)
![Energy Balance Sankey Diagram](media/energy-balance-sankey-diagram.png)
![PV System Energy Balance](media/pv-system-energy-balance.png)
![Energy Balance Irradiance](media/energy-balance-irradiance.png)
![Energy Balance Configuration](media/energy-balance-configuration.png)
![Energy Balance Inverters](media/energy-balance-inverters.png)

</details>

---

## 🔍 Engineering Evaluation & Recommendations

1. **Thermal Derating & Zero Clipping:** A `76.0%` Performance Ratio is highly realistic for Khartoum's high ambient temperatures. Notably, despite a `129.6%` DC/AC sizing factor, the simulation recorded **0 kWh of inverter clipping** because elevated cell operating temperatures naturally derate peak DC output below the `100 kW` AC threshold.
2. **Tilt Angle Trade-Off (`30°` vs. Latitude `15.6° N`):** While a shallower tilt (`15°–18°`) would marginally increase summer irradiation capture, a **`30°` tilt** was retained to reduce dust soiling accumulation and facilitate cleaning in Khartoum's dusty environment.
3. **BESS-Ready Architecture:** Since `65.2%` of generated energy is exported during peak daytime hours and real-world grid stability/export compensation can vary locally, selecting **SMA Sunny Tripower Hybrid X 25** inverters enables straightforward future **Battery Energy Storage System (BESS)** integration to cover the remaining `33,165 kWh/year` of nighttime demand and safeguard against grid outages.
4. **Commercial Deployment Note:** This academic simulation utilized a generic `600 Wp` monocrystalline module and estimated USD tariffs. For physical procurement, the module should be substituted with an equivalent certified Tier-1 commercial panel (e.g., JinkoSolar, LONGi, or Trina Solar) and updated with local EPC quotes.

---

## 📂 Repository Structure & Downloads

* 📄 **[Download Full PV*SOL Project Report (PDF)](files/School_Rooftop_Solar_PV_System_Report.pdf)**
* 🖼️ **`media/`** — 3D layout screenshots, string layouts, energy flow, and financial charts.
* 📁 **`files/`** — Exported PDF report and PV*SOL project files.
