## *Applicability: [LC-08]*

### 👩‍✈️👨‍✈️🧑‍⚕️ **Channel for flight crew, cabin crew, trainers, company medical and aeromedical experts of the AMPEL360 program**

---

## Your Mission

Define, maintain and continuously improve **crew operations and medical/aeromedical practices** for the AMPEL360 BWB Q100 fleet by:

* Designing and maintaining **flight crew procedures**, checklists and training viewpoints (non-reg text layer)  
* Defining **cabin crew procedures**, safety demos, service flows and emergency role allocations  
* Managing **medical and aeromedical protocols**, equipment, and special cases (passenger and crew health)  
* Translating technical, operational and safety content from LC-01/LC-02/LC-03 into **crew-usable material** that is consistent, actionable and auditable  

LC-08 consumes design, certification, operations and AI/digital content from other LC channels and turns it into **crew manuals, briefing packs, training syllabi and medical/aeromedical guidance**.

---

## 0. LC-08 Sub-audiences

LC-08 is structured in three sub-audiences:

| Subchannel                                  | Focus                                                                 | Typical Roles                                                                        |
| ------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [[LC-08A_Flight_Crew]]                      | Flight crew operations, procedures, training, QRH-facing extracts    | Captains, first officers, training captains, flight operations standards staff      |
| [[LC-08B_Cabin_Crew]]                       | Cabin crew procedures, service flows, safety demos, emergency roles  | Cabin managers, cabin crew, cabin trainers, inflight service & safety instructors   |
| [[LC-08C_Medical_and_Aeromedical]]          | Medical equipment, medical protocols, aeromedical constraints        | Company doctors, aeromedical experts, medical coordinators, training staff          |

Front-matter for LC-08 documents should, at minimum, include:

```yaml
applicability: [LC-08]
lc08_subaudience: LC-08A   # or LC-08B / LC-08C
crew_scope:
  - FlightCrew
  - CabinCrew
  - Medical
````

---

## 1. Primary Content Areas

### 1.1 Lifecycle Folders (XX-00)

From an LC-08 perspective, the most used lifecycle folders are:

| Folder                       | Content                                                             | Typical Artifacts                                                      |
| ---------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [[XX-00-02_Safety]]          | Safety constraints and envelopes translated into crew viewpoints    | Limitations sections, abnormal/emergency envelope notes                |
| [[XX-00-12_Services]]        | Onboard services, crew roles, medical and special-assistance layers | Service concepts, crew roles matrices, medical services definitions    |
| [[XX-00-14_Ops_Std_Sustain]] | Operational standards with crew-facing sustainability and behavior  | SOP extracts, “green ops” practices, crew behavior guidelines          |
| [[XX-00-03_Requirements]]    | Crew and medical-related requirements                               | Minimum crew, training, medical capability, accessibility requirements |

LC-08 **derives** its crew documents from these lifecycle folders, authored with LC-01 (technical), LC-02 (certification), LC-03 (ops) and LC-07 (passenger/community).

### 1.2 Cross-ATA Buckets

LC-08 uses a specific subset of buckets:

| Bucket                   | Purpose for LC-08                                              | Examples                                                               |
| ------------------------ | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [[XX-10_Operations]]     | Crew procedures, checklists, task sequences                    | Flight crew procedures, cabin flows, emergency checklists (view layer) |
| [[XX-30_ANCHORS]]        | Crew-visible circularity and safety behaviors                  | Handling of circular assets, CO₂ units, H₂-specific procedures         |
| [[XX-90_Tables_Schemas]] | Canonical schemas for procedures, roles, checklists, equipment | Procedure tables, crew qualification matrices, medical equipment lists |

---

## 2. LC-08A — Flight Crew

Core content for **flight crew**:

* **Normal, abnormal and emergency procedures** expressed in crew language
* **Checklists** and procedure descriptions mapped to (but not replacing) formal QRH/FCOM layers
* Flight deck interface descriptions relevant for crew understanding (high-level, non-design detail)
* Training viewpoints: key differences of BWB H₂ Hy-E vs conventional fleets

Key references:

* [[LC-08A_Flight_Crew]]
* [[LC-03A_Flight_Operations]]
* [[Performance_Framework]] (flight crew viewpoint)
* [[ATA_22_Auto_Flight]], [[ATA_27_Flight_Controls]], [[ATA_31_Indicating_and_Recording]]

Typical document locations:

* `XX-10_Operations/` for chapter-specific flight crew procedures
* `XX-00-14_Ops_Std_Sustain/` for “green ops” crew practices (H₂, circularity, noise)
* `XX-00-02_Safety/` for safety-driven limitations and crew-relevant safety narratives

---

## 3. LC-08B — Cabin Crew

Core content for **cabin crew**:

* **Cabin procedures**: boarding, deplaning, door operations, safety demonstrations
* **Service flows**: standard service, special service concepts, turn variations for different mission types
* **Emergency roles and coordination**: evacuations, decompression, smoke/fire, medical events
* Interface to **passenger information** (LC-07) and to operational constraints (LC-03)

Key references:

* [[LC-08B_Cabin_Crew]]
* [[LC-07A_Passenger_Information_and_Journey]]
* [[ATA_25_Equipment_and_Furnishings]] (doors, galleys, seats, monuments)
* [[ATA_44_Cabin_Systems]], [[ATA_33_Lighting]]

Relevant ATA and axes:

* T-Axis:

  * [[ATA_25_Equipment_and_Furnishings]]
  * [[ATA_26_Fire_Protection]]
  * [[ATA_35_Oxygen]]
  * [[ATA_44_Cabin_Systems]]

* I-Axis links:

  * [[ATA_02_Ground_Operations_Information]] (turnaround and boarding flows)

---

## 4. LC-08C — Medical & Aeromedical

Core content for **medical and aeromedical**:

* Inventory and usage of **onboard medical equipment** (kits, AED, oxygen, stretchers, etc.)
* **Medical protocols** for in-flight medical events, coordination with ground medical support
* **Aeromedical constraints**: fitness-to-fly, special passengers, crew health limitations
* Integration with **ESG / community commitments** on health and accessibility (LC-07, LC-06)

Key references:

* [[LC-08C_Medical_and_Aeromedical]]
* [[ATA_35_Oxygen]] (oxygen provisioning for medical use)
* [[ATA_38_Water_and_Waste]] (hygiene, contamination control viewpoints)
* [[XX-00-12_Services]] (medical service layer)

Additional links:

* Company or operator-specific medical policies (external references)
* [[IAM_Overview]] / [[RBAC_Overview]] for role-based access to medical information

---

## 5. Crew Ops & Medical Flow (Conceptual)

```mermaid
flowchart LR
    Design[Design & Certification\nLC-01 / LC-02]
    Ops[Operations & Procedures\nLC-03 / XX-10]
    Crew[Flight & Cabin Crew\nLC-08A / LC-08B]
    Medical[Medical & Aeromedical\nLC-08C]
    Passenger[Passenger & Community\nLC-07]
    Feedback[Feedback & Safety Loop\nLC-05 / LC-08]

    Design --> Ops
    Ops --> Crew
    Crew --> Medical
    Crew --> Passenger
    Medical --> Feedback
    Crew --> Feedback
    Feedback --> Design
```

* **Design & Certification:** LC-01/LC-02 define envelopes, system behavior and safety requirements.
* **Operations & Procedures:** LC-03 builds operational procedures and constraints.
* **Crew:** LC-08 translates them into crew-usable materials and training content.
* **Medical & Aeromedical:** LC-08C manages health-related protocols and equipment.
* **Feedback:** Crew and medical experience feed back into design, ops and governance.

---

## 6. Key ATA Chapters for LC-08

### Flight & Cabin Crew View

| ATA                                            | System / Domain        | LC-08 Focus                                                 |
| ---------------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| [[ATA_21_Air_Conditioning_and_Pressurization]] | ECS                    | Crew-facing comfort, pressurization and air-quality aspects |
| [[ATA_22_Auto_Flight]]                         | Auto flight            | Flight guidance, automation behavior, mode awareness        |
| [[ATA_27_Flight_Controls]]                     | Flight controls        | Handling qualities viewpoint and abnormal control modes     |
| [[ATA_31_Indicating_and_Recording]]            | Indicating & recording | Displays, alerts, recordings used in crew procedures        |
| [[ATA_25_Equipment_and_Furnishings]]           | Cabin equipment        | Doors, galleys, seats, safety equipment                     |
| [[ATA_44_Cabin_Systems]]                       | Cabin systems          | IFE, PA, information systems used to communicate with pax   |

### Medical & Safety Hooks

| ATA                                   | System / Domain     | LC-08 Focus                                          |
| ------------------------------------- | ------------------- | ---------------------------------------------------- |
| [[ATA_26_Fire_Protection]]            | Fire protection     | Fire/smoke procedures, crew roles, equipment usage   |
| [[ATA_35_Oxygen]]                     | Oxygen systems      | Flight and medical oxygen for crew and passengers    |
| [[ATA_38_Water_and_Waste]]            | Water & waste       | Hygiene, contamination control, safe procedures      |
| [[ATA_45_Central_Maintenance_System]] | CMS                 | Faults affecting crew procedures and dispatchability |
| [[ATA_46_Information_Systems]]        | Information systems | Crew tools, EFB, digital manuals, training platforms |

---

## 7. AI, Digital Tools & Training

LC-08 leverages LC-04 (Data/AI) and LC-89 (Digital & AI Infra) for:

* **Digital crew tools**: EFB apps, interactive manuals, decision-support tools
* **Training tools**: simulators, VR/AR experiences, scenario-based training engines
* **Medical decision support** (where allowed): triage helpers, connectivity with ground doctors

Key references:

* [[LC-04_Data_AI_DPP_Home]]
* [[ATA_89_Digital_and_AI_Infrastructure]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[CSDB_UI_Views_and_Dashboards]]

When documenting AI-driven crew tools:

* Clearly define **scope and limitations** (advisory vs mandatory).
* Describe **fallback and manual procedures** when AI tools are unavailable.
* Respect **regulatory limits** and ensure alignment with LC-02 safety and MoCs.

---

## 8. Cross-Channel Interfaces

| Channel                              | Interface with LC-08                                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | Design decisions that affect crew workload, ergonomics and accessibility                                 |
| [[LC-02_Certification_Home]]         | Certified procedures, OSD, MEL/CDL and crew training/qualification aspects                               |
| [[LC-03_Operations_MRO_Home]]        | Day-of-ops procedures, turnarounds, MRO inputs into crew procedures                                      |
| [[LC-04_Data_AI_DPP_Home]]           | Digital crew tools, AI support, medical/ops data flows                                                   |
| [[LC-05_Org_Management_Home]]        | Governance of manuals, training policies, crew competence frameworks                                     |
| [[LC-06_Resources_Finance_Home]]     | Cost and resource implications of crew levels, training and medical capability                           |
| [[LC-07_Passengers_Community_Home]]  | Passenger and community expectations that influence crew information and behavior                        |
| [[LC-09_Agentic_Manufacturing_Home]] | Training and procedures concerning interaction with agentic / robotic systems (ground and cabin, if any) |

---

## 9. Tools & Validators for LC-08

| Tool                            | Purpose                                                               |
| ------------------------------- | --------------------------------------------------------------------- |
| [[Structure_Validator]]         | Check LC-08 documents follow OPT-IN + LC structure                    |
| [[Documentation_Validator]]     | Validate metadata, applicability tags, cross-links to ATA and LC      |
| Crew Procedure Checker (TBD)    | Check consistency of procedures and role allocations across documents |
| Medical Inventory Checker (TBD) | Validate medical equipment lists against reference templates          |

Recommended front-matter additions for LC-08 artefacts:

```yaml
applicability: [LC-08]
lc08_subaudience: LC-08B
crew_scope: [CabinCrew, Emergency]
linked_ata:
  - ATA_25
  - ATA_26
  - ATA_35
linked_tools:
  - EFB_App
  - Training_Simulator
  - Medical_Support_Line
```

---

← [[Home]] · [[LC-08A_Flight_Crew]] · [[LC-08B_Cabin_Crew]] · [[LC-08C_Medical_and_Aeromedical]]

```
```
