# Lifecycle_Folders

```yaml
title: Lifecycle Folders — XX-00 Skeleton
applicability: [All LC Channels, All OPT-IN Axes]
audience_type: universal_lifecycle_structure
status: Active
confidentiality: INTERNAL_ENGINEERING
linked_axes: [O, P, T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
```

---

# 1. Purpose

The **Lifecycle Folders (XX-00)** constitute the **mandatory, transversal documentation skeleton** across the entire AMPEL360 OPT-IN framework.

They ensure that every system, subsystem, component, dataset, algorithm, process, or infrastructure element is documented **consistently**, using:

* the same lifecycle phases,
* the same evidence types,
* the same traceability structure,
* and the same review/approval routes.

They are the backbone that enables **PDDDS/IGCM**, **UTCS traceability**, **GenCCC cross-references**, and **CGen automation**.

---

# 2. Overview of the Lifecycle Skeleton (XX-00)

Every ATA chapter, subsystem, or OPT-IN element must contain the following lifecycle folders:

| Folder                             | Purpose                                                                     |
| ---------------------------------- | --------------------------------------------------------------------------- |
| **XX-00-01_Overview**              | Purpose, scope, boundaries, stakeholders, constraints.                      |
| **XX-00-02_Safety**                | Hazards, FHA/PSSA/SSA extracts, safety assumptions, critical items.         |
| **XX-00-03_Requirements**          | Functional/performance/safety requirements, applicability, ODD slices.      |
| **XX-00-04_Design**                | Architecture, design decisions, diagrams, models, assets, drawings.         |
| **XX-00-05_Interfaces**            | ICDs, data contracts, routing, connectors, integration constraints.         |
| **XX-00-06_Engineering**           | Analysis, simulation, computation, algorithms, FEM/CFD, performance.        |
| **XX-00-07_V_AND_V**               | Test plans, coverage matrices, MoCs, results, evidence, compliance.         |
| **XX-00-08_Prototyping**           | Lab builds, mock-ups, demonstrators, experimental setups.                   |
| **XX-00-09_Production_Planning**   | Industrialization, manufacturability, rates, tooling, process sheets.       |
| **XX-00-10_Certification**         | Certification basis, CRIs, means of compliance, authority Q&A, dossiers.    |
| **XX-00-11_EIS_Versions_Tags**     | Configuration states, versions, mods, SBs, EIS releases.                    |
| **XX-00-12_Services**              | Service procedures, support models, software updates, operational guidance. |
| **XX-00-13_Subsystems_Components** | CI catalogue, subcomponents, assemblies, part metadata.                     |
| **XX-00-14_Ops_Std_Sustain**       | Operational standards, sustainability, circularity, steady-state ops.       |

These folders appear **in every ATA chapter** and **in every OPT-IN axis** (O, P, T, I, N).

---

# 3. Why XX-00 exists

The XX-00 skeleton solves five structural problems:

## 3.1 Coherent storage of heterogeneous artefacts

LC-01 (design), LC-02 (certification), LC-03 (ops), LC-04 (AI), LC-09 (agents) all need to store evidence differently.
XX-00 standardizes **where things live**.

## 3.2 Predictable locations for CGen automation

CGen lanes expect known folders:

* Lane 1: indexes
* Lane 2: design extracts
* Lane 3: GenCCC cross-reference
* Lane 4: doc validators
* Lane 5: schemas & DPP updates

XX-00 is the anchor that allows full repo generation.

## 3.3 UTCS traceability from requirement → design → test → certification

XX-00 aligns 02 (Safety), 03 (Requirements), 04 (Design), 06 (Engineering), and 07 (V&V) for deterministic trace.

## 3.4 Certification compliance

Authorities expect **structured lifecycle artefacts**.
XX-00 provides a cert-ready structure independent of ATA chapter.

## 3.5 Digital product longevity

Across versions, fleets, and aircraft families (Q80, Q100, Q120), XX-00 ensures compatibility and reuse.

---

# 4. Detailed Folder Definitions

---

## **4.1 XX-00-01_Overview**

Defines the **scope, responsibilities, boundaries, assumptions, stakeholders**, and link to parent architecture.

Examples:

* what part of the wing/fuselage/subsystem is covered
* operational context
* constraints or exclusions
* responsible engineering authority

---

## **4.2 XX-00-02_Safety**

Captures the entire **safety foundation**:

* FHA, PSSA, SSA extracts
* hazard tables
* DAL allocation
* critical items, design constraints
* safety-related assumptions and prohibitions

This folder feeds LC-02A and certification dossiers.

---

## **4.3 XX-00-03_Requirements**

Canonically stores:

* functional requirements
* performance envelopes
* safety constraints
* applicability (ODD slices)
* verification IDs
* cross-links to GenCCC requirement registry

This is the master source for CGen requirement→evidence matrices.

---

## **4.4 XX-00-04_Design**

Includes all **architectural and design reasoning**, including:

* design notes
* decision logs
* parametric models
* CAD/BIM geometry exports (lightweight formats only)
* diagrams
* design guidelines or trade-offs

---

## **4.5 XX-00-05_Interfaces**

Defines all **ICDs and integration constraints**:

* electrical, mechanical, thermal, data, software interfaces
* connector specs
* data contracts (JSON/YAML schemas)
* UTCS-registered field definitions
* routing and penetrations

Critical for cross-ATA integration.

---

## **4.6 XX-00-06_Engineering**

The **analytical workbench**:

* FEM, CFD, thermal models
* load case results
* algorithm derivations
* surrogate models
* validation studies
* optimisation runs

(Only text + lightweight artefacts; no binaries.)

---

## **4.7 XX-00-07_V_AND_V**

Stores all **verification and validation evidence**:

* test plans
* coverage matrices
* means of compliance
* results summaries
* simulated vs. real comparison
* conformance reports for AI/ML models

Fed directly into LC-02B certification.

---

## **4.8 XX-00-08_Prototyping**

Documents the **physical or digital prototypes**:

* lab builds
* demonstrators
* mock-ups
* experimental testbeds

---

## **4.9 XX-00-09_Production_Planning**

Covers:

* manufacturability
* industrialization process sheets
* tooling
* rate planning
* supply chain constraints
* make/buy rationale

Linked to LC-06 and LC-09A.

---

## **4.10 XX-00-10_Certification**

Authoritative storage for:

* certification basis
* CRIs / Issue Papers
* authority Q&A
* TCDS-reference artefacts
* formal submissions
* compliance summaries

---

## **4.11 XX-00-11_EIS_Versions_Tags**

Controls:

* configuration states
* SBs / Mods
* variant tagging (Q80/Q100/Q120)
* change logs
* version gates

---

## **4.12 XX-00-12_Services**

All **service models**:

* operational procedures
* support models
* data service APIs
* update policies (software/hardware)

---

## **4.13 XX-00-13_Subsystems_Components**

Defines:

* component catalogue
* assemblies
* CI IDs
* standard parts

Directly linked to ATA chapters and LC-09 manufacturing.

---

## **4.14 XX-00-14_Ops_Std_Sustain**

Long-term operational and sustainability content:

* circularity models
* maintenance cycles
* steady-state operational envelopes
* energy/CO₂ flows
* environmental metrics

---

# 5. Cross-Domain Usage

| Lifecycle Folder       | LC-01 | LC-02 | LC-03 | LC-04         | LC-05 | LC-06 | LC-07 | LC-08 | LC-09 |
| ---------------------- | ----- | ----- | ----- | ------------- | ----- | ----- | ----- | ----- | ----- |
| XX-00-02_Safety        | ✔     | ✔     | —     | ✔ (AI safety) | —     | —     | —     | —     | ✔     |
| XX-00-03_Requirements  | ✔     | ✔     | ✔     | ✔             | —     | —     | —     | —     | ✔     |
| XX-00-04_Design        | ✔     | —     | —     | ✔             | —     | —     | —     | —     | ✔     |
| XX-00-07_V_AND_V       | ✔     | ✔     | ✔     | ✔             | —     | —     | —     | ✔     | ✔     |
| XX-00-10_Certification | —     | ✔     | —     | ✔ (AI MoCs)   | —     | —     | —     | —     | —     |

---

# 6. Location in the Repository

Example for ATA 53 (Fuselage):

```
ATA_53-FUSELAGE/
  53-00_GENERAL/
    53-00-01_Overview/
    53-00-02_Safety/
    53-00-03_Requirements/
    53-00-04_Design/
    53-00-05_Interfaces/
    53-00-06_Engineering/
    53-00-07_V_AND_V/
    53-00-08_Prototyping/
    53-00-09_Production_Planning/
    53-00-10_Certification/
    53-00-11_EIS_Versions_Tags/
    53-00-12_Services/
    53-00-13_Subsystems_Components/
    53-00-14_Ops_Std_Sustain/
```

The same pattern applies to:

* all ATA 00–99 chapters
* all OPT-IN axes (O, P, T, I, N)
* every LC channel, when generating documentation

---

# 7. Validators & Automation

CGen and GenCCC expect the following:

### Required:

* all XX-00 folders present
* correct numbering
* subfolders containing at least placeholder `.md`
* metadata YAML
* UTCS IDs for requirements/evidence

### Automated:

* index creation
* traceability matrices
* certification bundles
* DPP synchronisation
* diagram regeneration

---

# 8. Related Pages

* [[OPT-IN_Framework]]
* [[ATA_Structure]]
* [[UTCS_Overview]]
* [[GenCCC_Overview]]
* [[CGen_Overview]]
* [[Life_Cycle_Channels]]
* [[Documentation_Management_Policy]]

---

# AMPEL360 Q100 — OPT-IN Framework Documentation

Lifecycle folders are the foundation of **traceable, auditable, certifiable, reproducible** engineering content across the entire AMPEL360 digital ecosystem.

---
