---

# LC-01D_Software_Control_and_Embedded

```markdown
**Applicability:** LC-01 — Design & Systems Engineering
**Audience:** Embedded software engineers, control law developers, ECU/PMU designers, HSI architects, systems engineers, safety engineers, certification engineers.
**Related Axes:** T-Technology, O-Organization, N-Neural_Networks
**Key ATA:** ATA_20–49 (Systems), ATA_22_Auto_Flight, ATA_24_Electrical_Power, ATA_27_Flight_Controls, ATA_28_Fuel_and_Hydrogen_Systems, ATA_30_Ice_and_Rain_Protection, ATA_31_Indicating_and_Recording, ATA_36_Pneumatics, ATA_42_Integrated_Modular_Avionics, ATA_44_Cabin_Systems, ATA_46_Information_Systems, ATA_61_Propellers_and_Propulsors, ATA_70–79 (Engines & Powerplant), ATA_95_Neural_Networks, ATA_96_Digital_Product_Passport, ATA_97_AI_Integration, ATA_98_Traceability_and_Audit.
```
---

## 0. Purpose

LC-01D defines the **design-phase engineering environment** for all artefacts related to:

* Embedded software
* Control logic and algorithms
* Hardware–software interfaces (HSI)
* Real-time supervisory and safety-related software

across the AMPEL360 Q100 aircraft.

It consolidates system models, software requirements, architectures, control laws, timing and resource budgets, and interface specifications produced within the **LC-01 — Design & Systems Engineering** lifecycle.

LC-01D is the **software intelligence anchor** for AMPEL360, feeding:

* LC-02 — Certification & Authorities
* LC-03 — Operations & MRO
* LC-04 — Data, AI & DPP
* LC-06 — Resources & Finance (for software-related cost and scope baselines)

---

## 1. Scope

### 1.1 Included Domains

LC-01D includes all design artefacts for:

1. **Embedded Software Systems**

   Software hosted on real-time embedded platforms, including but not limited to:

   * Flight control computers (FCC) and augmentation computers (ATA_22_Auto_Flight, ATA_27_Flight_Controls)
   * Propulsor and engine ECUs (ATA_61_Propellers_and_Propulsors, ATA_70–79)
   * Power management units (ATA_24_Electrical_Power, ATA_88_Thermal_and_Energy_Infrastructure)
   * Hydrogen and fuel management controllers (ATA_28_Fuel_and_Hydrogen_Systems, ATA_86_Hydrogen_Infrastructure)
   * Environmental and cabin controllers (ATA_21_Air_Conditioning_and_Pressurization, ATA_44_Cabin_Systems)
   * Integrated Modular Avionics (IMA) applications (ATA_42_Integrated_Modular_Avionics)

2. **Control Algorithms & Logic**

   * Flight control laws and envelope protection (LC-01C, ATA_22_Auto_Flight, ATA_27_Flight_Controls)
   * BWB-specific stability augmentation and load control
   * Hybrid-electric power management, engine/fuel-cell/battery blending (ATA_24, ATA_71–ATA_76)
   * Thermal and ECS controllers (ATA_21, ATA_30, ATA_36)
   * Propulsor derating, protection and failure response (ATA_61, ATA_76_Engine_Controls)
   * Built-in test (BIT/BITE), self-diagnostics and PHM hooks (ATA_31_Indicating_and_Recording, ATA_45_Central_Maintenance_System)
   * Supervisory algorithms that consume or orchestrate ATA_95_Neural_Networks components

3. **Software Requirements & Architecture**

   * System and software requirements specifications (SRS, NFR)
   * High-level and low-level design (HLD, LLD)
   * Logical, runtime and deployment architectures
   * Dataflow and control-flow diagrams
   * Interface Control Documents (ICDs) linked to ATA systems and XX-05_Interfaces layer
   * Real-time scheduling, timing budgets, and partitioning models
   * Resource allocation (CPU, memory, bandwidth, I/O)

4. **Hardware–Software Interface (HSI)**

   * Sensor and actuator mappings and calibration points
   * Electrical and communication interfaces (ARINC-429, AFDX, CAN, Ethernet/TSN)
   * ADC/DAC specifications, IO tables, pin mappings
   * Latency, jitter and determinism envelopes
   * Redundancy, segregation and fault-containment boundaries

5. **Design-Phase Software Standards & Processes**

   * Application of DO-178C at design level
   * Model-based development practices (DO-331)
   * Tool qualification dependencies (DO-330)
   * Coding standards (e.g. MISRA-C/MISRA-C++) and modelling guidelines
   * Documentation patterns consistent with [[XX-40_Software]] and [[Naming_Conventions]]
   * Integration with [[ATA_95_Neural_Networks]], [[ATA_96_Digital_Product_Passport]], [[ATA_97_AI_Integration]] and [[ATA_98_Traceability_and_Audit]] for AI/ML-based components

### 1.2 Out of Scope

The following are defined and governed in other LC channels:

* **System safety assessment and DAL allocation** → [[LC-02A_Safety_and_Hazards]]
* **Verification, validation and MoCs** → [[LC-02B_V_and_V_and_Means_of_Compliance]]
* **Operational behaviour, in-service monitoring and airline procedures** → [[LC-03_Operations_MRO_Home]] and subchannels
* **Data pipelines, training sets, and AI governance** → [[LC-04_Data_AI_DPP_Home]] and [[LC-04C_DPP_and_AI_Governance]]
* **Program governance and risk decisions** → [[LC-05_Org_Management_Home]] and subchannels

LC-01D is strictly **design/engineering phase** for embedded and control software.

---

## 2. Relationship to LC-01 Subchannels

LC-01D is one of five subchannels under LC-01:

* [[LC-01A_Airframe_and_Structures]] — Provides structural and aeroelastic models used in control law and load-control design.
* [[LC-01B_Systems_and_Equipment]] — Defines physical system architectures, components and installations that LC-01D software supervises and controls.
* [[LC-01C_Flight_Controls_and_Auto_Flight]] — Provides handling qualities targets, control law specifications and pilot interface logic implemented in LC-01D.
* **LC-01D_Software_Control_and_Embedded** — Implements the real-time software and HSI that realize LC-01B/C behaviours.
* [[LC-01E_Integration_Architecture_and_Performance]] — Integrates LC-01D software behaviours at aircraft level and closes the loop to performance and mission-level constraints.

LC-01D consumes requirements from LC-01A/B/C and provides executable software designs and architectures to LC-01E and LC-02.

---

## 3. Key Artefacts

Typical LC-01D artefacts include:

* System and software requirement specifications (SRS, NFR)
* Software architecture descriptions (logical, runtime, deployment)
* Control law specification packs and tuning tables
* HLD/LLD documentation per component or application
* Real-time scheduling and timing budget analyses
* HSI definition packs and IO tables
* FSM/state-machine definitions, mode logic and reversion trees
* Model-based designs (Simulink, Modelica, Stateflow, formal models)
* Autocode configuration and constraints documentation
* Dataflow diagrams and ICDs aligned with [[XX-05_Interfaces]]
* Traceability anchors to requirements, hazards, tests and AI/ML artefacts (XX-00-02_Safety, XX-00-03_Requirements, XX-00-07_V_AND_V, ATA_95–98)

All artefacts are indexed for use in the **CSDB** and governed via:

* [[CSDB_Extended_Overview]]
* [[Classification_and_Metadata_Rules]]
* [[Versioning_and_EIS_Tagging]]

---

## 4. Architecture Domains

LC-01D structures software architecture into four complementary views:

### 4.1 Logical Architecture

* Functional decomposition into software components and services
* Interfaces between components (APIs, message flows, data structures)
* Redundancy patterns and degradation/reversion logic
* Mapping to ATA systems and LC-01B architecture baselines

### 4.2 Runtime Architecture

* Tasks/threads/processes, their priorities and scheduling policies
* Event handling, interrupt management and timing
* Health monitoring hooks and supervision loops
* Mechanisms for safe state transitions and mode management

### 4.3 Deployment Architecture

* Mapping of software components to physical computing resources (IMA modules, LRUs, LRMs)
* Memory partitioning and protection domains
* Network topology (buses, switches, domains)
* Performance and resource utilisation envelopes

### 4.4 HSI Architecture

* Sensor/actuator interfaces with electrical and mechanical systems from [[ATA_20_Standard_Practices_Airframe]] through [[ATA_79_Oil]]
* Detailed IO tables and calibration points
* Communication protocols and message sets (ARINC/AFDX/CAN/TSN)
* Structural links to [[ATA_53_Fuselage]], [[ATA_54_Nacelles_and_Pylons]], [[ATA_57_Wings]] when installation or routing constraints affect software timing or integrity.

---

## 5. Control & Algorithmic Framework

LC-01D is responsible for the engineering of algorithms that implement:

* Primary and secondary flight control laws (ATA_22_Auto_Flight, ATA_27_Flight_Controls)
* BWB-specific stability augmentation, load alleviation and envelope protection
* Power and energy management for hydrogen-electric propulsion (ATA_24, ATA_28_Fuel_and_Hydrogen_Systems, ATA_71–76)
* Thermal control, ice and rain protection, ECS logic (ATA_21, ATA_30, ATA_36)
* Condition monitoring, BIT/BITE hooks and maintenance signals (ATA_31, ATA_45_Central_Maintenance_System)
* Supervisory logic that coordinates neural networks defined in [[ATA_95_Neural_Networks]] and registered via [[ATA_96_Digital_Product_Passport]]

Algorithm artefacts include:

* Block diagrams and control structure sketches
* Equations and gain sets
* Lookup tables, schedules and maps
* Observer/estimator definitions
* Mode and state diagrams
* Performance envelopes and operating limits

---

## 6. Standards, Processes & Compliance

LC-01D ensures that software design artefacts are structured for downstream compliance with:

* DO-178C (design artefacts, traceability, integrity levels)
* DO-331 (Model-Based Development for control and logic designs)
* DO-330 (tool and autocode chain qualification, where applicable)
* ARP4754A / ARP4761 via alignment to safety artefacts hosted in [[LC-02A_Safety_and_Hazards]]
* Internal AMPEL360 standards **aligned with**:

  * [[Documentation_Management_Policy]]
  * [[Naming_Conventions]]
  * [[Versioning_and_EIS_Tagging]]

For AI/ML-based embedded behaviours, LC-01D relies on:

* [[LC-04B_AI_ML_Models_and_Training]]
* [[LC-04C_DPP_and_AI_Governance]]
* [[ATA_95_Neural_Networks]]
* [[ATA_96_Digital_Product_Passport]]
* [[ATA_97_AI_Integration]]
* [[ATA_98_Traceability_and_Audit]]

to ensure that neural components integrated into embedded software have well-defined DPP, governance and traceability.

---

## 7. Integration with ATA 95–98 and LC-04

When embedded intelligence uses neural networks or other AI models:

* **LC-01D** defines the **embedding and execution design**:

  * Interfaces, timing, resource envelopes and fallback behaviour
  * Safe states and reversion in case of model unavailability or anomalies

* **LC-04 and ATA 95–98** define the **data, training and governance**:

  * [[LC-04A_Data_Engineering_and_Schemas]] — data contracts and schemas
  * [[LC-04B_AI_ML_Models_and_Training]] — training, evaluation and deployment
  * [[LC-04C_DPP_and_AI_Governance]] — risk, policy and regulatory mapping
  * [[ATA_95_Neural_Networks]] — model catalogues and technical cards
  * [[ATA_96_Digital_Product_Passport]] — DPP records
  * [[ATA_97_AI_Integration]] — integration templates and patterns
  * [[ATA_98_Traceability_and_Audit]] — logging and audit chains

This separation ensures clear **ownership** and **traceability** between design, data, training and governance.

---

## 8. Repository Structure (Recommended)

A typical LC-01D structure in the CSDB or Git-based repository:

```text
LC-01D_Software_Control_and_Embedded/
├── README.md
├── 01_Requirements/
│   ├── SRS/
│   ├── NFR/
│   └── ICD/
├── 02_Architecture/
│   ├── Logical/
│   ├── Runtime/
│   ├── Deployment/
│   └── HSI/
├── 03_Algorithms/
│   ├── Flight_Control_Laws/
│   ├── Propulsion_Management/
│   ├── Energy_Management/
│   ├── Thermal_ECS/
│   └── Diagnostics/
├── 04_Design/
│   ├── HLD/
│   ├── LLD/
│   └── State_Machines/
├── 05_Models/
│   ├── Simulink/
│   ├── Modelica/
│   ├── FSM/
│   └── Autocode/
└── ASSETS/
    ├── Diagrams/
    ├── Dataflows/
    └── HSITables/
```

Each artefact should include metadata in line with:

* [[CSDB_Item_Templates]]
* [[Classification_and_Metadata_Rules]]
* [[XX-00-04_Design]] and [[XX-40_Software]]

---

## 9. Cross-Domain References

* [[LC-01_Design_Engineering_Home]]

* [[LC-01A_Airframe_and_Structures]]

* [[LC-01B_Systems_and_Equipment]]

* [[LC-01C_Flight_Controls_and_Auto_Flight]]

* [[LC-01E_Integration_Architecture_and_Performance]]

* [[LC-02A_Safety_and_Hazards]]

* [[LC-02B_V_and_V_and_Means_of_Compliance]]

* [[LC-04_Data_AI_DPP_Home]]

* [[LC-04B_AI_ML_Models_and_Training]]

* [[LC-04C_DPP_and_AI_Governance]]

* [[XX-00-03_Requirements]]

* [[XX-00-04_Design]]

* [[XX-00-07_V_AND_V]]

* [[XX-40_Software]]

* [[ATA_95_Neural_Networks]]

* [[ATA_96_Digital_Product_Passport]]

* [[ATA_97_AI_Integration]]

* [[ATA_98_Traceability_and_Audit]]

---

## 10. Summary

LC-01D_Software_Control_and_Embedded is the **core design channel for embedded and control software** in AMPEL360 Q100.

It provides:

* A consistent, certifiable and traceable framework for embedded software design
* A bridge between physical systems (LC-01A/B/C, ATA 20–79) and digital intelligence (LC-04, ATA 95–98)
* A structured interface to safety and certification evidence (LC-02A/B)
* A stable backbone for lifecycle governance via [[OPT-IN_Framework]], [[CSDB_Extended_Overview]], and [[Versioning_and_EIS_Tagging]]

By keeping LC-01D cleanly integrated with the HOME taxonomy, ATA navigation, XX-00 lifecycle layers and XX-40 software buckets, it ensures that all software-related design artefacts are **discoverable, auditable and reusable** across the AMPEL360 program.



