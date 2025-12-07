
# LC-02A — Safety & Hazards

```yaml
title: LC-02A — Safety & Hazards
applicability: [LC-02]
lc02_subaudience: LC-02A
audience_type: safety_and_hazards
linked_axes: [O, T, I, N]
linked_ata:
  - ATA_02_Ground_Operations_Information
  - ATA_20_Standard_Practices_Airframe
  - ATA_21_Air_Conditioning_and_Pressurization
  - ATA_22_Auto_Flight
  - ATA_24_Electrical_Power
  - ATA_27_Flight_Controls
  - ATA_28_Fuel_and_Hydrogen_Systems
  - ATA_32_Landing_Gear
  - ATA_34_Navigation
  - ATA_71_Power_Plant
  - ATA_72_Engine_Turbine_Turboprop_Turbofan
  - ATA_85_Circularity_Infrastructure
  - ATA_86_Hydrogen_Infrastructure
  - ATA_95_Neural_Networks
  - ATA_96_Digital_Product_Passport
  - ATA_98_Traceability_and_Audit
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06]
confidentiality: INTERNAL_ENGINEERING
```

---

## Overview

**LC-02A Safety & Hazards** is the authoritative entry point for all **hazard identification, classification, analysis and tracking activities** across the AMPEL360 BWB H₂-Hy-E Q100 program.

Its mission is to ensure that **what can go wrong** is:

1. fully identified,
2. rigorously analysed,
3. consistently mitigated through design, process, software, operations, and AI governance,
4. demonstrably compliant with ARP4754A/ARP4761 and CS-25/Part 25,
5. traceable through UTCS, GenCCC and the OPT-IN lifecycle.

LC-02A feeds both **system architecture** (LC-01), **V&V and MoCs** (LC-02B), **certification interactions** (LC-02C) and **operational safety** (LC-03).

---

# 1. Mission & Scope

## 1.1 Mission

Establish and maintain the **hazard baseline** for the AMPEL360 Q100, ensuring:

* compliance with ARP4754A / ARP4761 safety engineering processes,
* alignment with EASA CS-25 / FAA Part 25 safety objectives,
* correct DAL allocation for HW/SW/AI subsystems,
* identification of hazards specific to hydrogen-electric propulsion, BWB geometry and circularity,
* integration of AI/NN and digital-twin hazards under the N-axis,
* rigorous traceability across safety artefacts via UTCS.

## 1.2 In / Out of Scope

### Included (LC-02A)

* Hazard taxonomy and safety scope definition
* **FHA** (Functional Hazard Assessment)
* Contribution to **PSSA** and **SSA** hazard modelling
* **Common Cause Analyses** (ZSA, PRA, CMA, DHA)
* DAL determination
* Hazard logs and hazard closure lifecycle management
* AI/NN-related hazards and mitigations
* Safety assumptions, intents, constraints and derived safety requirements
* Safety inputs to V&V (coverage, MoC mapping)

### Excluded (handled elsewhere)

* Detailed V&V planning, coverage and MoCs (**LC-02B**)
* Authority interfaces, CRIs, findings, Q&A (**LC-02C**)
* Architecture/system design (**LC-01**)
* Operational and MRO procedures (**LC-03**)

---

# 2. Safety Domain in OPT-IN & ATA

## 2.1 OPT-IN Axis Relationships

* **O-Axis**: Safety governance, escalation, safety policy
* **T-Axis**: System hazards across ATA 20–49, 70–79
* **I-Axis**: Hydrogen/circularity infrastructure, ground hazards (ATA 85–88)
* **N-Axis**: AI, digital-twin, DPP and model-traceability hazards

## 2.2 Relevant ATA Chapters

### Airframe & Systems (T-axis)

ATA_20, 21, 22, 24, 27, 28, 32, 34, 71, 72

### Infrastructures (I-axis)

ATA_02, ATA_85, ATA_86

### Digital / AI (N-axis)

ATA_95, ATA_96, ATA_98

These chapters host **local hazard artefacts**, but LC-02A provides the **aircraft-level, cross-chapters safety definition**.

---

# 3. Lifecycle Structure (Safety in XX-00)

LC-02A maps into the standard lifecycle folders as follows:

| Folder                         | Safety Use                                                 | Typical Artefacts                       |
| ------------------------------ | ---------------------------------------------------------- | --------------------------------------- |
| **XX-00-01_Overview**          | Safety scope & domain definition                           | Roles, boundaries                       |
| **XX-00-02_Safety**            | Hazard registers and safety assumptions                    | Hazard lists, intents, constraints      |
| **XX-00-03_Requirements**      | High-level safety objectives & derived safety requirements | SO/ SR tables, DAL allocation           |
| **XX-00-07_V_AND_V**           | Safety V&V                                                 | Coverage, MoC results, test correlation |
| **XX-00-10_Certification**     | Authority rule mapping                                     | CS-25 compliance tables, MoCs           |
| **XX-00-11_EIS_Versions_Tags** | Config states                                              | Safety-significant mods, SB impact      |

Safety artefacts appear under each ATA and each OPT-IN axis, but LC-02A governs their coherence.

---

# 4. Hazard Taxonomy

## 4.1 Severity Levels (ARP4761 / CS-25)

| Severity         | Definition                                                   | Typical DAL |
| ---------------- | ------------------------------------------------------------ | ----------- |
| Catastrophic     | Loss of aircraft / multiple fatalities                       | A           |
| Hazardous        | Serious or fatal injuries / large reduction in safety margin | B           |
| Major            | Reduced capability, high workload, injuries to occupants     | C           |
| Minor            | Slight reduction in safety margin                            | D           |
| No Safety Effect | No impact on safety                                          | E           |

## 4.2 Hazard Categories

* **Airframe / BWB structure** — aeroelasticity, structural integrity, pressure vessel safety
* **Hydrogen & Energy systems** — H₂ leaks, ignition, battery thermal runaway, hybrid transients
* **Propulsion** — uncontained failures, thrust misallocation, control loss
* **Flight Controls & Avionics** — erroneous commands, loss of redundancy
* **Operations** — flight/ground ops, crew workload, procedural hazards
* **Human Factors** — misinterpretation, mode confusion, inadequate feedback
* **Digital / AI** — model drift, data corruption, non-determinism, confidence mis-prediction
* **Maintenance** — incorrect configuration, missed inspections
* **Environment** — weather, runway hazards, wildlife, ground energy systems

---

# 5. Safety Analysis Framework

Aligned with **ARP4754A / ARP4761**:

## 5.1 FHA — Functional Hazard Assessment

* Identifies hazards at function level
* Determines severity and DAL
* Produces top-level safety objectives (SO)

## 5.2 PSSA — Preliminary System Safety Assessment

* Assesses architecture alternatives
* Identifies required mitigations
* Ensures no single-point failures for DAL A/B systems
* Defines safety allocation per system

## 5.3 SSA — System Safety Assessment

* Closure of all safety requirements
* Demonstration that architecture + mitigations achieve objectives
* Correlation with V&V evidence

## 5.4 CCA — Common Cause Analysis

Includes:

* **ZSA** — Zonal Safety Analysis
* **PRA** — Particular Risks Analysis
* **CMA** — Common Mode Analysis
* **DHA** — Dependence Hazard Analysis

## 5.5 AI/ML Safety Extensions

* Hazard propagation path of AI-based subsystems
* Explainability, robustness, integrity checks
* Model drift detection and UTCS identity binding
* Derived safety requirements for AI roles in functions

---

# 6. Hazard Registry Structure

Each hazard entry includes:

* **Hazard ID** (`HZ-ATAxx-###`)
* Title and description
* Causes / triggers
* Severity and DAL
* Affected functions & architecture components
* Mitigations (design, SW, operational, procedural)
* Derived safety requirements (SR-IDs)
* Required/available V&V evidence
* Closure state (Open / Mitigated / Verified / Closed)
* Responsible owner

Registries typically live under:

* `XX-00-02_Safety/Hazard_Registry.md`
* and may be further split by ATA/system.

---

# 7. Example Hazards (Illustrative)

### Airframe & BWB

* HZ-AF-001 — Undetected BWB flutter onset
* HZ-AF-010 — Cabin decompression due to structural discontinuity

### Hydrogen / Electric Systems

* HZ-EN-003 — Hydrogen leak in ventilated compartment → ignition threat
* HZ-EN-012 — Hybrid-electric power transient causing control instability

### Systems & Avionics

* HZ-27-005 — Uncommanded surface deflection
* HZ-22-009 — Autopilot failure to disengage under limit conditions

### Digital / AI / UTCS

* HZ-NN-101 — ECS predictor stable but wrong (model drift)
* HZ-AI-203 — ML-based auto-flight suggests unsafe trajectory
* HZ-UTCS-301 — Mismatch between digital and physical configuration identity

---

# 8. Cross-Channel Interfaces

| LC Channel                   | Interaction with LC-02A                             |
| ---------------------------- | --------------------------------------------------- |
| **LC-01** Design Engineering | Safety constraints → architecture & system design   |
| **LC-02B** V&V               | Hazards → MoCs, coverage, test scope                |
| **LC-02C** Authorities       | Hazards → CRIs, authority discussions, findings     |
| **LC-03** Operations         | Operational hazards → procedures, MEL/CDL, training |
| **LC-04** Data/AI/DPP        | AI hazards, DPP entries, UTCS checks                |
| **LC-05** Management         | Safety KPIs, risk governance                        |
| **LC-06** Finance            | Safety-driven design-to-cost constraints            |
| **LC-07** Community          | Public safety narratives                            |
| **LC-08** Crew & Medical     | Crew procedures, emergency operations               |
| **LC-09** Agentic Systems    | Safety constraints for automated/robotic processes  |

---

# 9. Quick Reference

| Topic                 | Link                                         |
| --------------------- | -------------------------------------------- |
| Safety Taxonomy       | Safety_Taxonomy                              |
| Hazard Registry       | Hazard_Registry                              |
| Safety Requirements   | Safety_Requirements                          |
| V&V Interface         | [[LC-02B_V_and_V_and_Means_of_Compliance]]   |
| Authorities Interface | [[LC-02C_Authorities_Interfaces_and_Audits]] |
| AI/ML Safety          | ATA_95_Neural_Networks                       |
| UTCS                  | UTCS_Overview                                |
| GenCCC                | GenCCC_Overview                              |

---

AMPEL360 Q100 — OPT-IN Framework Documentation
Part of the AMPEL360-BWB-H₂-Hy-E certifiable documentation environment (PDDDS/IGCM).
All content complies with OPT-IN axes, ATA/iSpec hierarchy and the XX-00 lifecycle skeleton.

© AMPEL360 Program — Internal Engineering Use Only.

