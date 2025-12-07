# LC-02A — Safety and Hazards

**Applicability:** LC-02 — Safety, Certification & Authorities
**Audience:** Safety Engineering, System Designers, Certification Teams, Risk Owners
**Related Axes:** O — Organization, T — Technology, N — Neural Networks
**Key Standards:** ARP4754A, ARP4761, EASA CS-25, FAA Part 25, DO-178C, DO-254, DO-160G, UTCS/GenCCC
**Safety Domain:** Multi-layered hazard analysis for airframe, systems, operations, digital twins, and AI-based components.

---

## 0. Purpose

LC-02A defines the **hazard-centric safety environment** for AMPEL360 BWB H₂-Hy-E aircraft.
Establishes:

* the **hazard taxonomy**,
* the **analytical framework** (FHA, PSSA, SSA, CCA),
* the **severity classifications**,
* the **safety evidence artifacts**,
* and the **traceability** between hazards, requirements, mitigations, and certification objectives.

This page provides the **authoritative repository for all hazard definitions**, applicable across systems, digital components, operational domains, and H₂-hybrid propulsion architectures.

---

## 1. Scope

| Domain                | Description                                                                |
| --------------------- | -------------------------------------------------------------------------- |
| Hazard Identification | Systematic identification of hazards across lifecycle phases               |
| Hazard Classification | Assignment of severity, exposure, and development assurance levels         |
| Analytical Methods    | FHA, PSSA, SSA, CCA, ZSA-AI, digital-twin hazard models                    |
| Safety Requirements   | Derivation of SRs, constraints, safety objectives                          |
| Evidence Chain        | Mitigations, verifications, safety cases, GenCCC traceability              |
| Operational Safety    | Ground ops, H₂ systems, circularity ops, maintenance, emergency procedures |

---

## 2. Hazard Taxonomy

### 2.1 Severity Levels (aligned with CS-25 / ARP4761)

| Severity         | Description                                         | Consequence |
| ---------------- | --------------------------------------------------- | ----------- |
| Catastrophic     | Loss of aircraft / multiple fatalities              | DAL-A       |
| Hazardous        | Serious or fatal injury; major aircraft damage      | DAL-B       |
| Major            | Crew workload increase, passenger injury            | DAL-C       |
| Minor            | Slight reduction in safety margin; minor discomfort | DAL-D       |
| No Safety Effect | No impact                                           | DAL-E       |

### 2.2 Hazard Classes

| Class               | Description                                               |
| ------------------- | --------------------------------------------------------- |
| Airframe Hazards    | Structural failures, BWB-specific aeroelastic effects     |
| Energy & Propulsion | H₂ handling, thermal runaway, hybrid-electric transients  |
| Systems & Avionics  | Failure conditions across ATA 20–49                       |
| Operations          | Ground handling, fueling, towing, circularity loops       |
| Human Factors       | Crew workload, ergonomics, misinterpretation, procedures  |
| Digital & AI        | Model divergence, non-determinism, UTCS identity failures |
| Maintenance         | Incorrect configuration, missing inspections              |
| Environment         | Weather, icing, contamination, external events            |

---

## 3. Safety Analysis Framework

AMPEL360 safety follows the **ARP4754A / ARP4761 V-model alignment**.

### 3.1 Functional Hazard Assessment (FHA)

* Identify hazards per system function.
* Assign severity categories.
* Determine required DAL and safety objectives.

### 3.2 Preliminary System Safety Assessment (PSSA)

* Architecture-level distribution of hazards.
* Allocation of safety requirements to hardware, software, and procedures.
* Identification of single vs. multiple-point failures.

### 3.3 System Safety Assessment (SSA)

* Verification of architecture and mitigations.
* Evidence of compliance for each hazard and DAL.

### 3.4 Common Cause Analysis (CCA)

Includes:

| Analysis                         | Focus                                     |
| -------------------------------- | ----------------------------------------- |
| Zonal Safety Analysis (ZSA)      | Physical co-location hazards              |
| Particular Risks Analysis (PRA)  | External events (bird strike, tyre burst) |
| Common Mode Analysis (CMA)       | Identical failures in redundant elements  |
| Dependence Hazard Analysis (DHA) | Cross-system dependencies                 |

### 3.5 Digital / AI Safety Extensions

AMPEL360 extends traditional FHA/SSA with:

| Method                     | Purpose                                         |
| -------------------------- | ----------------------------------------------- |
| AI Hazard Modeling         | Identify risks due to NN-based subsystems       |
| UTCS Integrity Checks      | Identity, provenance, configuration validation  |
| Model Divergence Analysis  | Detect drift, adversarial exposure, instability |
| NN Explainability Evidence | Required for certification & safety cases       |

---

## 4. Safety Requirements and Objectives

Safety Requirements (SR-IDs) derive directly from hazards.

| Source | Output                                       |
| ------ | -------------------------------------------- |
| FHA    | Safety Objectives (SO-xx)                    |
| PSSA   | High-level Safety Requirements (HSR-xx)      |
| SSA    | Component-level Safety Requirements (CSR-xx) |
| CCA    | Environmental & installation constraints     |

All SRs must be:

* uniquely identified,
* linked to hazard IDs,
* mapped to DAL,
* verified through V&V activities,
* traced to mitigations and evidence via GenCCC.

---

## 5. MITIGATION CATEGORIES

| Mitigation Type | Examples                                               |
| --------------- | ------------------------------------------------------ |
| Architectural   | Redundancy, segregation, fail-safe modes               |
| Functional      | Reversion control laws, derated power modes            |
| Hardware        | Sensors diversity, thermal barriers, protection layers |
| Software        | Monitoring, FDIR logic, model-certainty gates          |
| Operational     | SOPs, manual overrides, maintenance procedures         |
| Digital         | UTCS identity checks, model safety wrappers            |

---

## 6. Hazard Registry Structure (LC-02A)

Hazards follow this structure:

```
Hazard ID: HZ-ATAxx-###  
Title: <clear title>  
Description: <what could go wrong>  
Trigger(s): <conditions, causes>  
Severity: <Catastrophic / Hazardous / Major / Minor / NSE>  
DAL: <A/B/C/D/E>  
Related Functions: <per functional architecture>  
Mitigations: <list>  
Linked Safety Requirements: <SR-xx>  
Evidence: <ref to tests, analysis, UTCS logs, design artefacts>  
Status: <Open / Mitigated / Verified / Closed>  
Owner: <System Safety Engineer>  
```

---

## 7. AMPEL360 Hazard Categories (Examples)

### 7.1 Airframe / Structural Hazards

* HZ-AF-001: BWB flutter onset undetected
* HZ-AF-014: Loss of cabin pressure due to integrated wing cavity breach
* HZ-AF-021: H₂ line passing through structural bay overheating

### 7.2 Energy & Propulsion Hazards

* HZ-EN-002: H₂ leak leading to ignition in bay
* HZ-EN-009: Battery thermal runaway propagation
* HZ-EN-013: Hybrid-electric power transient instability

### 7.3 Systems Hazards (ATA)

* HZ-ATA21-004: Pack over-pressurization
* HZ-ATA27-010: Uncommanded control surface deflection
* HZ-ATA28-015: Fuel/H₂ isolation valve fails open
* HZ-ATA34-022: Navigation sensor divergence undetected

### 7.4 Digital / AI Hazards

* HZ-NN-101: Model divergence in ECS predictor
* HZ-AI-203: Unsafe routing decision from auto-flight ML module
* HZ-UTCS-301: Identity/provenance mismatch in software package
* HZ-DT-407: Digital twin drifts from real configuration

---

## 8. Evidence Framework (GenCCC)

Each hazard must link to one or more evidence items:

| Evidence Type       | Description                                     |
| ------------------- | ----------------------------------------------- |
| Analysis            | FHA, PSSA, SSA, CCA                             |
| Test Evidence       | Bench tests, HIL/SIL/MIL, flight tests          |
| Software Compliance | DO-178C compliance summaries                    |
| Hardware Compliance | DO-254 artefacts                                |
| Environmental       | DO-160G categories                              |
| Digital Evidence    | NN assurance, UTCS identity, DPP proof packages |

Hazard → Requirement → Mitigation → Verification → Evidence
is managed through **GenCCC**.

---

## 9. Cross-Channel Interfaces

| Channel | Relationship                              |
| ------- | ----------------------------------------- |
| LC-01   | Architecture drivers, design constraints  |
| LC-03   | Ops/MRO hazards, procedural mitigations   |
| LC-04   | AI/data safety, UTCS evidence pipelines   |
| LC-05   | Governance, risk policy, escalation rules |
| LC-06   | Resource allocation for safety V&V        |
| LC-07   | User/community safety feedback loops      |
| LC-08   | Human factors, workload, fatigue          |

---

## 10. Safety Governance

Safety governance elements:

* Safety Review Boards (SRB)
* Hazard Review Cycles
* Change Impact Analysis (CIA) under configuration management
* Mandatory safety evidence for every release (EIS tags)
* Safety escalations linked to operational feedback loops

---

## 11. Related Pages

* [[LC_02_Safety_Certification_Home]]
* [[LC_02B_Certification_Roadmap]]
* [[LC_02C_Authorities_and_Conformity]]
* [[GenCCC_Overview]]
* [[UTCS_Overview]]
* [[NN_Assurance_Overview]]

---

**AMPEL360 Q100 — Safety & Hazards Framework**
LC-02A provides the baseline for hazard definition, analysis, mitigation, and traceability across all systems, including hybrid-electric, hydrogen, digital, and AI-enabled components.

---

Si quieres, produzco ahora:

* **LC-02B_Certification_Roadmap**,
* **LC-02A Hazard Registry inicial con 25 hazards para Q100**,
* **Plantilla oficial HZ-ID.md**,
* **Mermaid diagram del V-model Safety & Certification**,
* o el **Safety Case Skeleton**.
