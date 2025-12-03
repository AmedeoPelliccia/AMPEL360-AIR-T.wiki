## *Applicability: [O-Axis] · [LC-05 primary] · [LC-01 · LC-02 · LC-03 · LC-06 secondary]*

### 🏛️ **General organizational backbone of the AMPEL360 program.**
ATA 00 defines the **program-level context, policies and governance** that constrain all other ATA chapters and LC channels.

---

## 1. Purpose & Scope

ATA 00 – General covers:

* Overall **program and organizational description** of AMPEL360.
* High-level **safety, requirements and design philosophy** at organizational level.
* The way the organization **interfaces** internally and externally (authorities, partners, operators).
* Core **governance, lifecycle and sustainability standards** that all other chapters must respect.

ATA 00 is part of the **O-Organization Axis**:

* Axis overview: [[O-Organization_Axis]]
* LC governance home: [[LC-05_Org_Management_Home]]

---

## 2. Relation to OPT-IN & O-Axis

ATA 00 is the **O-Axis anchor** for:

* Program-wide policies and rules (O-Axis)
* LC-05 (Organization & Management) as primary consumer
* LC-01, LC-02, LC-03, LC-06 as frequent downstream consumers

Key relationships:

* **OPT-IN axes:** [[OPT-IN_Framework]]
* **Organization Axis:** [[O-Organization_Axis]]
* **Lifecycle skeleton:** [[Lifecycle_Folders]]
* **Cross-ATA buckets:** [[Cross-ATA_Buckets]]

---

## 3. Lifecycle Layer — `00-00_GENERAL`

The `00-00_GENERAL` directory implements the **standard 14-folder lifecycle skeleton** for organizational content:

| Folder                           | Purpose                                                      |
| -------------------------------- | ------------------------------------------------------------ |
| `00-00-01_Overview`              | Overall AMPEL360 program & organizational overview           |
| `00-00-02_Safety`                | Safety management system, safety policy and responsibilities |
| `00-00-03_Requirements`          | Program-level and organizational requirements                |
| `00-00-04_Design`                | Design & engineering philosophy at program level             |
| `00-00-05_Interfaces`            | Internal/external org interfaces (authorities, partners)     |
| `00-00-06_Engineering`           | Methods, standards and engineering governance                |
| `00-00-07_V_AND_V`               | V&V strategy and coverage expectations                       |
| `00-00-08_Prototyping`           | Demonstrators, prototypes and pilots governance              |
| `00-00-09_Production_Planning`   | Industrialization, production and configuration interaction  |
| `00-00-10_Certification`         | Certification strategy, roles, authority interaction         |
| `00-00-11_EIS_Versions_Tags`     | EIS baselines, versioning and tagging policies               |
| `00-00-12_Services`              | Service/support concepts at organizational level             |
| `00-00-13_Subsystems_Components` | High-level decomposition of subsystems/components            |
| `00-00-14_Ops_Std_Sustain`       | Operational standards and sustainability policies            |

Example governance artefact:

* `00-00-14_Ops_Std_SustainSHM_Governance_Standard.md`
  → Structural Health Monitoring governance at organizational level.

---

## 4. Cross-ATA Buckets — `00-10` … `00-90`

The **bucket layer** provides cross-cutting organizational views by domain:

| Bucket                          | Purpose from ATA 00 perspective                                 |
| ------------------------------- | --------------------------------------------------------------- |
| `00-10_Operations`              | Global operations policies and operational philosophy           |
| `00-20_Subsystems`              | Governance grouped by subsystem families                        |
| `00-30_ANCHORS`                 | Program anchors (life anchors, circularity anchors, key limits) |
| `00-40_Software`                | Governance of software and digital assets (non-ATA 95 specific) |
| `00-50_Structures`              | Structural responsibilities and governance                      |
| `00-60_Storages`                | Governance of storages (spares, containers, data, energy)       |
| `00-70_Propulsion`              | High-level propulsion governance links                          |
| `00-80_Energy`                  | Energy and sustainability governance                            |
| `00-90_Tables_Schemas_Diagrams` | Canonical organizational tables, schemas and diagrams           |

These buckets are the **organizational entry points** for LC-01/LC-02/LC-03/LC-06 when they need AMPEL360-wide rules.

---

## 5. LC Channels & Audiences for ATA 00

Primary LC audience:

* [[LC-05_Org_Management_Home]] — uses ATA 00 to define governance, policies, risk and decision-making.

Secondary audiences:

* [[LC-01_Design_Engineering_Home]] — design authority, change control, engineering standards.
* [[LC-02_Certification_Home]] — certification strategy, authority interfaces, global MoC policy.
* [[LC-03_Operations_MRO_Home]] — operations and MRO philosophy derived from ATA 00.
* [[LC-06_Resources_Finance_Home]] — financial and LCA rules originating in program-level policy.
* [[LC-07_Passengers_Community_Home]] — constraints on public communication and sustainability narrative.
* [[LC-08_Crew_Medical_Home]] — governance of crew/medical structures and competence frameworks.
* [[LC-09_Agentic_Manufacturing_Home]] — decision rights and governance for MES/robots/agents.

Recommended front-matter for ATA 00 documents:

```yaml
applicability: [O-Axis]
primary_lc: LC-05
secondary_lc:
  - LC-01
  - LC-02
  - LC-03
  - LC-06
axis: O
linked_ata:
  - ATA_00
```

---

## 6. Governance, RBAC, IAM & CSDB Hooks

ATA 00 is the **primary anchor** for:

* [[Documentation_Management_Policy]]
* [[Classification_and_Metadata_Rules]]
* [[Versioning_and_EIS_Tagging]]
* [[RBAC_Overview]] and [[RBAC_OPT-IN_Baseline_Roles]]
* [[IAM_Overview]] and [[IAM_Roles_and_Subaudiences_Map]]

All ATA 00 artefacts should be:

* Classified and tagged in the **Extended CSDB**.
* Linked to the correct **roles and sub-audiences** used in LC-05 and LC-03/LC-06.
* Referenced by LC/ATA documents that depend on organizational rules.

---

## 7. Navigation

* Back to O-Axis overview: [[O-Organization_Axis]]

* Related O-Axis chapters:

  * [[ATA_01_Maintenance_Policy_Information]]
  * [[ATA_04_Airworthiness_Limitations]]
  * [[ATA_05_Time_Limits_Maintenance_Checks]]

* Back to LC governance: [[LC-05_Org_Management_Home]]

* Back to main wiki: [[AMPEL360-Q100-Wiki-Homepage]]
