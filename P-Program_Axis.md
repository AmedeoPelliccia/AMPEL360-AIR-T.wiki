# P-Program_Axis

```yaml
title: P — Program Axis
applicability: [All LC Channels]
audience_type: program_axis
status: Active
confidentiality: INTERNAL_ENGINEERING
linked_axes: [P, O, T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
```

---

## 1. Purpose

The **P — Program Axis** groups all ATA chapters that define the **physical program context** of AMPEL360:

* aircraft **dimensions, stations and zoning**,
* **ground handling** conditions (lifting, shoring, towing, taxiing),
* **weight and balance** references,
* **servicing** points, fluids and turnaround-related baselines.

It provides the **common “physical world” reference frame** that all other axes depend on:

* LC-01 design and performance
* LC-02 certification envelopes
* LC-03 operations and MRO
* LC-06 resources, costs and industrialisation

The P axis is the **geometric and servicing backbone** of the Q100 (and family variants), independent of operator-specific manuals.

---

## 2. Included ATA Chapters

The P axis currently includes:

| ATA Chapter | Name                  | Focus                                          |
| ----------- | --------------------- | ---------------------------------------------- |
| ATA_06      | Dimensions_and_Areas  | Geometry, stations, zones, doors, clearances   |
| ATA_07      | Lifting_and_Shoring   | Jacking, lifting, shoring conditions           |
| ATA_08      | Leveling_and_Weighing | Level/trimming references, weighing procedures |
| ATA_09      | Towing_and_Taxiing    | Tow points, taxi limitations, path constraints |
| ATA_12      | Servicing             | Fluid types, points, quantities, servicing ops |

Each of these chapters adopts the **standard ATA + XX-00 lifecycle + XX-10…XX-90 buckets** pattern.

---

## 3. Role of the P Axis in AMPEL360

The P axis answers core questions such as:

* Where exactly is this component in the aircraft reference frame?
* Which ground operations are permissible and under what constraints?
* What servicing is required for a given mission profile?
* How do geometry and weight envelopes impact performance and certification?

It is the **geometric, kinematic and ground-operations reference** that all LC channels must obey.

---

## 4. Structure in the Repository

Canonical root:

```text
OPT-IN_FRAMEWORK/
  P-PROGRAM/
    ATA_06-DIMENSIONS_AND_AREAS/
    ATA_07-LIFTING_AND_SHORING/
    ATA_08-LEVELING_AND_WEIGHING/
    ATA_09-TOWING_AND_TAXIING/
    ATA_12-SERVICING/
```

Each ATA chapter under P follows:

```text
ATA_06-DIMENSIONS_AND_AREAS/
  06-00_GENERAL/
    06-00-01_Overview/
    06-00-02_Safety/
    06-00-03_Requirements/
    06-00-04_Design/
    06-00-05_Interfaces/
    06-00-06_Engineering/
    06-00-07_V_AND_V/
    06-00-08_Prototyping/
    06-00-09_Production_Planning/
    06-00-10_Certification/
    06-00-11_EIS_Versions_Tags/
    06-00-12_Services/
    06-00-13_Subsystems_Components/
    06-00-14_Ops_Std_Sustain/
  06-10_Operations/
  06-20_Subsystems/
  06-30_ANCHORS/
  06-40_Software/
  06-50_Structures/
  06-60_Storages/
  06-70_Propulsion/
  06-80_Energy/
  06-90_Tables_Schemas/
```

The same pattern applies to ATA_07, ATA_08, ATA_09, ATA_12.

---

## 5. Chapter Summaries

### 5.1 ATA_06_Dimensions_and_Areas

Defines:

* global aircraft dimensions (span, length, height)
* reference planes and stations (X/Y/Z axes, fuselage stations, wing stations)
* zones, access doors, and relevant clearances
* BWB-specific cabin and volume segment definitions

This chapter is authoritative for:

* geometry baselines (linked to LC-01A/LC-01E)
* external clearances for ground equipment (LC-03B)
* noise and community corridor mapping (LC-07B)

---

### 5.2 ATA_07_Lifting_and_Shoring

Defines:

* jacking and lifting points
* allowable load envelopes for jacking
* shoring patterns and supports
* restrictions during lifting operations

It is critical for:

* safe MRO operations (LC-03C)
* structural safety assumptions (LC-02A, XX-00-02_Safety)
* robotics and agentic systems operating around jacked aircraft (LC-09A/LC-09B).

---

### 5.3 ATA_08_Leveling_and_Weighing

Defines:

* leveling references and procedures
* weighing configurations and conditions
* correction factors and uncertainty envelopes
* mass reporting templates and UTCS-coded records

This chapter underpins:

* performance and stability baselines (LC-01E)
* weight and balance safety constraints (LC-02A)
* fleet monitoring of mass evolution (LC-03A / LC-06A)

---

### 5.4 ATA_09_Towing_and_Taxiing

Defines:

* towbar and towbarless interfaces
* towing speeds, paths and limitations
* taxi speed and steering constraints
* H₂-specific ground safety constraints during towing/taxiing

Essential for:

* airport integration models (LC-03A/B)
* ground risk assessments (LC-02A)
* community noise/impact corridors during taxi (LC-07B).

---

### 5.5 ATA_12_Servicing

Defines:

* servicing fluids and materials (H₂, water, oils, coolants, etc.)
* servicing points and access panels
* quantities, quality standards and inspection intervals
* servicing sequences for circularity and H₂ operations

This chapter is a key interface between:

* LC-03B ground/turnaround operations
* LC-08 crew procedures (cabin/flight crew awareness)
* LC-07C public sustainability communication (servicing-related emissions and loops).

---

## 6. Interaction with LC Channels

| LC Channel | How it Uses P Axis                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------ |
| **LC-01**  | Geometry, mass baselines, and servicing conditions as design constraints.                        |
| **LC-02**  | Safety envelopes, towing/taxi/lifting constraints, servicing limits as part of MoCs.             |
| **LC-03**  | Operational playbooks for ground and turnaround operations, leveling/weighing, towing.           |
| **LC-04**  | Data schemas and DPP entries that encode geometry, ground ops conditions and servicing events.   |
| **LC-05**  | Strategic program views: how geometry and servicing drive portfolio decisions and risks.         |
| **LC-06**  | Cost models for ground ops, servicing, GSE, and infrastructure investments.                      |
| **LC-07**  | Community and passenger narratives linked to visible operations (taxiing, servicing, noise).     |
| **LC-08**  | Crew awareness of servicing, towing, lifting constraints and their safety implications.          |
| **LC-09**  | Constraints for manufacturing test rigs, factory test stands and agentic ground support systems. |

---

## 7. Relationship with Other Axes

* **O axis (Organization)** provides **top-level rules**; P axis encodes **physical realisation** (where, how large, how to handle on ground).
* **T axis (Technology)** defines the **systems**; P axis defines the **aircraft context** in which they sit and are serviced.
* **I axis (Infrastructures)** covers the **external infrastructures**; P axis sets what the aircraft physically requires from them (clearances, servicing points, constraints).
* **N axis (NN & DPP)** provides **digital twins and DPP**; P axis defines the physical geometry and servicing events that are mirrored in those twins and passports.

---

## 8. Typical Artefacts under P Axis

Within `P-PROGRAM/ATA_06-DIMENSIONS_AND_AREAS/` and peers, you will typically find:

* **XX-00-01_Overview/**

  * high-level aircraft dimensional summary, BWB diagrams
* **XX-00-03_Requirements/**

  * geometric and ground handling requirements
* **XX-00-04_Design/**

  * reference geometry descriptions, station tables, layout sketches
* **XX-00-06_Engineering/**

  * clearance analyses, turning radius calculations, ground loads
* **XX-00-07_V_AND_V/**

  * validation of geometry vs. airport compatibility studies
* **XX-10_Operations/**

  * ground operations use-cases, servicing scenarios, mission turnarounds
* **XX-90_Tables_Schemas/**

  * stations/zones tables, towing speed tables, servicing quantity schemas.

---

## 9. Related Pages

* [[ATA_Chapter_Guide]]
* [[Lifecycle_Folders]]
* [[Cross_ATA_Buckets]]
* [[OPT-IN_Framework]]
* [[LC-03_Operations_MRO_Home]]
* [[LC-06_Resources_Finance_Home]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
The P — Program Axis provides the **physical program context** in which all design, certification, operations, AI and agentic systems must operate, ensuring a single, coherent reference for geometry, ground handling and servicing across the entire ecosystem.
