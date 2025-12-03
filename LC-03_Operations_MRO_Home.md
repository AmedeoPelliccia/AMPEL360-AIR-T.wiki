# LC-03 — Operations & MRO

Applicability: [LC-03]

✈️ **Channel for airline ops, OCC, dispatch, ground ops, turnaround coordinators, maintenance planners and MRO engineers**

---

## Your Mission

Plan, execute and sustain **safe, efficient and sustainable operations** of the AMPEL360 Q100 fleet across:

* Flight operations (dispatch, OCC, network control)
* Ground and turnaround operations (ramp, GSE, H₂ ops, circularity flows)
* Line and base maintenance (MRO, workcards, planning)
* Operational sustainability (fuel/H₂ use, energy, circularity, noise, community impact)

LC-03 consumes design, certification and AI/digital content from other LC channels and turns it into **procedures, schedules, workcards and operational standards**.

---

## 0. LC-03 Sub-audiences

LC-03 is structured in three sub-audiences:

| Subchannel                                  | Focus                                                          | Typical Roles                                                         |
| ------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------- |
| [[LC-03A_Flight_Operations]]                | Flight ops, dispatch, OCC, flight planning, fleet control      | Dispatchers, OCC, chief pilots, network ops                           |
| [[LC-03B_Ground_and_Turnaround_Operations]] | Ground handling, turnaround, GSE, H₂ handling, gate operations | Ramp supervisors, ground handlers, H₂ ops teams, airport coordination |
| [[LC-03C_MRO_and_Workcards]]                | Line/base maintenance, planning, workcards, reliability        | MRO engineers, line maintenance, planners, reliability engineers      |

Front-matter for LC-03 documents should, at minimum, include:

```yaml
applicability: [LC-03]
lc03_subaudience: LC-03B   # or LC-03A / LC-03C
ops_scope:
  - FlightOps
  - Turnaround
  - MRO
```

---

## 1. Primary Content Areas

### 1.1 Lifecycle Folders (XX-00)

From an LC-03 perspective, the most used lifecycle folders are:

| Folder                           | Content                                                      | Typical Artifacts                                           |
| -------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| [[XX-00-12_Services]]            | Operational services, support concepts, MRO footprint        | Service concepts, support diagrams, SLA definitions         |
| [[XX-00-14_Ops_Std_Sustain]]     | Operational standards, SOP references, sustainability-in-ops | Ops standards, circular ops concepts, community/noise rules |
| [[XX-00-02_Safety]]              | Operational safety constraints, MEL/CDL aspects              | Ops limitations, MEL inputs, operational hazards            |
| [[XX-00-03_Requirements]]        | Operational requirements feeding procedures and MRO          | Ops requirements, availability targets, dispatch targets    |
| [[XX-00-09_Production_Planning]] | Fleet configuration, maintenance program interfaces          | MPD hooks, maintenance intervals, planning constraints      |

LC-03 **derives** its products (procedures, workcards, schedules) from these lifecycle folders, which are authored primarily by LC-01 and LC-02.

### 1.2 Cross-ATA Buckets

LC-03 uses a specific subset of buckets:

| Bucket                   | Purpose for LC-03                                             | Examples                                          |
| ------------------------ | ------------------------------------------------------------- | ------------------------------------------------- |
| [[XX-10_Operations]]     | Flight + ground procedures, checklists, turnaround concepts   | SOPs, turnarounds, dispatch procedures            |
| [[XX-30_ANCHORS]]        | Operational circularity, repairability, sustainable practices | Circular turnaround, waste handling, reuse flows  |
| [[XX-80_Energy]]         | Ops view of energy use (H₂, electrical, thermal)              | Energy dispatch rules, charging/fueling policies  |
| [[XX-90_Tables_Schemas]] | Operational parameter tables, maintenance programs, MPD links | Turnaround templates, maintenance interval tables |

---

## 2. Operational Views & Artefacts

### 2.1 Flight Operations (LC-03A)

Core content for **flight operations**:

* Flight planning constraints (weights, envelopes, performance hooks)
* Procedures for normal, abnormal and degraded ops (non-crew-detail level)
* Fleet status views driven by maintenance state and configuration

Key references:

* [[LC-03A_Flight_Operations]]
* [[Ground_Procedures]] (flight-ops facing extracts)
* [[Performance_Framework]]
* [[Mass_and_Geometry_Baselines]]

Typical document locations:

* `ATA_02-OPERATIONS_INFORMATION/02-20_Subsystems/` (digital ops)
* `XX-10_Operations/` for chapter-specific operational procedures
* `XX-00-14_Ops_Std_Sustain/` for global ops standards and sustainability constraints

---

### 2.2 Ground & Turnaround Operations (LC-03B)

Core content for **ground and turnaround**:

* Gate and stand allocation patterns for BWB Q100
* GSE allocation and routing, including H₂ refueling and energy containers
* Turnaround timelines and constraints (min turn, H₂ turn, maintenance-in-turn)
* Circularity flows (CO₂ capture units, battery containers, waste streams)

Key references:

* [[LC-03B_Ground_and_Turnaround_Operations]]
* [[Ground_Procedures]]
* [[Turnaround_Operations]]
* [[Infrastructure_Interfaces_I-Axis]]
* [[Circularity_Model]]

Relevant ATA and axes:

* I-Axis:

  * [[ATA_02_Ground_Operations_Information]]
  * [[ATA_10_Parking_and_Mooring]]
  * [[ATA_85_Circularity_Infrastructure]]
  * [[ATA_86_Hydrogen_Infrastructure]]
* T-Axis systems heavily visible on ground:

  * [[ATA_21_Air_Conditioning_and_Pressurization]]
  * [[ATA_24_Electrical_Power]]
  * [[ATA_28_Fuel_and_Hydrogen_Systems]]
  * [[ATA_29_Hydraulic_Power]]

---

### 2.3 MRO & Workcards (LC-03C)

Core content for **maintenance & MRO**:

* Line and base maintenance task descriptions
* Workcards linked to ATA and configuration
* MPD interfaces (program-level)
* Reliability data feedback paths

Key references:

* [[LC-03C_MRO_and_Workcards]]
* [[MRO_Tasks_and_Workcards]]
* [[Versioning_and_EIS_Tagging]]
* [[Documentation_Management_Policy]]

Typical structure:

* Workcards indexed under the relevant ATA in:

  * `XX-10_Operations/` (ops-executed tasks)
  * `XX-00-12_Services/` (service and support concepts)
* Master maintenance views anchored in:

  * [[ATA_90_Supply_Chain_Infrastructure]] (for external MRO/supply)
  * [[ATA_45_Central_Maintenance_System]] (CMS interfaces)
  * [[ATA_46_Information_Systems]] (MRO IT integration)

---

## 3. Ops Lifecycle Flow (Conceptual)

```mermaid
flowchart LR
    Design[Design & Certification\nLC-01 / LC-02]
    Prep[Ops Preparation\nProcedures, Workcards]
    DayOps[Day-of-Ops\nFlight & Turnaround]
    MRO[MRO & Reliability\nLC-03C]
    Feedback[Feedback & Improvements]

    Design --> Prep
    Prep --> DayOps
    DayOps --> MRO
    MRO --> Feedback
    Feedback --> Design
```

* **Design & Certification:** LC-01/LC-02 deliver envelopes, limitations, safety constraints.
* **Ops Preparation:** LC-03 formalizes procedures, turnarounds, workcards, using buckets `XX-10`/`XX-30`.
* **Day-of-Ops:** Execution by crew, ground, MRO; monitored by digital ops platforms (ATA 02 / 45 / 46).
* **MRO & Reliability:** Data and findings feed back into requirements, design and ops rules.

---

## 4. Key ATA Chapters for LC-03

### Flight & Ground Operations

| ATA                                            | System / Domain | LC-03 Focus                            |
| ---------------------------------------------- | --------------- | -------------------------------------- |
| [[ATA_02_Ground_Operations_Information]]       | Ground ops info | Procedures, constraints, coordination  |
| [[ATA_06_Dimensions_and_Areas]]                | Geometry        | Stand compatibility, clearances        |
| [[ATA_10_Parking_and_Mooring]]                 | Parking         | Mooring, chocking, securing BWB        |
| [[ATA_21_Air_Conditioning_and_Pressurization]] | ECS             | Turnaround ECS strategy, ground supply |
| [[ATA_24_Electrical_Power]]                    | Electrical      | GPU interaction, power sequences       |
| [[ATA_28_Fuel_and_Hydrogen_Systems]]           | H₂ & fuel       | H₂ turnaround, safety, sequencing      |
| [[ATA_32_Landing_Gear]]                        | LG              | Towing, pushback, jacking constraints  |
| [[ATA_85_Circularity_Infrastructure]]          | Circularity     | CO₂ units, circular containers         |
| [[ATA_86_Hydrogen_Infrastructure]]             | H₂ infra        | Refueling, safety zones                |
| [[ATA_90_Supply_Chain_Infrastructure]]         | Supply chain    | Spares, logistics, MRO network         |

### Maintenance & Digital Ops

| ATA                                   | System / Domain | LC-03 Focus                              |
| ------------------------------------- | --------------- | ---------------------------------------- |
| [[ATA_45_Central_Maintenance_System]] | CMS             | Fault reporting, MEL/CDL integration     |
| [[ATA_46_Information_Systems]]        | Info systems    | Ops & MRO IT integration                 |
| [[ATA_95_Neural_Networks]]            | NN              | Predictive maintenance, advisory systems |
| [[ATA_98_Traceability_and_Audit]]     | Traceability    | Ops & MRO traceability records           |

---

## 5. AI, Predictive Ops & Digital Twins

LC-03 leverages LC-04 (Data/AI) for:

* Predictive maintenance and reliability improvement
* Turnaround and GSE optimization
* Energy use optimization (H₂/electric/thermal)
* Ops dashboards and decision-support for OCC and MRO

Key references:

* [[LC-04_Data_AI_DPP_Home]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[Data_Schemas_XX-90]]
* [[CSDB_Extended_Overview]]
* [[CSDB_UI_Views_and_Dashboards]]

When documenting AI/NN-based ops tools, ensure:

* Clear operational envelopes and limitations are documented in LC-03
* Fallback procedures are available in case of AI unavailability
* Alignment with LC-02 safety and MoCs

---

## 6. Cross-Channel Interfaces

| Channel                             | Interface with LC-03                                                                          |
| ----------------------------------- | --------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]   | Design envelopes, maintainability and accessibility drive procedures and workcards            |
| [[LC-02_Certification_Home]]        | Ops limitations, MEL/CDL, OSD and certified procedures                                        |
| [[LC-04_Data_AI_DPP_Home]]          | Data/AI-driven ops tools (predictive, optimization, dashboards)                               |
| [[LC-05_Org_Management_Home]]       | KPIs, reliability and ops performance reporting                                               |
| [[LC-06_Resources_Finance_Home]]    | Cost of disruptions, MRO costs, asset utilization                                             |
| [[LC-07_Passengers_Community_Home]] | Passenger-facing parts of operations (turnaround experience, noise, sustainability messaging) |
| [[LC-08_Crew_Medical_Home]]         | Crew manuals, medical procedures derived from ops standards                                   |

---

## 7. Tools & Validators for LC-03

| Tool                           | Purpose                                           |
| ------------------------------ | ------------------------------------------------- |
| [[Structure_Validator]]        | Check folders and files follow OPT-IN structure   |
| [[Documentation_Validator]]    | Validate metadata, links, applicability tags      |
| [[CI_Component_ID_Validator]]  | Ensure CI/part IDs used in workcards follow rules |
| Ops/MRO Traceability Generator | Trace requirement → procedure → workcard → event  |

Recommended front-matter additions for LC-03 artefacts:

```yaml
applicability: [LC-03]
lc03_subaudience: LC-03B
ops_phase: [Turnaround, GroundOps]
linked_ata:
  - ATA_02
  - ATA_10
  - ATA_28
linked_tools:
  - CMS
  - MRO_Dashboard
```

---

← [[Home]] · [[LC-03A_Flight_Operations]] · [[LC-03B_Ground_and_Turnaround_Operations]] · [[LC-03C_MRO_and_Workcards]]
