# **Cross_ATA_Buckets — XX-10 to XX-90 cross-cutting structures**

Aligned with your current skeleton:

* XX-10_Operations
* XX-20_Subsystems
* XX-30_ANCHORS
* XX-40_Software
* XX-50_Structures
* XX-60_Storages
* XX-70_Propulsion
* XX-80_Energy
* XX-90_Tables_Schemas

No comments, no meta.
Just the page.

---

# Cross_ATA_Buckets

```yaml
title: Cross-ATA Buckets — XX-10 to XX-90
applicability: [All LC Channels, All OPT-IN Axes]
audience_type: cross_chapter_architecture
status: Active
confidentiality: INTERNAL_ENGINEERING
linked_axes: [O, P, T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
```

---

# 1. Purpose

The **Cross-ATA Buckets (XX-10…XX-90)** provide a **horizontal structuring layer** across all ATA chapters and OPT-IN axes.

They answer the question:

> “Where do I put content that cuts across multiple ATA chapters or that is better viewed as a *‘type of thing’* (operations, subsystems, software, structures, energy, etc.) instead of a single ATA system?”

Cross-ATA buckets:

* complement the **XX-00 Lifecycle Folders**,
* provide a **system-of-systems view**,
* group similar artefacts (e.g. all software, all subsystems),
* allow **CGen, GenCCC, UTCS, and LC channels** to reason over classes of content (software, energy, storages…) instead of only per ATA chapter.

They are the backbone for **cross-cutting engineering, safety, operations, and AI governance views**.

---

# 2. Bucket Overview

| Bucket Folder        | Short Name | Primary Focus                                              |
| -------------------- | ---------- | ---------------------------------------------------------- |
| XX-10_Operations     | Operations | Operational concepts, procedures, playbooks, ops artefacts |
| XX-20_Subsystems     | Subsystems | System-level groupings below ATA, functional clusters      |
| XX-30_ANCHORS        | ANCHORS    | Circularity, modularity, repairability, structural anchors |
| XX-40_Software       | Software   | SW components, pipelines, scripts, code-level artefacts    |
| XX-50_Structures     | Structures | Structural assemblies, joints, supports, load paths        |
| XX-60_Storages       | Storages   | Hydrogen, batteries, tanks, material storages, logistics   |
| XX-70_Propulsion     | Propulsion | Propulsors, engines, fans, rotors, integrated propulsion   |
| XX-80_Energy         | Energy     | Energy flows, conversion chains, power management          |
| XX-90_Tables_Schemas | Tables     | Data tables, schemas, contracts, ontology, registries      |

Each bucket exists under the relevant ATA/axis and is tied to one or more **Lifecycle Folders (XX-00)**.

---

# 3. Relationship to Lifecycle Folders (XX-00)

The relationship is:

* **XX-00** = lifecycle phase (Overview, Safety, Requirements, Design, etc.)
* **XX-10…XX-90** = cross-cutting *domain grouping* (Operations, Subsystems, Software, etc.)

For a given ATA chapter, both layers combine:

Example (ATA 53 – Fuselage):

```text
ATA_53-FUSELAGE/
  53-00_GENERAL/          # Lifecycle folders
  53-10_Operations/       # Operations bucket for fuselage
  53-20_Subsystems/       # Subsystems under fuselage
  53-30_ANCHORS/          # Circularity/anchors specific to fuselage
  53-40_Software/         # SW logic related to ATA 53 (if any)
  53-50_Structures/       # Detailed fuse structural assemblies
  53-60_Storages/         # Storage within fuselage (if applicable)
  53-70_Propulsion/       # Interfaces to propulsion (if applicable)
  53-80_Energy/           # Energy flows involving fuselage structure
  53-90_Tables_Schemas/   # Data tables and schemas for ATA 53
```

This gives a **2D grid**:

* axis 1: lifecycle (XX-00)
* axis 2: cross-ATA buckets (XX-10…XX-90)

---

# 4. Bucket Definitions

---

## 4.1 XX-10_Operations

**Purpose:** Hold all **operational views**, procedures, and concepts that are not limited to a single lifecycle folder and may cut across design, safety, and services.

Typical content:

* operational scenarios and use cases
* operating modes and states
* turnaround concepts
* roles, responsibilities and operational concepts of employment (CONOPS)
* mission timelines

Use cases:

* LC-03 Flight Ops & Ground Ops
* LC-07 Community & Public views
* safety-related ops assumptions (LC-02A)

---

## 4.2 XX-20_Subsystems

**Purpose:** Group **coherent subsystems** that may involve several ATA references but are treated as one engineering object.

Examples:

* “Center Body Shell”, “Cabin Floor Grid”, “ECS Pack” inside ATA 53/ATA 21
* “Hydrogen Distribution Manifold” spanning ATA 28 + ATA 36
* “Cabin Experience Subsystem” spanning ATA 44 + ATA 46

Under a given ATA, XX-20 organizes subsystem subfolders:

```text
ATA_53-FUSELAGE/
  53-20_Subsystems/
    53-20-01_Center_Body_Shell/
    53-20-02_Cabin_Floor_Grid/
```

Each subsystem folder internally uses the **XX-00 lifecycle skeleton**.

---

## 4.3 XX-30_ANCHORS

**Purpose:** Capture **circularity, anchors, interfaces, repairability, modularity, and long-term sustainability**.

ANCHORS conceptually focuses on:

* where and how systems are attached, removed, or replaced
* circularity routes (reuse, remanufacture, recycle)
* integration of CO₂ capture, synthesis, and circular GSE units
* design for maintainability and modular swapping

Typical links:

* ATA_53_Fuselage, ATA_57_Wings, ATA_85_Circularity_Infrastructure
* LC-01A (Airframe & Structures), LC-03C (MRO), LC-07/LC-08 (ops)

---

## 4.4 XX-40_Software

**Purpose:** Centralize **software-related artefacts**:

* embedded SW components
* control logic documentation
* scripts, automation, toolchains
* pipelines and orchestration logic that are not confined to a single code repo
* requirements and architecture for software elements

This is especially relevant for:

* LC-01D_Software_Control_and_Embedded
* LC-04B_AI_ML_Models_and_Training
* LC-09B_Agentic_Orchestration_and_Optimization

---

## 4.5 XX-50_Structures

**Purpose:** Provide a **structural view** independent of pure ATA breakdown.

Content:

* assemblies, joints, reinforcement structures
* structural routes for loads
* mounts, frames, ribs, spars supporting subsystems
* structural aspects of circularity (repair, modular segments)

For ATA 53, XX-50 might look like:

```text
53-50_Structures/
  53-50-01_Frames_and_Longitudinals/
  53-50-02_Pressure_Shell_Panels/
  53-50-03_Joints_and_Fittings/
```

---

## 4.6 XX-60_Storages

**Purpose:** Describe **storage systems** across the aircraft and related infrastructures.

Includes:

* hydrogen tanks
* battery packs and related containers
* CO₂ storage modules
* logistics containers used in the circular chain

Cross-links with:

* ATA_28_Fuel_and_Hydrogen_Systems
* ATA_88_Thermal_and_Energy_Infrastructure
* LC-03B (GSE & ground storages)
* LC-09A (handling robots for storage units)

---

## 4.7 XX-70_Propulsion

**Purpose:** Group all **propulsion-related content** in a cross-ATA way.

Includes:

* propulsors/engine pods
* pylons and integration structures
* power conversion elements directly tied to thrust production
* multi-spool / multi-fan integration for BWB

This bucket is heavily used by:

* LC-01E_Integration_Architecture_and_Performance
* LC-02A_ Safety and Hazards
* LC-03A_Flight_Operations

---

## 4.8 XX-80_Energy

**Purpose:** Provide a **system-of-systems view of energy**:

* energy flows (chemical, electrical, thermal)
* conversion chains (H₂ → electrical → propulsion → heat → captured/vented)
* storage vs consumption vs recovery
* energy budgets per mission, per configuration

This is the key integration point for:

* ATA_24_Electrical_Power
* ATA_28_Fuel_and_Hydrogen_Systems
* ATA_88_Thermal_and_Energy_Infrastructure
* LC-01E (performance), LC-04 (data/AI), LC-06 (cost/ROI), LC-07C (public sustainability).

---

## 4.9 XX-90_Tables_Schemas

**Purpose:** Act as the **canonical home for structured data representations**:

* CSV/Parquet table definitions
* JSON/YAML schemas
* ontology, taxonomies, controlled vocabularies
* UTCS field registries
* cross-ATA tables used by CGen, GenCCC, CAOS, UTCS

Typical examples:

* requirement tables
* mission parameter tables
* energy budget tables
* DPP schema definitions
* model card templates

---

# 5. How Cross-ATA Buckets Are Used

## 5.1 By LC Channels

* **LC-01:** uses XX-20, XX-50, XX-60, XX-70, XX-80 to structure engineering artefacts across ATA.
* **LC-02:** reads XX-30, XX-40, XX-90 for safety chains, MoCs, test evidence tables.
* **LC-03:** consumes XX-10, XX-60, XX-80 for operations and MRO flows.
* **LC-04:** depends heavily on XX-40 (software), XX-80 (energy), XX-90 (schemas).
* **LC-09:** uses all buckets as the **operational domain** for agents and robotics (XX-20, XX-40, XX-60, XX-70, XX-80, XX-90).

## 5.2 By CGen & GenCCC

* **CGen**:

  * auto-discovers relevant artefacts by bucket code
  * generates indexes, cross-reference maps
  * builds specialized tables (e.g. all energy storages from all ATA under XX-60)

* **GenCCC**:

  * cross-links requirements, design, tests, and certification evidence across ATA using bucket semantics (e.g. all **Propulsion** references aggregated via XX-70 entries).

---

# 6. Naming & Structure Conventions

* Bucket folders always use:
  `XX-<bucket>_<Name>` (e.g. `53-20_Subsystems`, `20-60_Storages`).
* Inside each bucket, subfolders follow the same pattern as lifecycle (when needed):

  * `XX-20-01_<Subsystem_Name>/XX-00-01_Overview/…`
* Bucket-level `README.md` or equivalent “00_INDEX.md” must describe:

  * scope of the bucket for that ATA
  * list of children
  * cross-links to LC and UTCS codes.

---

# 7. Example: ATA 57 – Wings

```text
ATA_57-WINGS/
  57-00_GENERAL/
    57-00-01_Overview/
    57-00-03_Requirements/
    57-00-04_Design/
    ...
  57-20_Subsystems/
    57-20-01_Wing_Box/
    57-20-02_Flap_Well_and_Trailing_Edge/
  57-30_ANCHORS/
    57-30-01_Circularity_Anchors/
  57-50_Structures/
    57-50-01_Main_Spars/
    57-50-02_Ribs_and_Stiffeners/
  57-60_Storages/
    57-60-01_Wing_H2_Tanks/
  57-70_Propulsion/
    57-70-01_Pylon_Attachments/
  57-80_Energy/
    57-80-01_Wing_Energy_Routing/
  57-90_Tables_Schemas/
    57-90-01_Load_Tables/
    57-90-02_Energy_Routing_Schema.json
```

---

# 8. Related Pages

* [[Lifecycle_Folders]]
* [[OPT-IN_Framework]]
* [[ATA_Structure]]
* [[UTCS_Overview]]
* [[GenCCC_Overview]]
* [[CGen_Overview]]
* [[LC-01_Design_Engineering_Home]]
* [[LC-04_Data_AI_DPP_Home]]
* [[LC-09_Agentic_Manufacturing_Home]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
Cross-ATA Buckets provide the **horizontal view** that makes AMPEL360 a true **system-of-systems**, enabling engineering, operations, AI, manufacturing, and certification to reason over *classes* of artefacts instead of isolated ATA silos.
