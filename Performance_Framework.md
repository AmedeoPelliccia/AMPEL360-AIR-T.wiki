```yaml
---
title: Performance Framework
document_id: P-06-08-02
version: 1.0
status: DRAFT
applicability: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06]
audience_type: cross_lifecycle_baseline
linked_axes: [P, T, I, N]
linked_ata:
  - ATA_06_Dimensions_and_Areas
  - ATA_08_Leveling_and_Weighing
  - ATA_21_Air_Conditioning_and_Pressurization
  - ATA_24_Electrical_Power
  - ATA_27_Flight_Controls
  - ATA_28_Fuel_and_Hydrogen_Systems
  - ATA_30_Ice_and_Rain_Protection
  - ATA_32_Landing_Gear
  - ATA_53_Fuselage
  - ATA_57_Wings
confidentiality: INTERNAL_ENGINEERING
system_type: PDDDDS
business_view: DPP&P
---
```
## `**Purpose:** define how the AMPEL360 Q100 **performance baseline** is built, frozen, and consumed across the program, using the **same mass, geometry and mission assumptions** that live in the repository (baselines + analyses + CI watchdogs).`

This framework:

- Anchors performance to the **authoritative baselines**:
  - `baseline_mass_properties.json`
  - `baseline_dimensions.json`
- Connects them to **engineering reports** in `ANALYSIS_REPORTS/`
- Defines **how LC-01, LC-02, LC-03, LC-04, LC-06** use those results

See also: [[Mass_and_Geometry_Baselines]], [[AMPEL360_Q100_Overview]], [[Variant_Families_Q80_Q100_Q120]].

---

## 1. Inputs from the Repository (Cross-check)

### 1.1 Mass baseline (02-10-00)

Authoritative file:

```text
OPT-IN_FRAMEWORK/
└── I-INFRASTRUCTURES/
    └── ATA_02-OPERATIONS_INFORMATION/
        └── 02-10-00_AIRCRAFT_GENERAL_DATA/
            └── 01_OVERVIEW/
                └── baseline_mass_properties.json
````

Engineering reports used as **“frozen text sources”**:

```text
OPT-IN_FRAMEWORK/
└── I-INFRASTRUCTURES/
    └── ATA_02-OPERATIONS_INFORMATION/
        └── 02-10-00_AIRCRAFT_GENERAL_DATA/
            └── 06_ENGINEERING/
                └── ANALYSIS_REPORTS/
                    └── MASS/
                        ├── Mass_Breakdown_Analysis.md
                        └── CG_Envelope_Analysis.md
```

CI watchdog (already in repo, path-checked):

```text
tools/ci/mass_properties_baseline_watchdog.py
```

This script:

* Reads `baseline_mass_properties.json`
* Parses the markdown reports above
* Fails CI + writes `cd/mass/mass_properties_deviations_report.md` if:

  * Any **frozen** mass property in the markdown deviates from the JSON
  * Any key present in the baseline is missing from the reports

→ The performance framework **must never assume** MTOW/OEW/MZFW/MLW values
that are not in `baseline_mass_properties.json` + these reports.

---

### 1.2 Geometry baseline (02-11-00)

Authoritative file:

```text
OPT-IN_FRAMEWORK/
└── I-INFRASTRUCTURES/
    └── ATA_02-OPERATIONS_INFORMATION/
        └── 02-11-00_AIRCRAFT_DIMENSIONS_GEOMETRY/
            └── 01_OVERVIEW/
                └── baseline_dimensions.json
```

Engineering reports used as frozen sources:

```text
OPT-IN_FRAMEWORK/
└── I-INFRASTRUCTURES/
    └── ATA_02-OPERATIONS_INFORMATION/
        └── 02-11-00_AIRCRAFT_DIMENSIONS_GEOMETRY/
            └── 06_ENGINEERING/
                └── ANALYSIS_REPORTS/
                    ├── AERODYNAMIC/
                    │   └── Lift_Distribution_Analysis.md
                    ├── STRUCTURAL/
                    │   └── Pressure_Vessel_Analysis.md
                    └── CLEARANCE/
                        └── Ground_Clearance_Calculations.md
```

CI watchdog:

```text
tools/ci/geometry_baseline_watchdog.py
```

This script:

* Reads `baseline_dimensions.json`
* Parses the markdown reports above
* Fails CI + writes `cd/geometry/geometry_deviations_report.md` if:

  * Any **frozen** geometry parameter (wingspan, S, AR, sweep, length, gear heights, etc.)
    differs from the JSON
  * Any expected key is missing

→ The performance framework **must reference geometry** via
`baseline_dimensions.json` and these reports, **not** via ad-hoc numbers.

---

### 1.3 Pre-analysis performance layer (conceptual)

Pre-analysis runs (hand calcs, spreadsheet, simple code) use:

* Mass: from `baseline_mass_properties.json`
* Geometry: from `baseline_dimensions.json`
* Q100 top-level targets (already in wiki):

  * Range: ~3,500 km
  * Cruise Mach: ~0.78
  * Capacity: ~100 pax
  * BWB configuration, H₂ PEM fuel cells + electric propulsors

This page defines the **contract**:

* Pre-analysis results **must** state:

  * `mass_baseline_id` (e.g. `MASS-Q100-BL01`)
  * `geometry_baseline_id` (e.g. `GEOM-Q100-BL01`)
* Any later change to those baselines triggers:

  * CI failure in `mass_properties_baseline_watchdog.py` or `geometry_baseline_watchdog.py`
  * **Mandatory refresh** of performance results (Section 4)

---

## 2. Performance Framework Architecture

### 2.1 Concept

Performance is treated as a **service** sitting on top of:

* Mass & geometry baselines (02-10-00 / 02-11-00)
* Aerodynamic, propulsion and systems models (T-axis: 2X–7X)
* Mission & environment definitions (P-axis: ATA 06 / 08)

At wiki level, **Performance Framework**:

* Acts as the **entry point** for all performance topics
* Describes **what must be documented**, not the solver implementation
* Connects the right LC channels and ATA content

### 2.2 Repository touchpoints (by axis)

* **P-axis (Program)**

  * [[ATA_06_Dimensions_and_Areas]] — reference dimensions & areas
  * [[ATA_08_Leveling_and_Weighing]] — weight & balance envelopes
  * `MASS-QXX-BL**` files under `P-PROGRAM/MASS_PROPERTIES/` (weight statements)

* **T-axis (Technology)**

  * [[ATA_21_Air_Conditioning_and_Pressurization]] — bleed/thermal loads
  * [[ATA_24_Electrical_Power]] — electric power budgets
  * [[ATA_27_Flight_Controls]] — control authority, trim requirements
  * [[ATA_28_Fuel_and_Hydrogen_Systems]] — H₂ storage and usable energy
  * [[ATA_30_Ice_and_Rain_Protection]] — anti-ice power demands
  * [[ATA_32_Landing_Gear]] — take-off/landing gear loads & geometry
  * [[ATA_53_Fuselage]], [[ATA_57_Wings]] — structural and aero shape

* **I-axis (Infrastructures)**

  * [[ATA_02_Ground_Operations_Information]] — turn-around conditions
  * [[ATA_10_Parking_and_Mooring]] — stand and jacking envelopes
  * [[ATA_85_Circularity_Infrastructure]] — CO₂ battery and circularity impact
  * [[ATA_86_Hydrogen_Infrastructure]] — refueling rates, pressure, temperature

* **N-axis (Neural Networks & DPP)**

  * [[ATA_95_Neural_Networks]] — performance-related NN models
  * [[ATA_96_Digital_Product_Passport]] — DPP entries referencing performance IDs
  * [[ATA_98_Traceability_and_Audit]] — logging of performance baselines and changes

---

## 3. Documentation Structure (What Must Exist)

The **Performance Framework** documentation is structured as:

```text
Performance_Framework/
├── 01_Concept_and_Scope.md
├── 02_Missions_and_Cases.md
├── 03_Models_and_Assumptions.md
├── 04_Results_and_Margins.md
├── 05_CI_and_Automation.md
└── 06_LC_Interfaces.md
```

In the wiki, this page is the **landing page** and each bullet below maps to one of the files above.

### 3.1 Concept & Scope (01_Concept_and_Scope.md)

Content:

* Link back to:

  * [[AMPEL360_Q100_Overview]]
  * [[Mass_and_Geometry_Baselines]]

* Clearly state:

  * Which **variants** are covered (Q80 / Q100 / Q120)
  * Which **certification scenarios** (CS-25 Take-off, Climb, Cruise, Landing etc.)
  * Which **operational scenarios** (short-haul, mid-haul, etc.)

### 3.2 Missions & Cases (02_Missions_and_Cases.md)

Defines **named mission / performance cases**, for example:

* `PERF-Q100-RANGE-REF`
* `PERF-Q100-FIELD-LIMITED`
* `PERF-Q100-ETOPS-EQUIVALENT` (if applicable)

Each case must specify:

* `mass_baseline_id`, `geometry_baseline_id`
* Payload model (e.g. 100 pax @ X kg + baggage)
* Fuel/H₂ loading condition
* Environment (ISA, temperature offsets, wind)

No numbers are invented in the wiki: they are **referenced** from data files
under `P-PROGRAM` / `MASS_PROPERTIES` / `PERF_*` tables.

### 3.3 Models & Assumptions (03_Models_and_Assumptions.md)

Documents (text, not code):

* Aerodynamic model sources:

  * CFDs based on geometry exports (e.g. `53-00-04-ANLS-CFD-*.stl`)
  * Wind-tunnel or surrogate model references

* Propulsion & energy models:

  * H₂ PEM fuel cell stack models
  * Electric machine efficiency maps
  * CO₂ battery / peak-power model references (ATA 80 / 85 / 88)

* Mass, CG and inertia usage:

  * Clear statement: “All performance calculations use the frozen values
    from `baseline_mass_properties.json` + `baseline_dimensions.json`”

---

## 4. Integration of Pre-analysis Results

Pre-analysis results (hand calculations, first-order tools) must be:

1. **Anchored to baselines**

   * Each pre-analysis result declares:

     * `mass_baseline_id`
     * `geometry_baseline_id`
     * `perf_case_id` (e.g. `PERF-Q100-RANGE-REF`)

2. **Captured in machine-readable form**

   Suggested location (program-level):

   ```text
   OPT-IN_FRAMEWORK/
   └── P-PROGRAM/
       └── PERFORMANCE/
           ├── PERF-Q100-BL01_Results.parquet
           ├── PERF-Q100-BL01_Results.csv
           └── PERF-Q100-BL01_Results.md
   ```

3. **Summarised in this wiki page**

   The `PERF-Q100-BL01_Results.md` summary should be referenced from this
   Performance Framework page, and provide:

   * Design ranges and reserves
   * Field length requirements
   * Climb gradients
   * Energy budgets per mission segment

The **Mass & Geometry Baselines** page provides the anchor for mass and
geometry; this **Performance Framework** page is the anchor for the **results**
of that pre-analysis.

---

## 5. CI / Watchdogs and Performance Consistency

Performance is only valid if:

* Mass baselines are consistent:

  * `tools/ci/mass_properties_baseline_watchdog.py` passes
  * No `cd/mass/mass_properties_deviations_report.md` exists

* Geometry baselines are consistent:

  * `tools/ci/geometry_baseline_watchdog.py` passes
  * No `cd/geometry/geometry_deviations_report.md` exists

The Performance Framework defines the rule:

> If any mass or geometry deviation report exists, **all performance
> results tagged with the corresponding baseline IDs are considered
> invalid until recomputed and re-approved.**

The CI pipeline should:

1. Run both watchdogs
2. If deviations are found:

   * Mark the performance job as “outdated”
   * Require a new performance run + update of
     `PERF-QXX-BL**` result files before merge

---

## 6. Life-Cycle Channel Interfaces

### 6.1 LC-01 — Design & Systems Engineering

Uses:

* Geometry and mass baselines to:

  * Refine structures, systems and integration
* Performance results to:

  * Check that design changes remain inside margins

Key touchpoints:

* [[LC-01_Design_Engineering_Home]]
* [[LC-01E_Integration_Architecture_and_Performance]]
* [[Mass_and_Geometry_Baselines]]

### 6.2 LC-02 — Certification & Authorities

Uses:

* Performance results for:

  * CS-25 / Part 25 compliance (take-off, climb, landing, OEI, etc.)
* Assumptions from:

  * [[XX-00-02_Safety]]
  * [[XX-00-10_Certification]]

Key touchpoints:

* [[LC-02_Certification_Home]]
* [[Certification_Standards_DO-178C_DO-254_CS-25]]

### 6.3 LC-03 — Operations & MRO

Uses:

* Dispatch weight & balance envelopes
* Take-off/landing performance under real-world conditions
* Mission-level fuel/H₂ consumption as input to **CAOS** and ground ops

Key touchpoints:

* [[LC-03_Operations_MRO_Home]]
* [[Ground_Procedures]]
* [[Turnaround_Operations]]
* [[MRO_Tasks_and_Workcards]]

### 6.4 LC-04 — Data, AI & DPP

Uses:

* Performance data as:

  * Ground truth for NN surrogate models
  * Features/targets for energy optimisation, trajectory optimisation, etc.
* DPP entries to:

  * Store performance baseline IDs and key envelope parameters

Key touchpoints:

* [[LC-04_Data_AI_DPP_Home]]
* [[ATA_95_Neural_Networks]]
* [[ATA_96_Digital_Product_Passport]]
* [[ATA_98_Traceability_and_Audit]]

### 6.5 LC-05 / LC-06 — Management & Finance

Use:

* Performance metrics to support:

  * Business cases (LC-06A)
  * Sustainability and circularity narratives
  * Program milestone decisions (LC-05)

Key touchpoints:

* [[LC-05_Org_Management_Home]]
* [[LC-06_Resources_Finance_Home]]
* [[Carbon_Accounting_Framework]]
* [[Circularity_Model]]

---

## 7. Quick Reference

| Topic                        | Entry                                           |
| ---------------------------- | ----------------------------------------------- |
| Mass & geometry baselines    | [[Mass_and_Geometry_Baselines]]                 |
| Q100 overview                | [[AMPEL360_Q100_Overview]]                      |
| Variants                     | [[Variant_Families_Q80_Q100_Q120]]              |
| Performance entry point      | [[Performance_Framework]]                       |
| Mass watchdog script         | `tools/ci/mass_properties_baseline_watchdog.py` |
| Geometry watchdog script     | `tools/ci/geometry_baseline_watchdog.py`        |
| Program weight statements    | `P-PROGRAM/MASS_PROPERTIES/`                    |
| Performance result artefacts | `P-PROGRAM/PERFORMANCE/` (as defined here)      |
| LC-01 Design                 | [[LC-01_Design_Engineering_Home]]               |
| LC-02 Certification          | [[LC-02_Certification_Home]]                    |
| LC-03 Operations & MRO       | [[LC-03_Operations_MRO_Home]]                   |
| LC-04 Data, AI & DPP         | [[LC-04_Data_AI_DPP_Home]]                      |

---

← [[Mass_and_Geometry_Baselines]] · [[AMPEL360_Q100_Overview]] · [[LC-01_Design_Engineering_Home]]

```
```
