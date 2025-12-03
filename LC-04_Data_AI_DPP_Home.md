
## *Applicability: [LC-04]*

🧠 **Channel for data engineers, AI/ML engineers, MLOps, DPP owners, model risk and AI safety reviewers**

---

## Your Mission

Design, build and govern the **data, AI and Digital Product Passport (DPP) layer** of AMPEL360 Q100 so that:

* Models and data are **traceable, auditable and certifiable**
* Digital Product Passports reflect the **true configuration and lifecycle** of assets
* All AI/ML usage remains within defined **safety, regulatory and ethical boundaries**

LC-04 is where **data contracts, schemas, NN models and DPP entries** are defined, versioned and linked into the **Extended CSDB** and the OPT-IN structure.

---

## 0. LC-04 Sub-audiences

LC-04 is split into three sub-audiences:

| Subchannel                              | Focus                                          | Typical Roles                                                 |
| --------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| [[LC-04A_Data_Engineering_and_Schemas]] | Data models, interfaces, schemas, pipelines    | Data engineers, data architects, integration engineers        |
| [[LC-04B_AI_ML_Models_and_Training]]    | Model design, training, evaluation, deployment | AI/ML engineers, MLOps, model developers                      |
| [[LC-04C_DPP_and_AI_Governance]]        | DPP registry, AI policies, risk and compliance | DPP owners, AI governance, legal/compliance, safety reviewers |

Recommended front-matter for LC-04 artefacts:

```yaml
applicability: [LC-04]
lc04_subaudience: LC-04B      # or LC-04A / LC-04C
audience_type: technical_data_ai
linked_axes:
  - N
  - T
linked_ata:
  - ATA_95
  - ATA_96
  - ATA_97
  - ATA_98
```

---

## 1. Structural Anchors (Axes & ATA Chapters)

LC-04 is anchored mainly in the **N-axis** and the **software/data buckets** of all axes:

### 1.1 N-axis core chapters

| ATA                                 | Title                | LC-04 Role                                                   |
| ----------------------------------- | -------------------- | ------------------------------------------------------------ |
| [[ATA_95_Neural_Networks]]          | Neural Networks Core | Home for NN systems, model families, model cards             |
| [[ATA_96_Digital_Product_Passport]] | DPP                  | Canonical DPP definitions, asset passports, lifecycle events |
| [[ATA_97_AI_Integration]]           | AI Integration       | How AI services integrate with systems, UIs, operations      |
| [[ATA_98_Traceability_and_Audit]]   | Traceability & Audit | Logs, audit trails, monitoring, explainability evidence      |

### 1.2 Cross-axis AI & data usage

LC-04 consumes and provides content to all axes via:

* `XX-40_Software` — AI/ML services, inference endpoints, orchestration
* `XX-90_Tables_Schemas` — canonical data schemas, feature catalogs, parameter tables
* `XX-00-05_Interfaces` — data and model interfaces (ICDs, APIs, message contracts)
* `XX-00-06_Engineering` — experiments, evaluations, benchmark results
* `XX-00-11_EIS_Versions_Tags` — model & dataset baselines per configuration

Key reference pages:

* [[Data_Schemas_XX-90]]
* [[Model_Interfaces_XX-00-05]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[CSDB_Extended_Overview]]

---

## 2. Primary Content Areas for LC-04

### 2.1 Lifecycle Folders (XX-00)

From LC-04 perspective, the key lifecycle folders are:

| Folder                             | LC-04 Focus                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------- |
| [[XX-00-02_Safety]]                | AI/ML safety assumptions, ODD, risk analysis, mitigations                        |
| [[XX-00-03_Requirements]]          | Data & model requirements, performance targets, fairness/robustness requirements |
| [[XX-00-04_Design]]                | Architecture of data flows, model graphs, serving topologies                     |
| [[XX-00-05_Interfaces]]            | APIs, topics, feature contracts, embedding interfaces                            |
| [[XX-00-06_Engineering]]           | Experiments, benchmarks, ablations, error analyses                               |
| [[XX-00-07_V_AND_V]]               | Model test plans, test sets, robustness & regression suites                      |
| [[XX-00-10_Certification]]         | AI-related MoCs and evidence references (via LC-02)                              |
| [[XX-00-11_EIS_Versions_Tags]]     | Baseline IDs for datasets, models and pipelines                                  |
| [[XX-00-13_Subsystems_Components]] | Catalogs of deployed models and data subsystems                                  |

### 2.2 Buckets (XX-10…XX-90)

| Bucket                   | LC-04 Role                                                  |
| ------------------------ | ----------------------------------------------------------- |
| [[XX-20_Subsystems]]     | Logical “data/AI subsystems” (e.g. NN_ECS, NN_Propulsion)   |
| [[XX-40_Software]]       | Inference services, data services, training orchestrators   |
| [[XX-80_Energy]]         | AI-driven energy management models and their data           |
| [[XX-90_Tables_Schemas]] | Canonical schemas, feature dictionaries, DPP/UUID standards |

---

## 3. Data & Schema Layer (LC-04A)

**Goal:** ensure every data flow, feature set and contract is **explicit, documented and versioned**.

Key reference: [[LC-04A_Data_Engineering_and_Schemas]]

### 3.1 Canonical schemas & contracts

Typical locations:

* `.../XX-90_Tables_Schemas/`
* `.../95-00-05_Interfaces/01_DATA_INTERFACES/` (for N-axis specialisation)

Expected artefacts:

* `*_schema.json` (JSON Schema)
* `openapi.yaml` / `asyncapi.yaml` for REST / event APIs
* Feature catalogs (`Feature_Schemas.md`, `Feature_Dictionaries.csv`)
* Data lineage diagrams (`Data_Lineage_Map.svg`)

Example structure:

```text
OPT-IN_FRAMEWORK/N-NEURAL_NETWORKS_USERS_TRACEABILITY/
└── ATA_95_NEURAL_NETWORKS/
    └── 95-00-05_Interfaces/
        ├── 01_DATA_INTERFACES/
        │   ├── Data_Sources_Catalog.md
        │   ├── Feature_Schemas.md
        │   └── NN_Input_Output_Schema.schema.json
        └── 02_MODEL_INTERFACES/
            ├── Embedding_Space_Definition.md
            └── NN_IO_Architecture.svg
```

### 3.2 Lineage, quality and governance

Data artefacts must be tied into the Extended CSDB:

* Source systems and transformations documented in:

  * [[CSDB_Extended_Overview]]
  * [[CSDB_UI_Views_and_Dashboards]]
* Quality criteria:

  * Coverage, missingness, bias checks
  * Versioned data snapshots for training & evaluation

Recommended front-matter fields for data assets:

```yaml
data_asset_type: feature_table        # feature_table | raw_log | label_set | schema
data_owner_lc: [LC-04]
linked_models:
  - 95-20-21-002_Cabin_Temp_Predictor
lineage_id: CSDB-DATA-000123
quality_status: VERIFIED              # DRAFT | VERIFIED | DEPRECATED
```

---

## 4. AI/ML Models & Training (LC-04B)

**Goal:** define and manage the life-cycle of models in a **traceable, certifiable way**, especially for ATA 95–98.

Key reference: [[LC-04B_AI_ML_Models_and_Training]]

### 4.1 Model families and instances

Models are organised under ATA 95 and specific system chapters:

* Example: `95-20-21_NN_ECS/` (ECS-related neural networks)
* Other examples: NN_Flight_Controls, NN_Propulsion, NN_Predictive_Maintenance

Typical structure:

```text
OPT-IN_FRAMEWORK/N-NEURAL_NETWORKS_USERS_TRACEABILITY/
└── ATA_95_NEURAL_NETWORKS/
    └── 95-20-21_NN_ECS/
        ├── README.md
        ├── 95-20-21-001_ECS_NN_Overview.md
        ├── 95-20-21-002_Cabin_Temp_Predictor.md
        ├── 95-20-21-003_Air_Quality_Monitor.md
        ├── MODELS/
        │   ├── 95-20-21-A-101_Cabin_Temp_Predictor_Model_Card.yaml
        │   ├── 95-20-21-A-101_v1.onnx
        │   └── 95-20-21-A-101_v1_eval_report.md
        └── DATA/
            ├── Train_Dataset_Spec.md
            └── Eval_Dataset_Spec.md
```

### 4.2 Model cards and lifecycle

Every production-eligible model must have a **model card**:

* Inputs/outputs and feature dependencies
* Training data specification (with references to LC-04A assets)
* Metrics (performance, robustness, fairness where relevant)
* Known limitations and ODD (operational design domain)
* Fallback and monitoring configuration

Model card governance ties into:

* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[XX-00-02_Safety]] and [[XX-00-07_V_AND_V]] entries for AI systems
* [[XX-00-11_EIS_Versions_Tags]] for fielded versions

Recommended front-matter snippet in model card:

```yaml
applicability: [LC-04, LC-02]
lc04_subaudience: LC-04B
model_id: 95-20-21-A-101
model_family: NN_ECS_Cabin_Temperature
deployment_status: EXPERIMENTAL   # EXPERIMENTAL | OPS_TRIAL | FLEET_ACTIVE | RETIRED
linked_datasets:
  - CSDB-DATA-000123
  - CSDB-DATA-000124
linked_requirements:
  - 21-00-03-REQ-0123
linked_safety_assessments:
  - 21-00-02-FHA-001
  - 21-00-02-SSA-002
```

---

## 5. Digital Product Passport & AI Governance (LC-04C)

**Goal:** ensure every relevant asset (aircraft, major component, model, data product) has a **Digital Product Passport** that is:

* Technically accurate
* Legally/compliantly sound
* Machine-readable and integrated into operations

Key reference: [[LC-04C_DPP_and_AI_Governance]]

### 5.1 DPP registry (ATA 96)

Standard structure:

* `ATA_96_Digital_Product_Passport/96-20_Subsystems/`
* One DPP template per asset class (aircraft, battery container, H₂ tank, NN service, etc.)

Expected artefacts:

* DPP schemas (`DPP_Asset.schema.json`)
* Asset-type templates (`Q100_Aircraft_DPP_Template.yaml`)
* Governance rules (`DPP_Governance_ATA_96.md`)

### 5.2 AI governance & policy

AI governance content is where **LC-04C** meets **LC-02** and **LC-05**:

* Policies for safe and compliant AI usage in operations
* Risk taxonomies, escalations, review processes
* Retention policies for logs, datasets and models
* Obligations under applicable AI regulations and safety standards

Key references:

* [[DPP_Governance_ATA_96]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[Documentation_Management_Policy]]
* [[Classification_and_Metadata_Rules]]

Recommended front-matter for governance docs:

```yaml
applicability: [LC-04, LC-05, LC-02]
lc04_subaudience: LC-04C
policy_scope:
  - AI_Governance
  - DPP
regulatory_mapping:
  - CS-25
  - DO-178C
  - DO-326A
  - EU_AI_Regulatory_Framework
```

---

## 6. Safety & Certification Boundaries (Link to LC-02)

LC-04 **does not own certification**; LC-02 does.
LC-04 provides **evidence and structure**:

* Data & model requirements → feed into `XX-00-03_Requirements`
* Model safety assumptions → captured in `XX-00-02_Safety` and ARP4761 artefacts
* Model V&V results → referenced from `XX-00-07_V_AND_V` and `XX-00-10_Certification`
* DPP contents → provide traceability for authorities and audits (ATA 96, 98)

Always align with:

* [[LC-02_Certification_Home]]
* [[Certification_Standards_DO-178C_DO-254_CS-25]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]

---

## 7. Cross-Channel Interfaces

| Channel                              | Interface with LC-04                                                                           |
| ------------------------------------ | ---------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | Design defines the physical/logical systems; LC-04 models and data represent them digitally.   |
| [[LC-02_Certification_Home]]         | LC-04 provides AI/data evidence; LC-02 uses it in safety and certification artefacts.          |
| [[LC-03_Operations_MRO_Home]]        | Ops & MRO consume AI services and DPP; LC-04 defines their technical contracts and monitoring. |
| [[LC-05_Org_Management_Home]]        | Management views KPIs, risk metrics and compliance dashboards built on LC-04 data.             |
| [[LC-06_Resources_Finance_Home]]     | Cost models, usage metrics and ROI analyses rely on LC-04 data marts and pipelines.            |
| [[LC-07_Passengers_Community_Home]]  | Public explanations of AI usage and sustainability rely on safe abstractions from LC-04.       |
| [[LC-08_Crew_Medical_Home]]          | Crew tools and decision-support using AI must be backed by LC-04 artefacts and governance.     |
| [[LC-09_Agentic_Manufacturing_Home]] | LC-04 provides schemas and contracts; LC-09 is the non-human consumer for MES/agents.          |

---

## 8. Tools & Validators for LC-04

| Tool                          | Purpose                                             |
| ----------------------------- | --------------------------------------------------- |
| [[Structure_Validator]]       | Enforce OPT-IN structure and required folders       |
| [[Documentation_Validator]]   | Check front-matter, applicability, cross-links      |
| [[CI_Component_ID_Validator]] | Validate IDs used in DPP and model references       |
| Schema Validators (JSON/YAML) | Validate `*_schema.json` and OpenAPI/AsyncAPI files |
| Model Card Linting            | Ensure completeness and consistency of model cards  |
| Lineage Consistency Checks    | Ensure CSDB lineage references resolve correctly    |

Recommended front-matter pattern for **any LC-04 artefact**:

```yaml
applicability: [LC-04]
lc04_subaudience: LC-04A
confidentiality: INTERNAL_TECH
linked_csdb_item: CSDB-AI-000001
linked_axes: [T, I, N]
linked_lc_channels: [LC-01, LC-02, LC-03]
```

---

← [[Home]] · [[LC-04A_Data_Engineering_and_Schemas]] · [[LC-04B_AI_ML_Models_and_Training]] · [[LC-04C_DPP_and_AI_Governance]]
