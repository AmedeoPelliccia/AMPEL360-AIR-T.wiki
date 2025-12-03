```markdown
**OPT-IN Axis:** O — Organization
**ATA Chapter:** 01
**Title:** Operations Information
**Applicability:** Q100 BWB H₂-Hy-E Aircraft
**LC Channels:** [[LC-03_Operations_MRO_Home]] · [[LC-05_Org_Management_Home]] · [[LC-08_Crew_Medical_Home]]
```
---

## 1. Purpose

ATA 01 provides **operational information** required for flight planning, dispatch, and day-to-day aircraft operations. It serves as the primary reference for:

* Flight crew operational data
* Dispatch requirements and limitations
* Weight and balance fundamentals
* Performance planning references
* Operational policies and standards

---

## 2. Scope

This chapter covers information needed by:

| Audience           | Use                                        |
| ------------------ | ------------------------------------------ |
| Flight Crew        | Pre-flight planning, dispatch, limitations |
| Dispatch           | Release authorization, MEL/CDL application |
| Operations Control | Fleet management, route planning           |
| Training           | Crew familiarization, type rating          |

**Excludes:** Detailed maintenance procedures (see [[ATA_05_Time_Limits_Maintenance_Checks]]), system descriptions (see T-Axis chapters).

---

## 3. Q100 Operations Overview

### 3.1 Aircraft Identity

| Parameter     | Value                       |
| ------------- | --------------------------- |
| Model         | Q100 (Quantum 100)          |
| Configuration | Blended Wing Body (BWB)     |
| Propulsion    | H₂ Fuel Cells + DEP (16 MW) |
| Capacity      | 100 passengers              |
| Range         | 3,500 km                    |
| Cruise Speed  | Mach 0.78                   |

### 3.2 Operational Envelope

| Limit                       | Value     |
| --------------------------- | --------- |
| Max Operating Altitude      | FL410     |
| Max Operating Speed (VMO)   | 340 KIAS  |
| Max Operating Mach (MMO)    | 0.82      |
| Max Takeoff Weight (MTOW)   | 65,000 kg |
| Max Landing Weight (MLW)    | 58,000 kg |
| Max Zero Fuel Weight (MZFW) | 52,000 kg |

### 3.3 Propulsion Specifics

| Parameter         | Value              |
| ----------------- | ------------------ |
| LH₂ Capacity      | 3,000 kg           |
| Fuel Cell Power   | 20 MW (PEM)        |
| Battery Capacity  | 5 MWh (Li-ion)     |
| SAF Reserve       | 500 L (backup)     |
| DEP Configuration | 4× 4MW ducted fans |

---

## 4. Chapter Structure (OPT-IN)

```text
ATA_01_OPERATIONS_INFORMATION/
├── 01-00_GENERAL/
│   ├── 01-00-01_Overview/
│   ├── 01-00-02_Safety/
│   ├── 01-00-03_Requirements/
│   ├── 01-00-04_Design/
│   ├── 01-00-05_Interfaces/
│   ├── 01-00-06_Engineering/
│   ├── 01-00-07_V_AND_V/
│   ├── 01-00-08_Prototyping/
│   ├── 01-00-09_Production_Planning/
│   ├── 01-00-10_Certification/
│   ├── 01-00-11_EIS_Versions_Tags/
│   ├── 01-00-12_Services/
│   ├── 01-00-13_Subsystems_Components/
│   └── 01-00-14_Ops_Std_Sustain/
├── 01-10_Operations/
│   ├── 01-10-01_Dispatch_Requirements/
│   ├── 01-10-02_Flight_Planning_Data/
│   ├── 01-10-03_Weight_Balance_Basics/
│   └── 01-10-04_Route_Limitations/
├── 01-20_Subsystems/
│   └── README.md      # N/A for ATA 01 (placeholder only)
├── 01-30_ANCHORS/
│   ├── 01-30-01_Emissions_Profile/
│   └── 01-30-02_Sustainability_Ops/
├── 01-40_Software/
│   ├── 01-40-01_EFB_Applications/
│   └── 01-40-02_Dispatch_Tools/
├── 01-50_Structures/
│   └── README.md      # N/A for ATA 01
├── 01-60_Storages/
│   └── README.md      # N/A for ATA 01
├── 01-70_Propulsion/
│   └── README.md      # N/A for ATA 01
├── 01-80_Energy/
│   └── README.md      # N/A for ATA 01
└── 01-90_Tables_Schemas/
    ├── 01-90-01_Performance_Tables/
    ├── 01-90-02_Limitation_Summary/
    └── 01-90-03_Abbreviations/
```

---

## 5. Key Content Areas

### 5.1 Dispatch Requirements (01-10-01)

| Category    | Content                              |
| ----------- | ------------------------------------ |
| MEL         | Minimum Equipment List applicability |
| CDL         | Configuration Deviation List         |
| ETOPS       | Extended operations (if applicable)  |
| Special Ops | CAT II/III, RVSM, PBN                |

### 5.2 Flight Planning Data (01-10-02)

| Data Type          | Reference                       |
| ------------------ | ------------------------------- |
| Fuel consumption   | LH₂ burn rates by phase         |
| Performance        | Takeoff, climb, cruise, descent |
| Alternate planning | Reserve requirements            |
| Weather limits     | Crosswind, contaminated runway  |

### 5.3 Weight & Balance Basics (01-10-03)

| Parameter   | Typical Value  |
| ----------- | -------------- |
| OEW         | 35,000 kg      |
| Max Payload | 17,000 kg      |
| CG Range    | 18% – 38% MAC  |
| Fuel Arm    | Station 42.5 m |

→ Detailed W&B procedures in [[ATA_08_Leveling_and_Weighing]]

### 5.4 Hydrogen Operations (Q100-Specific)

| Topic                | Content                          |
| -------------------- | -------------------------------- |
| LH₂ fuel state       | Temperature, pressure monitoring |
| Boil-off management  | Venting procedures, limits       |
| Refuel coordination  | Ground interface requirements    |
| Emergency procedures | H₂ leak response                 |

→ Detailed H₂ systems in [[ATA_28_Fuel_and_Hydrogen_Systems]]
→ Infrastructure in [[ATA_86_Hydrogen_Infrastructure]]

---

## 6. Operational Limitations Summary

### 6.1 Speed Limits

| Limit            | Value    | Condition   |
| ---------------- | -------- | ----------- |
| VMO              | 340 KIAS | Below FL280 |
| MMO              | 0.82     | Above FL280 |
| VFE (Flaps 1)    | 230 KIAS | —           |
| VFE (Flaps Full) | 180 KIAS | —           |
| VLO (Gear)       | 250 KIAS | Extension   |
| VLE (Gear)       | 280 KIAS | Extended    |

### 6.2 Weight Limits

| Limit    | Value     |
| -------- | --------- |
| MTOW     | 65,000 kg |
| MLW      | 58,000 kg |
| MZFW     | 52,000 kg |
| Max Ramp | 65,200 kg |

### 6.3 Environmental Limits

| Condition                | Limit    |
| ------------------------ | -------- |
| Max Crosswind (T/O, Ldg) | 35 kt    |
| Max Tailwind             | 15 kt    |
| Min Temp (Ground Ops)    | -40°C    |
| Max Temp (Ground Ops)    | +55°C    |
| Max Altitude (T/O)       | 9,000 ft |

---

## 7. Publications Structure

| Document   | Content              | Update Cycle  |
| ---------- | -------------------- | ------------- |
| AFM Ch.1   | Limitations          | Per amendment |
| AFM Ch.2   | Normal procedures    | Per amendment |
| FCOM Vol.1 | Systems description  | Quarterly     |
| FCOM Vol.2 | Operating procedures | Quarterly     |
| QRH        | Quick reference      | Per revision  |
| MEL/CDL    | Dispatch deviations  | Per revision  |

---

## 8. Interfaces

### 8.1 Related ATA Chapters

| ATA                                       | Interface                     |
| ----------------------------------------- | ----------------------------- |
| [[ATA_00_General]]                        | Document structure, standards |
| [[ATA_04_Airworthiness_Limitations]]      | ALI, CMRs                     |
| [[ATA_05_Time_Limits_Maintenance_Checks]] | Scheduled maintenance         |
| [[ATA_08_Leveling_and_Weighing]]          | Weight & balance              |
| [[ATA_28_Fuel_and_Hydrogen_Systems]]      | Fuel planning, H₂ ops         |

### 8.2 Infrastructure Interfaces

| ATA                                      | Interface       |
| ---------------------------------------- | --------------- |
| [[ATA_02_Ground_Operations_Information]] | Ground handling |
| [[ATA_86_Hydrogen_Infrastructure]]       | LH₂ refueling   |

---

## 9. Certification Basis

| Requirement | Reference                          |
| ----------- | ---------------------------------- |
| EASA        | CS-25.1581 (Operating limitations) |
| FAA         | 14 CFR 25.1581                     |
| OSD         | Operational Suitability Data       |

→ [[LC-02_Certification_Home]] for compliance details

---

## 10. EFB Applications (01-40)

| Application            | Function          | DAL |
| ---------------------- | ----------------- | --- |
| Performance Calculator | T/O, landing data | C   |
| Weight & Balance       | Loading, CG       | C   |
| Flight Planning        | Route, fuel       | D   |
| Electronic Charts      | Navigation        | D   |
| MEL Reference          | Dispatch guidance | E   |

---

## 11. ANCHORS Integration (01-30)

### 11.1 Emissions Profile

| Phase      | CO₂ Equivalent            |
| ---------- | ------------------------- |
| Ground ops | Near-zero (electric taxi) |
| Flight     | Zero (H₂ → H₂O)           |
| Lifecycle  | Per DPP metrics           |

### 11.2 Sustainability Operations

* Green dispatch optimization
* Noise-preferred procedures
* Continuous descent approach
* Single-engine taxi

→ [[XX-30_ANCHORS]] for ANCHORS framework

---

## 12. Quick Reference

| Item          | Value                      |
| ------------- | -------------------------- |
| ATA Chapter   | 01                         |
| OPT-IN Axis   | O — Organization           |
| Primary LC    | LC-03, LC-05, LC-08        |
| Key Buckets   | 01-10, 01-40, 01-90        |
| Certification | CS-25.1581, 14 CFR 25.1581 |

---

## 13. Related Pages

### OPT-IN Framework

* [[OPT-IN_Framework]]
* [[O-Organization_Axis]]
* [[Lifecycle_Folders]]
* [[Cross-ATA_Buckets]]

### Adjacent ATA Chapters

* [[ATA_00_General]]
* [[ATA_02_Ground_Operations_Information]]
* [[ATA_04_Airworthiness_Limitations]]
* [[ATA_05_Time_Limits_Maintenance_Checks]]

### LC Channels

* [[LC-03_Operations_MRO_Home]]
* [[LC-05_Org_Management_Home]]
* [[LC-08_Crew_Medical_Home]]

---

← [[Home]] · [[ATA_Chapter_Guide]] · [[O-Organization_Axis]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
This document is part of the AMPEL360-BWB-H2-Hy-E structured documentation system.
All content complies with the OPT-IN axes (O–P–T–I–N), ATA/iSpec hierarchy, and the mandatory XX-00 lifecycle skeleton.
