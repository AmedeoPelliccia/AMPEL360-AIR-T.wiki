
```yaml
---
title: MRO Tasks & Workcards
applicability: [LC-03]
lc03_subaudience: LC-03C
audience_type: mro_engineering
linked_axes: [O, P, T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04]
confidentiality: INTERNAL_OPERATIONS
---
```
# MRO Tasks & Workcards

✈️ **LC-03C — Line/Base Maintenance, Planning, Workcards, Reliability**

This page defines how **MRO tasks and workcards** are structured, identified and managed in the AMPEL360 PDDDS/IGCM environment, and how they connect to:

- OPT-IN axes (O/P/T/I/N) and ATA chapters  
- Lifecycle folders (especially `XX-00-12_Services` and `XX-10_Operations`)  
- Extended CSDB, DPP entries and digital ops systems (CMS/MRO IT)

---

## 1. Concepts & Definitions

### 1.1 Task vs Workcard

| Concept | Description | Typical Owner |
|---------|-------------|----------------|
| **MRO Task** | Logical definition of a maintenance action (what, why, when). Independent of a specific aircraft or event. | MRO engineering, MPD authors |
| **Workcard** | Executable instance of one or more tasks, formatted for performance by maintenance staff or agents (how, where, on which serial number, with which data). | Line/base maintenance, MRO planners |

A **task** can appear in multiple **workcards** (e.g. zonal “packages”), and a **workcard** can implement one or more tasks (e.g. combined access + inspection).

---

### 1.2 Where tasks & workcards live (OPT-IN)

From a structural perspective:

- **Task definitions (WHAT/WHY/WHEN)**  
  Live primarily under:
  - `XX-00-12_Services/` — service & support concepts  
  - `XX-00-14_Ops_Std_Sustain/` — ops standards, sustainability hooks  
  - `ATA_05_Time_Limits_Maintenance_Checks` — program-level checks (A/C/D-level analogues)

- **Workcards (HOW/WHERE/WHO)**  
  Are organised under:
  - `XX-10_Operations/` — executable procedures and maintenance operations  
  - `ATA_45_Central_Maintenance_System` & `ATA_46_Information_Systems` — digital representation for CMS/MRO IT  

The **Extended CSDB** links:

- Task ID ↔ Workcard ID ↔ ATA ↔ CI (component) ↔ LC channels ↔ DPP entries

---

## 2. Identification & Naming

### 2.1 Task ID pattern

Logical maintenance tasks use a **task ID** that is stable over time:

```text
MT-<ATA>-<ZONAL>-<NNNN>
````

Where:

* `ATA` = 2-digit ATA chapter (e.g. `28`, `53`)
* `ZONAL` = 2–3 character code for aircraft zone or domain (e.g. `ZF`, `RW`, `CAB`)
* `NNNN` = 4-digit sequential task number

Examples:

* `MT-28-ZF-0012` — Inspect hydrogen feed lines in fuselage zone ZF
* `MT-53-RW-0105` — Check structural fasteners in right wing root area

Task IDs appear in:

* `XX-00-12_Services/` task definition files
* MPD/maintenance program tables
* DPP entries related to planned maintenance patterns

---

### 2.2 Workcard ID pattern

Workcards use a **workcard ID** designed for shop-floor execution and digital systems:

```text
WC-<ATA>-<TASKFAMILY>-<NNNN>
```

Where:

* `ATA` = 2-digit ATA chapter
* `TASKFAMILY` = task family code (INSP, LUB, FNC, OPC, RPL, MOD, REP, SVS, CPCP, ZON)
* `NNNN` = 4-digit sequential number

Examples:

* `WC-28-INSP-0102` — Workcard for H₂ system visual inspection
* `WC-53-ZON-0201` — Wing root zonal inspection workcard
* `WC-32-RPL-0007` — Landing gear actuator replacement workcard

These IDs are validated by [[CI_Component_ID_Validator]] and referenced in:

* CMS/MRO IT systems (electronic tasking)
* Workcard PDFs/markdown
* DPP/MRO logs in `ATA_96` and `ATA_98`

---

## 3. Directory Structure & Placement

### 3.1 Chapter-level structure

Per ATA chapter, MRO content is placed as:

```text
ATA_XX-<CHAPTER_NAME>/
├── XX-00_GENERAL/
│   ├── XX-00-12_Services/
│   │   ├── XX-00-12-01_Maintenance_Concept.md
│   │   ├── XX-00-12-02_Fleet_Support_Strategy.md
│   │   └── TASKS/
│   │       ├── MT-XX-<ZONAL>-0001_Task_Definition.md
│   │       └── MT-XX-<ZONAL>-0002_Task_Definition.md
│   └── XX-00-14_Ops_Std_Sustain/
│       └── XX-00-14-XX_MRO_Sustainability_Standards.md
└── XX-10_Operations/
    └── MRO/
        ├── WORKCARDS/
        │   ├── WC-XX-INSP-0001_Workcard.md
        │   ├── WC-XX-RPL-0002_Workcard.md
        │   └── ...
        └── PACKAGES/
            ├── PKG-XX-LINE-A001_A-Check_Package.md
            └── PKG-XX-LINE-C010_C-Check_Package.md
```

* `TASKS/` holds **canonical task definitions**
* `WORKCARDS/` holds **executable workcards**
* `PACKAGES/` groups workcards into **A/B/C-like checks or special campaigns**

---

## 4. Task Types & Classification

### 4.1 Task type codes

| Code | Task Type                      | Description                                       |
| ---- | ------------------------------ | ------------------------------------------------- |
| INSP | Inspection                     | Visual or detailed inspection                     |
| LUB  | Lubrication                    | Lubrication tasks                                 |
| FNC  | Functional Check               | Functional check of systems/components            |
| OPC  | Operational Check              | Operational/system-level check in real conditions |
| RPL  | Replacement                    | Scheduled replacement of component/part           |
| MOD  | Modification                   | Embodiment of SB, mod or retrofit                 |
| REP  | Repair                         | Corrective maintenance/repair action              |
| SVS  | Servicing                      | Fluid servicing, tyre pressure, general service   |
| CPCP | Corrosion Prevention & Control | Corrosion focused tasks                           |
| ZON  | Zonal Inspection               | Composite zonal area inspections                  |

Tasks and workcards both use these codes:

* In **task definitions**, as metadata: `task_type: INSP`
* In **workcard IDs** and filenames: `WC-XX-INSP-0001_Workcard.md`

---

## 5. Task Definition Template

Tasks are defined once and then reused in multiple workcards or packages.

### 5.1 Task definition front-matter

```markdown
---
document_type: mro_task_definition
task_id: MT-28-ZF-0012
task_type: INSP
applicability: [LC-03]
lc03_subaudience: LC-03C
linked_ata: [ATA_28]
linked_axes: [T, I]
intervals:
  - type: FH        # Flight Hours
    value: 2000
  - type: FC        # Flight Cycles
    value: 1000
labor_time: 2.5      # MH (man-hours)
skill_codes: [A, E]  # Airframe, Electrical
zone: ZF
access_level: MEDIUM
linked_workcards:
  - WC-28-INSP-0102
  - WC-28-ZON-0201
linked_mpds:
  - MPD-28-001
linked_dpp_items:
  - DPP-Q100-AIRFRAME-001
---
```

### 5.2 Task definition body

```markdown
# MT-28-ZF-0012 — Inspect Hydrogen Feed Lines in Zone ZF

## 1. Objective

Verify the structural integrity and installation condition of hydrogen feed lines in fuselage zone ZF to detect:

- Leaks
- Chafing
- Improper supports or clamp conditions
- Signs of thermal or mechanical damage

## 2. Applicability

- Aircraft model: AMPEL360 Q100
- Configurations: As per [[Versioning_and_EIS_Tagging]]
- Affected ATA: [[ATA_28_Fuel_and_Hydrogen_Systems]]

## 3. Interval

See front-matter `intervals`. Detailed MPD tables: [[ATA_05_Time_Limits_Maintenance_Checks]].

## 4. References

- Design data: 28-00-04_Design (routing & installation drawings)
- Safety: 28-00-02_Safety (hazard: H2-LEAK-ZF)
- Certification: 28-00-10_Certification (relevant MoCs)

## 5. High-Level Task Description

1. Gain access to ZF as per access procedure (see linked workcard).
2. Inspect tubing, fittings, clamps and supports.
3. Record findings per CMS defect taxonomy.
4. Restore configuration and close access workcard.
```

---

## 6. Workcard Template

Workcards are **operator-facing** and may be printed or consumed by CMS/MRO systems.

### 6.1 Workcard front-matter

```markdown
---
document_type: workcard
workcard_id: WC-28-INSP-0102
task_ids:
  - MT-28-ZF-0012
  - MT-28-ZF-0013
applicability: [LC-03, LC-08]
lc03_subaudience: LC-03C
linked_ata: [ATA_28]
linked_axes: [T, I]
aircraft_model: Q100
fleet_applicability: [Q100-BASELINE]
labor_time_planned: 3.0   # MH
required_skills: [A, E]
required_zones: [ZF]
required_tools:
  - TOOL-28-0001
  - TOOL-COMMON-0003
required_materials:
  - MAT-CLAMP-28-0007
  - MAT-SEAL-28-0002
safety_remarks:
  - H2 system must be inerted/isolated as per H2 safety procedure
  - No hot work in area ZF during task execution
csdb_item_id: CSDB-MRO-000234
---
```

### 6.2 Workcard body

```markdown
# WC-28-INSP-0102 — Hydrogen Feed Lines Inspection in Zone ZF

## 1. Prerequisites

- Aircraft parked, grounded and de-energised as per [[Ground_Procedures]]
- H₂ system isolated and depressurised as per [[ATA_28_Fuel_and_Hydrogen_Systems]] ops procedure
- Access to Zone ZF prepared (see linked access workcard if applicable)

## 2. Required Documentation

- AMM extracts: ATA 28–Hydrogen System, ZF area
- Task definitions:
  - [[MT-28-ZF-0012_Task_Definition]]
  - [[MT-28-ZF-0013_Task_Definition]]
- Safety procedures:
  - [[XX-00-02_Safety]] → H2-LEAK, H2-ZONE-ZF

## 3. Procedure

1. Confirm aircraft status and H₂ safety conditions (tagging/LOTO).
2. Open designated panels and access points in Zone ZF.
3. Perform detailed inspection:
   - Tubing for dents, kinks, corrosion, mechanical damage.
   - Fittings for leaks, signs of distress or staining.
   - Clamps and supports for position, torque witness, integrity.
4. Record all findings in CMS with:
   - Defect type, severity, ATA reference, and CI (component) IDs.
5. If defects exceed allowable limits:
   - Apply immediate temporary repair, or
   - Open follow-on workcard as per CMS rules.
6. Restore the configuration:
   - Close panels, remove access stands and tooling.
   - Remove all tags and update aircraft status.

## 4. Completion Data

| Field | Value |
|-------|-------|
| Date | ____ |
| Aircraft Reg | ____ |
| FH / FC at completion | ____ / ____ |
| Zone(s) inspected | ____ |
| Findings raised (CMS IDs) | ____ |
| Performed by | ____ |
| Checked by | ____ |

## 5. Sustainability & Circularity Notes

- Segregate and register any removed hardware as per [[Circularity_Model]] and [[ATA_85_Circularity_Infrastructure]].
- Log H₂ venting events in energy/circularity monitoring tool (LC-04/LC-09 integration).
```

---

## 7. Packages & Maintenance Program Integration

### 7.1 Maintenance packages

Packages group workcards for planning and execution:

```text
PKG-<LEVEL>-<NNNN>
```

Examples:

* `PKG-A-0001` — A-check like package for Q100
* `PKG-C-0100` — C-check like package
* `PKG-SV-0200` — Special visit / campaign

Package documents live under:

```text
XX-10_Operations/MRO/PACKAGES/
```

and include:

* List of included workcards (`WC-*`)
* Estimated ground time and resource demand
* Constraints (airport capabilities, hangar requirements, H₂ infra)

### 7.2 MPD & program-level mapping

The **Maintenance Planning Document (MPD)** references tasks and packages:

* Each MPD line → one or more task IDs (`MT-*`)
* Each task ID → one or more workcards (`WC-*`) by operator
* Packages (`PKG-*`) map MPD tasks into executable events

Program-level content is anchored in:

* [[ATA_05_Time_Limits_Maintenance_Checks]]
* [[XX-00-12_Services]] (for service concepts and support levels)

---

## 8. Digital Integration (CMS, MRO IT, Agents)

Workcards and tasks are consumed by:

* **CMS / Central Maintenance System** (ATA 45)
* **Information Systems** (ATA 46)
* **Agentic systems** for planning and scheduling (LC-09)

Data interfaces are described in:

* [[Data_Schemas_XX-90]]
* [[Model_Interfaces_XX-00-05]]
* [[LC-09_Agentic_Manufacturing_Home]]

Key principles:

* Every workcard has a **CSDB item ID** and a **DPP trace** (where relevant).
* Execution events (completed workcards) are logged in a way that LC-04 can consume for:

  * Reliability analysis
  * AI training (e.g. predictive maintenance)
  * Audit and traceability (ATA 98)

---

## 9. Cross-Channel Interfaces

| Channel                             | Interface                                                                                          |
| ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]   | Design accessibility, maintainability and configuration drive tasks and workcards.                 |
| [[LC-02_Certification_Home]]        | Some tasks are part of certification maintenance requirements and must be visible in MoCs.         |
| [[LC-03_Operations_MRO_Home]]       | LC-03C is the owner of this page; LC-03A/B consume the effects (ground time, constraints).         |
| [[LC-04_Data_AI_DPP_Home]]          | Workcard execution logs feed AI models and DPP lifecycle entries.                                  |
| [[LC-05_Org_Management_Home]]       | Fleet availability, maintenance cost and reliability KPIs are built from workcard/task data.       |
| [[LC-06_Resources_Finance_Home]]    | Labor and material consumption from workcards feed cost models.                                    |
| [[LC-07_Passengers_Community_Home]] | Certain tasks (e.g. interior refurbishments, noise treatments) have passenger/community impact.    |
| [[LC-08_Crew_Medical_Home]]         | Some tasks are tightly coupled to crew safety equipment (Oxygen, medical kits, emergency systems). |

---

← [[LC-03_Operations_MRO_Home]] · [[ATA_05_Time_Limits_Maintenance_Checks]] · [[Circularity_Model]] · [[CSDB_Extended_Overview]]

```
::contentReference[oaicite:0]{index=0}
```
