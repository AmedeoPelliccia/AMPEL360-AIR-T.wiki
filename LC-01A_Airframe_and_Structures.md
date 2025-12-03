```YAML
---
title: LC-01A — Airframe & Structures
applicability: [LC-01]
lc01_subaudience: LC-01A
audience_type: design_engineering_structures
linked_axes: [P, T, I, N]
linked_ata:

* ATA_20_Standard_Practices_Airframe
* ATA_51_Standard_Practices_Structures
* ATA_52_Doors
* ATA_53_Fuselage
* ATA_54_Nacelles_and_Pylons
* ATA_55_Stabilizers
* ATA_56_Windows
* ATA_57_Wings
  linked_lc_channels: [LC-01, LC-02, LC-03, LC-04]
  confidentiality: INTERNAL_ENGINEERING

---
```
# LC-01A — Airframe & Structures

🔧 **Subchannel of LC-01 — Design & Systems Engineering**
Scope: **BWB airframe geometry, primary/secondary structure, loads, stiffness, mass properties, jointing and integration** for the AMPEL360 Q100 (and family).

This page is the **entry point for all structural and airframe design work** inside the OPT-IN / ATA framework.

---

## 1. Mission & Scope

### 1.1 Mission

Design, analyse and maintain the **airframe and structural definition** of the AMPEL360 Q100 so that it:

* Meets **aeroelastic, strength and fatigue** requirements
* Embeds the **BWB geometry and cabin layout** constraints
* Hosts **systems, storages, propulsion and circularity structures** (ANCHORS)
* Remains **traceable** to requirements, loads, tests and certification evidence

### 1.2 In / Out of Scope

**In scope (LC-01A):**

* Global BWB geometry and structural layout (span, sweep, thickness distribution)
* Primary structures (wings, center body, frames, spars, ribs, skins, pressure shells)
* Secondary structures (floor grids, monuments supports, system racks, fairings)
* Structural interfaces to:

  * Systems (T-axis chapters)
  * Infrastructures (I-axis — docking, mooring, GSE)
  * Propulsion and storages (ATA 70–79, storages in ATA 60)
* Structural aspects of circularity and ANCHORS (repairability, modularity, reuse)

**Out of scope (but tightly linked):**

* Detailed system design (LC-01B)
* Control laws and autoflight (LC-01C)
* Software/embedded implementation (LC-01D)
* Pure performance modelling (LC-01E, but with structural inputs)

---

## 2. Structural Domain in OPT-IN & ATA

### 2.1 Axes

* **P-axis (Program)** — baseline geometry & mass:

  * [[ATA_06_Dimensions_and_Areas]]
  * [[ATA_08_Leveling_and_Weighing]]
* **T-axis (Technology)** — structural subsystems:

  * [[ATA_20_Standard_Practices_Airframe]]
  * [[ATA_51_Standard_Practices_Structures]]
  * [[ATA_52_Doors]]
  * [[ATA_53_Fuselage]]
  * [[ATA_54_Nacelles_and_Pylons]]
  * [[ATA_55_Stabilizers]]
  * [[ATA_56_Windows]]
  * [[ATA_57_Wings]]
* **I-axis (Infrastructures)** — structural interfaces to ground:

  * [[ATA_02_Ground_Operations_Information]]
  * [[ATA_10_Parking_and_Mooring]]
* **N-axis (Neural Networks & DPP)** — structural digital twins:

  * [[ATA_95_Neural_Networks]] (structural NN models)
  * [[ATA_96_Digital_Product_Passport]] (structural DPP entries)

---

## 3. Primary Content Areas (Where Things Live)

### 3.1 Lifecycle Folders (XX-00)

From LC-01A perspective, the most important lifecycle folders are:

| Folder                             | Structural Focus              | Typical Content                                       |
| ---------------------------------- | ----------------------------- | ----------------------------------------------------- |
| [[XX-00-01_Overview]]              | Structural scope & boundaries | Structural breakdown, BWB zones, load paths           |
| [[XX-00-02_Safety]]                | Structural safety assumptions | SF factors, damage tolerance, critical items          |
| [[XX-00-03_Requirements]]          | Loads, stiffness, margins     | Strength, fatigue, aeroelastic requirements           |
| [[XX-00-04_Design]]                | Geometry, layout, sizing      | 3D models, drawings, design notes, sizing reports     |
| [[XX-00-05_Interfaces]]            | Interfaces with systems/infra | ICDs for mounting points, penetrations, routings      |
| [[XX-00-06_Engineering]]           | Analyses & simulations        | FEM/CFD coupling, load cases, optimisation runs       |
| [[XX-00-07_V_AND_V]]               | Tests & correlation           | Static tests, fatigue tests, GVT, correlation reports |
| [[XX-00-08_Prototyping]]           | Mock-ups, demonstrators       | Coupons, test articles, demo airframes                |
| [[XX-00-11_EIS_Versions_Tags]]     | Config & mod state            | Structural change log, SB/Mod baselines               |
| [[XX-00-13_Subsystems_Components]] | Structural parts catalogue    | CIs, assemblies, standard parts, joints               |

> For each structural ATA (51–57), these folders exist under `ATA_XX-<CHAPTER>/XX-00_GENERAL`.

---

### 3.2 Buckets (XX-10…XX-90)

LC-01A works mainly with:

| Bucket               | Use in LC-01A                                                              |
| -------------------- | -------------------------------------------------------------------------- |
| [[XX-20_Subsystems]] | Structural subsystems (e.g. center-body shell, wing box, cabin floor grid) |
| [[XX-30_ANCHORS]]    | Repairability, modularity, circular structural concepts                    |
| [[XX-40_Software]]   | Structural analysis pipelines, optimisation scripts, parametric models     |
| [[XX-50_Structures]] | Concrete structural assemblies, joints, routes and support paths           |
| [[XX-60_Storages]]   | Hydrogen tanks, energy storage embedded into structure                     |
| [[XX-70_Propulsion]] | Structural interface to propulsion units, pylons, integration points       |

Example for ATA 53:

```text
ATA_53-FUSELAGE/
├── 53-00_GENERAL/
│   ├── 53-00-03_Requirements/
│   ├── 53-00-04_Design/
│   ├── 53-00-06_Engineering/
│   └── ...
├── 53-20_Subsystems/
│   ├── 53-20-01_Center_Body_Shell/
│   └── 53-20-02_Cabin_Floor_Grid/
└── 53-50_Structures/
    ├── 53-50-01_Frames_and_Longitudinals/
    ├── 53-50-02_Pressure_Shell_Panels/
    └── 53-50-03_Joints_and_Fittings/
```

---

## 4. Geometry, Loads & Mass Properties

### 4.1 Geometry Baselines

Geometry for BWB Q100 is governed by:

* P-axis global definitions:

  * [[AMPEL360_Q100_Overview]]
  * [[Mass_and_Geometry_Baselines]]
  * [[Performance_Framework]]
* T-axis implementation in:

  * `XX-00-04_Design/ASSETS/` (BIM/CAD models, assemblies, layouts)

Typical assets:

* Outer mold line (OML) surfaces
* Internal structure layouts (spars, ribs, frames)
* Cabin layout structures (seat tracks, monuments supports, overhead bins mounts)

### 4.2 Loads & Envelopes

Structural loads are defined in:

* [[XX-00-03_Requirements]] (load envelopes, design cases)
* `XX-00-06_Engineering/` (load case catalogues, FEM models)

They must be consistent with:

* Flight operations envelopes (LC-03A)
* Certification loads assumptions (LC-02A/B)
* Performance missions (LC-01E)

---

## 5. Structural ANCHORS, Circularity & Repairability

LC-01A is tightly linked to **ANCHORS** (`XX-30_ANCHORS`) for structural aspects:

* Design for **repairability** (accessibility, modular replacement)
* Design for **circularity** (material selection, reuse, recycling routes)
* Design for **energy harvesting / integration** (e.g. structural photovoltaics, piezo, etc.)

Key references:

* [[XX-30_ANCHORS]]
* [[Circularity_Model]]
* [[ATA_85_Circularity_Infrastructure]]

Typical artefacts:

* Structural **repair concepts** and standard repairs
* Modular replacement schemes for large assemblies
* Material flow descriptions (from initial build to reuse/recycling)

---

## 6. Digital Twins, Data & AI (Link to LC-04)

Structural domain is deeply integrated with LC-04:

* Structural **FEM, mass, stiffness and damage data** become assets in:

  * [[Data_Schemas_XX-90]]
  * [[Model_Interfaces_XX-00-05]]
* Structural **NNs and surrogate models** sit under:

  * [[ATA_95_Neural_Networks]] (e.g. NN_FEM surrogate, loads → response)
* **DPP entries** track structural configuration and major repairs:

  * [[ATA_96_Digital_Product_Passport]]
* **Traceability and audit** of structural changes:

  * [[ATA_98_Traceability_and_Audit]]

LC-01A defines the **authoritative source** for structural data schemas and contracts consumed in LC-04.

---

## 7. Tools, Assets & Validators

Recommended patterns for structural content:

* **Design assets**

  * `.../XX-00-04_Design/ASSETS/ASSEMBLIES/` — full airframe / sub-assemblies
  * `.../ASSETS/DRAWINGS/` — 2D/3D drawings (SVG, PNG exports, etc.)
  * `.../ASSETS/MODELS/` — parametric CAD / FEM models (metadata only if binaries)

* **Engineering assets**

  * `.../XX-00-06_Engineering/` — load cases, FEM configs, optimisation studies

Key validators:

* [[Structure_Validator]] — ensures XX-00 and bucket structure is correct
* [[Drawing_Validator]] — structural drawing naming conventions
* [[CI_Component_ID_Validator]] — CI numbers for structural parts and assemblies

---

## 8. Cross-Channel Interfaces

| Channel                              | Interface with LC-01A                                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| [[LC-01_Design_Engineering_Home]]    | Parent channel; LC-01A provides structural backbone for all other LC-01 subchannels.                         |
| [[LC-02_Certification_Home]]         | Structural safety, strength, fatigue and damage tolerance evidence feed into ARP4754A/ARP4761 work and MoCs. |
| [[LC-03_Operations_MRO_Home]]        | Accessibility, inspection and repair concepts drive MRO tasks & workcards, turnaround constraints.           |
| [[LC-04_Data_AI_DPP_Home]]           | Structural digital twins, data schemas and NN surrogates are produced/consumed here.                         |
| [[LC-05_Org_Management_Home]]        | Structural maturity, weight trends and risk are top-level KPIs.                                              |
| [[LC-06_Resources_Finance_Home]]     | Structural choices impact cost, industrialisation and supply chain.                                          |
| [[LC-07_Passengers_Community_Home]]  | Cabin, windows, noise and comfort depend on structural design.                                               |
| [[LC-08_Crew_Medical_Home]]          | Crew egress paths, emergency exits and structural integrity in emergencies.                                  |
| [[LC-09_Agentic_Manufacturing_Home]] | Robotic manufacturing, MES recipes and quality checks are driven by structural definitions.                  |

---

## 9. Quick Reference

| Item                      | Link                                                                              |
| ------------------------- | --------------------------------------------------------------------------------- |
| Structural ATA chapters   | [[ATA_51_Standard_Practices_Structures]] · [[ATA_53_Fuselage]] · [[ATA_57_Wings]] |
| Geometry & mass baselines | [[Mass_and_Geometry_Baselines]]                                                   |
| Structural ANCHORS        | [[XX-30_ANCHORS]] · [[Circularity_Model]]                                         |
| Structural digital twin   | [[ATA_95_Neural_Networks]] · [[ATA_96_Digital_Product_Passport]]                  |
| MRO integration           | [[MRO_Tasks_and_Workcards]]                                                       |
| Governance & policies     | [[Documentation_Management_Policy]] · [[Classification_and_Metadata_Rules]]       |

---

← [[LC-01_Design_Engineering_Home]] · [[ATA_53_Fuselage]] · [[ATA_57_Wings]]
