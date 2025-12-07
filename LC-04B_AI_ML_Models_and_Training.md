# LC-04B_AI_ML_Models_and_Training

```yaml
title: LC-04B — AI/ML Models & Training
applicability: [LC-04]
lc04_subaudience: LC-04B
audience_type: ai_ml_models_and_training
linked_axes: [O, P, T, I, N]
linked_ata:
  - ATA_00_General
  - ATA_01_Operations_Information
  - ATA_02_Ground_Operations_Information
  - ATA_20_Standard_Practices_Airframe
  - ATA_21_Air_Conditioning_and_Pressurization
  - ATA_22_Auto_Flight
  - ATA_24_Electrical_Power
  - ATA_27_Flight_Controls
  - ATA_28_Fuel_and_Hydrogen_Systems
  - ATA_31_Indicating_and_Recording
  - ATA_34_Navigation
  - ATA_42_Integrated_Modular_Avionics
  - ATA_46_Information_Systems
  - ATA_71_Power_Plant
  - ATA_72_Engine_Turbine_Turboprop_Turbofan
  - ATA_85_Circularity_Infrastructure
  - ATA_86_Hydrogen_Infrastructure
  - ATA_89_Digital_and_AI_Infrastructure
  - ATA_95_Neural_Networks
  - ATA_96_Digital_Product_Passport
  - ATA_97_AI_Integration
  - ATA_98_Traceability_and_Audit
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
confidentiality: INTERNAL_ENGINEERING
```

---

## Overview

**LC-04B — AI/ML Models & Training** defines how **AI and machine learning models** are:

* designed and specified,
* trained and validated,
* evaluated and stress-tested,
* deployed and served,
* documented via **model cards and assurance artefacts**,

for the AMPEL360 BWB H₂-Hy-E Q100 (and family).

LC-04B is the **engineering home** for AI/ML subsystems across all OPT-IN axes and LC channels, especially those mapped to **ATA_95_Neural_Networks, ATA_97_AI_Integration and ATA_98_Traceability_and_Audit**.

It consumes canonical data from [[LC-04A_Data_Engineering_and_Schemas]] and is governed by policies and DPP rules from [[LC-04C_DPP_and_AI_Governance]].

---

# 1. Mission & Scope

## 1.1 Mission

LC-04B’s mission is to:

* design **safe, robust and certifiable** AI/ML models for AMPEL360,
* ensure **traceable training and evaluation pipelines**,
* provide **clear, standardised model documentation** (model cards, risk assessments, limitations),
* integrate AI/ML functions safely into aircraft/ground/digital operations,
* support evidence needs for **safety, certification and audits** (LC-02A/B/C).

## 1.2 In / Out of Scope

**In scope (LC-04B_AI_ML_Models_and_Training):**

* Model design (problem framing, architecture selection, feature design)
* Training, validation and test pipelines (including synthetic data)
* Performance and robustness evaluation (metrics, scenarios, edge cases)
* Serving and runtime configuration (where and how models run)
* Model cards, risk assessments, known limitations, intended use and misuse
* Model registries, versioning and UTCS/DPP integration
* Links between models and **ATA_95** subsystems and use cases

**Out of scope (but tightly linked):**

* Canonical data engineering and schemas (→ [[LC-04A_Data_Engineering_and_Schemas]])
* DPP artefacts, AI policies, AI-related regulatory alignment (→ [[LC-04C_DPP_and_AI_Governance]])
* System-level safety and hazard analysis (→ [[LC-02A_Safety_and_Hazards]])
* Means of Compliance and V&V strategy (→ [[LC-02B_V_and_V_and_Means_of_Compliance]])
* Software integration and runtime platforms (→ LC-01D_Software_Control_and_Embedded, ATA_42/46)

---

# 2. AI/ML Domain in OPT-IN & ATA

## 2.1 OPT-IN Axes

* **P-axis** – Program-level AI roadmap, use-case portfolio, prioritisation.
* **T-axis** – AI/ML embedded in aircraft systems and functions (e.g. ECS, FMS, energy management).
* **I-axis** – AI/ML for infrastructure, logistics, circularity and H₂ operations.
* **N-axis** – Neural networks and AI as first-class systems (ATA_95/97), plus DPP and traceability (ATA_96/98).
* **O-axis** – Organisational capability, governance, risk and policy around AI/ML.

## 2.2 ATA Perspective

Typical mapping:

* **ATA_95_Neural_Networks** – concrete AI/ML subsystems (e.g. NN_ECS, NN_Turnaround, NN_Energy).
* **ATA_97_AI_Integration** – orchestration of AI subsystems in the wider architecture.
* **ATA_96_Digital_Product_Passport** – model identity, provenance, lifecycle.
* **ATA_98_Traceability_and_Audit** – audit trails, model events, lineage.

LC-04B is where **ATA_95** models are engineered; their integration and governance is managed with LC-01/LC-02/LC-04C.

---

# 3. Lifecycle Structure (Model Perspective)

## 3.1 XX-00 Folders for AI/ML

For each AI/ML subsystem (e.g. an ATA_95-20-21 ECS NN), LC-04B uses:

| Folder                     | AI/ML Focus                              | Typical Content                                          |
| -------------------------- | ---------------------------------------- | -------------------------------------------------------- |
| XX-00-01_Overview          | Use case, scope, stakeholders            | Problem statement, intended/forbidden use, risk level    |
| XX-00-02_Safety            | Safety and risk view                     | Safety role of the model, failure modes, hazard links    |
| XX-00-03_Requirements      | Functional & non-functional requirements | Accuracy, latency, robustness, interpretability, DAL     |
| XX-00-04_Design            | Model design                             | Architecture, features, baselines, design rationale      |
| XX-00-05_Interfaces        | Inputs/outputs/interfaces                | I/O schema, APIs, message schemas, contract expectations |
| XX-00-06_Engineering       | Training & evaluation pipelines          | Data splits, training configs, experiment logs           |
| XX-00-07_V_AND_V           | V&V & stress testing                     | Test suites, robustness tests, regression suites         |
| XX-00-08_Prototyping       | Experiments & pilots                     | A/B trials, lab tests, shadow modes                      |
| XX-00-10_Certification     | Evidence mapping                         | MoCs, links to safety/certification dossiers             |
| XX-00-11_EIS_Versions_Tags | Model versions                           | Model registry entries, release tags, rollback policy    |
| XX-00-14_Ops_Std_Sustain   | Operational standards                    | Monitoring rules, retraining policies, decommissioning   |

## 3.2 Buckets (XX-10…XX-90)

Common buckets:

| Bucket                   | Use in LC-04B                                                  |
| ------------------------ | -------------------------------------------------------------- |
| XX-20_Subsystems         | Each AI subsystem as a subfolder (e.g. NN_ECS, NN_Turnaround)  |
| XX-40_Software           | Training code, serving configurations, deployment manifests    |
| XX-60_Storages           | Model artefact storage, embeddings, feature stores             |
| XX-80_Energy             | AI models tied to energy and circularity optimisation          |
| **XX-90_Tables_Schemas** | Feature schemas, label schemas, evaluation metrics definitions |

---

# 4. Model Design

## 4.1 Problem Framing

Each model must have:

* **Clear problem statement** (classification, regression, control, ranking, optimisation, etc.)
* **Operational context** (onboard, ground, planning, advisory vs. commanding)
* **Safety and criticality level** (e.g. DAL, AI risk level)
* **Input/output semantics** tied to LC-04A schemas and UTCS IDs

## 4.2 Architecture Selection

Considerations:

* Classical vs. deep models (and hybrids)
* Real-time constraints (latency, determinism, compute availability)
* Explainability vs. performance trade-offs
* Redundancy and fall-back strategies (rule-based, traditional algorithms)
* Compatibility with safety requirements from [[LC-02A_Safety_and_Hazards]]

Design artefacts include:

* Architecture diagrams
* Baseline model definitions
* Rationale documents (why this design vs alternatives)

---

# 5. Training & Evaluation Pipelines

## 5.1 Data Handling

Training data comes from **LC-04A canonical datasets**:

* Strict schema adherence (no ad-hoc fields)
* UTCS-based identity for all records and splits
* Data selection criteria documented (ranges, filters, time windows)
* Synthetic data usage documented and clearly flagged (including generators and assumptions)

## 5.2 Splits and Protocols

* Train/validation/test splits with **temporal and leakage considerations**
* Cross-validation or rolling-window evaluation when needed
* Holdout sets for future regression and “post-deployment” evaluations
* Support for scenario-based and hazard-based test sets (link to LC-02A/B)

## 5.3 Metrics & Evaluation

Metrics must be:

* Domain-appropriate (e.g. RMSE, MAE, AUROC, precision/recall, calibration, stability)
* Safety-aware (false positives/negatives weighted by impact)
* Segmented by **subgroups, regimes, edge conditions** (hot/cold, new airports, rare failures)
* Versioned and recorded in experiment logs

Outputs include:

* Evaluation reports
* Comparison to baselines
* Threshold and operating point selection rationale

---

# 6. Robustness, Generalisation & Stress Testing

LC-04B defines robustness evaluation patterns:

* **Distribution shifts** – unseen environments, new routes, new aircraft states
* **Adversarial conditions** (within safety limits) – extreme but plausible inputs
* **Sensor and data failures** – missing, delayed, noisy or inconsistent inputs
* **Degraded system modes** – fallback scenarios from LC-01/LC-02

Stress-testing artefacts:

* Scenario catalogues
* Robustness metrics and results
* Links from scenarios to **hazards and requirements** (LC-02A/LC-02B)

---

# 7. Serving, Runtime & Integration

## 7.1 Serving Patterns

Patterns include:

* **Onboard embedded inference** (in constrained environments)
* **Ground-side batch or streaming inference** (e.g. planning, analytics)
* **Hybrid modes** (pre-computed guidance + onboard adaptation)

Key topics:

* Latency and compute constraints
* Monitoring and health-checks of model services
* Rollout strategies (shadow mode, canary, phased deployment)
* Version selection, rollback and safe fallback logic

## 7.2 Integration with Systems

Integration with:

* T-axis systems (e.g. ATA_21, 22, 28, 31, 34, 42, 46)
* I-axis infrastructures (H₂, circularity, logistics)
* LC-03 operations tools and OCC views
* LC-09 agentic systems and manufacturing

Each integration must have:

* Interface contracts (from LC-04A)
* Safety overlays (from LC-02A/B)
* Responsibility boundaries (which component is authoritative for which decision)

---

# 8. Model Cards & Documentation

Each deployed (or candidate) model must have a **Model Card**, including:

* Identity (UTCS ID, version, owner, contact)
* Purpose and scope (intended use, misuse, operational context)
* Data used (sources, time ranges, key pre-processing)
* Architecture summary
* Performance metrics and benchmark comparisons
* Robustness and limitations (known failure modes, blind spots)
* Safety and risk view (links to hazards, DAL, mitigations)
* Monitoring and maintenance plan (drift detection, retraining triggers)
* Regulatory and compliance notes (if applicable)

Model cards are stored under **XX-00-04_Design** or **XX-00-06_Engineering** for each AI subsystem and are referenced in LC-02B and LC-02C artefacts.

---

# 9. Monitoring, Drift & Lifecycle Management

LC-04B defines:

* **Runtime metrics** (accuracy proxies, stability, operational KPIs)
* **Drift detection** mechanisms (data, concept, performance drift)
* **Alerting and escalation paths** (who acts when metrics degrade)
* **Retraining policies** (frequency, triggers, re-approval requirements)
* **Decommissioning policies** (when to retire models and how)

States in lifecycle:

* Experimental → Candidate → Approved → Deployed → Monitored → Deprecated → Retired

All transitions must be recorded with UTCS and DPP entries (link to [[LC-04C_DPP_and_AI_Governance]] and ATA_96/98).

---

# 10. Cross-Channel Interfaces

| Channel                                      | Interface with LC-04B_AI_ML_Models_and_Training                                                 |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]            | Defines system context and constraints for AI/ML; consumes model outputs for design/performance |
| [[LC-02A_Safety_and_Hazards]]                | Provides hazard context; receives model-related hazards and mitigations                         |
| [[LC-02B_V_and_V_and_Means_of_Compliance]]   | Uses LC-04B artefacts as evidence for MoCs and coverage                                         |
| [[LC-02C_Authorities_Interfaces_and_Audits]] | Needs model cards, training/evaluation records, and traceability                                |
| [[LC-03_Operations_MRO_Home]]                | Produces operational data; consumes AI outputs for dispatch, turnaround, MRO                    |
| [[LC-04A_Data_Engineering_and_Schemas]]      | Supplies canonical data; enforces schemas and contracts                                         |
| [[LC-04C_DPP_and_AI_Governance]]             | Governs policies, risk levels, approvals and regulatory alignment                               |
| [[LC-05_Org_Management_Home]]                | Uses AI portfolio views and risk dashboards                                                     |
| [[LC-06_Resources_Finance_Home]]             | Evaluates costs/benefits of AI solutions                                                        |
| [[LC-09_Agentic_Manufacturing_Home]]         | Deploys AI models into agentic/robotic workflows                                                |

---

# 11. Tools, Assets & Patterns

Examples of LC-04B artefacts:

* Model specifications and design docs
* Training scripts and configuration files (with UTCS IDs)
* Experiment logs and evaluation reports
* Robustness test suites and results
* Model cards and AI risk assessments
* Model registry entries and lifecycle logs

Patterns:

* **“Model-as-product”** approach (clear owner, backlog, lifecycle).
* **“Data-contract-first”** design (no free-form data dependencies).
* **Integration with CGen/GenCCC** for automated documentation and evidence refresh.

---

# 12. Related Pages

* [[LC-04_Data_AI_DPP_Home]]
* [[LC-04A_Data_Engineering_and_Schemas]]
* [[LC-04C_DPP_and_AI_Governance]]
* [[LC-02A_Safety_and_Hazards]]
* [[LC-02B_V_and_V_and_Means_of_Compliance]]
* [[UTCS_Overview]]
* [[GenCCC_Overview]]

---

AMPEL360 Q100 — OPT-IN Framework Documentation
LC-04B_AI_ML_Models_and_Training defines how AMPEL360 **designs, trains, evaluates, deploys and documents AI/ML models**, enabling safe, certifiable and traceable AI integration across the entire BWB H₂-Hy-E ecosystem.

© AMPEL360 Program — All rights reserved. Use restricted to authorised stakeholders under the AMPEL360 Documentation Management Policy.
