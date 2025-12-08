# ATA_Chapter_Guide

```yaml
title: ATA Chapter Guide — Structure, Usage and Conventions
applicability: [All LC Channels, All OPT-IN Axes]
audience_type: ata_chapter_architecture
status: Active
confidentiality: INTERNAL_ENGINEERING
linked_axes: [O, P, T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
```

---

# 1. Purpose

The **ATA Chapter Guide** defines how the AMPEL360 Q100 program:

* interprets ATA/iSpec chapter structure,
* maps ATA chapters into the **OPT-IN axes** (O–P–T–I–N),
* embeds the **Lifecycle Folders (XX-00)** and **Cross-ATA Buckets (XX-10…XX-90)**,
* and applies the ATA chapter pattern consistently across all LC channels and repositories.

It exists to ensure that:

* every system, subsystem, infrastructure and NN/DPP element has a **clear ATA home**,
* engineering, operations, certification and AI domains all speak a **shared chapter language**,
* **CGen, GenCCC, UTCS and DPP** can reason reliably over chapter structure.

---

# 2. ATA in AMPEL360 — High-Level View

AMPEL360 uses **ATA chapters as the primary technical taxonomy** for:

* on-board systems and powerplant
* structures / airframe
* ground infrastructures
* neural networks, DPP and AI integration

Each ATA chapter lives inside exactly one primary OPT-IN axis:

* **O — ORGANIZATION**: general rules, high-level operations information
* **P — PROGRAM**: dimensions, areas, servicing, shoring, etc.
* **T — TECHNOLOGY**: on-board systems and airframe (ATA 20–79)
* **I — INFRASTRUCTURES**: GSE, ground ops, circularity, H₂ infra, logistics, energy, digital infra
* **N — NEURAL NETWORKS & DPP**: NN models, AI integration, DPP and traceability

All chapters also share the **same lifecycle skeleton (XX-00)** and **cross-ATA buckets (XX-10…XX-90)**.

---

# 3. ATA Chapters by OPT-IN Axis

## 3.1 O — ORGANIZATION

Chapters:

* ATA_00_General
* ATA_01_Operations_Information
* ATA_04_Airworthiness_Limitations
* ATA_05_Time_Limits_Maintenance_Checks

Typical focus:

* top-level aircraft descriptive data
* operational information and overview
* mandatory airworthiness limitations
* time limits and standard maintenance check structure

These chapters provide **program-wide constraints and references** for all LC channels.

---

## 3.2 P — PROGRAM

Chapters:

* ATA_06_Dimensions_and_Areas
* ATA_07_Lifting_and_Shoring
* ATA_08_Leveling_and_Weighing
* ATA_09_Towing_and_Taxiing
* ATA_12_Servicing

Typical focus:

* geometric envelope, stations, zones
* ground handling conditions
* towing and taxiing rules
* servicing points and procedures

P-axis chapters define **global aircraft geometry and practical handling context**.

---

## 3.3 T — TECHNOLOGY (On-board Systems & Powerplant)

### 3.3.1 Aircraft Systems (ATA 20–49)

* ATA_20_Standard_Practices_Airframe
* ATA_21_Air_Conditioning_and_Pressurization
* ATA_22_Auto_Flight
* ATA_23_Communications
* ATA_24_Electrical_Power
* ATA_25_Equipment_and_Furnishings
* ATA_26_Fire_Protection
* ATA_27_Flight_Controls
* ATA_28_Fuel_and_Hydrogen_Systems
* ATA_29_Hydraulic_Power
* ATA_30_Ice_and_Rain_Protection
* ATA_31_Indicating_and_Recording
* ATA_32_Landing_Gear
* ATA_33_Lighting
* ATA_34_Navigation
* ATA_35_Oxygen
* ATA_36_Pneumatics
* ATA_37_Vacuum
* ATA_38_Water_and_Waste
* ATA_39_Electrical_Electronic_Panels_and_Multipurpose_Components
* ATA_40_Multisystem
* ATA_41_Water_Ballast
* ATA_42_Integrated_Modular_Avionics
* ATA_43_Emergency_Solar_Panel_System (program extension)
* ATA_44_Cabin_Systems
* ATA_45_Central_Maintenance_System
* ATA_46_Information_Systems
* ATA_47_Nitrogen_Generation_System
* ATA_48_In_Flight_Fuel_Dispensing
* ATA_49_APU

These are the **classical systems chapters**, extended with AMPEL360-specific ones (e.g. ATA 43).

### 3.3.2 Structures / Airframe (ATA 50–57)

* ATA_50_Cargo
* ATA_51_Standard_Practices_Structures
* ATA_52_Doors
* ATA_53_Fuselage
* ATA_54_Nacelles_and_Pylons
* ATA_55_Stabilizers
* ATA_56_Windows
* ATA_57_Wings

These chapters host all **BWB structural and airframe content**, including ANCHORS and circularity integration.

### 3.3.3 Propeller / Rotor (ATA 60–69)

* ATA_60_Standard_Practices_Propeller_Rotor
* ATA_61_Propellers_and_Propulsors
* ATA_62_Main_Rotor
* ATA_63_Rotor_Drives
* ATA_64_Tail_Rotor
* ATA_65_Tail_Rotor_Drive
* ATA_66_Folding_Blades_and_Pylon
* ATA_67_Rotors_Flight_Controls
* ATA_68_Unassigned
* ATA_69_Unassigned

For AMPEL360, these cover **propulsor assemblies and relevant rotor-like configurations**.

### 3.3.4 Powerplant & Propulsion (ATA 70–79)

* ATA_70_Standard_Practices_Engines
* ATA_71_Power_Plant
* ATA_72_Engine_Turbine_Turboprop_Turbofan
* ATA_73_Engine_Fuel_and_Control
* ATA_74_Ignition
* ATA_75_Bleed_Air
* ATA_76_Engine_Controls
* ATA_77_Engine_Indicating
* ATA_78_Exhaust
* ATA_79_Oil

For hydrogen-electric, these chapters map to **propulsion modules, hybrid trains and associated systems**, even when not “engines” in the classical sense.

---

## 3.4 I — INFRASTRUCTURES

Chapters:

* ATA_02_Ground_Operations_Information
* ATA_03_Equipment_Requirements
* ATA_10_Parking_and_Mooring
* ATA_13_Special_Services
* ATA_85_Circularity_Infrastructure
* ATA_86_Hydrogen_Infrastructure
* ATA_87_Logistics_Infrastructure
* ATA_88_Thermal_and_Energy_Infrastructure
* ATA_89_Digital_and_AI_Infrastructure
* ATA_90_Supply_Chain_Infrastructure

These define the **ground, circularity, energy, digital and logistics ecosystem** around the aircraft.

---

## 3.5 N — NEURAL NETWORKS & DPP

Chapters:

* ATA_95_Neural_Networks
* ATA_96_Digital_Product_Passport
* ATA_97_AI_Integration
* ATA_98_Traceability_and_Audit

These chapters are AMPEL360-specific and define:

* NN models and ML systems
* DPP templates and registries
* AI integration with safety, certification and ops
* traceability and audit infrastructures (UTCS, GenCCC, CADET, QAUDIT)

---

# 4. Standard ATA Path Pattern

Every ATA chapter follows the **same base path pattern**:

```text
<OPT-IN Axis>/<ATA_XX-Chapter_Name>/
  XX-00_GENERAL/
    XX-00-01_Overview/
    XX-00-02_Safety/
    XX-00-03_Requirements/
    XX-00-04_Design/
    XX-00-05_Interfaces/
    XX-00-06_Engineering/
    XX-00-07_V_AND_V/
    XX-00-08_Prototyping/
    XX-00-09_Production_Planning/
    XX-00-10_Certification/
    XX-00-11_EIS_Versions_Tags/
    XX-00-12_Services/
    XX-00-13_Subsystems_Components/
    XX-00-14_Ops_Std_Sustain/
  XX-10_Operations/
  XX-20_Subsystems/
  XX-30_ANCHORS/
  XX-40_Software/
  XX-50_Structures/
  XX-60_Storages/
  XX-70_Propulsion/
  XX-80_Energy/
  XX-90_Tables_Schemas/
```

Example:

```text
OPT-IN_FRAMEWORK/T-TECHNOLOGY_AMEDEOPELLICCIA-ON_BOARD_SYSTEMS/
  A-AIRFRAME/
    ATA_57-WINGS/
      57-00_GENERAL/
      57-20_Subsystems/
      57-30_ANCHORS/
      57-50_Structures/
      57-90_Tables_Schemas/
```

---

# 5. File Naming Conventions

## 5.1 General Rule

For content under an ATA chapter:

```text
<ATA>-<Section>-<SubSection>_<Short_Description>.md
```

Examples:

* `57-00-01_Overview.md`
* `57-00-03-001A_Structural_Requirements.md`
* `57-20-01_Center_Body_Shell.md`
* `02-00-01-002A_Applicability_Matrix.md`

Where:

* `<ATA>` = numeric chapter, e.g. `57`, `02`, `85`
* `00` = general lifecycle bundle, or `10`,`20`,`30`… for buckets
* `01` = lifecycle/bucket folder index
* optional `-00xA` = document sequence and revision seed

## 5.2 Metadata

Each main document includes a YAML-like header:

```yaml
Title: "<Human-readable title>"
Identifier: "AMPEL360-<ATA>-<XX>-<DocID>"
Version: "1.0.0"
Status: "Draft"
AccessLevel: "Internal"
Author: "<Domain or Person>"
Axis: "<O|P|T|I|N>"
ATA: "<ATA_xx_Chapter_Name>"
LifecycleFolder: "XX-00-03_Requirements"
Bucket: "XX-20_Subsystems"   # if applicable
UTCS_ID: "<UTCS code>"
```

(This header is consumed by CGen, GenCCC, UTCS, and LC channel views.)

---

# 6. LC Channels ↔ ATA Mapping

Each LC channel interacts with ATA chapters in a **structured way**:

| LC Channel                          | Main ATA Focus                                               |
| ----------------------------------- | ------------------------------------------------------------ |
| LC-01 — Design & Systems Eng.       | All T-axis chapters + structures (50–57)                     |
| LC-02 — Certification & Authorities | All chapters used as cert evidence, esp. 00–05, 20–79, 95–98 |
| LC-03 — Operations & MRO            | O-, P-, I-axis chapters (01, 02, 03, 10, 12, 85–90)          |
| LC-04 — Data, AI & DPP              | ATA 46, 89, 95–98 plus XX-90_Tables_Schemas                  |
| LC-05 — Organization & Management   | All ATA references at summary/decision level                 |
| LC-06 — Resources & Finance         | Cost views of ATA 20–79, 85–90                               |
| LC-07 — Passengers & Community      | ATA 01, 02, 21, 31, 44, 85, 88                               |
| LC-08 — Crew & Medical Ops          | ATA 01, 21, 26, 35, 44, 45                                   |
| LC-09 — Agentic & Manufacturing     | ATA 51–57, 60–79, 46, 89, 95–98 (for agents & MES)           |

---

# 7. How to Choose the Right ATA Chapter

When creating or locating an artefact, follow this decision path:

1. **Is it a system or structure on the aircraft?**
   → Place under **T-axis** (ATA 20–79), then refine to exact chapter.

2. **Is it ground, infrastructure, circularity or logistics?**
   → Place under **I-axis** (ATA 02, 03, 10, 13, 85–90).

3. **Is it organisational, general or high-level operations information?**
   → Place under **O-axis** (ATA 00, 01, 04, 05).

4. **Is it geometry, servicing or physical program context?**
   → Place under **P-axis** (ATA 06–09, 12).

5. **Is it neural network, DPP, AI integration, or traceability logic?**
   → Place under **N-axis** (ATA 95–98).

Then:

* use **XX-00** lifecycle folder for phase (Overview, Requirements, Design, etc.)
* use **XX-10…XX-90** bucket if cross-cutting (Operations, Subsystems, Software, Energy, etc.)

---

# 8. Example: A New ECS Neural Network

Suppose you define an NN for cabin temperature prediction integrated with ECS:

1. **Base system:** ECS → ATA_21_Air_Conditioning_and_Pressurization (T-axis).
2. **NN/AI layer:** ATA_95_Neural_Networks (N-axis).
3. **Traceability:** ATA_98_Traceability_and_Audit.
4. **Lifecycle folders:**

   * `21-00-03_Requirements` for ECS requirements
   * `95-20-21_NN_ECS/95-20-21-002_Cabin_Temp_Predictor.md` for NN spec
   * `95-00-07_V_AND_V` for NN evidence
5. **Cross-ATA buckets:**

   * `21-40_Software` for ECS SW integration
   * `95-90_Tables_Schemas` for training/eval/log schemas

All cross-linked through UTCS IDs and GenCCC.

---

# 9. Validators & Automation Hooks

CGen, GenCCC and other tools rely on ATA conventions:

* **ATA_XX-Name** pattern in folder names.
* Presence of **57-00_GENERAL** + bucket folders (`57-20_Subsystems`, `57-50_Structures`, etc.).
* Conformance of files to `<ATA>-<Section>-<SubSection>_<Title>.md`.
* Metadata headers with `ATA:` and `Axis:`.
* UTCS IDs for traceability.

Validators report:

* missing lifecycle folders for an ATA
* stray files outside ATA structure
* inconsistent ATA naming
* missing cross-ATA bucket where expected (e.g. XX-50 for structures).

---

# 10. Related Pages

* [[OPT-IN_Framework]]
* [[Lifecycle_Folders]]
* [[Cross_ATA_Buckets]]
* [[UTCS_Overview]]
* [[GenCCC_Overview]]
* [[CGen_Overview]]
* [[Life_Cycle_Channels]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
The ATA Chapter Guide provides the **canonical spine** connecting systems, structures, infrastructures, neural networks, and digital product passports across the entire lifecycle of the AMPEL360 BWB H₂ Hy-E family.
