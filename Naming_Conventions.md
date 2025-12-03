# Naming_Conventions

**Applicability:** All AMPEL360 Q100 repositories, CSDB items, wiki pages and CI artefacts  
**Audience:** All contributors (engineering, certification, operations, data/AI, management)  
**Related Pages:** [[OPT_IN_Framework]] · [[Lifecycle_Folders]] · [[Cross_ATA_Buckets]] · [[ATA_Chapter_Guide]] · [[CSDB_Item_Templates]] · [[Classification_and_Metadata_Rules]] · [[Versioning_and_EIS_Tagging]]

---

## 0. Purpose

This page defines the **standard naming conventions** for:

* Wiki pages
* Directories and CSDB items
* Document IDs and filenames
* ASSETS and technical drawings
* Software and AI artefacts (high level)

The goal is to ensure that **every artefact is globally unique, traceable and machine-parseable** across the AMPEL360 ecosystem (LC, ATA, OPT-IN, XX-buckets, CSDB, CI).

---

## 1. Scope

These conventions apply to:

* All wiki pages under **AMPEL360 Q100**
* All files and folders in **Git/CSDB** repositories (Markdown, CSV, models, diagrams, scripts)
* All formal documentation items referenced by ATA, LC or XX-bucket schemes
* All CI tools that inspect names (validators, pre-commit hooks, GitHub Actions)

They do not override specific regulatory formats (e.g. authority forms, OEM specs) but define how those are referenced in AMPEL360.

---

## 2. General Principles

1. **Global Uniqueness**

   * Artefact names must be unique in scope through **numeric prefixes** (ATA, XX-00, LC, UTCS IDs).

2. **Human-Readable & Machine-Readable**

   * Names are designed to be easy to read and easy to parse (regex-friendly).

3. **Stable Prefix, Flexible Suffix**

   * Use a **stable numeric/structural prefix** and a descriptive **text suffix**:

     * `61-00-02-SFHA-001_Propulsor_System_Hazards.md`

4. **No Spaces in Filenames**

   * Use `_` underscores between words in the **descriptor** part.
   * Use `-` hyphens for **structural separators** (ATA, method, counters).

5. **Consistency Over Perfection**

   * When in doubt, follow examples from this page rather than inventing new patterns.

---

## 3. Wiki Page Names

Wiki page names follow a **Title_Case_with_Underscores** pattern.

### 3.1 Simple Pages

* `Home`
* `Getting_Started`
* `Glossary`
* `Performance_Framework`
* `Mass_and_Geometry_Baselines`

Pattern:

```text
<Title_Words_Separated_By_Underscores>
Example:  Performance_Framework
```

### 3.2 Lifecycle Channels (LC)

LC pages use a **channel prefix + title**:

* `LC_01_Design_Engineering_Home`
* `LC_01A_Airframe_and_Structures`
* `LC_01B_Systems_and_Equipment`
* `LC_01C_Flight_Controls_and_Auto_Flight`
* `LC_01D_Software_Control_and_Embedded`
* `LC_01E_Integration_Architecture_and_Performance`

Pattern:

```text
LC_0X[_Letter]_<Title_Words>
Example: LC_03B_Ground_and_Turnaround_Operations
```

### 3.3 ATA Pages

ATA wiki pages use:

```text
ATA_XX_Title
```

Examples:

* `ATA_21_Air_Conditioning_and_Pressurization`
* `ATA_28_Fuel_and_Hydrogen_Systems`
* `ATA_61_Propellers_and_Propulsors`
* `ATA_95_Neural_Networks`
* `ATA_96_Digital_Product_Passport`

### 3.4 XX-Bucket Pages

Cross-ATA buckets use:

```text
XX_YY_Title
```

Examples:

* `XX_00_01_Overview`
* `XX_00_02_Safety`
* `XX_00_04_Design`
* `XX_40_Software`
* `XX_70_Propulsion`
* `XX_80_Energy`

---

## 4. Directory and Folder Names

Folders represent:

* **LC channels**
* **ATA chapters**
* **OPT-IN axes**
* **XX-buckets**
* **Local sections** (e.g. `01_Requirements`, `ASSETS`)

### 4.1 LC and Top-Level Folders

Examples:

```text
LC_01_Design_Engineering/
LC_02_Certification/
LC_03_Operations_MRO/
LC_04_Data_AI_DPP/
```

If the LC is subdivided:

```text
LC_01A_Airframe_and_Structures/
LC_01B_Systems_and_Equipment/
LC_01C_Flight_Controls_and_Auto_Flight/
LC_01D_Software_Control_and_Embedded/
LC_01E_Integration_Architecture_and_Performance/
```

### 4.2 OPT-IN Axes

Under `OPT_IN_FRAMEWORK/`:

```text
O_ORGANIZATION_.../
P_PROGRAM_.../
T_TECHNOLOGY_.../
I_INFRASTRUCTURES_.../
N_NEURAL_NETWORKS_USERS_TRACEABILITY/
```

Or shorter index pages:

* `O_Organization_Axis`
* `T_Technology_Axis` etc.

### 4.3 ATA Folders

Use **numeric ATA codes + short title**:

```text
ATA_21_Air_Conditioning_and_Pressurization/
ATA_28_Fuel_and_Hydrogen_Systems/
ATA_57_Wings/
ATA_61_Propellers_and_Propulsors/
ATA_95_Neural_Networks/
```

Within an ATA chapter:

```text
ATA_57_WINGS/
└── 57_00_GENERAL/
    └── 57_00_04_Design/
        └── ASSETS/
```

### 4.4 Lifecycle and Section Folders

Inside LC or ATA, use numbered folders to sort by lifecycle:

```text
01_Requirements/
02_Architecture/
03_Algorithms/
04_Design/
05_Models/
ASSETS/
```

---

## 5. Document IDs and Filenames

### 5.1 General Pattern

For formal engineering documents (Markdown):

```text
<PrefixBlocks>_<Descriptor>.md
```

Where `<PrefixBlocks>` is made of hyphen-separated blocks:

```text
<ATA/XX/Lifecycle>-<Section>-<Subtype>-<Counter/Code>
```

Example (safety, ATA 61):

```text
61-00-02-SFHA-001_Propulsor_System_Hazards.md
61-00-02-PSSA-001_Preliminary_Safety_Assessment.md
61-00-02-FTA-001_Propulsor_Failure_Trees.md
61-00-02-FMEA-001_Component_Failure_Modes.md
61-00-02-CCA-001_Common_Cause_Analysis.md
61-00-02-TRC-001_Safety_Traceability_Matrix.md
```

### 5.2 README Files

Use a **numeric 000** slot when a directory holds formal artefacts:

```text
61-00-02-000_README.md
53-30-00-000_README.md
95-20-21-000_README.md
```

Otherwise, at simple folder level `README.md` is acceptable, especially for:

* `LC_01D_Software_Control_and_Embedded/README.md`
* `LC_01E_Integration_Architecture_and_Performance/README.md`

### 5.3 ATA-Based Artefacts

When directly tied to an ATA section:

```text
<ATA>-<Section>-<Subtype>-<Counter>_<Descriptor>.md
```

Examples:

```text
57-00-04-ANLS-001_Flap_Well_Envelope_Study.md
02-20-14-A-003_GSE_Allocation_Model.md
85-30-05-002_CO2_Capture_Pilot_Container.md
```

### 5.4 LC / XX-Bucket Artefacts

For lifecycle-oriented documents:

```text
XX-00-02-001_Safety_General_Principles.md
XX-40-01-001_Software_Architecture_Overview.md
LC_01D-03-002_Embedded_Architecture_Guidelines.md
```

(Where XX/LC-specific schemas are detailed in [[Lifecycle_Folders]] and [[Cross_ATA_Buckets]].)

---

## 6. ASSETS and Technical Drawings

All design folders should include an `ASSETS/` subtree.

### 6.1 Standard ASSETS Substructure

Recommended pattern:

```text
ASSETS/
├── ASSEMBLIES/
├── DRAWINGS/
├── EXPORTS/
├── INSTALLATIONS/
├── MODELS/
└── TEMPLATES/
```

For operations/infrastructures, adapt where needed (`DIAGRAMS/`, `LAYOUTS/`, etc.).

### 6.2 File Naming in ASSETS

Use the document/ATA prefix plus a short code:

```text
57-00-04-A001_Wing_Flap_Well_Envelope.svg
57-00-04-A002_Overhead_Bin_Supports.svg
02-20-14-A001_Ground_Ops_Architecture.drawio
02-20-14-A003_GSE_Allocation_Model.svg
```

Pattern:

```text
<ATA/XX>-<Section>-<AssetCode>_<Descriptor>.<ext>
```

Where:

* `<AssetCode>` uses a letter for type (`A` for asset, `D` diagram, etc.) + three-digit counter.
* `<Descriptor>` uses `_` to separate words.

---

## 7. Software, Models and AI Artefacts (High Level)

Software and model artefacts should align to:

* [[XX_40_Software]]
* [[ATA_95_Neural_Networks]]
* [[ATA_96_Digital_Product_Passport]]
* [[ATA_97_AI_Integration]]
* [[ATA_98_Traceability_and_Audit]]

### 7.1 Software Components

For code modules or specs:

```text
XX-40-<Area>-<Counter>_<Descriptor>.<ext>
Examples:
XX-40-01-001_Software_Architecture_Spec.md
XX-40-01-010_Digital_Twin_Runtime_Design.md
```

### 7.2 Neural Networks / Models

High-level naming (see ATA 95/96 pages for deeper rules):

```text
95-20-21-002_Cabin_Temp_Predictor.md        # Documentation
95-20-21-002_Cabin_Temp_Predictor.onnx      # Model file
95-20-21-002_DPP.json                       # DPP record
```

Key ideas:

* Use **same numeric core** for doc, model and DPP artefacts.
* Only change the **suffix and extension**.

---

## 8. Status, Revisions and Tags (Name vs Metadata)

Naming is kept **stable**; status and versions live mainly in metadata (see [[Versioning_and_EIS_Tagging]]).

In filenames:

* Avoid embedding version in the core ID, e.g. `61-00-02-SFHA-001`.
* If absolutely needed for exports, append:

```text
61-00-02-SFHA-001_Propulsor_System_Hazards_v1.2.pdf
```

Within the document metadata block (YAML or header):

* `Document ID:` stable
* `Version:` updated
* `Status:` DRAFT / REVIEW / RELEASED

---

## 9. Quick Reference Cheat Sheet

```text
# Wiki pages
Home
LC_01D_Software_Control_and_Embedded
ATA_61_Propellers_and_Propulsors
XX_40_Software
Performance_Framework

# Folders
LC_01D_Software_Control_and_Embedded/
ATA_57_Wings/
XX_20_Subsystems/
XX_80_Energy/
ASSETS/DRAWINGS/

# Formal docs
61-00-02-SFHA-001_Propulsor_System_Hazards.md
61-00-02-000_README.md
02-20-14-A-003_GSE_Allocation_Model.md
57-00-04-ANLS-001_Flap_Well_Envelope_Study.md

# Assets
02-20-14-A001_Ground_Ops_Architecture.drawio
57-00-04-A001_Wing_Flap_Well_Envelope.svg
95-20-21-002_Cabin_Temp_Predictor.onnx
```

---

## 10. Governance and Automation

Naming conventions are enforced and monitored by:

* [[Structure_Validator]]
* [[Documentation_Validator]]
* [[Drawing_Validator]]
* [[CI_Component_ID_Validator]]
* [[Pre_commit_Hooks]]
* [[GitHub_Actions_CI_CD]]

Any new artefact should be checked against:

* [[CSDB_Item_Templates]]
* [[Classification_and_Metadata_Rules]]
* [[Versioning_and_EIS_Tagging]]

to ensure that naming, metadata and lifecycle tags remain consistent across AMPEL360.

---

← [[Home]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**  
This document is part of the AMPEL360-BWB-H2-Hy-E structured documentation system.  
All content complies with the OPT-IN axes (O–P–T–I–N), ATA/iSpec hierarchy, and the mandatory XX-00 lifecycle skeleton.

© AMPEL360 Program — All rights reserved.  
Use of this document is restricted to authorized stakeholders and governed by the AMPEL360 Documentation Management Policy.