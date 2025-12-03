## *Applicability: [LC-06]*

💶 **Channel for finance, resources, industrialization, procurement, logistics, and investment views of the AMPEL360 program**

---

## Your Mission

Ensure that the AMPEL360 BWB program is **financially viable**, **industrializable at scale**, and **sustainably resourced**, by:

* Building and maintaining **CAPEX/OPEX and unit-cost models** for aircraft, systems, and operations  
* Designing the **supply chain and industrialization path** (suppliers, factories, automation, logistics)  
* Planning and monitoring **resources**: materials, workforce, energy, circularity assets, digital/AI infra  
* Structuring **investment and funding views** for internal governance and external stakeholders  

LC-06 consumes technical content from LC-01/LC-02 and operational views from LC-03 and turns it into **business cases, industrialization plans, resource roadmaps and investment narratives**.

---

## 0. LC-06 Sub-audiences

LC-06 is structured in three sub-audiences:

| Subchannel                                        | Focus                                                          | Typical Roles                                                                   |
| ------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------|
| [[LC-06A_Costing_and_Business_Cases]]             | Costing, business cases, unit costs, CAPEX/OPEX, ROI          | Controllers, financial analysts, program finance, strategy                      |
| [[LC-06B_Supply_Chain_and_Industrialization]]     | Supply chain, industrialization, ramp-up, logistics           | Procurement, industrialization engineers, supply-chain managers, logistics      |
| [[LC-06C_Investment_and_Funding_Views]]           | Investment strategy, funding rounds, risk/return views        | Program leadership, investors, finance partners, corporate strategy             |

Front-matter for LC-06 documents should, at minimum, include:

```yaml
applicability: [LC-06]
lc06_subaudience: LC-06B   # or LC-06A / LC-06C
finance_scope:
  - Costing
  - Industrialization
  - Investment
````

---

## 1. Primary Content Areas

### 1.1 Lifecycle Folders (XX-00)

From an LC-06 perspective, the most used lifecycle folders are:

| Folder                           | Content                                                      | Typical Artifacts                                              |
| -------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| [[XX-00-03_Requirements]]        | Financial, resource and industrialization requirements       | Target unit cost, ramp-up targets, resource constraints        |
| [[XX-00-09_Production_Planning]] | Industrialization and ramp-up planning                       | Rate plans, ramp-up curves, line capacity assumptions          |
| [[XX-00-11_EIS_Versions_Tags]]   | Entry-into-service baselines and variant tagging             | Version trees, configuration tags with cost/impact annotations |
| [[XX-00-12_Services]]            | Service and support cost perspectives                        | Support models, MRO business models, service contract shells   |
| [[XX-00-14_Ops_Std_Sustain]]     | Sustainability standards and their cost/benefit implications | Carbon-negative targets, circularity assumptions, penalties    |

LC-06 **derives** its financial and resource views from these lifecycle folders, which are co-authored primarily with LC-01 (engineering), LC-02 (certification) and LC-03 (operations & MRO).

### 1.2 Cross-ATA Buckets

LC-06 uses a specific subset of buckets:

| Bucket                   | Purpose for LC-06                                                 | Examples                                                     |
| ------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| [[XX-20_Subsystems]]     | Cost and resource footprints of subsystems across ATA             | System cost breakdown, component cost drivers                |
| [[XX-50_Structures]]     | Structural and airframe cost & industrialization levers           | Material choices, manufacturing route cost impacts           |
| [[XX-60_Storages]]       | Storage and energy container cost / resource views                | LH₂ tanks, battery containers, CO₂ containers cost envelopes |
| [[XX-80_Energy]]         | Energy production and use from a cost and resource perspective    | H₂ production cost, grid energy, thermal system costs        |
| [[XX-90_Tables_Schemas]] | Canonical financial and resource schemas for data-driven analysis | Cost tables, rate plans, supplier tables, KPI schemas        |

---

## 2. LC-06A — Costing & Business Cases

Core content for **costing and business cases**:

* Program-level **business case** for BWB H₂ Hy-E architectures
* **Unit cost models** per aircraft, per flight hour, per passenger-km
* CAPEX/OPEX breakdowns for airframe, systems, infrastructures and circular assets
* Sensitivity analyses (H₂ price, energy price, traffic assumptions, learning curves)

Key references:

* [[LC-06A_Costing_and_Business_Cases]]
* [[Performance_Framework]] (links performance → cost)
* [[Mass_and_Geometry_Baselines]] (drivers for weight and cost)
* [[ATA_85_Circularity_Infrastructure]], [[ATA_86_Hydrogen_Infrastructure]], [[ATA_88_Thermal_and_Energy_Infrastructure]]

Typical document locations:

* `XX-90_Tables_Schemas/` for cost tables and KPI schemas
* `XX-00-03_Requirements/` for key financial/availability/affordability requirements
* `XX-00-09_Production_Planning/` for rate and learning-curve assumptions

---

## 3. LC-06B — Supply Chain & Industrialization

Core content for **supply chain and industrialization**:

* **Make/buy strategies** for major ATA domains (structures, propulsion, energy systems, digital)
* **Supplier network** and location strategies (H₂ infra, circular infra, manufacturing)
* **Industrialization plans**: factories, automation levels, robotics integration, MES hooks
* **Logistics and spares**: containers, energy assets, CO₂ units, H₂ supply, global MRO network

Key references:

* [[LC-06B_Supply_Chain_and_Industrialization]]
* [[ATA_90_Supply_Chain_Infrastructure]]
* [[ATA_87_Logistics_Infrastructure]]
* [[ATA_02_Ground_Operations_Information]] (for ground/process interfaces)
* [[CSDB_Extended_Overview]] and [[CSDB_Item_Templates]] (for item-level traceability)

Relevant ATA and axes:

* I-Axis (infra):

  * [[ATA_85_Circularity_Infrastructure]]
  * [[ATA_86_Hydrogen_Infrastructure]]
  * [[ATA_87_Logistics_Infrastructure]]
  * [[ATA_88_Thermal_and_Energy_Infrastructure]]
  * [[ATA_89_Digital_and_AI_Infrastructure]]

* T-Axis (on-board):

  * [[ATA_24_Electrical_Power]], [[ATA_28_Fuel_and_Hydrogen_Systems]], [[ATA_70_Standard_Practices_Engines]], [[ATA_71_Power_Plant]]

---

## 4. LC-06C — Investment & Funding Views

Core content for **investment and funding**:

* **Investment roadmaps** aligned with technology maturity and certification phases
* **Funding rounds** narratives (what is funded when, and for what risk reduction)
* Risk/return curves that connect engineering milestones with financial de-risking
* Alignment with sustainability and circular economy frameworks for green finance

Key references:

* [[LC-06C_Investment_and_Funding_Views]]
* [[LC-05_Org_Management_Home]] (governance and decision frameworks)
* [[ATA_89_Digital_and_AI_Infrastructure]] and [[ATA_95_Neural_Networks]] (investments in AI/digital)
* [[ATA_85_Circularity_Infrastructure]] / [[ATA_86_Hydrogen_Infrastructure]] for green-investment levers

---

## 5. Capital & Resource Flow (Conceptual)

```mermaid
flowchart LR
    Vision[Program Vision\nStrategy & Targets]
    BusinessCase[Business Cases\nLC-06A]
    Industrial[Industrialization & Supply Chain\nLC-06B]
    Funding[Investment & Funding Views\nLC-06C]
    Execution[Execution & Operations\nLC-01 / LC-03]
    Feedback[KPIs & Lessons Learned\nLC-05 / LC-06]

    Vision --> BusinessCase
    BusinessCase --> Industrial
    Industrial --> Funding
    Funding --> Execution
    Execution --> Feedback
    Feedback --> Vision
```

* **Program Vision:** Strategic goals and sustainability targets set by LC-05 and leadership.
* **Business Cases:** LC-06A turns vision into financially credible scenarios.
* **Industrialization & Supply Chain:** LC-06B designs the physical and supplier infrastructure.
* **Funding:** LC-06C connects investment timing to de-risking stages.
* **Execution:** LC-01/LC-03 deliver technical and operational results.
* **Feedback:** KPIs and financial performance update business cases and strategy.

---

## 6. Key ATA Chapters for LC-06

### Infrastructure & Supply Chain

| ATA                                          | System / Domain  | LC-06 Focus                                            |
| -------------------------------------------- | ---------------- | ------------------------------------------------------ |
| [[ATA_85_Circularity_Infrastructure]]        | Circularity      | Cost and value of CO₂ units, circular flows, recycling |
| [[ATA_86_Hydrogen_Infrastructure]]           | H₂ infra         | H₂ production, storage, refueling cost structures      |
| [[ATA_87_Logistics_Infrastructure]]          | Logistics        | Global logistics, container flows, MRO network         |
| [[ATA_88_Thermal_and_Energy_Infrastructure]] | Thermal & energy | Energy generation/distribution cost and resources      |
| [[ATA_89_Digital_and_AI_Infrastructure]]     | Digital & AI     | Cost of digital, AI platforms, data infrastructure     |
| [[ATA_90_Supply_Chain_Infrastructure]]       | Supply chain     | Supplier network, industrial nodes, spares network     |

### Finance-Relevant Technical Hooks

| ATA                                      | System / Domain   | LC-06 Focus                               |
| ---------------------------------------- | ----------------- | ----------------------------------------- |
| [[ATA_24_Electrical_Power]]              | Electrical power  | CAPEX/OPEX of electrical architectures    |
| [[ATA_28_Fuel_and_Hydrogen_Systems]]     | Fuel & H₂ systems | Tank, piping, safety systems cost & risk  |
| [[ATA_70_Standard_Practices_Engines]]    | Engines           | Engine/propulsion cost, maintenance hooks |
| [[ATA_71_Power_Plant]]                   | Powerplant        | Integrated powerplant cost views          |
| [[ATA_02_Ground_Operations_Information]] | Ground ops info   | Ops processes that drive recurring costs  |

---

## 7. AI, Analytics & Data Schemas

LC-06 leverages LC-04 (Data/AI) for:

* **Cost and KPI analytics** (dashboards, forecasting, sensitivity analyses)
* **Supply chain risk analytics** (scenario-based stress testing)
* **Industrialization planning tools** (line rate simulations, capacity planning)

Key references:

* [[LC-04_Data_AI_DPP_Home]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[XX-90_Tables_Schemas]] (canonical schemas for cost, suppliers, capacities)
* [[CSDB_UI_Views_and_Dashboards]] (views for finance and supply-chain stakeholders)

When documenting AI/analytics tools from an LC-06 perspective, ensure:

* Assumptions and data sources are explicit.
* Outputs are clearly labelled as **scenarios/estimates**, not guarantees.
* Regulatory and governance constraints (LC-05, ATA 95–98) are referenced where applicable.

---

## 8. Cross-Channel Interfaces

| Channel                              | Interface with LC-06                                                                   |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | Design choices impacting cost and manufacturability                                    |
| [[LC-02_Certification_Home]]         | Certification path cost, additional test or safety requirements                        |
| [[LC-03_Operations_MRO_Home]]        | Operational and MRO cost, disruption cost, asset utilization                           |
| [[LC-04_Data_AI_DPP_Home]]           | Data and AI infrastructure costs, analytics capabilities                               |
| [[LC-05_Org_Management_Home]]        | Governance, KPIs, risk frameworks and decision thresholds                              |
| [[LC-07_Passengers_Community_Home]]  | Revenue and community-impact views that feed into business cases                       |
| [[LC-08_Crew_Medical_Home]]          | Crew and medical resource planning and associated cost                                 |
| [[LC-09_Agentic_Manufacturing_Home]] | Automation, robotics and agentic systems affecting industrialization cost and capacity |

---

## 9. Tools & Validators for LC-06

| Tool                          | Purpose                                                         |
| ----------------------------- | --------------------------------------------------------------- |
| [[Structure_Validator]]       | Check LC-06 documents follow OPT-IN + LC structure              |
| [[Documentation_Validator]]   | Validate metadata, links, applicability and LC tags             |
| [[CI_Component_ID_Validator]] | Ensure CI/part IDs used in costing/industrial views match rules |
| Cost Model Checker (planned)  | Sanity-check cost tables for structure and completeness         |

Recommended front-matter additions for LC-06 artefacts:

```yaml
applicability: [LC-06]
lc06_subaudience: LC-06A
finance_scope: [Costing, BusinessCase]
linked_ata:
  - ATA_85
  - ATA_86
  - ATA_90
linked_tools:
  - Cost_Dashboard
  - SupplyChain_Simulator
```

---

← [[Home]] · [[LC-06A_Costing_and_Business_Cases]] · [[LC-06B_Supply_Chain_and_Industrialization]] · [[LC-06C_Investment_and_Funding_Views]]

```
```
