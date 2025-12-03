# LC-02 — Certification & Authorities

Applicability: [LC-02]

📋 **Channel for DERs, certification engineers, safety analysts, and authority liaisons**

---

## Your Mission

Demonstrate compliance with airworthiness requirements through systematic safety assessment, verification, and evidence generation for Type Certification.

LC-02 consumes design, operational and AI/ML content from other LC channels and turns it into **certification-grade evidence** for authorities (EASA, FAA, others).

---

## 0. LC-02 Sub-audiences

LC-02 is structured in three sub-audiences:

| Subchannel                                   | Focus                                               | Typical Roles                                   |
| -------------------------------------------- | --------------------------------------------------- | ----------------------------------------------- |
| [[LC-02A_Safety_and_Hazards]]                | Safety assessment, FHA/PSSA/SSA/CCA, DAL allocation | Safety engineers, system safety leads           |
| [[LC-02B_V_and_V_and_Means_of_Compliance]]   | V&V planning, MoCs, coverage, traceability          | V&V leads, test engineers, compliance engineers |
| [[LC-02C_Authorities_Interfaces_and_Audits]] | Authority interface, CRIs, findings, audits         | DERs, chief engineers, authority liaisons       |

Front-matter for LC-02 documents should, at minimum, include:

```yaml
applicability: [LC-02]
lc02_subaudience: LC-02A   # or LC-02B / LC-02C
regulatory_scope:
  - EASA-CS-25
  - FAA-14CFR-Part25
  - SpecialConditions: [SC-BWB, SC-H2, SC-DEP]
```

---

## 1. Primary Content Areas

### Lifecycle Folders (XX-00)

| Folder                     | Content                                    | Artifacts                                         |
| -------------------------- | ------------------------------------------ | ------------------------------------------------- |
| [[XX-00-02_Safety]]        | FHA, PSSA, SSA, CCA, DAL allocation        | Hazard analyses, fault trees, safety requirements |
| [[XX-00-03_Requirements]]  | System requirements, traceability          | SRD, derived requirements, allocation matrices    |
| [[XX-00-07_V_AND_V]]       | Verification plans, test results, coverage | VVP, test reports, coverage analysis              |
| [[XX-00-10_Certification]] | Compliance matrix, MoCs, DER findings      | CRI, MoC evidence, SOC, findings log              |

### Supporting Folders

| Folder                | Content                              |
| --------------------- | ------------------------------------ |
| [[XX-00-01_Overview]] | System scope, boundaries, FDAL/IDAL  |
| [[XX-00-04_Design]]   | Design data supporting safety claims |
| [[XX-40_Software]]    | DO-178C artifacts (DAL A–E)          |

---

## 2. Certification Basis

### Regulatory Framework

| Authority              | Regulation            | Scope                                                       |
| ---------------------- | --------------------- | ----------------------------------------------------------- |
| **EASA**               | CS-25                 | Large Aeroplane Airworthiness                               |
| **FAA**                | 14 CFR Part 25        | Transport Category Aircraft                                 |
| **Special Conditions** | SC-BWB, SC-H2, SC-DEP | BWB configuration, H₂ fuel, Distributed Electric Propulsion |

### Development Standards

| Standard     | Application                  | Key Objectives                           |
| ------------ | ---------------------------- | ---------------------------------------- |
| **ARP4754A** | System development assurance | FDAL allocation, development process     |
| **ARP4761**  | Safety assessment            | FHA, PSSA, SSA, CCA methodologies        |
| **DO-178C**  | Airborne software            | DAL A–E, 71 objectives (DAL-A)           |
| **DO-254**   | Airborne electronic hardware | Design assurance levels                  |
| **DO-160G**  | Environmental qualification  | Temperature, vibration, EMI, lightning   |
| **DO-326A**  | Airworthiness security       | Threat assessment, security requirements |

→ [[Certification_Standards_DO-178C_DO-254_CS-25]]

---

## 3. Safety Assessment Process

```mermaid
flowchart TB
    FHA["FHA\nFunctional Hazard Assessment"]
    PSSA["PSSA\nPreliminary System Safety Assessment"]
    SSA["SSA\nSystem Safety Assessment"]
    CCA["CCA\nCommon Cause Analysis"]
    
    FHA -->|Hazard classification\nDAL allocation| PSSA
    PSSA -->|Safety requirements\nFault trees| Design["Design Implementation"]
    Design --> SSA
    CCA -->|Independence evidence| SSA
    SSA -->|Compliance evidence| TC["Type Certificate"]
```

### Assessment Artifacts by Phase

| Phase        | Assessment | Location | Key Deliverables                      |
| ------------ | ---------- | -------- | ------------------------------------- |
| Concept      | FHA        | XX-00-02 | Hazard list, severity/probability     |
| Development  | PSSA       | XX-00-02 | Fault trees, safety requirements      |
| Development  | CCA        | XX-00-02 | ZSA, PRA, CMA                         |
| Verification | SSA        | XX-00-02 | Compliance evidence, analysis closure |

### Failure Condition Classification

| Classification   | Probability | Effect                           |
| ---------------- | ----------- | -------------------------------- |
| Catastrophic     | < 10⁻⁹      | Hull loss, fatalities            |
| Hazardous        | < 10⁻⁷      | Serious injury, major damage     |
| Major            | < 10⁻⁵      | Significant workload, discomfort |
| Minor            | < 10⁻³      | Slight workload increase         |
| No Safety Effect | —           | No operational impact            |

---

## 4. Development Assurance Levels

### DAL Allocation (ARP4754A)

| DAL | Failure Condition | SW Objectives (DO-178C) | HW Objectives (DO-254) |
| --- | ----------------- | ----------------------- | ---------------------- |
| A   | Catastrophic      | 71                      | Full assurance         |
| B   | Hazardous         | 69                      | Full assurance         |
| C   | Major             | 62                      | Reduced assurance      |
| D   | Minor             | 28                      | Basic assurance        |
| E   | No Safety Effect  | 5                       | Minimal                |

### Q100 DAL Allocations (Key Systems)

| ATA | System           | FDAL | IDAL | Rationale               |
| --- | ---------------- | ---- | ---- | ----------------------- |
| 27  | Flight Controls  | A    | A    | Loss of control         |
| 28  | H₂ Fuel System   | A    | B    | Fire/explosion hazard   |
| 24  | Electrical Power | B    | B    | Loss of essential power |
| 22  | Auto Flight      | B    | C    | Autopilot malfunction   |
| 21  | ECS              | C    | C    | Cabin environment       |
| 45  | Predictive Maint | D    | —    | Advisory only           |

---

## 5. Means of Compliance (MoC)

| MoC | Method                  | Typical Use             |
| --- | ----------------------- | ----------------------- |
| MC1 | Compliance statement    | Design standards        |
| MC2 | Analysis/calculation    | Structural, thermal     |
| MC3 | Safety assessment       | FHA, SSA, CCA           |
| MC4 | Laboratory test         | Component qualification |
| MC5 | Ground test             | System integration      |
| MC6 | Flight test             | Performance, handling   |
| MC7 | Inspection              | Manufacturing, assembly |
| MC8 | Simulation              | Failure scenarios       |
| MC9 | Equipment qualification | DO-160G                 |

### Compliance Matrix Structure

```
Para | Requirement        | MoC   | Evidence     | Status
-----|--------------------|-------|--------------|--------
25.1309(b) | System safety | MC3   | SSA-27-001   | ✅ Compliant
25.1316    | Lightning     | MC2,MC4 | LTA-24-001 | 🟡 In progress
```

---

## 6. AI/ML Certification (ATA 95–98)

→ [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]

### NN Safety Considerations

| Aspect               | Requirement           | Evidence           |
| -------------------- | --------------------- | ------------------ |
| Operational envelope | Defined, monitored    | ODD specification  |
| Training data        | Documented, validated | Dataset provenance |
| Inference bounds     | Runtime monitoring    | Safety wrapper     |
| Explainability       | Interpretable outputs | SHAP, attention    |
| Fail-safe            | Graceful degradation  | Fallback logic     |

### DAL for NN Systems

| Application                 | Typical DAL | Notes            |
| --------------------------- | ----------- | ---------------- |
| Flight control augmentation | A/B         | Safety-critical  |
| Predictive maintenance      | D           | Advisory         |
| Passenger services          | E           | No safety effect |

---

## 7. Evidence Packages

### Per-System Certification Package

```
XX-00-10_Certification/
├── XX-00-10-01_Certification_Plan.md
├── XX-00-10-02_Compliance_Matrix.xlsx
├── XX-00-10-03_Statement_of_Compliance.md
├── XX-00-10-04_DER_Findings/
│   ├── Finding_001_Resolution.md
│   └── Finding_002_Resolution.md
├── XX-00-10-05_MoC_Evidence/
│   ├── MC2_Analyses/
│   ├── MC3_Safety/
│   ├── MC4_Tests/
│   └── MC6_Flight/
└── XX-00-10-06_Authority_Correspondence/
```

### Key Certification Documents

| Document                | Purpose                     | Location        |
| ----------------------- | --------------------------- | --------------- |
| Certification Plan      | Overall strategy, schedule  | XX-00-10-01     |
| Compliance Matrix       | Para-by-para status         | XX-00-10-02     |
| Statement of Compliance | Final declaration           | XX-00-10-03     |
| TCDS                    | Type Certificate Data Sheet | Authority issue |

---

## 8. Key ATA Chapters for Certification

### Safety-Critical Systems

| ATA                                  | System     | Certification Focus               |
| ------------------------------------ | ---------- | --------------------------------- |
| [[ATA_26_Fire_Protection]]           | Fire       | H₂ fire safety special conditions |
| [[ATA_27_Flight_Controls]]           | FCS        | FBW certification, control laws   |
| [[ATA_28_Fuel_and_Hydrogen_Systems]] | Fuel       | Cryogenic H₂ special conditions   |
| [[ATA_71_Power_Plant]]               | Propulsion | DEP certification basis           |

### Software-Intensive Systems

| ATA                                    | System    | DO-178C Scope |
| -------------------------------------- | --------- | ------------- |
| [[ATA_22_Auto_Flight]]                 | Autopilot | DAL B         |
| [[ATA_27_Flight_Controls]]             | FBW       | DAL A         |
| [[ATA_34_Navigation]]                  | NAV       | DAL B/C       |
| [[ATA_42_Integrated_Modular_Avionics]] | Platform  | Mixed DAL     |

---

## 9. Certification Milestones

| Milestone    | Target  | Activities                          |
| ------------ | ------- | ----------------------------------- |
| PDR          | 2025-Q2 | FHA complete, preliminary DAL       |
| CDR          | 2026-Q2 | PSSA complete, SSA draft            |
| TRR          | 2027-Q2 | V&V plans approved                  |
| First Flight | 2027-Q4 | Flight test plan approved           |
| TC           | 2029-Q2 | SSA closed, compliance demonstrated |
| EIS          | 2029-Q2 | OSD approved                        |

---

## 10. Tools & Validators

| Tool                          | Purpose                     |
| ----------------------------- | --------------------------- |
| [[Structure_Validator]]       | OPT-IN folder compliance    |
| [[CI_Component_ID_Validator]] | Part number validation      |
| Traceability Matrix Generator | Requirement → Test coverage |

---

## 11. Cross-Channel Interfaces

| Channel                           | Interface                                       |
| --------------------------------- | ----------------------------------------------- |
| [[LC-01_Design_Engineering_Home]] | Design data → V&V input                         |
| [[LC-03_Operations_MRO_Home]]     | Ops constraints → MoC selection & assumptions   |
| [[LC-04_Data_AI_DPP_Home]]        | NN safety evidence, data/AI lifecycle           |
| [[LC-05_Org_Management_Home]]     | Certification status reporting, risk dashboards |

---

## 12. Quick Reference

| Item                | Value                      |
| ------------------- | -------------------------- |
| Certification basis | CS-25, Part 25 + SC        |
| Primary standards   | ARP4754A, ARP4761, DO-178C |
| Target TC           | 2029-Q2                    |
| DER delegation      | TBD                        |

---

← [[Home]] · [[LC-02A_Safety_and_Hazards]] · [[LC-02B_V_and_V_and_Means_of_Compliance]] · [[LC-02C_Authorities_Interfaces_and_Audits]]
