```yaml
**Applicability:** LC-01 — Design & Systems Engineering
**Audience:** Flight Controls, Auto-Flight, Flight-Dynamics, Handling-Qualities, FCS Software, Safety & Certification Teams
**Related Axes:** T-Technology, O-Organization, N-Neural Networks
**Key ATA:** ATA_22 | ATA_27 | ATA_76 | ATA_95
```
---

## 0. Purpose

LC-01C provides the **engineering environment** for all artefacts related to **Flight Controls (FCS), Auto-Flight, Control Laws, Actuation, Fly-By-Wire, Augmentation, and Stability/Handling** for the AMPEL360 BWB Q100.

It consolidates design, requirements, architectures, V&V, safety, and certification evidence across the **XX-00 lifecycle skeleton** and the **cross-ATA buckets**.

---

## 1. Scope

### 1.1 In Scope

* Primary flight controls (elevons, flaps, spoilers integration for BWB)
* Secondary flight controls (high-lift, speedbrakes)
* Fly-By-Wire architecture and FCC logic
* Control laws (normal, direct, protected, degraded)
* Auto-Flight (AP, FD, FMS couplings, envelope protections)
* Actuation (hydraulic, electro-hydrostatic, electro-mechanical)
* FCS-ECS-Propulsion cross-feed (ATA 27 × 21 × 70)
* Handling qualities & flight dynamics
* Stability augmentation + gust alleviation
* Neural Network advisory modules (ATA 95)
* DO-178C, DO-254, ARP4754A full lifecycle integration

### 1.2 Out of Scope

* Propulsion control systems (ATA 76 separate domain)
* Avionics integration (ATA 23 / 34)
* Structural aeroelasticity not related to control (ATA 57)

---

## 2. Navigation & Structure

### 2.1 Primary Engineering Structure (Lifecycle Skeleton)

All content lives in:

```text
ATA_27-FLIGHT_CONTROLS/
└── 27-00_GENERAL/
    ├── 27-00-01_Overview
    ├── 27-00-02_Safety
    ├── 27-00-03_Requirements
    ├── 27-00-04_Design
    ├── 27-00-05_Interfaces
    ├── 27-00-06_Engineering
    ├── 27-00-07_V_AND_V
    ├── 27-00-08_Prototyping
    ├── 27-00-09_Production_Planning
    ├── 27-00-10_Certification
    ├── 27-00-11_EIS_Versions_Tags
    ├── 27-00-12_Services
    ├── 27-00-13_Subsystems_Components
    └── 27-00-14_Ops_Std_Sustain
```

Auto-Flight (ATA 22) mirrors the same 14-folder skeleton.

---

## 3. Engineering Domains (LC-01C Sub-Areas)

### 3.1 Flight Control Surfaces & Kinematics (ATA 27)

* BWB elevon-dominant architecture
* Multi-segment high-lift surfaces
* Control-effectiveness matrices per flight phase
* Redundancy and load-shedding logic
* Aeroelastic-to-actuation coupling rules

### 3.2 Actuation & Power (ATA 27 × 29 × 24)

* EHA/EMA/EHA-hybrid actuation
* Hydraulic vs electric priority rules
* Fault-tolerant Distribution Architecture
* Power margin and peak load analysis

### 3.3 Fly-By-Wire Architecture (FCS Core)

* Triple-redundant FCC topology
* Command/monitor logic
* Transition to Direct Law & degraded modes
* Latency budgets & determinism envelopes
* Failure detection & recovery patterns

### 3.4 Control Laws & Flight Dynamics

* Normal Law (outer/inner loops)
* Protections: α-protect, β-limit, pitch/roll rate limiters
* Gust Load Alleviation (GLA)
* Structural mode suppression
* Mission-phase-dependent gain scheduling

### 3.5 Auto-Flight System (ATA 22)

* Autopilot (AP) levels 1-4
* Flight Director (FD) logic
* Coupling with FMS (trajectory + VNAV/LNAV)
* Auto-throttle/Auto-Power (ATA 76 interface)
* Takeoff/Approach/Go-around modes

### 3.6 Neural Network Assisted Modules (ATA 95)

* NN-based envelope advisory
* Predictive gust estimator
* Fault classification for actuation + sensors
* Verification via NN Safety Bucket (95-20-xx)
* Model cards, data lineage, DAL-mapping

---

## 4. Safety, Certification & Standards

### 4.1 Safety (LC-02 Interlock)

* FMEA/FHA/FTI integration via 27-00-02
* Common-cause analysis (CCA) for FCS channels
* DAL A/B for FCC software
* Hazard categories linked to OSD & MEL/CDL

### 4.2 Certification (ATA 27/22 × LC-02)

Key standards:

* CS-25 Subpart C/J
* DO-178C (software)
* DO-254 (hardware)
* DO-160 (environmental)
* ARP4754A (systems engineering)
* ARP4761 (safety)

### 4.3 Evidence Integration

* Requirements trace matrix (RTM: 27-00-03 → 27-00-07 → 27-00-10)
* Model-based evidence (Simulink, FMU, OpenVSP, CFD coupling)
* Neural network evidence (model cards, FAIRness profiles)

---

## 5. Modelling, Simulation & Digital Twin

### 5.1 Control Law Development Stack

* Non-linear 6DOF BWB model
* Aero-propulsion-control co-simulation
* Sensor/actuator dynamics + latency modelling
* FCS/FMS integrated Sim-in-the-Loop

### 5.2 V&V Environments

* SIL (Software-in-the-Loop)
* HIL (Hardware-in-the-Loop)
* PIL (Processor-in-the-Loop)
* Iron Bird for actuation domains
* Digital twin with real-time parameter updates

### 5.3 NN Integration Testbeds

* Adversarial robustness testing
* Sensor drift simulation
* Extreme turbulence model dataset (synthetic)
* NN fallback & comparator logic (deterministic envelope)

---

## 6. Cross-ATA Interfaces

### Core Interfaces

| ATA        | Interface                                                            |
| ---------- | -------------------------------------------------------------------- |
| **ATA 21** | Cabin pressure control laws impact on flight dynamics (BWB coupling) |
| **ATA 24** | Electrical supply to EHAs and FCCs                                   |
| **ATA 29** | Hydraulics distribution and redundancy                               |
| **ATA 70** | Propulsive control for auto-power integration                        |
| **ATA 76** | Engine control laws + AP/FM couplings                                |
| **ATA 95** | NN modules, AI envelopes, DPP lineage                                |
| **ATA 98** | Traceability and audit evidence                                      |

---

## 7. Expected Artefacts (LC-01C Deliverables)

### Mandatory

* 27-00-03 Requirements set
* Control law specification
* Flight dynamics model documentation
* Actuation architecture diagrams
* Safety analysis (FHA, FMEA, FTA, CCA)
* V&V test reports (SIL/HIL/PIL)
* Certification evidence bundles

### Optional / Advanced

* NN advisory model cards & lineage
* Digital twin auto-calibration models
* Aeroelastic-FCS co-simulation data
* Handling qualities pilot feedback logs

---

## 8. Tools & Repositories

* MATLAB/Simulink + Stateflow
* Modelica, FMI/FMU exporter
* Python (NumPy, JAX, CFD loaders)
* GitHub CI (model checks, validator suite)
* NN validators (ATA 95-40)
* MBSE (SysML v2)

---

## 9. Related Pages

* [[LC-01_Design_Engineering_Home]]
* [[ATA_27_Flight_Controls]]
* [[ATA_22_Auto_Flight]]
* [[Control_Laws_Framework]]
* [[Handling_Qualities_Standards]]
* [[NN_Flight_Envelope_Advisor_95-20-27]]
* [[Certification_Standards_DO-178C_DO-254_CS-25]]

---

**End of LC-01C_Flight_Controls_and_Auto_Flight**
