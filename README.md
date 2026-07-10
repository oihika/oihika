# Oihika Arpit

## Renewable Energy Systems | Smart Grids | Battery Storage | EV Integration | Energy Optimization

**Electronics and Communication Engineering graduate** building applied projects in renewable energy systems, smart grids, battery energy storage, EV charging, V2G integration, hydropower-inspired hybrid systems, and Python-based energy optimization.

My portfolio is designed for the **German renewable energy and smart-grid market**, with strong alignment to the **Energiewende**, including solar PV integration, battery storage, EV flexibility, grid stability, heat-pump electrification, and decarbonized energy management.

**Target Market:** Germany | Renewable Energy | Smart Grid | Battery Storage | EV Integration
**LinkedIn:** https://www.linkedin.com/in/oihikaa-arpit-0134083b9/
**Email:** [oihikadatta10@gmail.com](mailto:oihikadatta10@gmail.com)

---
## 🌱 Focus Areas

### ⚡ Renewable Energy Systems

Designing, simulating, and optimizing renewable energy systems involving solar PV, hydropower concepts, battery energy storage, and hybrid renewable integration for practical energy-management applications.

### ☀️ Solar PV System Design & PVsyst

Designing and simulating grid-connected and off-grid solar PV systems using **PVsyst**, including load assessment, PV array sizing, battery bank sizing, inverter and MPPT charge controller selection, cable sizing, performance analysis, and techno-economic evaluation following industry-standard engineering practices.

### 🔌 Smart Grid & Microgrid Control

Developing control-oriented models for microgrids, district energy systems, grid-support strategies, and renewable energy coordination under operational constraints.

### 🔋 Battery Energy Storage Systems (BESS)

Modeling battery state of charge, charging/discharging behavior, battery sizing, grid import reduction, self-consumption improvement, and degradation-aware energy management.

### 🚗 EV Charging & Vehicle-to-Grid (V2G)

Analyzing EV charging flexibility, vehicle-to-grid support, battery degradation cost, tariff sensitivity, and the role of EVs in future distributed energy systems.

### ☀️ Solar PV Techno-Economics

Evaluating rooftop solar PV and PV-BESS systems through energy yield analysis, load matching, self-consumption, self-sufficiency, cost savings, payback period, LCOE, and CO₂ emission reduction.

### 📊 Grid Frequency Forecasting

Building data-driven forecasting models for short-term grid-frequency deviation prediction using weather features, renewable generation proxies, and machine learning techniques.

### 🐍 Python-Based Energy Simulation & Optimization

Using Python, Pandas, NumPy, Matplotlib, Plotly, optimization frameworks, machine learning, and energy datasets to develop reproducible renewable energy simulations, techno-economic analyses, and smart energy management solutions.


---

# ⚡ Flagship Projects

## 1.⚡ Degradation-Aware MPC for a Freiburg Renewable District Microgrid 🇩🇪

### PV | BESS | EV Charging | Heat-Pump Flexibility | AC Grid Validation | Battery Aging

**Repository:** https://github.com/oihika/Degradation-Aware-MPC-for-a-Freiburg-Renewable-District-Microgrid

**Degradation-Aware MPC for a Freiburg Renewable District Microgrid** is an advanced Germany-focused renewable energy optimization project that develops a **Model Predictive Control (MPC)** framework for a representative district microgrid in Freiburg, Germany.

The project focuses on intelligent coordination of **solar PV, wind generation, battery energy storage, EV charging, V2G-style flexibility, heat-pump demand, dynamic electricity prices, carbon-aware dispatch, and grid constraints**. It is designed to demonstrate how renewable districts can be operated more efficiently while reducing energy cost, CO₂ emissions, peak grid import, battery degradation, voltage violations, and feeder congestion.

---

### 🌍 Project Scope

The simulated microgrid integrates:

* ☀️ Solar PV generation
* 🌬️ Wind generation
* 🔋 Battery Energy Storage System
* 🚗 EV charging and V2G-style flexibility
* 🏠 Heat-pump demand flexibility
* ⚡ Grid import and export
* 📉 Dynamic electricity price response
* 🌱 Carbon-aware dispatch
* 🔌 Feeder congestion and voltage validation
* 🧠 Rainflow-based battery aging analysis

The system compares conventional operation with an optimization-based control strategy to show the value of smart energy management in renewable-rich districts.

---

### 🧠 Methodology

The project uses a degradation-aware MPC approach, where dispatch decisions are optimized over a rolling time horizon. The controller coordinates generation, storage, flexible demand, and grid exchange while considering technical and economic constraints.

```text
PV + Wind + Load + EV + Heat Pump Forecasts
                  ↓
       Degradation-Aware MPC Optimizer
                  ↓
 Battery Dispatch | EV Charging | Heat-Pump Flexibility | Grid Exchange
                  ↓
 Cost | CO₂ | Battery Aging | Peak Import | Voltage | Feeder KPIs
```

---

### 🛠️ Technologies & Methods

* Python
* Pandas and NumPy
* Matplotlib / Plotly
* CVXPY optimization
* Model Predictive Control
* Battery SOC modelling
* Rainflow battery aging analysis
* Renewable generation forecasting
* Dynamic tariff response
* Carbon-aware dispatch
* pandapower / OpenDSS validation scope

---

### 📊 Key Outcomes

This project demonstrates:

* Optimization-based renewable district energy management
* Cost-aware and carbon-aware dispatch
* Battery lifetime-aware operation
* EV and heat-pump flexibility coordination
* Grid import/export reduction
* Peak-load management
* Feeder congestion and voltage-constraint awareness
* Germany-relevant smart-grid application

---

### 🇩🇪 Germany Relevance

This project is strongly aligned with Germany’s **Energiewende** and the technical challenges of integrating distributed renewable energy, battery storage, electric mobility, and heat-pump electrification into local distribution networks.

By using **Freiburg, Germany** as the reference location, the project connects renewable energy simulation with practical German energy-transition themes such as smart grids, PV expansion, EV-grid integration, residential flexibility, grid congestion management, and carbon reduction.

It is relevant to MSc and professional domains including:

* Renewable Energy Systems
* Smart Grid Engineering
* Energy Management
* Electrical Power Engineering
* Sustainable Energy Technologies
* E-Mobility and Grid Integration
* Battery Storage and Power Electronics

---

### 🌱 Portfolio Value

This project is one of the strongest technical projects in my renewable energy portfolio because it combines:

* renewable energy modelling
* optimization and control
* battery storage operation
* EV charging flexibility
* heat-pump demand response
* grid constraint validation
* battery aging awareness
* Germany-focused energy transition analysis

It reflects my interest in applying Python, control systems, and energy analytics to real-world renewable energy and smart-grid challenges.

---

### ⚠️ Limitations

This is an academic and portfolio-level simulation. Some datasets, including district load, EV demand, heat-pump demand, electricity prices, carbon intensity, and renewable generation profiles, may be simplified or assumption-based.

The AC grid validation, feeder congestion checks, voltage analysis, and OpenDSS/pandapower components are designed as validation layers, not as certified industrial grid studies. Battery aging is represented through a simplified rainflow-based approach rather than a full electrochemical battery model.

---

### 🚀 Future Scope

Future enhancements may include:

* Real Freiburg weather data from PVGIS or NASA POWER
* Longer simulations covering weekly, monthly, and annual operation
* More realistic EV mobility and charging profiles
* Detailed heat-pump thermal demand modelling
* Stronger pandapower-based AC load-flow validation
* OpenDSS-based unbalanced feeder analysis
* Improved battery degradation and cycle-life cost modelling
* Stochastic forecasting for PV, load, EV demand, prices, and carbon intensity
* Interactive Streamlit dashboard
* Comparison of rule-based, cost-only MPC, carbon-aware MPC, and degradation-aware MPC

---

### Repository Tags

`Python` `CVXPY` `Pandas` `NumPy` `Matplotlib` `Renewable Energy` `Microgrid` `Model Predictive Control` `Battery Storage` `Battery Degradation` `EV Charging` `V2G` `Heat Pumps` `Smart Grid` `Freiburg` `Germany` `Energiewende`

---
 ## 2. ⚡ Off-Grid Solar PV System Design and Techno-Economic Analysis using PVsyst

**Off-Grid Solar PV | Battery Energy Storage | PVsyst | Battery Sizing | Economic Analysis | Standalone Renewable Energy System**

**Repository:**
https://github.com/oihika/OffGrid-PV-System-Design-PVsyst

**Off-Grid Solar PV System Design and Techno-Economic Analysis using PVsyst** is a comprehensive engineering project that demonstrates the complete design of a standalone solar photovoltaic (PV) system for a residential load in Bilhari, Madhya Pradesh, India.

The project applies industry-standard engineering practices using **PVsyst** to design and validate an off-grid solar power system capable of supplying electrical energy independently from the utility grid. It integrates detailed load assessment, PV array sizing, battery bank sizing, inverter selection, MPPT charge controller sizing, cable sizing, system losses, and techno-economic evaluation into a complete renewable energy system design.

The objective is to develop a technically reliable, energy-efficient, and economically feasible off-grid PV system while following practical engineering design standards used in the renewable energy industry.

---

## 🌞 Project Overview

The project simulates the complete design workflow of an off-grid photovoltaic power system by integrating:

☀️ Daily load assessment and energy-demand analysis

🔋 Battery Energy Storage System (BESS) sizing

⚡ Solar PV array sizing using PVsyst

🔌 Inverter sizing and DC/AC system configuration

📈 MPPT charge controller sizing

⚙️ Cable sizing and voltage-drop verification

📉 System-loss assessment and performance evaluation

💰 Techno-economic analysis of the complete system

The final system configuration is designed to provide reliable energy supply while considering battery autonomy, depth of discharge (DoD), temperature correction, and overall system efficiency.

---

## 🏗️ System Design Workflow

Residential Electrical Load
↓
Daily Energy Assessment
↓
Battery Bank Sizing
↓
PV Array Sizing (PVsyst)
↓
MPPT Charge Controller Selection
↓
Inverter Selection
↓
Cable & Protection Design
↓
Performance Simulation
↓
Techno-Economic Evaluation

---

## 🛠️ Technologies and Methods

• PVsyst

• Solar PV System Design

• Load Assessment

• PV Array Sizing

• Battery Bank Sizing

• Battery Autonomy Analysis

• Depth of Discharge (DoD) Analysis

• MPPT Charge Controller Sizing

• Inverter Sizing

• Cable Sizing

• Voltage Drop Assessment

• Performance Ratio Evaluation

• Energy Yield Analysis

• Techno-Economic Analysis

---

## 📊 Key Features

✔ Complete off-grid PV system engineering

✔ Load profile and daily energy demand analysis

✔ PV array sizing using PVsyst

✔ Battery sizing considering DoD and temperature correction

✔ Series and parallel battery-bank configuration

✔ Inverter and MPPT controller selection

✔ Cable sizing and electrical protection considerations

✔ Performance and energy-yield evaluation

✔ Economic feasibility assessment

✔ Engineering documentation and design validation

---

## 🌱 Portfolio Value

This project demonstrates my practical understanding of professional solar PV engineering and complements my Python-based renewable energy simulations by incorporating an industry-standard software platform widely used in commercial solar projects.

It highlights my ability to:

• Design complete off-grid photovoltaic systems

• Perform engineering calculations for battery storage systems

• Configure PV arrays and battery banks

• Select inverters and MPPT charge controllers

• Evaluate technical and economic performance

• Apply renewable energy engineering principles using professional software

This project strengthens my portfolio by combining theoretical renewable energy knowledge with practical engineering design methods used in solar EPC, consulting, and project development.

---

## 🇩🇪 Germany Relevance

Although the case study is based in India, the engineering methodology is directly applicable to international renewable energy projects.

The project demonstrates skills relevant to Germany's renewable energy sector, including:

• Solar PV System Engineering

• Battery Energy Storage Systems (BESS)

• Standalone and Hybrid Renewable Energy Systems

• PV Performance Simulation

• Energy System Design

• Renewable Energy Project Engineering

• Sustainable Energy Technologies

The experience gained through PVsyst complements my Python-based renewable energy projects and reflects the multidisciplinary skills required for modern solar engineering and the ongoing energy transition.

---

## ⚠️ Limitations

This project is an academic and portfolio-level engineering design. Certain assumptions—including load profile, component selection, battery specifications, and economic parameters—are based on the design scenario and available project data.

The PVsyst simulation is intended to demonstrate engineering methodology and system optimization rather than represent a commercial installation or certified EPC design.

---

## 🚀 Future Scope

Future enhancements may include:

• Integration of real meteorological datasets from PVGIS or NASA POWER

• Grid-connected and hybrid PV-BESS configurations

• Lithium-ion battery comparison with lead-acid systems

• Battery degradation and lifecycle-cost analysis

• Sensitivity analysis for PV size, battery capacity, and system losses

• Advanced financial analysis including LCOE, NPV, and IRR

• Integration with Python-based optimization and forecasting models

• Comparative studies between rule-based sizing and optimization-based design

---

**Repository Tags**

PVsyst • Solar PV • Off-Grid Solar • Renewable Energy • Battery Energy Storage • BESS • PV Array Sizing • Battery Sizing • MPPT • Inverter Sizing • Cable Sizing • Techno-Economic Analysis • Solar Engineering • Energy Yield • Electrical Engineering • Sustainable Energy

-----
## 3. 🔋 Battery Degradation-Aware PV-BESS Energy Management and Sizing for Munich Households

### Solar PV | Battery Storage | Degradation Analysis | LCOE | Payback | Second-Life EV Batteries

**Repository:** https://github.com/oihika/Battery-Degradation-Aware-PV-BESS-Energy-Management-and-Sizing-for-Munich-Households

**Battery Degradation-Aware PV-BESS Energy Management and Sizing for Munich Households** is a Python-based renewable energy simulation and optimization project focused on residential solar PV and battery storage systems in **Munich, Germany**.

The project analyzes how different battery sizes and battery technologies affect household energy independence, grid import/export, long-term battery aging, replacement timing, payback period, and levelized cost of energy. It is designed to support technically and economically informed battery-sizing decisions for German solar households.

---

### 🌞 Project Overview

This project simulates a residential **PV-BESS system** for Munich households by combining solar PV generation, household electricity demand, battery operation, grid interaction, and long-term degradation analysis.

The model evaluates:

* ☀️ Solar PV generation
* 🏠 Residential household load demand
* 🔋 Battery charging and discharging
* 📊 State of Charge analysis
* 📉 Depth of Discharge analysis
* 🧠 15-year battery degradation
* 🔁 Battery replacement timing
* 💶 Payback period
* ⚡ LCOE impact
* 📐 Battery sizing optimization
* ♻️ New Li-ion vs second-life EV battery comparison
* 📈 Frequency-support style operational plots

The objective is to identify an economical and technically reliable battery size for Munich households while considering long-term battery aging and lifecycle cost.

---

### 📊 System Architecture

```text
🌍 Munich Solar Resource Assumption
            ↓
☀️ PV Generation Model
            ↓
🏠 Residential Load Profile
            ↓
⚡ Hourly Energy Management Simulation
       ↙                    ↘
🔋 Battery Storage       🔌 Grid Import/Export
       ↓                    ↓
📉 SOC, DOD, Degradation, LCOE and Payback Analysis
```

---

### 🛠️ Technologies and Methods

* Python
* Pandas
* Matplotlib
* PV generation simulation
* Residential load modelling
* Battery SOC and DOD tracking
* Battery degradation modelling
* Battery sizing analysis
* Payback period calculation
* LCOE estimation
* New Li-ion vs second-life EV battery comparison
* Long-term techno-economic analysis

---

### 📊 Key Features

* Hourly PV-BESS energy management simulation
* Munich household solar-resource assumption
* Residential demand and grid interaction analysis
* Battery charging/discharging strategy
* SOC and DOD visualization
* 15-year battery degradation curve
* Battery replacement timing estimation
* Battery size comparison
* Payback period and LCOE analysis
* Second-life EV battery comparison
* Grid import/export and energy-balance plots

---

### 🇩🇪 Germany Relevance

This project is strongly aligned with Germany’s **Energiewende**, especially the growing role of rooftop solar PV, residential battery storage, energy independence, and self-consumption optimization.

For German households, PV-BESS systems can reduce grid dependency and increase the use of locally generated solar electricity. However, battery degradation, replacement cost, and system sizing strongly affect long-term economic performance. This project addresses these practical concerns by combining technical battery operation with lifecycle-oriented techno-economic analysis.

The project is relevant to MSc and professional areas such as:

* Renewable Energy Systems
* Battery Energy Storage Systems
* Solar PV Techno-Economics
* Smart Grid Engineering
* Energy Management
* Power Electronics and Storage
* Sustainable Energy Technologies

---

### 🌱 Portfolio Value

This project demonstrates my ability to connect renewable energy simulation with battery lifecycle analysis and economic decision-making.

It highlights skills in:

* PV-BESS system modelling
* battery SOC and DOD analysis
* degradation-aware energy management
* storage sizing optimization
* lifecycle cost evaluation
* payback and LCOE calculation
* Python-based renewable energy simulation
* Germany-focused residential energy analysis

It strengthens my renewable energy portfolio by showing not only how a PV-BESS system operates, but also how battery aging affects long-term technical and financial performance.

---

### ⚠️ Limitations

This project is an academic and portfolio-level simulation. Solar generation, household load, tariff assumptions, battery cost, degradation behavior, and second-life battery parameters may be simplified or assumption-based.

The battery degradation model is designed for educational lifecycle analysis and does not represent a full electrochemical aging model. Frequency-support plots are conceptual and do not represent certified grid-service qualification.

---

### 🚀 Future Scope

Future improvements may include:

* Real Munich solar data from PVGIS or NASA POWER
* Real German household load profiles
* Dynamic electricity tariff integration
* Carbon-intensity-based battery dispatch
* More detailed battery degradation modelling
* Temperature-dependent degradation effects
* Seasonal and annual PV-BESS performance comparison
* Sensitivity analysis for battery size, PV size, tariff, and battery cost
* Streamlit dashboard for interactive sizing decisions
* pandapower-based grid impact validation
* Comparison of rule-based, cost-optimized, and degradation-aware dispatch strategies

---

### Repository Tags

`Python` `Pandas` `Matplotlib` `Solar PV` `Battery Energy Storage` `PV-BESS` `Battery Degradation` `SOC` `DOD` `LCOE` `Payback Period` `Battery Sizing` `Second-Life EV Battery` `Munich` `Germany` `Energiewende`

-----

## 4.  ⚡ Jabalpur Hydro–Solar–Battery Hybrid Energy Simulation

### Hydro-PV-BESS Energy Management System Inspired by Rani Avanti Bai Hydel Power Station

**Repository:** https://github.com/oihika/Hydro-PV-BESS-Energy-Management-System-JABALPUR-RANI-AVANTI-BAI-HYDEL-POWER-PLANT-2-45mw

**Jabalpur Hydro–Solar–Battery Hybrid Energy Simulation** is a Python-based renewable energy dispatch project that models a hybrid energy system for **Jabalpur, India**, integrating solar photovoltaic generation, battery energy storage, hydropower reserve, and fossil grid fallback.

The hydropower reserve concept is inspired by vocational training exposure at **Rani Avanti Bai Hydel Power Station, Bargi Nagar, Jabalpur**, with reference to the plant’s **2 × 45 MW hydel generation setup**. The project connects field-level hydropower learning with Python-based energy simulation, hybrid renewable dispatch, and SCADA-style monitoring.

---

### 🌞 Project Overview

This project simulates a **24-hour energy dispatch strategy** that prioritizes renewable energy sources before using fossil grid backup.

The system integrates:

* ☀️ **Solar PV generation** for daytime renewable supply
* 🔋 **Battery Energy Storage System** for charging, discharging, and SOC tracking
* ⚡ **Hydropower reserve** inspired by Rani Avanti Bai Hydel Power Station
* 🔌 **Fossil grid fallback** for unmet demand after renewable dispatch
* 🖥️ **SCADA-style monitoring prototype** for visualizing system operation
* 📄 **Vocational training report attachment** connecting field exposure with the simulation model

---

### 🏗️ System Architecture

```text
        ☀️ Solar PV Generation
                 ↓
        ⚡ Energy Dispatch Logic
          ↙        ↓        ↘
   🔋 Battery   ⚡ Hydro   🔌 Fossil Backup
          \        |        /
           → 🏠 Load Demand
```

The dispatch logic follows this priority:

```text
Solar PV → Battery Storage → Hydropower Reserve → Fossil Grid Fallback
```

---

### 🛠️ Technologies Used

* Python
* Pandas
* Matplotlib
* Energy dispatch logic
* Battery SOC simulation
* Renewable energy modelling
* SCADA-style monitoring prototype
* Vocational training-based project documentation

---

### 📊 Key Features

* 24-hour hybrid renewable energy dispatch simulation
* Solar PV generation and load matching
* Battery charging and discharging analysis
* Battery state-of-charge tracking
* Hydropower reserve contribution
* Fossil grid fallback calculation
* Renewable share and grid-dependency analysis
* SCADA-style monitoring view prototype
* Vocational training report attachment for academic documentation

---

### 🖥️ SCADA-Style Monitoring Prototype

The project includes a simplified SCADA-style monitoring view to represent operational visibility of the hybrid energy system.

The monitoring prototype displays:

* Hourly load demand
* Solar PV contribution
* Battery charge/discharge status
* Battery SOC level
* Hydropower reserve contribution
* Fossil grid fallback requirement
* Source-wise energy mix
* Renewable supply share
* Operating status and alerts

This is not an industrial SCADA system. It is an academic prototype designed to show how renewable energy dispatch, source status, and grid fallback can be monitored in a structured way.

---

### 📄 Vocational Training Connection

This project is inspired by practical exposure gained during vocational training at **Rani Avanti Bai Hydel Power Station**. The training introduced key concepts such as hydropower generation, turbine-generator operation, control room monitoring, SCADA observation, transformers, auxiliary systems, switchyard operation, and grid evacuation.

The project extends this learning by combining hydropower concepts with modern renewable energy technologies such as solar PV, battery storage, and hybrid energy management.

---

### 🌱 Portfolio Value

This project demonstrates practical understanding of:

* Hybrid renewable energy systems
* Hydropower-supported energy dispatch
* Solar PV and BESS integration
* Battery SOC-based operation
* Grid fallback minimization
* Python-based energy simulation
* SCADA-inspired monitoring design
* Field-learning to portfolio-project conversion

It strengthens my renewable energy portfolio by combining **vocational training exposure**, **Python simulation**, and **hybrid clean-energy system design**.

---

### ⚠️ Limitations

This project is an academic simulation. It does not use real-time SCADA data or confidential plant operation data. The hydropower reserve is represented through a simplified model inspired by field learning, not by actual dispatch records from the plant.

The solar PV, load demand, battery parameters, and fallback logic may use synthetic or assumed values for educational modelling.

---

### 🚀 Future Scope

Future improvements may include:

* Real Jabalpur solar irradiance data using NASA POWER or PVGIS
* Extended simulation from 24 hours to monthly or annual analysis
* Improved battery degradation modelling
* More realistic hydropower reserve operation
* Streamlit-based interactive dashboard
* Advanced SCADA-style visualization
* Grid stability and load-flow validation
* Economic and CO₂ reduction analysis
* Comparison between rule-based and optimization-based dispatch

---

### Repository Tags

`Python` `Pandas` `Matplotlib` `Renewable Energy` `Hydropower` `Solar PV` `Battery Energy Storage` `BESS` `Energy Dispatch` `SCADA Prototype` `Jabalpur` `Rani Avanti Bai Hydel Power Station`

# 🇩🇪 Germany Relevance

This portfolio is aligned with Germany’s **Energiewende** priorities: renewable energy integration, rooftop solar PV expansion, battery storage deployment, EV charging flexibility, heat-pump electrification, grid stability, and decarbonized energy management. The projects combine energy engineering concepts with Python-based simulation, optimization, forecasting, and monitoring to reflect challenges relevant to renewable energy developers, grid operators, EV-infrastructure companies, and energy-technology teams in Germany.

---

# ⚠️ Limitations

These projects are academic and portfolio-level simulations. Some household load profiles, EV demand patterns, tariff assumptions, battery parameters, hydropower reserve logic, and grid fallback values are synthetic or simplified for educational modeling.

The SCADA-style view in the Jabalpur Hydro–Solar–Battery project is a **monitoring prototype**, not a real industrial SCADA system. It is intended to demonstrate dashboard structure, operational visualization, energy-source status, alerts, and dispatch monitoring.

Real-time plant data from Rani Avanti Bai Hydel Power Station is not used due to access limitations. The vocational training report is included as field-exposure documentation, while the simulation is an independent academic model inspired by the training experience.

---

# 🚀 Future Scope

Planned future enhancements include:

* Add real weather data from PVGIS, NASA POWER, or German open energy datasets.
* Improve battery degradation modeling using rainflow cycle counting and lifetime-cost estimation.
* Add pandapower-based AC load-flow validation.
* Add OpenDSS-based unbalanced feeder validation for distribution-grid studies.
* Extend simulations from 24-hour operation to weekly, monthly, and annual studies.
* Integrate dynamic electricity tariffs and carbon-intensity-based dispatch.
* Improve SCADA-style dashboards with clearer KPIs, operating alerts, source-priority logic, and fault-status views.
* Add realistic EV charging, heat-pump, and household load profiles.
* Compare rule-based dispatch with optimization-based control.
* Develop IEEE-style project reports for academic and professional presentation.
---

## 5.☀️ Solardach Energie Dashboard

### Rooftop PV-BESS Analysis for German Cities

**Repository:** https://github.com/oihika/Solardach-Energie-Dashboard-Rooftop-PV-BESS-Analysis-for-German-Cities

**Solardach Energie Dashboard** is an interactive Python-based renewable energy analytics project designed to simulate and evaluate the performance of a residential rooftop **Solar PV + Battery Energy Storage System (PV-BESS)** across selected German cities.

The project combines solar energy modelling, household demand analysis, battery storage simulation, grid interaction, cost comparison, and sustainability metrics into one decision-support workflow for residential energy management.

### Key Features

* ☀️ Hourly solar irradiance-based PV generation analysis
* 🏠 Residential electricity demand modelling
* 🔋 Battery charging, discharging, and SOC simulation
* ⚡ Grid import and export analysis
* 💶 German electricity tariff and savings comparison
* 📉 Payback period estimation
* 🌱 CO₂ emission reduction calculation
* 📊 Interactive dashboard-style visualization

### Technical Scope

This project uses **Python, Pandas, Matplotlib/Plotly, and energy simulation logic** to analyze how rooftop solar PV and battery storage can improve household self-consumption, reduce grid dependency, lower electricity costs, and support Germany’s clean energy transition.

### Germany Relevance

The project is aligned with Germany’s **Energiewende** by focusing on rooftop solar expansion, residential battery storage, self-consumption improvement, grid import reduction, and household-level decarbonization. It demonstrates how data-driven PV-BESS analysis can support smarter residential energy decisions in German cities.

### Portfolio Value

This project highlights my skills in renewable energy analytics, solar PV modelling, battery storage simulation, techno-economic assessment, Python-based dashboard development, and sustainability-focused energy optimization.

---

## 5. 🚗 Techno-Economic Analysis of Smart EV Charging and Vehicle-to-Grid Integration for German Solar Households

### Smart EV Charging | V2G | Solar PV | Battery Degradation | German Energy Transition

**Repository:** https://github.com/oihika/Techno-Economic-V2G-Analysis-for-German-Cities

**Techno-Economic Analysis of Smart EV Charging and Vehicle-to-Grid Integration for German Solar Households** is a Python-based renewable energy and e-mobility simulation project focused on residential solar households in Germany.

The project evaluates how electric vehicles can be managed more intelligently through **unmanaged charging, smart charging, and vehicle-to-grid operation**. It combines rooftop solar PV generation, household demand, EV charging demand, dynamic electricity pricing, grid import/export behavior, EV state-of-charge tracking, CO₂ emissions, battery degradation cost, and V2G benefit analysis into one techno-economic workflow.

---

### 🌞 Project Overview

This project simulates EV energy management for German solar households by comparing different charging strategies:

* **Unmanaged EV charging:** EV charges without optimization, often increasing peak grid demand.
* **Smart EV charging:** EV charging is shifted to lower-cost or higher-solar-generation periods.
* **Vehicle-to-grid operation:** EV battery supports the household or grid during high-price or high-demand periods.

The objective is to study whether smart charging and V2G can reduce electricity cost, improve solar self-consumption, reduce peak grid demand, lower CO₂ emissions, and provide economic value after considering battery degradation cost.

---

### ⚡ System Components

The model analyzes:

* ☀️ Rooftop solar PV generation
* 🏠 Residential household electricity demand
* 🚗 EV charging demand
* 🔋 EV battery state of charge
* ⚡ Grid import and export
* 💶 Dynamic electricity pricing
* 🌱 CO₂ emissions impact
* 📉 Peak demand reduction
* 🧠 Battery degradation cost
* 📊 Net V2G benefit

---

### 🛠️ Technologies and Methods

* Python
* Pandas
* Matplotlib
* Energy simulation logic
* EV state-of-charge tracking
* Smart charging strategy
* V2G dispatch analysis
* Techno-economic modelling
* CO₂ emissions calculation
* Battery degradation cost estimation
* IEEE-style report output structure

---

### 📊 Key Features

* Comparison of unmanaged charging, smart charging, and V2G operation
* Hourly EV battery SOC simulation
* Solar PV self-consumption analysis
* Grid import/export calculation
* Peak grid demand reduction analysis
* Dynamic electricity tariff response
* CO₂ emission comparison
* Battery degradation cost estimation
* Net economic benefit calculation for V2G
* Visual plots and IEEE-style project reporting

---

### 🇩🇪 Germany Relevance

This project is highly relevant to Germany’s **Energiewende**, where rooftop solar PV, electric mobility, residential flexibility, and smart grid operation are becoming increasingly important.

As EV adoption grows, unmanaged charging can increase stress on distribution grids. Smart charging and V2G can help German households use more local solar energy, reduce grid peaks, improve energy flexibility, and support decarbonization goals. This project demonstrates how EVs can act not only as transportation assets but also as flexible energy resources in solar-powered residential systems.

---

### 🌱 Portfolio Value

This project demonstrates my ability to combine renewable energy analytics, EV-grid integration, techno-economic modelling, and Python-based simulation. It reflects practical understanding of how residential solar PV, EV charging, battery degradation, and grid interaction can be evaluated together for future smart energy systems.

It is especially relevant for roles, internships, and MSc pathways related to:

* Renewable Energy Systems
* Smart Grid Engineering
* EV Charging Infrastructure
* E-Mobility and Grid Integration
* Energy Management
* Battery Storage and Power Electronics
* Sustainable Energy Technologies

---

### ⚠️ Limitations

This project is an academic and portfolio-level simulation. Some inputs, such as household demand, EV arrival/departure behavior, electricity prices, CO₂ intensity, PV generation, and battery degradation cost, may be simplified or assumption-based.

The V2G model is designed for techno-economic analysis and does not represent a certified grid-interconnection study. Battery degradation is estimated at a simplified cost level rather than through a full electrochemical battery aging model.

---

### 🚀 Future Scope

Future enhancements may include:

* Real German household load and EV mobility datasets
* City-wise solar PV profiles using PVGIS or NASA POWER
* Dynamic German electricity market price integration
* Carbon-intensity-based EV charging optimization
* More detailed EV battery degradation modelling
* Distribution-grid impact analysis using pandapower
* Comparison across multiple German cities
* Streamlit dashboard for interactive scenario analysis
* Sensitivity analysis for tariff rates, battery size, EV usage, and V2G compensation
* IEEE-style project report with figures, KPIs, and references

---

### Repository Tags

`Python` `Pandas` `Matplotlib` `EV Charging` `Vehicle-to-Grid` `V2G` `Solar PV` `Smart Charging` `Battery Degradation` `Germany` `Energiewende` `Techno-Economic Analysis` `Renewable Energy` `Smart Grid`


# 📫 Contact & Availability

I am open to **renewable energy roles, internships, research collaborations, project opportunities, and entry-level energy-system positions** related to smart grids, battery storage, EV integration, PV-BESS analysis, hybrid renewable systems, and Python-based energy simulation.

**LinkedIn:** https://www.linkedin.com/in/oihikaa-arpit-0134083b9/
**Email:** [oihikadatta10@gmail.com](mailto:oihikadatta10@gmail.com)

### Clean Energy | Smart Grids | Storage | EV Flexibility | Hybrid Renewable Systems | Germany-Focused Energy Transition
