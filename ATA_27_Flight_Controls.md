```yaml
---

**Axis:** T — Technology (On-board Systems & Powerplant)
**Sub-Axis:** M — Mechanics (Flight Controls & Actuation)
**OPT-IN Layer:** ATA 27 — Flight Controls
**Lifecycle Root:** `27-00_GENERAL` (14-folder skeleton)
**Primary LC Channel:** [[LC-01_Design_Engineering_Home]] / [[LC-01C_Flight_Controls_and_Auto_Flight]]

---
```
## 1. Role of ATA 27 in AMPEL360

ATA 27 covers all **flight control functions and hardware** of the AMPEL360 BWB Q100, including:

* Primary and secondary control surfaces
* Actuation systems (hydraulic, electro-hydrostatic, electro-mechanical)
* Fly-By-Wire (FBW) architecture and control computers
* Control laws and stability augmentation
* Integration with auto-flight, propulsion and structural dynamics

ATA 27 is the **system-centric anchor** for all artefacts related to **flight control authority, controllability, handling qualities and associated safety**.

---

## 2. Scope

### 2.1 Included Systems

ATA 27 includes, but is not limited to:

* Primary control surfaces: elevons, spoilers, BWB-specific surface combinations
* Secondary controls: high-lift devices, speed brakes (if assigned to 27)
* Control actuators: EHA, EMA, hydraulic actuators, actuated tabs
* FBW architecture:

  * Flight Control Computers (FCC)
  * Sensors and command paths related to FCS
  * Redundancy and monitoring logic
* Command and feedback paths between:

  * Pilot controls (sidesticks, panels, switches)
  * FCS computers
  * Actuation hardware
* Control laws and mode logic (Normal, Alternate, Direct, Degraded)
* Structural load-alleviation and stability augmentation when implemented via FCS
* Health monitoring and built-in tests (BIT/BITE) for flight controls

### 2.2 Excluded Systems (Referenced Elsewhere)

* Auto-Flight functions primarily managed under **ATA 22**
* Engine control systems (ATA 76)
* Avionics buses and general communication infrastructure (ATA 23 / ATA 46)
* Structural design of wings and control surfaces (ATA 57)
* Purely software-generic aspects (cross-chapter under `XX-40_Software`)

---

## 3. Lifecycle Structure (27-00_GENERAL)

ATA 27 uses the **mandatory 14-folder lifecycle skeleton** under `27-00_GENERAL`:

```text
ATA_27-FLIGHT_CONTROLS/
└── 27-00_GENERAL/
    ├── 27-00-01_Overview
    ├── 27-00-02_Safety
    ├── 27-00-03_Requirements
    ├── 27-00-04_Design
    ├── 27-00-05_Interfaces
    ├── 27-00-06_Engineering
    ├── 27-00-07_V_AND_V
    ├── 27-00-08_Prototyping
    ├── 27-00-09_Production_Planning
    ├── 27-00-10_Certification
    ├── 27-00-11_EIS_Versions_Tags
    ├── 27-00-12_Services
    ├── 27-00-13_Subsystems_Components
    └── 27-00-14_Ops_Std_Sustain
```

### 3.1 Typical Content by Folder

| Folder                           | Purpose                                                                     |
| -------------------------------- | --------------------------------------------------------------------------- |
| `27-00-01_Overview`              | High-level description, architecture snapshots, links to LC-01C.            |
| `27-00-02_Safety`                | FHA, FMEA, FTA, CCA, hazard logs, safety assumptions, DAL allocation input. |
| `27-00-03_Requirements`          | System and sub-system requirements, traceable to LC-01/LC-02 and CS-25.     |
| `27-00-04_Design`                | Architectures, schematics, surface sets, actuation layouts, control laws.   |
| `27-00-05_Interfaces`            | ICDs with ATA 21/24/29/70/76/95, data and physical interfaces.              |
| `27-00-06_Engineering`           | Analyses (loads, redundancy, margins), performance, tuning artefacts.       |
| `27-00-07_V_AND_V`               | Test plans, SIL/HIL/PIL results, coverage metrics, regression logs.         |
| `27-00-08_Prototyping`           | Iron bird rigs, bench tests, prototype iterations.                          |
| `27-00-09_Production_Planning`   | Industrialization, tooling implications, build sequences.                   |
| `27-00-10_Certification`         | Compliance tables, MoC mapping, certification dossiers.                     |
| `27-00-11_EIS_Versions_Tags`     | Configuration baselines and tagging per EIS/variant.                        |
| `27-00-12_Services`              | Service documents, support solutions, tech data hooks.                      |
| `27-00-13_Subsystems_Components` | Actuator families, FCC variants, LRUs, components catalogues.               |
| `27-00-14_Ops_Std_Sustain`       | Operational standards and sustainability-related constraints for FCS.       |

For skeleton rules, see: [[Lifecycle_Folders]].

---

## 4. Cross-ATA Buckets Used by ATA 27

ATA 27 uses the **XX-10…XX-90 buckets** to host cross-cutting content:

| Bucket                   | ATA 27 Usage                                                               |
| ------------------------ | -------------------------------------------------------------------------- |
| [[XX-10_Operations]]     | FCS operational procedures, abnormal control handling, degraded mode ops.  |
| [[XX-20_Subsystems]]     | Decomposed FCS sub-systems: surfaces, actuation, FCC, sensors, logic.      |
| [[XX-30_ANCHORS]]        | FCS maintainability, repair strategies, circularity of hydraulic/electric. |
| [[XX-40_Software]]       | FCS control software, auto-coded modules, safety SW components.            |
| [[XX-50_Structures]]     | Aeroelastic interfaces, hinge-moment models, integration with ATA 57.      |
| [[XX-60_Storages]]       | Data logs, flight profiles relevant to FCS performance.                    |
| [[XX-70_Propulsion]]     | FCS–propulsion coupling (if applicable to thrust-vectoring or trim).       |
| [[XX-80_Energy]]         | Electrical/hydraulic demand profiles and resilience.                       |
| [[XX-90_Tables_Schemas]] | FCS configuration tables, tuning tables, model schemas, envelope tables.   |

---

## 5. Engineering Domains in ATA 27

### 5.1 Surfaces, Kinematics & Effectors

* BWB-specific surface allocation (elevons, split surfaces)
* Deflection limits, rate limits, and hinge moment models
* Kinematic chains and mechanical margins

### 5.2 Actuation Systems

* EHA/EMA configuration and redundancy principles
* Hydraulic circuits (if applicable) and energy budgets
* Fault detection, isolation and reconfiguration logic

### 5.3 FBW Architecture

* FCC sets, voting logic, command/monitor channels
* Data buses and signal integrity assumptions (coordination with ATA 23/46)
* Latency, determinism and timing constraints

### 5.4 Control Laws & Modes

* Mode structure (Normal/Alternate/Direct/Degraded)
* Inner/outer loop decomposition
* Handling-qualities related tuning and envelopes
* Ground, takeoff, climb, cruise, approach and landing law configurations

### 5.5 Structural & Aeroelastic Interaction

* Load-alleviation and gust response logic
* Aeroelastic margin evidence and constraints coming from ATA 57
* Feedback from structural digital twin models

---

## 6. Interfaces with Other ATA Chapters

| ATA Chapter                                    | Interface Type                                   | Notes                                  |
| ---------------------------------------------- | ------------------------------------------------ | -------------------------------------- |
| [[ATA_21_Air_Conditioning_and_Pressurization]] | Structural/loads compatibility, envelope effects | Pressurization effects on FCS margins. |
| [[ATA_24_Electrical_Power]]                    | Power supply to FCC and actuators                | Voltage, current, quality constraints. |
| [[ATA_29_Hydraulic_Power]]                     | Hydraulic supply to actuators                    | Redundancy and priority rules.         |
| [[ATA_57_Wings]]                               | Structural integration, hinge lines, loads       | BWB wing structure + control surfaces. |
| [[ATA_22_Auto_Flight]]                         | Command coupling, AP/FD integration              | Authority split and hierarchy.         |
| [[ATA_76_Engine_Controls]]                     | Auto-thrust or thrust modulation coupling        | If control laws use thrust inputs.     |
| [[ATA_95_Neural_Networks]]                     | NN-based advisory and monitoring modules         | Envelope advisors, fault classifiers.  |
| [[ATA_98_Traceability_and_Audit]]              | End-to-end traceability of FCS design and tests  | Regulatory audits and evidence trails. |

All interface definitions must be reflected under `27-00-05_Interfaces` and, where software-heavy, under `XX-40_Software`.

---

## 7. Safety & Certification Context

ATA 27 is a **high-criticality system**; most functions are **DAL A/B**.

Key references (captured in `27-00-02_Safety` and `27-00-10_Certification`):

* CS-25 Subparts C, D, E, F, G (control and handling)
* CS 25.671, 25.672, 25.673, 25.679, 25.681, 25.683, 25.689, 25.691, 25.695, etc.
* ARP4754A (system-level development)
* ARP4761 (safety assessment)
* DO-178C (FCS software)
* DO-254 (FCC and complex electronic hardware)
* DO-160 (environmental)

Safety artefacts must be **fully traceable** to design, V&V and certification evidence.

---

## 8. Digital Twin, AI & DPP Integration

ATA 27 uses digital twin and AI/NN components coordinated via ATA 95 and ATA 96:

* FCS digital twin models capturing dynamics, margins, wear and degradation.
* NN-based envelope advisors, anomaly detection and gust prediction (ATA 95-20-27).
* Digital Product Passport entries for FCS LRUs (actuators, FCCs, sensors) under [[ATA_96_Digital_Product_Passport]].
* Full traceability of training data, model versions and deployment configurations under [[ATA_98_Traceability_and_Audit]].

All AI components interacting with FCS must:

* Have clear operational envelopes and fallback behaviours.
* Be documented in `27-00-03_Requirements`, `27-00-04_Design` and ATA 95 artefacts.
* Not compromise deterministic behaviour required for DAL A/B.

---

## 9. Expected Artefacts for ATA 27

### 9.1 Mandatory Artefacts

* System description and architecture diagrams (`27-00-01`, `27-00-04`)
* Full requirements set with traceability (`27-00-03`, `27-00-07`, `27-00-10`)
* Safety analyses (FHA, FMEA, FTA, CCA) (`27-00-02`)
* Control law specifications and gain tables (`27-00-04`, `XX-90_Tables_Schemas`)
* V&V plans and reports, coverage metrics, regression logs (`27-00-07`)
* Configuration baselines per variant (Q80/Q100/Q120) (`27-00-11`)
* Maintenance and service concepts (`27-00-12`, `XX-10_Operations`)

### 9.2 Optional / Advanced Artefacts

* Co-simulation artefacts with aero/propulsion (BWB-specific)
* Detailed handling qualities evaluations and pilot feedback logs
* NN-based support tools and model cards (ATA 95)
* Circularity/repairability concepts for actuators and FCCs (`XX-30_ANCHORS`)

---

## 10. Navigation & Related Pages

* Lifecycle: [[Lifecycle_Folders]] · [[Cross-ATA_Buckets]]
* LC channel: [[LC-01_Design_Engineering_Home]] · [[LC-01C_Flight_Controls_and_Auto_Flight]]
* Related ATA: [[ATA_22_Auto_Flight]] · [[ATA_57_Wings]] · [[ATA_21_Air_Conditioning_and_Pressurization]] · [[ATA_24_Electrical_Power]] · [[ATA_29_Hydraulic_Power]]
* AI/Traceability: [[ATA_95_Neural_Networks]] · [[ATA_96_Digital_Product_Passport]] · [[ATA_97_AI_Integration]] · [[ATA_98_Traceability_and_Audit]]

---

**ATA 27 — Flight Controls** is the canonical anchor for all design, safety, software and operational artefacts related to controllability and handling of the AMPEL360 BWB Q100 across the full OPT-IN lifecycle.
