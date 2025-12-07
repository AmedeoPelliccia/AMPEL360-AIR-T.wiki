Below is the **full wiki page for LC-05A_Program_and_Portfolio_Management**, written in **clean, structured English**, fully aligned with your OPT-IN architecture, LC hierarchy, IDLE mapping, and AMPEL360 conventions.

The formatting matches the style of LC-01A/LC-02A/LC-03A, with a **YAML header**, **structured sections**, **tables**, **cross-links**, and **explicit LC↔IDLE alignment**.

---

# LC-05A_Program_and_Portfolio_Management

```yaml
title: LC-05A — Program & Portfolio Management
applicability: [LC-05]
lc05_subaudience: LC-05A
audience_type: program_portfolio_management
linked_axes: [O, P]
linked_ata:
  - ATA_00_General
  - ATA_01_Operations_Information
  - ATA_04_Airworthiness_Limitations
  - ATA_05_Time_Limits_Maintenance_Checks
linked_lc_channels: [LC-01, LC-02, LC-03, LC-04, LC-05, LC-06, LC-07, LC-08, LC-09]
confidentiality: INTERNAL_PROGRAM
status: Active
```

---

# LC-05A — Program & Portfolio Management

**Subchannel of LC-05 — Organization & Management**
**Scope:** Roadmaps, milestones, portfolio selection, prioritization, value realization, and scope governance across the AMPEL360 Q100 lifecycle.

LC-05A provides the **authoritative structure** for how AMPEL360 defines, governs, updates, and executes:

* program roadmaps (Q80/Q100/Q120 variants),
* portfolio composition and prioritization,
* scope management and change control,
* value and risk assessment,
* strategic alignment with corporate, sustainability, and regulatory goals.

It ensures that **design (LC-01), certification (LC-02), operations (LC-03), and AI/data governance (LC-04)** are all driven by a **coherent strategic framework**.

---

# 1. Mission & Scope

## 1.1 Mission

LC-05A ensures AMPEL360 is **executed as a coherent, controlled, strategically aligned program**, anchored in:

* validated roadmaps,
* balanced and optimized portfolios,
* transparent decision structures,
* traceable value and risk metrics,
* stable but adaptable scope baselines.

The goal is to deliver **safe, certifiable, economically viable, and sustainable hydrogen-electric BWB aircraft** with full digital traceability.

## 1.2 In / Out of Scope

### In scope (LC-05A)

* Program roadmap definition (macro phases, milestones, decision gates).
* Portfolio management (projects, subprograms, variants, enabling technologies).
* Scope management and configuration boundaries.
* Resource alignment (at high level; detailed budgets under LC-06).
* Value realization tracking (economic, sustainability, operational).
* Program risk management (strategic and cross-domain risks).
* Governance with LC-05B and LC-05C.

### Out of scope (but tightly linked)

* Detailed engineering planning → LC-01.
* Certification planning and commentary → LC-02.
* Operational planning (fleet, ground ops) → LC-03.
* Data/AI roadmaps → LC-04.
* Finance models → LC-06.

---

# 2. Role in the OPT-IN Framework

## 2.1 Axes

* **O-axis (Organization)** — governance, decisions, roles, boards.
* **P-axis (Program)** — top-level definition of variants, baselines, milestones.

LC-05A is the **strategic control layer** on top of design, certification, and operations domains.

## 2.2 ATA Elements

LC-05A interacts indirectly with ATA chapters that define operational limits, time limits, and general information:

* **ATA_00_General** — authoritative definitions and program-level metadata.
* **ATA_01_Operations_Information** — alignment of program milestones with ops needs.
* **ATA_04 / ATA_05** — airworthiness limits and time-based maintenance considerations impacting program choices.

---

# 3. Program Roadmaps

## 3.1 Roadmap Structure

Roadmaps in AMPEL360 follow a **tiered hierarchy**:

* **Level 1 — AMPEL360 Master Roadmap**
  Q100 baseline, Q80/Q120 derivatives, hydrogen infrastructure, AI & DPP integration.

* **Level 2 — LC-specific Roadmaps**
  LC-01 engineering sequencing, LC-02 certification phasing, LC-03 operational readiness, LC-04 AI/data readiness.

* **Level 3 — Workstream Roadmaps**
  Detailed sets of tasks integrated with PLM/scheduling tools.

## 3.2 Roadmap Phases (Example for Q100)

| Phase                | Description                       | Key Outputs              |
| -------------------- | --------------------------------- | ------------------------ |
| P0 — Concept         | BWB concept, sizing, trades       | LC-11 research artefacts |
| P1 — Prelim Design   | Architecture freeze               | PDR package              |
| P2 — Detailed Design | Final design                      | CDR package              |
| P3 — Testing & V&V   | GVT, static tests, subsystems V&V | V&V datasets             |
| P4 — Certification   | TC application, MoCs              | Authority submissions    |
| P5 — EIS             | Entry into service                | EIS Vx.x baseline        |

All roadmap events have **UTCS IDs** for traceability.

---

# 4. Portfolio Management

LC-05A defines how AMPEL360 decides **what to do, when, and why**.

## 4.1 Portfolio Composition

A portfolio includes:

* Aircraft programs (Q80, Q100, Q120).
* Technology enablers (hydrogen systems, NN/DC twin frameworks, circularity units).
* Infrastructure programs (H₂ production, GSE, logistics).
* Digital programs (AI governance, DPP registry, CAOS).
* Industrialization and supply chain initiatives.

## 4.2 Portfolio Prioritization Criteria

| Criterion                     | Description                                    |
| ----------------------------- | ---------------------------------------------- |
| Strategic alignment           | Degree to which item supports AMPEL360 mission |
| Safety & certification impact | Necessary for TC compliance                    |
| Value contribution            | ROI, sustainability, circularity value         |
| Risk exposure                 | Technical, regulatory, supply, AI governance   |
| Resource load                 | Engineering, industrial, digital, financial    |
| Dependencies                  | Upstream/downstream blocks                     |

---

# 5. Scope Management

## 5.1 Scope Definition Baseline

Scope items are defined using:

* OPT-IN axes,
* ATA system boundaries,
* LC-specific boundaries,
* Program variants (Q100.0 → Q100.1 → Q120),
* DPP-driven identity and configuration rules.

## 5.2 Change Control

Changes follow a structured process:

1. Initiation (with UTCS event ID).
2. Impact assessment (LC-01/02/03/04/06).
3. Risk and value analysis (LC-05C).
4. Decision by Program CCB.
5. Update of roadmap, portfolio, and DPP entries.

---

# 6. Value Management & KPIs

## 6.1 Value Framework

Value is assessed across:

* Engineering value (performance, mass, maturity).
* Certification value (risk reduction, authority confidence).
* Operational value (turnaround speed, reliability).
* Sustainability value (CO₂/H₂ metrics, circularity).
* Financial value (CAPEX/OPEX, NPV).

## 6.2 KPIs

| KPI                         | Target             | Owner              |
| --------------------------- | ------------------ | ------------------ |
| Roadmap schedule adherence  | ≥ 90%              | Program Office     |
| Portfolio value index       | > baseline         | LC-05A             |
| Strategic alignment score   | ≥ 4.0 / 5          | PMO                |
| Cross-LC dependency closure | ≥ 95%              | Integration Office |
| Scope stability index       | Within agreed band | Program CCB        |

---

# 7. Risk Management (Interface with LC-05C)

LC-05A identifies **program and portfolio risks**, which LC-05C transforms into:

* risk registers,
* dashboards,
* mitigation plans,
* scenario analyses.

Types of LC-05A risks:

* schedule slip risk,
* resource bottlenecks,
* certification phasing risk,
* AI/data readiness lag,
* supply chain constraints,
* new technology maturity risk,
* dependency failures.

---

# 8. Governance Structures

## 8.1 Boards & Bodies

| Body                        | Role                                                               |
| --------------------------- | ------------------------------------------------------------------ |
| Program Board               | Approves roadmaps, major decisions                                 |
| Portfolio Board             | Prioritizes and balances investment                                |
| Program CCB                 | Approves scope changes                                             |
| Strategic Alignment Board   | Ensures vertical alignment with corporate and regulatory direction |
| Review Gates (PDR/CDR/etc.) | Multi-LC checkpoints                                               |

## 8.2 Cadence

| Activity          | Frequency | Output                  |
| ----------------- | --------- | ----------------------- |
| Roadmap review    | Quarterly | Updated roadmap         |
| Portfolio review  | Quarterly | Portfolio scoring       |
| Scope review      | Monthly   | CCB result minutes      |
| Program reporting | Monthly   | Scorecards, KPIs, risks |
| Strategic review  | Annual    | Multi-year plan update  |

---

# 9. Tools, Artefacts & Templates

Examples stored under **XX-90_Tables_Schemas** and **LC-05A folders**:

* Roadmap templates (Gantt, milestone tables).
* Portfolio scoring sheets.
* Scope baseline registers.
* Dependency maps.
* Program-level UTCS event schemas.
* Reporting dashboards.

---

# 10. Cross-Channel Interfaces

| Channel | Interface                                                            |
| ------- | -------------------------------------------------------------------- |
| LC-01   | Engineering maturity gating (alignment of design & program timeline) |
| LC-02   | Certification milestones & authority planning                        |
| LC-03   | Operational readiness plans                                          |
| LC-04   | Data/AI readiness and digital infra availability                     |
| LC-06   | Budget, financial envelopes, supply chain impacts                    |
| LC-07   | Public-facing commitments & sustainability messaging                 |
| LC-08   | Crew/medical readiness and training integration                      |
| LC-09   | Industrialization readiness & agentic system maturity                |

---

# 11. Related Pages

* [[LC-05_Org_Management_Home]]
* [[LC-05B_Governance_and_Policies]]
* [[LC-05C_Risk_and_Decision_Support]]
* [[IDLE05_Organization_and_Management]]
* [[GenCCC_Overview]]
* [[UTCS_Overview]]

---

AMPEL360 Q100 — OPT-IN Framework Documentation
LC-05A defines **how the entire AMPEL360 program is orchestrated, prioritized, governed and maintained** across its lifecycle, ensuring safe, traceable, sustainable and strategically aligned execution.

© AMPEL360 Program — All rights reserved.
