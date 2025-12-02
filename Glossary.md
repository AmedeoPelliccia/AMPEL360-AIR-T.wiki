
Applicability: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06]

This glossary defines the core terms used across the **AMPEL360 Q100** program, the **OPT-IN Framework**, and the extended **CSDB**.

---

## 1. Program & Aircraft

### AMPEL360
Aviation program: “Aviation Model by Proactive Engineering Leaders”. Hydrogen-hybrid blended-wing-body regional aircraft family.  
Related: [[AMPEL360_Q100_Overview]]

### Q100
Baseline AMPEL360 variant: ~100 passenger BWB hydrogen-hybrid aircraft.  
Related: [[BWB_H2_Hy-E_Architecture]]

### Q80 / Q120
Smaller and stretched variants of the AMPEL360 family.  
Related: [[Variant_Families_Q80_Q100_Q120]]

### BWB (Blended-Wing-Body)
Configuration integrating fuselage and wing to improve efficiency and internal volume for tanks, cabins and systems.  
Related: [[BWB_H2_Hy-E_Architecture]]

### H₂ Hy-E
Hydrogen-hybrid electric propulsion architecture combining hydrogen energy storage with electric power conversion and distribution.  
Related: [[Performance_Framework]]

### EIS (Entry Into Service)
Target date and configuration for certified, operational aircraft in revenue service.  
Related: [[Versioning_and_EIS_Tagging]]

---

### PDDDS — Product Digital Data Development, Distribution and Sustainment System

The AMPEL360 Q100 digital environment is a **Product Digital Data Development, Distribution and Sustainment System (PDDDS)**.

It governs the full lifecycle of **digital product data**:

- Development (creation and evolution of documents, models, schemas, NN artefacts)
- Distribution (making the right information available to the right LC audience)
- Sustainment (long-term maintenance, versioning, EIS tagging and retirement)

It sits on top of:

- The **OPT-IN Framework** (O–P–T–I–N axes and ATA structure)
- The **Extended CSDB** (metadata and traceability)
- The **LC channels** (LC-01…LC-06) and their sub-audiences
- The **RBAC/IAM** model (who can view, edit, approve and retire artefacts)

Related: [[OPT-IN_Framework]], [[CSDB_Extended_Overview]], [[LC-01_Design_Engineering_Home]] … [[LC-06_Resources_Finance_Home]]

---

### IGCM — Information Generation, Control & Management

**Information Generation, Control & Management (IGCM)** is the control layer of the PDDDS system.

It defines how:

- Information is **generated** (templates, lifecycle folders, buckets, validators)
- Information is **controlled** (status, approvals, RBAC, IAM, CSDB rules)
- Information is **managed** over time (traceability, versioning, EIS tags, audits)

IGCM ensures that:

- Every artefact in the OPT-IN / ATA tree has clear **ownership**, **status** and **applicability (LC)**  
- Flows between design, certification, operations, data/AI and management are **governed and auditable**
- AI/NN and DPP content (ATA 95–98) is integrated into the same governance fabric

Related: [[Documentation_Management_Policy]], [[AI_ML_Safety_and_Lifecycle_ATA_95-98]], [[RBAC_Overview]], [[IAM_Overview]]


## 2. Frameworks & Axes

### OPT-IN
Global documentation and system framework:  
O = Organization  
P = Program  
T = Technology  
I = Infrastructures  
N = Neural Networks  
Related: [[OPT-IN_Framework]]

### O-Axis (Organization)
Axis covering policies, operational limitations, maintenance philosophy and corporate rules.  
Related: [[O-Organization_Axis]], [[ATA_00_General]], [[ATA_01_Operations_Information]]

### P-Axis (Program)
Axis covering aircraft geometry, lifting/shoring, towing, servicing and fleet-level aspects.  
Related: [[P-Program_Axis]], [[ATA_06_Dimensions_and_Areas]]

### T-Axis (Technology)
Axis for on-board systems organized by ATA chapters (ECS, fuel, flight controls, etc.).  
Related: [[T-Technology_Axis]], [[Technology_Subsystems_Index]]

### I-Axis (Infrastructures)
Axis for airports, hydrogen value chain, logistics, supply chain and circular infrastructure.  
Related: [[I-Infrastructures_Axis]], [[ATA_85_Circularity_Infrastructure]]

### N-Axis (Neural Networks)
Axis for AI/ML, Digital Product Passports, AI integration, traceability and audit.  
Related: [[N-Neural_Networks_Axis]], [[ATA_95_Neural_Networks]]

### LC (Life-Cycle Audience)
Channel grouping users by role and information needs (LC-01 to LC-06).  
Related: [[LC-01_Design_Engineering]] … [[LC-06_Resources_Finance]]

### LC-01 — Design & Systems Engineering
Audience focused on design, interfaces, engineering analysis, software and structures.  
Related: [[LC-01_Design_Engineering]]

### LC-02 — Certification & Authorities
Audience focused on safety, V&V, compliance, means of compliance and evidence.  
Related: [[LC-02_Certification]]

### LC-03 — Operations & MRO
Audience focused on procedures, workcards, turnaround and maintenance information.  
Related: [[LC-03_Operations_MRO]]

### LC-04 — Data, AI & DPP
Audience focused on schemas, datasets, models, NN safety and lifecycle.  
Related: [[LC-04_Data_AI_DPP]]

### LC-05 — Organization & Management
Audience focused on governance, policies, program status, risk and decision-making.  
Related: [[LC-05_Org_Management]]

### LC-06 — Resources & Finance
Audience focused on cost, supply chain, industrialization, investment and production planning.  
Related: [[LC-06_Resources_Finance]]

---

## 3. ATA, Lifecycle & Buckets

### ATA Chapter
Standard iSpec 2200 / ATA chapter structuring aircraft systems (e.g. 21 Air Conditioning, 28 Fuel, 53 Fuselage).  
Related: [[ATA_Chapter_Guide]]

### XX-00_GENERAL
Lifecycle root for each ATA chapter containing 14 compulsory folders (01 Overview to 14 Ops/Sustain).  
Related: [[Lifecycle_Folders]]

### Lifecycle Folder (01–14)
Standard lifecycle slice reused for all ATA chapters (e.g. 03 Requirements, 04 Design, 05 Interfaces, 10 Certification).  
Related: [[Lifecycle_Folders]]

### Cross-ATA Buckets
Functional buckets XX-10 to XX-90 reused across all ATA chapters (Operations, Subsystems, ANCHORS, Software, etc.).  
Related: [[Cross-ATA_Buckets]]

### XX-10_Operations
Bucket grouping operational concepts and procedures (turnaround, ops scenarios) for a chapter.  
Related: [[XX-10_Operations]]

### XX-20_Subsystems
Bucket containing the main system decomposition and subsystem documentation.  
Related: [[XX-20_Subsystems]]

### XX-30_ANCHORS
Bucket for circularity, harvesting, repairability, LCA and carbon accounting.  
Related: [[XX-30_ANCHORS]]

### XX-40_Software
Bucket for software, embedded functions, controllers, diagnostics and ML/NN.  
Related: [[XX-40_Software]]

### XX-50_Structures
Bucket for structural components, mounts, supports and load paths.  
Related: [[XX-50_Structures]]

### XX-60_Storages
Bucket for tanks, reservoirs, cryogenic and other storage systems.  
Related: [[XX-60_Storages]]

### XX-70_Propulsion
Bucket for propulsive interfaces and couplings.  
Related: [[XX-70_Propulsion]]

### XX-80_Energy
Bucket for electrical and thermal energy conversion and distribution.  
Related: [[XX-80_Energy]]

### XX-90_Tables_Schemas
Bucket for data schemas, tables, SDS, catalogs and indexes.  
Related: [[XX-90_Tables_Schemas]]

---

## 4. ANCHORS, CSDB & Operations

### ANCHORS
Aircraft Networks, Circular, Harvesting, Operating & Renewable Systems.  
Framework for circular energy, harvesting and repeatable/repairable systems and operations.  
Related: [[XX-30_ANCHORS]], [[Circularity_Model]]

### CAOS
Computer Aided Ops and Services.  
Digital operations and services framework integrating OPT-IN, CSDB and LC audiences.  
Related: [[CAOS_Operations_Integration]]

### CSDB Ampliado
Extended Common Source DataBase bridging S1000D concepts with OPT-IN, LC audiences, NN/DPP and GitHub artefacts.  
Related: [[CSDB_UI_Views_and_Dashboards]]

### GSE (Ground Support Equipment)
All ground-side equipment needed to support operations and turnaround.  
Related: [[Turnaround_Operations]]

### Workcard
Operations or maintenance task description used by LC-03 for line/base maintenance and MRO planning.  
Related: [[MRO_Tasks_and_Workcards]]

### Applicability (LC)
Set of LC channels for which a document or artefact is relevant, for example: `applicability: [LC-01, LC-02]`.  
Related: [[Lifecycle_Folders]]

### Status (Document)
Workflow state of an artefact (DRAFT, REVIEW, APPROVED, RETIRED). Used by CSDB and governance.  
Related: [[Documentation_Management_Policy]]

---

## 5. AI, DPP & Neural Networks

### Neural Networks (ATA 95)
Family of onboard and ground AI models: predictors, optimizers, monitors and decision-support systems.  
Related: [[ATA_95_Neural_Networks]]

### Digital Product Passport (DPP)
Digital record describing lifecycle, configuration, risks and sustainability properties for assets and models.  
Related: [[ATA_96_Digital_Product_Passport]]

### AI Integration (ATA 97)
Integration of AI components into systems and operations, including human-in-the-loop and safety concepts.  
Related: [[ATA_97_AI_Integration]]

### Traceability & Audit (ATA 98)
Governance, logging, audit trails and traceability paths across requirements, models, data and evidence.  
Related: [[ATA_98_Traceability_and_Audit]]

### DPP ID
Unique identifier for a DPP entry, used in front-matter and CSDB (for example: `DPP-53-00-04-001`).  
Related: [[ATA_96_Digital_Product_Passport]]

### NN Model ID
Unique identifier for a neural network model (for example: `NN-95-20-21-002`), linking code, artefacts, tests and DPP entries.  
Related: [[ATA_95_Neural_Networks]]

### Model Card
Structured description of a model’s purpose, data, limitations, risks and evaluation results.  
Related: [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]

### Safety Level / DAL
Design Assurance Level applied to software or AI components (for example: DAL-A to DAL-E).  
Related: [[Certification_Standards_DO-178C_DO-254_CS-25]]

---

## 6. Documentation, IDs & Validators

### Document ID
Structured identifier combining ATA, lifecycle/bucket and sequence (for example: `53-00-04-001`).  
Related: [[Naming_Conventions]]

### Repo Path
Physical path of an artefact inside the Git repository. Used by CSDB to link metadata to files.  
Related: [[OPT-IN_Framework]]

### CI Component ID
Identifier for configuration items and components, validated by CI tools to enforce naming rules.  
Related: [[CI_Component_ID_Validator]]

### Structure Validator
Tool that checks OPT-IN structure: required folders, naming, XX-00 and bucket presence.  
Related: [[Structure_Validator]]

### Documentation Validator
Tool that checks document metadata, presence of required sections and internal links.  
Related: [[Documentation_Validator]]

### Drawing Validator
Tool for verifying drawing file names and formats against Q100 drawing rules.  
Related: [[Drawing_Validator]]

### Pre-commit Hooks
Git hooks that run validators locally before allowing commits.  
Related: [[Pre-commit_Hooks]]

---

## 7. Operations, Sustainability & Finance

### LCA (Life Cycle Assessment)
Analysis of environmental impacts across the aircraft, infrastructure and operations lifecycle.  
Related: [[Life_Cycle_Assessment_LCA]]

### Carbon Accounting
Quantification and allocation of emissions and removals over operations and infrastructure.  
Related: [[Carbon_Accounting_Framework]]

### Repairability & Modularity
Design principles enabling easier repair, upgrade and reuse of systems and components.  
Related: [[Repairability_and_Modularity]]

### Production Planning
Processes and artefacts related to industrialization, ramp-up, capacity and scheduling.  
Related: [[XX-00-09_Production_Planning]]

### Cost & Resources
Financial and resource-related metrics and documentation, driven mainly by LC-06.  
Related: [[LC-06_Resources_Finance]]

---
