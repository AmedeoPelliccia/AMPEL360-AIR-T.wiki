# LC-01 — Design & Systems Engineering (Home)

Applicability: [LC-01]

LC-01 is the **Design & Systems Engineering channel** of the AMPEL360 PDDDS/IGCM environment.  
If you work on airframe, systems, propulsion, software, integration or performance, this is your home.

This page explains:

- What LC-01 is for  
- How LC-01 is split into **sub-audiences**  
- Where to start, and which folders / ATA / buckets you should use  
- How LC-01 connects to Certification, Operations, Data/AI and Management

---

## 1. Purpose of LC-01

LC-01 supports all engineering activities needed to define and evolve the aircraft:

- Airframe and structures design  
- Systems definition and integration (ATA 20–49, 70–79)  
- Propulsion and powerplant architecture  
- Software and control logic (non-AI core)  
- Performance, mass properties and global architecture

Within the **PDDDS** (Product Digital Data Development, Distribution and Sustainment System), LC-01:

- Generates and maintains **design data** (requirements, design, interfaces, engineering analysis)  
- Feeds **LC-02** (Certification) with clear, traceable content  
- Supports **LC-03** (Operations & MRO) by designing operable and maintainable systems  
- Collaborates with **LC-04** (Data, AI & DPP) where models and data affect design choices

---

## 2. LC-01 Sub-audiences

LC-01 is divided into sub-audiences to keep navigation and content focused:

- **LC-01A — Airframe & Structures**  
  Fuselage, wings, stabilizers, cargo, doors, structural supports and mounts.

- **LC-01B — Systems & Equipment**  
  ECS, fuel/H₂, hydraulics, oxygen, pneumatics, communications, water/waste and other classical systems.

- **LC-01C — Flight Controls, Auto Flight & Landing Gear**  
  Flight control surfaces, actuators, auto flight, landing gear and related systems.

- **LC-01D — Software, Control & Embedded**  
  Non-AI software, embedded systems, control laws, DO-178C/DO-254 implementation from the design side.

- **LC-01E — Integration, Architecture & Performance**  
  System architecture, integration between ATA, performance, configuration baselines and trade-offs.

Each dedicated page refines navigation and priorities:

- [[LC-01A_Airframe_and_Structures]]  
- [[LC-01B_Systems_and_Equipment]]  
- [[LC-01C_Flight_Controls_and_Auto_Flight]]  
- [[LC-01D_Software_Control_and_Embedded]]  
- [[LC-01E_Integration_Architecture_and_Performance]]

---

## 3. Quick Start for LC-01 Engineers

If you have just arrived:

1. Read **[[Getting_Started]]** to configure your environment:
   - Clone repository
   - Install pre-commit hooks
   - Learn and run validators

2. Review the **OPT-IN structure**:
   - [[OPT-IN_Framework]]  
   - [[Lifecycle_Folders]]  
   - [[Cross-ATA_Buckets]]  
   - [[ATA_Chapter_Guide]]

3. Identify your **main ATA chapters** and **sub-audience**:
   - Airframe: ATA 50–57 → LC-01A  
   - Systems: ATA 20–49 → LC-01B  
   - Prop/Rotor/Engines: ATA 60–79 → LC-01B/LC-01C  
   - Software/control: XX-40 + relevant ATA → LC-01D  
   - Architecture/performance: cross-ATA + P/T/I → LC-01E

4. Always set front-matter with `applicability: [LC-01]`  
   If useful, add `lc01_subaudience: LC-01A` (or B/C/D/E).

---

## 4. Core Folders and Buckets for LC-01

LC-01 works mainly within the **lifecycle folders** and a subset of **buckets**.

### 4.1. Lifecycle folders (XX-00)

From an LC-01 perspective, the most used are:

- `XX-00-01_Overview` – high-level technical overview of the chapter or system  
- `XX-00-03_Requirements` – system and design requirements  
- `XX-00-04_Design` – design descriptions, diagrams, architecture  
- `XX-00-05_Interfaces` – ICDs, mechanical, electrical, logical interfaces  
- `XX-00-06_Engineering` – analyses, trade-offs, calculations, models  
- `XX-00-07_V_AND_V` – test definitions from design side  
- `XX-00-11_EIS_Versions_Tags` – configuration and baseline references (especially LC-01E)

When creating or editing documents here, always:

- Provide clear purpose and scope  
- Respect naming rules (see [[Naming_Conventions]])  
- Include `applicability: [LC-01, …]` when relevant to multiple LC

### 4.2. Cross-ATA buckets

From LC-01, the most important buckets are:

- `XX-20_Subsystems` – main system decomposition and subsystem descriptions  
- `XX-40_Software` – controllers, embedded software, system-level logic  
- `XX-50_Structures` – structural elements, mounts, supports  
- `XX-60_Storages` – tanks, H₂ storage, reservoirs  
- `XX-70_Propulsion` – propulsive interfaces, powertrain couplings  
- `XX-80_Energy` – electrical/thermal energy conversion and distribution  
- `XX-90_Tables_Schemas` – configuration tables, parameter sets, schemas used by design

---

## 5. Typical Navigation (Examples)

### 5.1. Airframe & Structures (LC-01A)

For fuselage, wings, stabilizers and related structure:

- Start from **T-Axis**: [[T-Technology_Axis]]  
- Go to the relevant ATA:
  - [[ATA_53_Fuselage]]  
  - [[ATA_57_Wings]]  
  - [[ATA_55_Stabilizers]]  
  - [[ATA_50_Cargo]]  
- Inside each chapter:
  - `XX-00-03_Requirements`  
  - `XX-00-04_Design`  
  - `XX-00-05_Interfaces`  
  - `XX-50_Structures`  
- For detail and patterns: [[LC-01A_Airframe_and_Structures]]

---

### 5.2. Systems & Equipment (LC-01B)

For ECS, fuel/H₂, hydraulics, etc.:

- T-Axis → System ATA:
  - [[ATA_21_Air_Conditioning_and_Pressurization]]  
  - [[ATA_28_Fuel_and_Hydrogen_Systems]]  
  - [[ATA_29_Hydraulic_Power]]  
  - [[ATA_35_Oxygen]]  
  - [[ATA_36_Pneumatics]]  
  - [[ATA_38_Water_and_Waste]]  
- Use:
  - `XX-00-03_Requirements`  
  - `XX-00-04_Design`  
  - `XX-00-05_Interfaces`  
  - `XX-00-06_Engineering`  
  - `XX-20_Subsystems` (system breakdown)  
  - `XX-60_Storages` and `XX-80_Energy` when relevant  
- See: [[LC-01B_Systems_and_Equipment]]

---

### 5.3. Flight Controls, Auto Flight & Landing Gear (LC-01C)

- ATA focus:
  - [[ATA_22_Auto_Flight]]  
  - [[ATA_27_Flight_Controls]]  
  - [[ATA_32_Landing_Gear]]  
- Combine:
  - `XX-00-03_Requirements`  
  - `XX-00-04_Design`  
  - `XX-00-05_Interfaces`  
  - `XX-00-06_Engineering`  
  - `XX-00-07_V_AND_V`  
  - `XX-40_Software` and `XX-80_Energy` for actuators and control  
- See: [[LC-01C_Flight_Controls_and_Auto_Flight]]

---

### 5.4. Software, Control & Embedded (LC-01D)

- Start from:
  - `XX-40_Software` in each relevant ATA  
  - [[Software_Documentation_XX-40]]  
- Look for:
  - Functional and software requirements (`XX-00-03`)  
  - Software architecture and design (`XX-00-04` + `XX-40_Software`)  
  - Interfaces and ICD (`XX-00-05`)  
  - V&V plan (`XX-00-07`)  
  - Certification evidence (`XX-00-10`)  
- Coordinate with:
  - [[ATA_95_Neural_Networks]] and [[ATA_97_AI_Integration]] when software interacts with AI  
- See: [[LC-01D_Software_Control_and_Embedded]]

---

### 5.5. Integration, Architecture & Performance (LC-01E)

- Navigate through:
  - [[P-Program_Axis]] and [[T-Technology_Axis]]  
  - Cross-ATA overviews and architecture documents  
- Focus on:
  - `XX-00-01_Overview`  
  - `XX-00-03_Requirements` (top-level)  
  - `XX-00-04_Design` (system architecture)  
  - `XX-00-11_EIS_Versions_Tags` (baselines)  
  - `XX-00-14_Ops_Std_Sustain` (design impact on ops and sustainability)  
- For performance and baselines:
  - [[Mass_and_Geometry_Baselines]]  
  - [[Performance_Framework]]  
- See: [[LC-01E_Integration_Architecture_and_Performance]]

---

## 6. How LC-01 interacts with other LC channels

- With **LC-02 (Certification)**:  
  - Requirements and safety content from `XX-00-02` and `XX-00-03` must be usable as certification input.  
  - V&V plans in `XX-00-07` and certification evidence in `XX-00-10` must be traceable.

- With **LC-03 (Operations & MRO)**:  
  - Design choices must support maintainability, turnaround and operations.  
  - `XX-10_Operations`, `XX-00-12_Services` and `XX-00-14_Ops_Std_Sustain` are shared touchpoints.

- With **LC-04 (Data, AI & DPP)**:  
  - Design data drives models; models feedback into design.  
  - Coordination through `XX-40_Software`, `XX-90_Tables_Schemas`, ATA 95–98.

- With **LC-05/LC-06 (Management & Finance)**:  
  - Design maturity, baselines and changes affect planning, risk and cost.  
  - Use `XX-00-11_EIS_Versions_Tags` and program-level documents to keep alignment.

---

## 7. Creating or Updating LC-01 Content

When you create or update LC-01 content:

- Use the standard header (see [[Getting_Started]]) and include:
  - `applicability: [LC-01]`
  - optional `lc01_subaudience: LC-01A` (or B/C/D/E)
- Place files under the correct:
  - Axis (usually T, sometimes P/I)  
  - ATA chapter  
  - Lifecycle folder and/or bucket
- Run validators before committing:
  - [[Structure_Validator]]  
  - [[Documentation_Validator]]  
  - [[Drawing_Validator]] when drawings are added

If you are unsure where something belongs:

- Check **[[OPT-IN_Framework]]**  
- Look at a similar document in another ATA as a pattern  
- Or raise the question in **GitHub Discussions** with the LC-01 tag

---

LC-01 is where the aircraft is imagined, structured and made consistent.  
Use this channel to keep every design artefact traceable, reviewable and ready for certification and operations.
