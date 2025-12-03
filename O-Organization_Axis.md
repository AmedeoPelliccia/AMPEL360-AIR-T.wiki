## *Applicability: [O-Axis] · Cross-LC Governance Layer*

### 🏛️ **Axis for organizational context, policies, airworthiness limitations and maintenance philosophy that constrain all LC channels.**

The **O-Organization Axis** is the horizontal layer that defines how AMPEL360 is governed and operated, independently of any single ATA system. It is implemented primarily through:

* **ATA 00 — General** (`ATA_00-GENERAL`)
* **ATA 01 — Maintenance Policy Information** (`ATA_01-MAINTENANCE_POLICY_INFORMATION`)
* **ATA 04 — Airworthiness Limitations** (`ATA_04-AIRWORTHINESS_LIMITATIONS`)
* **ATA 05 — Time Limits & Maintenance Checks** (`ATA_05-TIME_LIMITS_MAINTENANCE_CHECKS`)

---

## 0. O-Axis Audiences & LC Channels

The O-Axis content is consumed by multiple LC channels. Primary and secondary audiences:

### 0.1 Primary LC Audience

| LC Channel                    | Focus                                         | Typical Roles                                         |
| ----------------------------- | --------------------------------------------- | ----------------------------------------------------- |
| [[LC-05_Org_Management_Home]] | Program governance, policies, risk, decisions | Program managers, PMO, governance boards, risk owners |

### 0.2 Secondary LC Audiences

| LC Channel                           | O-Axis Consumption Role                                       |
| ------------------------------------ | ------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | Design authority, configuration & change control rules        |
| [[LC-02_Certification_Home]]         | Airworthiness limitations, MoC ownership, authority roles     |
| [[LC-03_Operations_MRO_Home]]        | Ops & MRO policies, maintenance philosophy, MPD/limitations   |
| [[LC-04_Data_AI_DPP_Home]]           | Data/AI governance, AI safety boards, DPP ownership           |
| [[LC-06_Resources_Finance_Home]]     | Investment rules, LCA/cost governance, sustainability targets |
| [[LC-07_Passengers_Community_Home]]  | Communication policies, sustainability narrative constraints  |
| [[LC-08_Crew_Medical_Home]]          | Crew staffing, competence and medical governance              |
| [[LC-09_Agentic_Manufacturing_Home]] | Governance of MES/robots/agents and decision rights           |

Front-matter for O-axis documents should reflect this cross-LC nature:

```yaml
applicability: [O-Axis]
primary_lc: LC-05
secondary_lc:
  - LC-01
  - LC-02
  - LC-03
  - LC-06
axis: O
```

---

## 1. O-Axis Structure Across ATA 00 / 01 / 04 / 05

All four O-Axis ATA chapters share the **same structural pattern**, to keep governance consistent and machine-usable.

### 1.1 Lifecycle Layer (XX-00_GENERAL)

For each ATA:

* `00-00_GENERAL/`
* `01-00_GENERAL/`
* `04-00_GENERAL/`
* `05-00_GENERAL/`

they all contain the **14 lifecycle folders**:

1. `XX-00-01_Overview`
2. `XX-00-02_Safety`
3. `XX-00-03_Requirements`
4. `XX-00-04_Design`
5. `XX-00-05_Interfaces`
6. `XX-00-06_Engineering`
7. `XX-00-07_V_AND_V`
8. `XX-00-08_Prototyping`
9. `XX-00-09_Production_Planning`
10. `XX-00-10_Certification`
11. `XX-00-11_EIS_Versions_Tags`
12. `XX-00-12_Services`
13. `XX-00-13_Subsystems_Components`
14. `XX-00-14_Ops_Std_Sustain`

Example (ATA 00, organizational SHM standard):

* `00-00-14_Ops_Std_SustainSHM_Governance_Standard.md`
  → Defines structural health monitoring governance and responsibility at O-Axis level, consumed by LC-01, LC-02, LC-03 and LC-05.

### 1.2 Cross-ATA Buckets (XX-10 … XX-90)

For each ATA (00, 01, 04, 05), the **cross-ATA buckets** exist and are interpreted from an organizational/governance standpoint:

* `XX-10_Operations` — Ops policies and organizational rules for operations
* `XX-20_Subsystems` — Governance grouped by subsystem domain
* `XX-30_ANCHORS` — Program-level anchors (life limits, circularity anchors, inspection anchors)
* `XX-40_Software` — Governance of software items and digital tools (non-ATA 95-specific)
* `XX-50_Structures` — Structural governance, responsibilities, SHM and inspection patterns
* `XX-60_Storages` — Storage and inventory policies (spares, energy, data)
* `XX-70_Propulsion` — Governance hooks for propulsion limits and policies
* `XX-80_Energy` — Energy and sustainability governance (including circular assets)
* `XX-90_Tables_Schemas_Diagrams` — Canonical governance tables and diagrams (e.g. MPD-style tables, limitation tables)

---

## 2. Per-ATA Organizational Focus

### 2.1 ATA 00 — General (`ATA_00-GENERAL`)

**Role:** Global organizational context for AMPEL360.

* `00-00-*` — program and organization overview, safety management system, governance charters, high-level requirements and policies.
* `00-10`…`00-80` — global operations, subsystems, structures, energy and propulsion governance.
* `00-90_Tables_Schemas_Diagrams` — master organizational tables and schemas (org charts, governance matrices, RACI).

### 2.2 ATA 01 — Maintenance Policy Information (`ATA_01-MAINTENANCE_POLICY_INFORMATION`)

**Role:** Maintenance policy and information frameworks.

* `01-00-*` — maintenance philosophy, MSG-3/RCM assumptions, maintenance program structure, interfaces with operators and MRO.
* `01-10`…`01-80` — maintenance policy per operations, subsystem, structures, propulsion and energy.
* `01-90_Tables_Schemas_Diagrams` — MPD-style tables, maintenance interval schemas and policy diagrams.

### 2.3 ATA 04 — Airworthiness Limitations (`ATA_04-AIRWORTHINESS_LIMITATIONS`)

**Role:** Organizational handling of airworthiness limitations.

* `04-00-*` — airworthiness limitations overview, safety basis, engineering evidence, certification artifacts.
* `04-10`…`04-80` — operations and subsystem views of airworthiness limitations (structures, propulsion, energy).
* `04-90_Tables_Schemas_Diagrams` — official limitation tables and schemas used by LC-02 and LC-03.

### 2.4 ATA 05 — Time Limits & Maintenance Checks (`ATA_05-TIME_LIMITS_MAINTENANCE_CHECKS`)

**Role:** Time limits and maintenance check governance.

* `05-00-*` — global philosophy for checks, time limits and reliability targets.
* `05-10`…`05-80` — operations and subsystem views of checks (ops integration, structural checks, propulsion, energy).
* `05-90_Tables_Schemas_Diagrams` — MPD time-limit tables, check packages, templates consumed by LC-03 and LC-08.

---

## 3. How O-Axis Feeds LC Channels

### 3.1 LC-05 — Organization & Management

* Uses **all four ATA O-Axis chapters** as primary sources.
* Hosts governance docs that reference:

  * `00-00-*` for global program governance
  * `01-00-*` for maintenance policy governance
  * `04-00-*` / `05-00-*` for limitations and time limits
* LC-05 views are **readable overlays** on top of the more structured O-axis skeleton.

### 3.2 LC-01 / LC-02 / LC-03 / LC-06 / LC-07 / LC-08 / LC-09

* LC-01 / LC-02 derive **design authority, certification responsibility and approval flows** from `00-00-*`, `04-00-*`, `05-00-*`.
* LC-03 & LC-08 consume **maintenance policies, time limits, airworthiness limitations** from ATA 01/04/05 to build procedures and workcards.
* LC-06 consumes **cost, LCA and resource governance rules** defined under ATA 00/01/05.
* LC-07 uses O-Axis constraints to frame public-facing sustainability and safety narrative.
* LC-09 (agentic systems) uses O-Axis for **decision rights, human-in-the-loop rules** and constraints for MES/robots/agents.

---

## 4. O-Axis & Extended CSDB / Governance

The O-Axis is tightly linked to:

* [[Documentation_Management_Policy]]
* [[Classification_and_Metadata_Rules]]
* [[Versioning_and_EIS_Tagging]]
* [[RBAC_Overview]] and [[IAM_Overview]]

These define:

* Who can create/modify/approve O-axis content.
* How O-axis documents are classified and tagged in the Extended CSDB.
* How changes to O-axis artefacts propagate into LC channels and ATA systems.

Recommended minimal front-matter for O-Axis documents:

```yaml
applicability: [O-Axis]
primary_lc: LC-05
axis: O
linked_ata:
  - ATA_00
  - ATA_01
  - ATA_04
  - ATA_05
governance:
  owner_role: "Program_Governance_Lead"
  approval_body: "AMPEL360_Governance_Board"
status: "DRAFT"
version: "1.0"
```

---

## 5. Navigation

* Back to OPT-IN overview: [[OPT-IN_Framework]]

* Back to LC-05 channel: [[LC-05_Org_Management_Home]]

* ATA roots:

  * [[ATA_00_General]]
  * [[ATA_01_Maintenance_Policy_Information]]
  * [[ATA_04_Airworthiness_Limitations]]
  * [[ATA_05_Time_Limits_Maintenance_Checks]]

* Back to main wiki: [[AMPEL360-Q100-Wiki-Homepage]]
