# LC-08A_Flight_Crew

```yaml
title: LC-08A — Flight Crew
applicability: [LC-08]
lc08_subaudience: LC-08A
audience_type: flight_crew_operations
linked_axes: [O, P, T, I, N]
linked_ata:
  - ATA_00_General
  - ATA_01_Operations_Information
  - ATA_02_Ground_Operations_Information
  - ATA_21_Air_Conditioning_and_Pressurization
  - ATA_22_Auto_Flight
  - ATA_23_Communications
  - ATA_24_Electrical_Power
  - ATA_27_Flight_Controls
  - ATA_28_Fuel_and_Hydrogen_Systems
  - ATA_31_Indicating_and_Recording
  - ATA_34_Navigation
  - ATA_42_Integrated_Modular_Avionics
  - ATA_46_Information_Systems
linked_lc_channels:
  [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
confidentiality: INTERNAL_OPERATIONS
status: Active
```

---

# 1. Purpose

LC-08A defines the **operational environment for AMPEL360 flight crew**, covering:

* flight crew procedures (normal/abnormal/emergency)
* checklists and flows
* QRH-derived content (non-regulatory text layer)
* cockpit interfaces, alerts, messaging
* hydrogen-electric propulsion specifics
* blended-wing-body (BWB) flight characteristics
* AI assistance, automation boundaries and crew authority

It acts as the **operational reference** for crew-facing material that is not itself a regulatory OM-A/B document but is traceable to them.

---

# 2. Mission & Scope

## 2.1 Mission

To provide flight crews with **clear, consistent and certifiable operational guidance** enabling safe and efficient operation of the AMPEL360 BWB H₂ Hy-E aircraft.

This includes:

* standard operating procedures (SOPs)
* crew task allocation
* FMA/FMS/AP/FD behaviour
* hydrogen system management
* emergency response principles
* automation monitoring and intervention strategies

## 2.2 In Scope

* Non-reg text layer of procedures (QRH-derived)
* Normal/Abnormal/Emergency procedures
* Checklist philosophy and design
* Crew-interface schemas (alerts, messages, callouts)
* Crew resource management (CRM) integration points
* Automation interaction guidelines
* Hydrogen system crew handling (ATA 28)
* Energy management philosophy

## 2.2 Out of Scope

* Regulatory OM-A/OM-B/QRH text → airline responsibility
* Certification test procedures → LC-02B
* Engineering descriptions → LC-01
* Ground operations (see LC-03B)
* Cabin procedures (see LC-08B)

---

# 3. Flight Crew Operating Environment

## 3.1 BWB Flight Characteristics

The BWB configuration affects:

* rotation attitudes
* low-speed envelope protection
* yaw and roll coupling
* control law augmentation (ATA 27 → LC-01C)

Crew documentation must provide:

* recommended techniques
* envelope awareness cues
* visual/kinematic references for non-traditional airframe geometry

---

## 3.2 Hydrogen-Electric Propulsion Considerations

Key crew-relevant items:

* start-up/shutdown flows
* hydrogen isolation & purge logic
* electrical power distribution modes
* degraded propulsion modes
* abnormal conditions (leaks, over-temp, pressure deviations)
* ground H₂ safety integration (LC-03B / ATA 86)

---

## 3.3 Automation & AI Assistance

Automation stack includes:

* autoflight (ATA 22)
* flight control laws (ATA 27)
* predictive energy management
* AI advisory agents (non-authoritative)

Crew-facing guidance describes:

* when AI may propose decisions
* when crew must override
* standard callouts for AI-generated advisories

---

# 4. Crew Procedures & Checklists

## 4.1 Normal Procedures

Cover all phases:

* Pre-flight
* Power-up & H₂ system priming
* Taxi
* Takeoff & climb
* Cruise energy management
* Descent, approach and landing
* Taxi-in and shutdown

Checklists are to be:

* **short, action-oriented and memory-compatible**
* designed under the **“challenge–response”** philosophy unless otherwise justified
* cross-referenced to aircraft system behaviour

---

## 4.2 Abnormal Procedures

Examples:

* Degraded energy cell performance
* Single-propulsor degradation
* H₂ leak indication
* ECS abnormal modes
* Pressurisation/ventilation issues
* Air data/IRS anomalies
* Avionics or display partial failures

Procedures follow:

* diagnosis → containment → stabilisation → recovery
* clear flight deck task allocation

---

## 4.3 Emergency Procedures

High-priority, memory-based items include:

* H₂ leak with ignition risk
* Rapid depressurisation
* Flight control law reversion
* Electrical emergency mode
* Fire/smoke indications (flight deck, bay, cell)

Emergency checklists exist in:

```
LC-08A/Procedures/Emergency/
```

---

## 4.4 Checklist Architecture (XX-00 Skeleton)

Checklists stored under:

```
XX-00-12_Services/
   ├── Normal/
   ├── Abnormal/
   ├── Emergency/
```

Each checklist includes:

* Trigger condition
* Crew task allocation
* Required callouts
* Systems affected
* UTCS code for traceability
* Cross-references (QRH → LC-08A → ATA chapters)

---

# 5. Crew Interfaces, Alerts & Messaging

Documentation defines:

* **alert categories** (warning, caution, advisory, memo)
* **flight deck messages** (syntax, colour, hierarchy)
* **standard callouts**
* **energy cell notifications**
* **automation mode annunciations (FMA)**

All interface definitions must align with:

* LC-01D (software & avionics)
* LC-01C (autoflight/control laws)
* LC-04A/B (data and AI integration)

---

# 6. Crew Resource Management (CRM)

CRM guidelines tailored to:

* non-traditional BWB crew field of view
* energy-based decision-making
* multi-system monitoring under hydrogen propulsion
* delegation to AI advisors with maintained human authority
* degraded operations requiring high crew coordination

---

# 7. Data, DPP & Traceability

Flight crew documentation incorporates:

* UTCS identifiers for each procedure
* DPP entries for crew-relevant systems
* traceable links to performance, requirements, and MoCs

Crew-facing dashboards replicate traceable:

* hydrogen usage
* propulsion performance
* noise impact (LC-07B)
* circularity metrics (ATA 85)

---

# 8. Cross-Channel Interfaces

| Channel        | Interaction                                           |
| -------------- | ----------------------------------------------------- |
| **LC-01**      | Provides behaviour of systems, airframe & propulsion  |
| **LC-02**      | Ensures procedures align with safety evidence & MoCs  |
| **LC-03A**     | Flight operations, dispatch integration               |
| **LC-03B**     | Ground H₂, turnaround, ramp procedures                |
| **LC-04A/B/C** | Data, AI, DPP links + AI advisory stack               |
| **LC-05**      | Governance and policy validation                      |
| **LC-06**      | Operational cost implications                         |
| **LC-07**      | Passenger & community communication alignment         |
| **LC-08B/C**   | Cabin crew + medical interfaces                       |
| **LC-09**      | Agentic systems, automated dispatch or control inputs |

---

# 9. Artefacts

Located in `LC-08A/`:

* **Normal_Procedures.md**
* **Abnormal_Procedures.md**
* **Emergency_Procedures.md**
* **Checklist_Index.md**
* **Crew_Interface_Definitions.md**
* **Automation_Interaction_Guide.md**
* **H2_Propulsion_Crew_Guide.md**
* **UTCS_Traceability_Map.json**

---

# 10. Related Pages

* [[LC-08_Crew_Medical_Home]]
* [[LC-08B_Cabin_Crew]]
* [[LC-08C_Medical_and_Aeromedical]]
* [[LC-03A_Flight_Operations]]
* [[LC-03B_Ground_and_Turnaround_Operations]]
* [[ATA_28_Fuel_and_Hydrogen_Systems]]
* [[ATA_42_Integrated_Modular_Avionics]]
* [[UTCS_Overview]]

---

AMPEL360 Q100 — OPT-IN Framework Documentation
All content aligns with OPT-IN axes (O–P–T–I–N), ATA/iSpec hierarchy, and the mandatory XX-00 lifecycle skeleton.
Traceable, certifiable operational knowledge for hydrogen-electric BWB aviation.

