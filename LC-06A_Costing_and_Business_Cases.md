# LC-06A_Costing_and_Business_Cases

```yaml
title: LC-06A — Costing & Business Cases
applicability: [LC-06]
lc06_subaudience: LC-06A
audience_type: costing_business_cases
linked_axes: [O, P]
linked_ata:
  - ATA_00_General
  - ATA_01_Operations_Information
  - ATA_04_Airworthiness_Limitations
  - ATA_05_Time_Limits_Maintenance_Checks
linked_lc_channels: 
  [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
confidentiality: INTERNAL_FINANCIAL
status: Active
```

---

# LC-06A — Costing & Business Cases

**Subchannel of LC-06 — Resources & Finance**
**Scope:** CAPEX/OPEX models, business case formulation, unit cost modelling, ROI, NPV, and long-term economic viability for AMPEL360 Q100 (and family variants Q80/Q120).

LC-06A provides the **financial intelligence layer** of AMPEL360, ensuring that strategic, engineering, certification, AI, operational and industrialization decisions are matched with **robust, certified financial modelling**.

It is the authoritative source for **program economics**, feeding roadmap decisions (LC-05A), governance (LC-05B), and risk analysis (LC-05C).

---

# 1. Mission & Scope

## 1.1 Mission

To establish and maintain the **economic baseline** of AMPEL360 through:

* Verified CAPEX & OPEX models
* Forward-looking business cases with NPV/ROI analysis
* Unit cost estimation (aircraft, infrastructure, energy loops)
* Cost-risk integration (with LC-05C)
* Financial evaluation of design, certification, operations, and AI decisions
* Alignment with sustainability and circularity economics (ATA 85–88)

LC-06A ensures AMPEL360 remains **economically viable, investable, and strategically aligned**, while meeting safety, certification, and sustainability commitments.

---

## 1.2 In / Out of Scope

### In Scope (LC-06A)

* CAPEX/OPEX modelling (aircraft + ground + digital stack)
* Unit cost modelling (per aircraft, per BWB component, per mission)
* Program business cases (Q100 baseline + variants)
* ROI/NPV/payback models
* Financial scenario & sensitivity modelling
* Supply chain cost modelling (with LC-06B)
* Total Cost of Ownership (TCO) for operators
* Cost dependencies (design, certification, operations, AI models)

### Out of Scope

* Supply chain structures and ramp-up → LC-06B
* Funding & investment strategy → LC-06C
* Engineering cost drivers (detailed level) → LC-01 inputs
* Certification cost structures → LC-02 integration
* Operational cost modelling → LC-03 input data

---

# 2. Financial Modelling Framework

LC-06A establishes a **consistent model stack** for costs and business viability.

## 2.1 Cost Dimensions

| Dimension               | Examples                                                       |
| ----------------------- | -------------------------------------------------------------- |
| **CAPEX**               | Airframe, propulsion, H₂ systems, factory cells, digital infra |
| **OPEX**                | Energy cost (H₂/electric), maintenance, crew, GSE, AI/cloud    |
| **Lifecycle Cost**      | Development → certification → production → EIS → sustainment   |
| **Sustainability Cost** | Circularity, CO₂ capture, ANCHORS logistics                    |
| **Digital/AI Cost**     | DPP registry, training costs, inference infra, monitoring      |

## 2.2 Cost Breakdown Structure (CBS)

AMPEL360 uses a canonical multi-axis CBS:

* **Aircraft CBS** (airframe, systems, propulsion, energy storage)
* **Infrastructure CBS** (H₂ production, logistics, GSE, circularity ops)
* **Digital CBS** (DPP, UTCS, AI/ML cloud, CAOS systems)
* **Operational CBS** (turnaround, crew, maintenance, reliability)
* **Industrial CBS** (factory, automation, supply chain)

CBS entries include:

* cost element ID
* UTCS identity
* owner domain (LC channel)
* cost type (CAPEX/OPEX/R&D/recurring)
* cost driver(s) and dependencies

---

# 3. Business Case Structure

## 3.1 Required Business Case Components

Each business case (e.g., Q100 baseline, H₂ infra, circularity module) must include:

* **Scope & assumptions** (with UTCS ID)
* **Market analysis & demand modelling**
* **CAPEX/OPEX projections**
* **Revenue modelling** (direct + indirect + sustainability-linked)
* **NPV, IRR, ROI, payback calculations**
* **Sensitivity analysis & scenario modelling**
* **Risk-adjusted economics** (input from LC-05C)
* **Regulatory, environmental and sustainability constraints**
* **Decision recommendation**

## 3.2 Economic KPIs

| KPI                            | Description                                        |
| ------------------------------ | -------------------------------------------------- |
| **ROI**                        | Return on investment across lifecycle              |
| **NPV (Discounted)**           | Long-term project viability                        |
| **IRR**                        | Internal rate of return                            |
| **Unit Cost**                  | Cost per aircraft / per mission / per energy cycle |
| **Cash Flow Profile**          | Development → certification → production           |
| **Payback Period**             | Investment recovery timeframe                      |
| **Sustainability Value Index** | Economic value of CO₂-negative ops                 |

---

# 4. Cost Models (AMPEL360-Specific)

AMPEL360 introduces cost categories not present in conventional aircraft programs.

## 4.1 Hydrogen & Energy Systems

Cost model includes:

* H₂ production (green electrolysis)
* Storage & compression
* Airport H₂ logistics
* Energy return cycles (CO₂ → carbon units, ANCHORS routing)
* Powertrain hybridization cost impacts

## 4.2 Circularity Infrastructure (ATA 85–88)

Costs related to:

* CO₂ capture units
* Carbon synthesis modules
* Material recovery / remanufacturing
* Reverse logistics
* Energy & emissions incentives (IFRS/SFDR value integration)

## 4.3 AI/ML & Digital Twin Stack

Costs include:

* Training & inference compute
* DPP registry & UTCS identity storage
* CAOS orchestration
* Safety-critical AI validation
* Model monitoring & audit automation

---

# 5. Sensitivity & Scenario Analysis

LC-06A performs structured scenario modelling:

## 5.1 Scenario Types

| Scenario                              | Description                                |
| ------------------------------------- | ------------------------------------------ |
| **Cost Escalation Scenario**          | Supply chain or energy price shocks        |
| **Certification Delay Scenario**      | Extension of P2/P3 phases                  |
| **Design Change Scenario**            | New architecture or subsystem variant      |
| **Operational Demand Scenario**       | Load factor and mission frequency changes  |
| **AI Performance Scenario**           | ML model reliability impacts on operations |
| **Sustainability Incentive Scenario** | Carbon credits or emissions taxes changes  |

## 5.2 Sensitivity Analysis Tools

* Tornado/sensitivity charts
* Monte Carlo simulations
* Break-even analysis
* Multivariate elasticity checks
* Risk-adjusted NPV curves

All models include **UTCS tags** for cross-version comparability.

---

# 6. Decision-Support Outputs

LC-06A provides financial insight to:

* **Program Board** (strategic decisions)
* **Program CCB** (scope changes)
* **Engineering & Certification Boards** (design/cert choices)
* **AI Governance Board** (cost of AI lifecycle decisions)
* **Operations Board** (cost impact of procedures)
* **Investors / external bodies** (optional summaries via LC-06C)

Outputs include:

* Cost dashboards
* Unit cost calculators
* Full business cases (PDF/Markdown)
* NPV/ROI monthly refresh
* Forecast & variance reports
* “Cost of Delay” indicators

---

# 7. Cross-Channel Interfaces

| LC Channel | Interface with LC-06A                                |
| ---------- | ---------------------------------------------------- |
| **LC-01**  | Design impacts on cost (mass, complexity, materials) |
| **LC-02**  | Certification effort, testing cost drivers           |
| **LC-03**  | Operational costs, H₂/GSE economics                  |
| **LC-04**  | AI/ML compute cost, DPP/Digital infra cost           |
| **LC-05A** | Portfolio/roadmap financial inputs                   |
| **LC-05B** | Policy-driven financial constraints                  |
| **LC-05C** | Risk-adjusted financial models                       |
| **LC-06B** | Supply chain and industrialization cost inputs       |
| **LC-06C** | Investment and funding decisions                     |
| **LC-07**  | Public sustainability value proposition              |
| **LC-08**  | Crew cost modelling                                  |
| **LC-09**  | Manufacturing cost (robotics, MES, automation)       |

---

# 8. Templates & Artefacts

Stored under:
**LC-06A/** and **XX-90_Tables_Schemas/Economics/**

Includes:

* CAPEX model template
* OPEX model template
* Unit Cost Calculator
* Business Case Template
* Sensitivity Analysis workbook
* Scenario Simulation scripts
* Economic Metadata Schema (UTCS-compatible)

---

# 9. Related Pages

* [[LC-06_Resources_Finance_Home]]
* [[LC-06B_Supply_Chain_and_Industrialization]]
* [[LC-06C_Investment_and_Funding_Views]]
* [[LC-05A_Program_and_Portfolio_Management]]
* [[LC-05C_Risk_and_Decision_Support]]
* [[UTCS_Overview]]
* [[GenCCC_Overview]]

---

AMPEL360 Q100 — OPT-IN Framework Documentation
LC-06A ensures **economic accountability, forecast quality, and investment-grade insight** across the AMPEL360 program, enabling financially informed decision-making for a safety-critical hydrogen-electric aircraft ecosystem.

© AMPEL360 Program — Internal Financial Use Only.

---
