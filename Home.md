# AMPEL360 Q100 Wiki

```text
\ \  / /  | |  | |  
 \ \/ / __ _ _ __   ___   | |  | |  
  \  / / _` | '_ \ / _ \  | |  | |  
  /  \| (_| | | | | (_) | | |__| |  
 /_/\_\\__,_|_| |_|\___/   \____/
```

![Welcome to AMPEL360 Q100](AMPEL360_Welcome.png)

**Blended-Wing-Body Hydrogen-Hybrid Electric Aircraft**
*Documentation Hub — OPT-IN Framework v1.1*

**System Type:** Product Digital Data Development, Distribution and Sustainment System (**PDDDS**)
**Core Function:** Information Generation, Control & Management (**IGCM**)

---

## 1. Who are you? (Select your Life-Cycle Channel)

Choose the channel that best matches your role. Each channel has its own “sub-environment” (landing page, views, filters).

* 🔧 **Design & Systems Engineering — [[LC-01_Design_Engineering_Home]]**
  Airframe, systems, flight controls, software, integration, performance.

* 📋 **Certification & Authorities — [[LC-02_Certification_Home]]**
  Safety, requirements, V&V, means of compliance, evidence, audits.

* ✈️ **Operations & MRO — [[LC-03_Operations_MRO_Home]]**
  Flight ops, ground ops, turnaround, MRO tasks and workcards.

* 🧠 **Data, AI & DPP — [[LC-04_Data_AI_DPP_Home]]**
  Schemas, datasets, NN models, AI lifecycle, Digital Product Passports.

* 🏢 **Organization & Management — [[LC-05_Org_Management_Home]]**
  Governance, program status, policies, risk and decision support.

* 💰 **Resources & Finance — [[LC-06_Resources_Finance_Home]]**
  Cost, industrialization, supply chain, investment, business cases.

> If you are not sure, start with **[[Getting_Started]]** and then come back to pick your LC.

---

## 2. OPT-IN Framework in One Glance

The AMPEL360 documentation and digital product data are organized using the **OPT-IN Framework**:

* **O — Organization**
  Policies, limitations, maintenance philosophy.
  See: [[O-Organization_Axis]], [[ATA_00_General]], [[ATA_01_Operations_Information]]

* **P — Program**
  Geometry, lifting & shoring, towing, servicing, aircraft-level views.
  See: [[P-Program_Axis]], [[ATA_06_Dimensions_and_Areas]]

* **T — Technology**
  On-board systems, structures, propulsion, powerplant.
  See: [[T-Technology_Axis]], [[Technology_Subsystems_Index]]

* **I — Infrastructures**
  Airports, hydrogen value chains, logistics, supply chain infrastructures.
  See: [[I-Infrastructures_Axis]], [[ATA_85_Circularity_Infrastructure]]

* **N — Neural Networks**
  AI/ML, Digital Product Passport, AI integration, traceability and audit.
  See: [[N-Neural_Networks_Axis]], [[ATA_95_Neural_Networks]]

Core structural rules:

* Every ATA chapter has a **lifecycle layer** `XX-00_GENERAL` with **14 folders**.
  See: [[Lifecycle_Folders]]
* Cross-functional content uses **buckets** `XX-10…XX-90`.
  See: [[Cross-ATA_Buckets]]
* Naming, IDs and paths follow strict patterns.
  See: [[Naming_Conventions]]

---

## 3. What do you want to do?

### 3.1. New contributor: get oriented

1. Read **[[Getting_Started]]** for environment, hooks and validators.
2. Check **[[OPT-IN_Framework]]** to understand axes, lifecycle and buckets.
3. Use **[[ATA_Chapter_Guide]]** if you already know the ATA you care about.

---

### 3.2. Design, Systems & Engineering work

If you are designing or modifying systems, structures or software:

* Go to **[[LC-01_Design_Engineering_Home]]**.
* Navigate via:

  * **T-Axis**: [[T-Technology_Axis]]
  * **ATA**: e.g. [[ATA_21_Air_Conditioning_and_Pressurization]], [[ATA_28_Fuel_and_Hydrogen_Systems]], [[ATA_53_Fuselage]], [[ATA_57_Wings]]
* Use the lifecycle folders:

  * `XX-00-03_Requirements`
  * `XX-00-04_Design`
  * `XX-00-05_Interfaces`
  * `XX-00-06_Engineering`
  * `XX-00-07_V_AND_V`

For file structure and templates, see **[[Getting_Started]]** and **[[Lifecycle_Folders]]**.

---

### 3.3. Certification, Safety & Compliance

If you work with safety, compliance or authorities:

* Go to **[[LC-02_Certification_Home]]**.
* Focus on:

  * `XX-00-02_Safety`
  * `XX-00-03_Requirements`
  * `XX-00-07_V_AND_V`
  * `XX-00-10_Certification`
* Check AI/ML safety and DAL topics in **[[AI_ML_Safety_and_Lifecycle_ATA_95-98]]**.
* Reference standards: **[[Certification_Standards_DO-178C_DO-254_CS-25]]**.

---

### 3.4. Operations, MRO & Turnaround

If you are focused on operations:

* Go to **[[LC-03_Operations_MRO_Home]]**.
* Use:

  * Buckets `XX-10_Operations` and `XX-30_ANCHORS`
  * Lifecycle folders `XX-00-12_Services` and `XX-00-14_Ops_Std_Sustain`
* Typical navigation:

  * **Infrastructures (I-Axis)**: [[ATA_02_Ground_Operations_Information]], [[ATA_10_Parking_and_Mooring]]
  * **Ops content**: [[Ground_Procedures]], [[Turnaround_Operations]], [[MRO_Tasks_and_Workcards]]

---

### 3.5. Data, AI, Neural Networks & DPP

If your work is data, AI or DPP:

* Go to **[[LC-04_Data_AI_DPP_Home]]**.
* Core chapters:

  * [[ATA_95_Neural_Networks]]
  * [[ATA_96_Digital_Product_Passport]]
  * [[ATA_97_AI_Integration]]
  * [[ATA_98_Traceability_and_Audit]]
* Typical buckets:

  * `XX-40_Software`
  * `XX-90_Tables_Schemas`
* See also:

  * [[Data_Schemas_XX-90]]
  * [[Model_Interfaces_XX-00-05]]
  * [[CSDB_Extended_Overview]]

---

### 3.6. Governance, Management & Finance

For governance and management views:

* Go to **[[LC-05_Org_Management_Home]]** and **[[LC-06_Resources_Finance_Home]]**.
* Start with:

  * [[Documentation_Management_Policy]]
  * [[Classification_and_Metadata_Rules]]
  * [[Versioning_and_EIS_Tagging]]
* For program, cost and industrialization views:

  * [[AMPEL360_Q100_Overview]]
  * [[Variant_Families_Q80_Q100_Q120]]
  * [[Life_Cycle_Assessment_LCA]]
  * [[Carbon_Accounting_Framework]]

---

## 4. PDDDS, IGCM and Extended CSDB

The AMPEL360 wiki + repository implement a unified digital data system:

* **PDDDS — Product Digital Data Development, Distribution and Sustainment System**
  The overall system governing how digital product data is created, distributed and sustained across all LC audiences.

* **IGCM — Information Generation, Control & Management**
  The control layer defining templates, statuses, approvals, versioning and audits for every artefact.

* **Extended CSDB (CSDB Ampliado)**
  The metadata and traceability layer linking:

  * OPT-IN axes (O/P/T/I/N)
  * ATA chapters
  * Lifecycle folders and buckets
  * LC audiences and sub-audiences
  * NN models and DPP entries

For more details, see:

* [[CSDB_Extended_Overview]]
* [[CSDB_UI_Views_and_Dashboards]]
* [[RBAC_Overview]]
* [[IAM_Overview]]

---

## 5. Repository, Tools & CI

Source repository:

* `https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E`

Before committing changes:

* Install hooks: see **[[Pre-commit_Hooks]]**
* Run validators:

  * [[Structure_Validator]]
  * [[Documentation_Validator]]
  * [[Drawing_Validator]]
  * [[CI_Component_ID_Validator]]

CI/CD flows are documented in **[[GitHub_Actions_CI_CD]]**.

---

## 6. If you are lost

1. Go to **[[Getting_Started]]**
2. Check your LC channel (**Section 1** of this page)
3. Use **[[Glossary]]** for terminology
4. If something is missing or unclear, open a discussion in **GitHub Discussions** for the repo

*AMPEL360 Q100 — a PDDDS/IGCM environment for traceable, certifiable product data across the entire OPT-IN lifecycle.*


