# LC-08B_Cabin_Crew

```yaml
title: LC-08B — Cabin Crew
applicability: [LC-08]
lc08_subaudience: LC-08B
audience_type: cabin_operations
linked_axes: [O, P, T, I, N]
linked_ata:
  - ATA_00_General
  - ATA_25_Equipment_and_Furnishings
  - ATA_26_Fire_Protection
  - ATA_28_Fuel_and_Hydrogen_Systems
  - ATA_30_Ice_and_Rain_Protection
  - ATA_33_Lighting
  - ATA_35_Oxygen
  - ATA_38_Water_and_Waste
  - ATA_44_Cabin_Systems
  - ATA_46_Information_Systems
linked_lc_channels:
  [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08]
confidentiality: INTERNAL_OPERATIONS
status: Active
```

---

# 1. Purpose

LC-08B defines the **complete operational environment for AMPEL360 cabin crew**, covering:

* cabin procedures and passenger interactions
* safety demonstrations and compliance duties
* normal/emergency cabin flows
* service procedures in a BWB cabin layout
* hydrogen-related passenger safety messaging
* integration with AI tools, digital twins and UX dashboards
* cabin system monitoring and reporting

It provides a **standard, certifiable, airline-neutral operational framework** for cabin crew tasks.

---

# 2. Mission & Scope

## 2.1 Mission

To ensure cabin crew can operate the AMPEL360 BWB H₂ Hy-E aircraft **safely, efficiently and consistently**, while delivering a **high-quality passenger experience**, and maintaining full compliance with safety, environmental, and operational standards.

## 2.2 In Scope

* Pre-flight cabin checks
* Passenger boarding flows
* Safety demonstrations (including hydrogen-specific messaging)
* Cabin security, stowage, and compliance monitoring
* Service flows, catering ergonomics, waste handling
* Abnormal and emergency cabin procedures
* Passenger management, communication and briefings
* Coordination with flight deck and ground crew
* Integration with digital cabin systems and UTCS-traceable logs

## 2.3 Out of Scope

* Flight deck procedures → LC-08A
* Medical/aeromedical protocols → LC-08C
* Dispatch and turnaround ops → LC-03A/B
* Maintenance actions → LC-03C
* Engineering detail of cabin systems → LC-01B

---

# 3. Cabin Crew Operating Environment

## 3.1 BWB Cabin Layout Implications

The blended-wing-body architecture introduces:

* wider cabin zones requiring new movement/flow patterns
* non-linear aisle layouts
* variable window positions impacting safety briefing points
* distributed emergency exits replaced by *zone-specific egress doors*
* wider galley locations and optimised stowage geometry

Crew documentation explains:

* traffic flow strategies
* efficient distribution across zones
* communication rules for distributed cabin teams

---

## 3.2 Hydrogen-Electric Aircraft Cabin Considerations

Passengers require clear, calm communication about:

* hydrogen system safety
* fuel cell operations and ventilation logic
* what crew monitor during flight
* what cabin changes passengers may notice (noise, airflow, lights)

Crew materials include **approved messaging templates**.

---

# 4. Normal Procedures

## 4.1 Pre-Flight & Boarding

Includes:

* cabin readiness checks (ATA 25, 44, 38)
* emergency equipment verification (ATA 26, 35)
* galley safety checks & inventory
* seat, belt, stowage and overhead bin checks
* boarding announcements and hydrogen briefing inserts

## 4.2 Taxi, Takeoff & Climb

* cabin secure procedures
* cross-check flows for distributed cabin zones
* compliance scanning (seat belts, PEDs, stowage)
* noise and vibration cues unique to BWB

## 4.3 Cruise Operations

* service flows optimised for wide-aspect cabin
* cabin surveillance
* monitoring of:

  * ECS behaviour (ATA 21)
  * smoke/odour reports (ATA 26)
  * passenger wellbeing
* use of digital cabin dashboards

## 4.4 Descent, Approach & Landing

* cabin preparation and communications
* galley, trolleys & stowage securement
* landing briefings depending on airport noise procedures (LC-07B)

## 4.5 Taxi-in & Turnaround Bridge

* deboarding procedures
* cabin checks
* waste and recycling workflows
* reporting abnormalities to MRO (LC-03C)

---

# 5. Abnormal Procedures

Examples:

* cabin smoke or odour
* ECS malfunction affecting cabin comfort
* H₂-related passenger concerns
* disruptive passenger
* pressurisation irregularities

Each abnormal checklist includes:

* triggers
* immediate crew response
* internal communications
* escalation escalation paths
* cross-references to flight deck procedures

---

# 6. Emergency Procedures

High-priority emergency roles include:

* rapid decompression actions
* evacuation coordination (BWB distributed exit logic)
* fire/smoke response (ATA 26)
* incapacitated crew response
* ditching (if applicable)

Emergency checklists stored in:

```
LC-08B/Procedures/Emergency/
```

---

# 7. Service & Experience Flows

## 7.1 Service Philosophy for BWB Cabin

* decentralised service zones
* autonomous/robotic trolley assistance (LC-09 integration)
* circularity-compliant waste handling (ATA 85)
* accessibility-first cabin zoning
* energy-aware service timing (supporting LC-03A trajectory optimisation)

## 7.2 Passenger Experience Touchpoints

Crew instructions define:

* key communication anchors
* turbulence management
* rest periods
* personalised assistance via AI-enabled cabin systems

---

# 8. Digital Tools, Dashboards & DPP

Cabin crew interact with:

* **AI cabin assistant** (advisory)
* **UTCS-logged events** (e.g., seat issues, smoke alarms)
* **Cabin System Status Dashboard** (ATA 44, ATA 46)
* **Passenger experience digital forms**

All interactions must be:

* traceable
* privacy-compliant
* aligned with LC-04C AI/DPP governance

---

# 9. CRM & Coordination

Crew communication covers:

* inter-zone coordination
* coordinated responses to abnormalities
* joint decision-making with flight deck
* liaison with ground teams (LC-03B)
* crowd management under stress

---

# 10. Cross-Channel Interfaces

| Channel    | Interaction                                      |
| ---------- | ------------------------------------------------ |
| **LC-08A** | Coordination with flight deck, cross-check flows |
| **LC-08C** | Medical event handling, aeromedical support      |
| **LC-03A** | Flight operations announcements                  |
| **LC-03B** | Ground ops + H₂ safety integration               |
| **LC-03C** | MRO reporting of cabin defects                   |
| **LC-07A** | Passenger communications                         |
| **LC-07C** | Sustainability messaging                         |
| **LC-04**  | Digital/DPP/AI tools for cabin crew              |
| **LC-05**  | Governance, policies, duty/rest frameworks       |

---

# 11. Artefacts

Stored under `LC-08B/`:

* **Normal_Cabin_Procedures.md**
* **Abnormal_Cabin_Procedures.md**
* **Emergency_Cabin_Procedures.md**
* **Safety_Demonstration_Script.md**
* **Service_Flow_Designs.md**
* **Cabin_Zoning_Diagrams/**
* **UTCS_Cabin_Traceability_Map.json**

---

# 12. Related Pages

* [[LC-08_Crew_Medical_Home]]
* [[LC-08A_Flight_Crew]]
* [[LC-08C_Medical_and_Aeromedical]]
* [[ATA_44_Cabin_Systems]]
* [[ATA_26_Fire_Protection]]
* [[LC-03B_Ground_and_Turnaround_Operations]]
* [[UTCS_Overview]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
All content aligns with LC/OPT-IN structure, ATA/iSpec hierarchy, lifecycle skeleton XX-00, GenCCC evidence mapping and UTCS traceability.

