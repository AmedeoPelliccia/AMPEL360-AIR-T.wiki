# IDLE01 — Design, Architecture and System Engineering

<div align="center">

```
██╗██████╗ ██╗     ███████╗ ██████╗  ██╗
██║██╔══██╗██║     ██╔════╝██╔═████╗███║
██║██║  ██║██║     █████╗  ██║██╔██║╚██║
██║██║  ██║██║     ██╔══╝  ████╔╝██║ ██║
██║██████╔╝███████╗███████╗╚██████╔╝ ██║
╚═╝╚═════╝ ╚══════╝╚══════╝ ╚═════╝  ╚═╝
```

[![Channel](https://img.shields.io/badge/Channel-IDLE01-blue)]() [![Framework](https://img.shields.io/badge/Framework-IDLE_v1.0-purple)]() [![Status](https://img. shields.io/badge/Status-Active-brightgreen)]()

**Concept, architecture, system-of-systems engineering, experience and service design.**

</div>

---

## 🎯 Quick Navigation

| 🔹 Focus Areas | 🔹 Governance | 🔹 Resources |
|:---|:---|:---|
| [[#1-overall-ecosystem-vision-and-reference-architectures\|Ecosystem Vision]] | [[#architecture-review-board-arb\|ARB Process]] | [[#templates--resources\|Templates]] |
| [[#2-service-and-user-journey-design\|Service Design]] | [[#design-review-checklist\|Review Checklist]] | [[#tools--technologies\|Tools]] |
| [[#3-system-of-systems-engineering-and-interfaces\|Systems Engineering]] | [[#governance--review\|Governance]] | [[#getting-started\|Getting Started]] |
| [[#4-standards-patterns-and-reference-models\|Standards & Patterns]] | [[#cross-channel-dependencies\|Dependencies]] | [[#related-pages\|Related Pages]] |

---

## Overview

**IDLE01** is the foundational channel for all design, architecture, and systems engineering activities within Integrated Digital Living Ecosystems.  It establishes the vision, reference architectures, and design principles that guide the development and evolution of:

| Domain | Examples |
|:-------|:---------|
| 🏙️ **Smart Cities** | Urban infrastructure, civic services, mobility networks |
| 🚗 **Mobility Systems** | Connected vehicles, MaaS platforms, traffic management |
| 🏥 **Healthcare Platforms** | Digital health, telemedicine, patient experience |
| ⚡ **Energy Networks** | Smart grids, distributed energy, demand response |
| 🌐 **Hybrid Environments** | Physical–digital integration, IoT ecosystems |

---

## Scope

| Area | Description | Key Outputs |
|:-----|:------------|:------------|
| 🎯 **Concept Development** | Early-stage ideation, feasibility studies, and concept validation | Concept documents, feasibility reports |
| 🏗️ **Architecture** | Enterprise, solution, and technical architecture design | Architecture blueprints, ADRs |
| 🔗 **System-of-Systems Engineering** | Integration of multiple interconnected systems | Interface catalogs, integration patterns |
| 👤 **Experience Design** | User journeys, service design, and human-centered design | Journey maps, service blueprints |
| 📐 **Standards & Patterns** | Reference models, design patterns, and best practices | Pattern libraries, guidelines |

---

## Typical Roles

| Role | Responsibilities | Key Interactions |
|:-----|:-----------------|:-----------------|
| 🏗️ **System Architect** | Define system structure, components, and integration patterns | IDLE02, IDLE04, IDLE09 |
| 🎨 **Service Designer** | Design end-to-end service experiences and touchpoints | IDLE03, IDLE07 |
| 👤 **UX Designer** | Create user interfaces and interaction designs | IDLE04, IDLE07 |
| 🔧 **Solution Engineer** | Translate architecture into implementable solutions | IDLE04, IDLE06 |
| 🏢 **Enterprise Architect** | Align technology strategy with business objectives | IDLE05, IDLE06 |

---

## Focus Areas

### 1. Overall Ecosystem Vision and Reference Architectures

> **Purpose:** Define the strategic vision and architectural foundations for the digital living ecosystem.

**Key Activities:**
- ✓ Define the strategic vision for the digital living ecosystem
- ✓ Create and maintain reference architectures
- ✓ Establish architecture governance and review processes
- ✓ Document architecture decision records (ADRs)

```mermaid
flowchart TB
    subgraph VISION["🎯 ECOSYSTEM VISION"]
        V["Vision &<br/>Strategy"]
        RA["Reference<br/>Architecture"]
    end
    
    subgraph ARCHITECTURE["🏗️ ARCHITECTURE LAYERS"]
        PA["Platform<br/>Architecture"]
        SA["Solution<br/>Architecture"]
        IA["Integration<br/>Architecture"]
    end
    
    subgraph IMPLEMENTATION["⚙️ IMPLEMENTATION"]
        IMPL["Implementation<br/>& Deployment"]
    end
    
    V --> RA
    RA --> PA
    RA --> SA
    RA --> IA
    
    PA --> IMPL
    SA --> IMPL
    IA --> IMPL
    
    style VISION fill:#e3f2fd
    style ARCHITECTURE fill:#f3e5f5
    style IMPLEMENTATION fill:#e8f5e9
```

**Architecture Layers:**

| Layer | Purpose | Artifacts |
|:------|:--------|:----------|
| **Enterprise Architecture** | Business-IT alignment | Capability maps, value streams |
| **Platform Architecture** | Shared infrastructure & services | Platform blueprints, service catalogs |
| **Solution Architecture** | Domain-specific designs | Solution designs, component models |
| **Integration Architecture** | Cross-system connectivity | Integration patterns, API strategies |

---

### 2.  Service and User Journey Design

> **Purpose:** Create seamless, human-centered experiences across all touchpoints. 

**Key Activities:**
- ✓ Map citizen/user journeys across touchpoints
- ✓ Design seamless omnichannel experiences
- ✓ Create service blueprints and experience maps
- ✓ Validate designs through user research and testing

```mermaid
flowchart LR
    subgraph RESEARCH["🔍 RESEARCH"]
        UR["User<br/>Research"]
        P["Personas"]
    end
    
    subgraph DESIGN["🎨 DESIGN"]
        JM["Journey<br/>Mapping"]
        SB["Service<br/>Blueprints"]
        WF["Wireframes &<br/>Prototypes"]
    end
    
    subgraph VALIDATE["✅ VALIDATE"]
        UT["User<br/>Testing"]
        IT["Iteration"]
    end
    
    UR --> P --> JM --> SB --> WF --> UT --> IT
    IT -.-> JM
    
    style RESEARCH fill:#fff3e0
    style DESIGN fill:#e1f5fe
    style VALIDATE fill:#e8f5e9
```

**Design Artifacts:**

| Artifact | Purpose | Format |
|:---------|:--------|:-------|
| 👥 **User Personas** | Represent target user segments | Profile cards, empathy maps |
| 🗺️ **Journey Maps** | Visualize end-to-end user experiences | Visual maps, storyboards |
| 📋 **Service Blueprints** | Detail front-stage and back-stage processes | Layered diagrams |
| 🖼️ **Wireframes & Prototypes** | Validate design concepts early | Figma, interactive prototypes |

---

### 3.  System-of-Systems Engineering and Interfaces

> **Purpose:** Ensure seamless integration and interoperability across complex system landscapes.

**Key Activities:**
- ✓ Define system boundaries and interfaces
- ✓ Manage cross-system dependencies
- ✓ Establish integration patterns and protocols
- ✓ Ensure interoperability across domains

```mermaid
flowchart TB
    subgraph SYSTEMS["🔗 SYSTEM-OF-SYSTEMS"]
        S1["System A<br/>(Mobility)"]
        S2["System B<br/>(Energy)"]
        S3["System C<br/>(Healthcare)"]
        S4["System D<br/>(Smart City)"]
    end
    
    subgraph INTEGRATION["⚡ INTEGRATION LAYER"]
        API["API Gateway"]
        EVENT["Event Bus"]
        DATA["Data Mesh"]
    end
    
    S1 <--> API
    S2 <--> API
    S3 <--> EVENT
    S4 <--> EVENT
    API <--> DATA
    EVENT <--> DATA
    
    style SYSTEMS fill:#fce4ec
    style INTEGRATION fill:#e8eaf6
```

**Interface Types:**

| Interface Type | Examples | Standards |
|:---------------|:---------|:----------|
| 🔌 **API Contracts** | REST, GraphQL, gRPC specifications | OpenAPI 3.0, AsyncAPI |
| 📨 **Event Schemas** | AsyncAPI, CloudEvents definitions | CloudEvents, AMQP |
| 📊 **Data Exchanges** | File formats, streaming protocols | JSON Schema, Avro, Parquet |
| 📡 **Physical Interfaces** | IoT protocols, sensor networks | MQTT, CoAP, OPC-UA |

---

### 4. Standards, Patterns and Reference Models

> **Purpose:** Ensure consistency, quality, and compliance across the ecosystem. 

**Key Activities:**
- ✓ Curate and maintain design pattern libraries
- ✓ Adopt and adapt industry standards
- ✓ Define domain-specific reference models
- ✓ Ensure consistency across the ecosystem

**Standards Framework:**

| Category | Standards & Frameworks | Application |
|:---------|:-----------------------|:------------|
| 🏗️ **Architecture** | TOGAF, ArchiMate, C4 Model | Enterprise & solution design |
| 🔗 **Integration** | ISO 19941, API-first design | System interoperability |
| 📊 **Data** | ISO 8000, FAIR principles | Data quality & governance |
| 🔐 **Security** | ISO 27001, Zero Trust Architecture | Security by design |
| 🌱 **Sustainability** | ISO 14001, Green IT principles | Environmental responsibility |
| ♿ **Accessibility** | WCAG 2. 1 AA, EN 301 549 | Inclusive design |

---

### 5.  Design Guidelines and Experience Frameworks

> **Purpose:** Maintain consistent, accessible, and brand-aligned experiences.

**Design System Components:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  DESIGN SYSTEM STRUCTURE                                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐│
│  │ FOUNDATIONS │  │ COMPONENTS  │  │  PATTERNS   │  │  TEMPLATES  ││
│  ├─────────────┤  ├─────────────┤  ├─────────────┤  ├─────────────┤│
│  │ • Colors    │  │ • Buttons   │  │ • Forms     │  │ • Pages     ││
│  │ • Typography│  │ • Inputs    │  │ • Navigation│  │ • Layouts   ││
│  │ • Spacing   │  │ • Cards     │  │ • Data      │  │ • Flows     ││
│  │ • Icons     │  │ • Modals    │  │ • Feedback  │  │ • Dashboards││
│  │ • Motion    │  │ • Tables    │  │ • Search    │  │ • Wizards   ││
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘│
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Key Principles:**

| Principle | Description | Validation |
|:----------|:------------|:-----------|
| 🎯 **Consistency** | Uniform patterns across all touchpoints | Design reviews |
| ♿ **Accessibility** | WCAG 2. 1 AA compliance minimum | Automated + manual testing |
| 📱 **Responsiveness** | Adaptive across devices | Cross-device testing |
| ⚡ **Performance** | Fast, efficient interfaces | Lighthouse audits |
| 🌍 **Localization** | Multi-language, cultural adaptation | i18n reviews |

---

## Key Deliverables

| Deliverable | Description | Owner | Cadence |
|:------------|:------------|:------|:--------|
| 📐 **Reference Architecture Document** | Ecosystem-wide architecture blueprint | Enterprise Architect | Quarterly update |
| 🗺️ **Service Blueprint Library** | Collection of service designs | Service Designer | Per initiative |
| 📋 **Architecture Decision Records** | Documented design decisions | System Architect | Per decision |
| 🎨 **Design System** | UI/UX component library | UX Designer | Continuous |
| 🔌 **Interface Catalog** | API and integration specifications | Solution Engineer | Per release |
| 📊 **Architecture Governance Framework** | Review and approval processes | Architecture Board | Annual review |

---

## Governance & Review

### Architecture Review Board (ARB)

```mermaid
flowchart LR
    subgraph INPUT["📥 INPUTS"]
        PROP["Architecture<br/>Proposals"]
        ADR["ADRs"]
        INT["Integration<br/>Requests"]
    end
    
    subgraph ARB["🏛️ ARCHITECTURE REVIEW BOARD"]
        REV["Review &<br/>Deliberation"]
    end
    
    subgraph OUTPUT["📤 OUTPUTS"]
        APP["Approval /<br/>Rejection"]
        REC["Recommendations"]
        ACT["Action Items"]
    end
    
    PROP --> REV
    ADR --> REV
    INT --> REV
    REV --> APP
    REV --> REC
    REV --> ACT
    
    style INPUT fill:#fff3e0
    style ARB fill:#e3f2fd
    style OUTPUT fill:#e8f5e9
```

| Aspect | Details |
|:-------|:--------|
| **Frequency** | Bi-weekly or per major milestone |
| **Chair** | Enterprise Architect |
| **Participants** | Enterprise Architect, Domain Architects, Security Lead, Tech Leads |
| **Quorum** | Minimum 3 voting members |
| **Inputs** | Architecture proposals, ADRs, integration requests |
| **Outputs** | Approval/rejection, recommendations, action items |

---

### Design Review Checklist

| Category | Checkpoint | Required |
|:---------|:-----------|:---------|
| 🏗️ **Architecture** | Alignment with reference architecture | ✅ |
| 🔐 **Security** | Compliance with security standards | ✅ |
| ♿ **Accessibility** | WCAG 2.1 AA requirements met | ✅ |
| 🔗 **Interoperability** | Interface contracts validated | ✅ |
| 🌱 **Sustainability** | Environmental considerations addressed | ✅ |
| 💰 **Cost** | Resource implications reviewed | ✅ |
| 📈 **Scalability** | Growth capacity validated | ⚠️ Recommended |
| 🔄 **Maintainability** | Operational readiness assessed | ⚠️ Recommended |

---

## Tools & Technologies

| Category | Recommended Tools | Purpose |
|:---------|:------------------|:--------|
| 🏗️ **Architecture Modeling** | Archi, Sparx EA, LeanIX | Enterprise architecture |
| 📊 **Diagramming** | Mermaid, Draw.io, Lucidchart | Visual documentation |
| 🎨 **Design Systems** | Figma, Storybook, Zeroheight | UI/UX design |
| 🔌 **API Design** | OpenAPI/Swagger, Stoplight, Postman | Interface specification |
| 🤝 **Collaboration** | Miro, Confluence, GitHub Wiki | Team collaboration |
| 📋 **Requirements** | Jira, Azure DevOps, Linear | Backlog management |
| 🔍 **Code Analysis** | SonarQube, CodeClimate | Quality assurance |

---

## Cross-Channel Dependencies

```mermaid
flowchart TB
    IDLE01["🏗️ IDLE01<br/>Design & Architecture"]
    
    IDLE02["🧪 IDLE02<br/>Testing & Certification"]
    IDLE03["🔧 IDLE03<br/>Operations & Maintenance"]
    IDLE04["💻 IDLE04<br/>Data, Analytics & AI"]
    IDLE05["🏢 IDLE05<br/>Organization & Management"]
    IDLE06["💰 IDLE06<br/>IT Resources & Finance"]
    IDLE09["🤖 IDLE09<br/>Agencies & Automation"]
    
    IDLE01 --> |"Testability &<br/>Certification Reqs"| IDLE02
    IDLE01 --> |"Operability &<br/>Observability"| IDLE03
    IDLE01 <--> |"Data Architecture &<br/>AI Patterns"| IDLE04
    IDLE01 --> |"Governance<br/>Alignment"| IDLE05
    IDLE01 --> |"Infrastructure &<br/>Cost Optimization"| IDLE06
    IDLE01 <--> |"Automation &<br/>Agentic Design"| IDLE09
    
    style IDLE01 fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style IDLE02 fill:#f3e5f5
    style IDLE03 fill:#e8f5e9
    style IDLE04 fill:#fff3e0
    style IDLE05 fill:#fce4ec
    style IDLE06 fill:#e0f2f1
    style IDLE09 fill:#f5f5f5
```

| Channel | Relationship | Key Interfaces |
|:--------|:-------------|:---------------|
| [[IDLE02_Testing_Certification_and_Authorities\|IDLE02]] | Architecture must support testability and certification requirements | Test strategies, compliance frameworks |
| [[IDLE03_Operations_Maintenance_and_Customer_Care\|IDLE03]] | Design for operability, observability, and maintainability | Runbooks, monitoring specs |
| [[IDLE04_Data_Analytics_AI_and_Software_Development\|IDLE04]] | Align data architecture and AI integration patterns | Data models, ML pipelines |
| [[IDLE05_Organization_and_Management\|IDLE05]] | Architecture governance aligned with organizational strategy | Governance policies |
| [[IDLE06_IT_Resources_and_Finance\|IDLE06]] | Infrastructure requirements and cost optimization | Capacity plans, budgets |
| [[IDLE09_Agencies_Automatizations_and_Supply_Chains_Optimizations\|IDLE09]] | Design for automation and agentic system integration | Agent interfaces, workflows |

---

## LC Mapping

> This channel maps to the **AMPEL360 Life-Cycle (LC) framework** for aerospace-grade traceability.

```mermaid
flowchart LR
    subgraph IDLE["🌐 IDLE FRAMEWORK"]
        I01["IDLE01<br/>Design & Architecture"]
    end
    
    subgraph LC["✈️ AMPEL360 LC FRAMEWORK"]
        LC01["LC-01<br/>Design Engineering"]
    end
    
    subgraph ATA["📚 ATA CHAPTERS"]
        ATA95["ATA 95<br/>AI/ML Systems"]
        ATA27["ATA 27<br/>Flight Controls"]
        ATA42["ATA 42<br/>IMA"]
    end
    
    I01 <--> LC01
    LC01 --> ATA95
    LC01 --> ATA27
    LC01 --> ATA42
    
    style IDLE fill:#e3f2fd
    style LC fill:#f3e5f5
    style ATA fill:#e8f5e9
```

| IDLE | LC | Focus | Key ATA Chapters |
|:-----|:---|:------|:-----------------|
| **IDLE01** | [[LC-01_Design_Engineering_Home\|LC-01]] | Design & Engineering | 20, 27, 42, 53, 57, 95 |

### LC-01 Alignment Details

| LC-01 Area | IDLE01 Contribution |
|:-----------|:--------------------|
| **Airframe Architecture** | BWB configuration, structural concepts |
| **Systems Architecture** | Subsystem integration patterns |
| **Propulsion Architecture** | H₂ fuel cell system design |
| **Software Architecture** | IMA partitioning, AI/ML integration |
| **Integration Engineering** | Interface definitions, system-of-systems |
| **Certification-Aware Design** | DO-178C/DO-254 compliance patterns |

---

## Templates & Resources

### Architecture Decision Record (ADR) Template

```markdown
# ADR-XXX: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-YYY]

## Date
YYYY-MM-DD

## Context
[Describe the issue, constraints, and forces at play]

## Decision
[Describe the decision made and the rationale]

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Trade-off 1]
- [Trade-off 2]

### Risks
- [Risk 1 and mitigation]

## Compliance
- [ ] Reviewed by ARB
- [ ] Security assessment complete
- [ ] Documented in architecture repository
```

---

### Service Blueprint Template

| Layer | Touchpoint 1 | Touchpoint 2 | Touchpoint 3 | Touchpoint 4 |
|:------|:-------------|:-------------|:-------------|:-------------|
| **📱 User Actions** | ...  | ... | ... | ... |
| **👁️ Frontstage** | ...  | ... | ... | ... |
| **⚙️ Backstage** | ... | ... | ... | ...  |
| **🔧 Support Processes** | ... | ... | ... | ...  |
| **📊 Systems** | ... | ...  | ... | ... |

---

### System Context Diagram (C4 Level 1)

```mermaid
flowchart TB
    subgraph USERS["👥 USERS"]
        CIT["Citizens"]
        OPS["Operators"]
        ADM["Administrators"]
    end
    
    subgraph SYSTEM["🏗️ [SYSTEM NAME]"]
        CORE["Core System"]
    end
    
    subgraph EXTERNAL["🌐 EXTERNAL SYSTEMS"]
        EXT1["External System 1"]
        EXT2["External System 2"]
        EXT3["External System 3"]
    end
    
    CIT --> CORE
    OPS --> CORE
    ADM --> CORE
    CORE <--> EXT1
    CORE <--> EXT2
    CORE --> EXT3
```

---

## Getting Started

### For New Team Members

```
┌─────────────────────────────────────────────────────────────────────┐
│  🚀 ONBOARDING CHECKLIST                                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. □ Review the IDLE Framework Overview                           │
│       → [[IDLE_Standard_Channels]]                                 │
│                                                                     │
│  2.  □ Familiarize yourself with the Reference Architecture         │
│       → Architecture repository / Confluence                       │
│                                                                     │
│  3. □ Identify your role and responsibilities                      │
│       → See "Typical Roles" section above                          │
│                                                                     │
│  4. □ Access the Design System and Templates                       │
│       → Figma / Storybook / Templates folder                       │
│                                                                     │
│  5. □ Join relevant communication channels                         │
│       → Slack: #architecture, #design-system                       │
│                                                                     │
│  6. □ Attend ARB orientation session                               │
│       → Contact Enterprise Architect                               │
│                                                                     │
│  7. □ Complete security and compliance training                    │
│       → LMS / Training portal                                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Quick Reference Commands

| Action | Where | How |
|:-------|:------|:----|
| **Submit ADR** | GitHub | Create PR to `/docs/adrs/` |
| **Request ARB Review** | Jira | Create ticket with label `arb-review` |
| **Update Design System** | Figma | Branch from main, submit for review |
| **Add Interface Spec** | API Portal | Use OpenAPI template |

---

## Related Pages

### IDLE Framework

| Page | Description |
|:-----|:------------|
| [[IDLE_Standard_Channels]] | Framework overview and all channels |
| [[IDLE02_Testing_Certification_and_Authorities]] | Testing and certification |
| [[IDLE03_Operations_Maintenance_and_Customer_Care]] | Operations and support |
| [[IDLE04_Data_Analytics_AI_and_Software_Development]] | Data, AI, and development |
| [[IDLE05_Organization_and_Management]] | Organization and governance |
| [[IDLE06_IT_Resources_and_Finance]] | Resources and finance |
| [[IDLE09_Agencies_Automatizations_and_Supply_Chains_Optimizations]] | Automation and supply chains |

### AMPEL360 Integration

| Page | Description |
|:-----|:------------|
| [[LC-01_Design_Engineering_Home]] | Life-cycle design engineering |
| [[OPT-IN_FRAMEWORK/README]] | OPT-IN Framework overview |
| [[BWB_H2_Hy-E_Architecture]] | BWB architecture reference |
| [[AMPEL360_DOCUMENTATION_STANDARD]] | Documentation standards |

### Governance & Standards

| Page | Description |
|:-----|:------------|
| [[CSDB_Extended_Overview]] | Configuration database |
| [[Documentation_Management_Policy]] | Documentation policies |
| [[AI_ML_Safety_and_Lifecycle_ATA_95-98]] | AI/ML governance |

---

## Document Control

| Field | Value |
|:------|:------|
| **Document ID** | IDLE01-ARCH-001 |
| **Version** | 2.0 |
| **Status** | Active |
| **Framework** | IDLE v1.0 |
| **Owner** | AMPEL360 Architecture WG |
| **Approved By** | Architecture Review Board |
| **Created** | 2025-11-01 |
| **Last Updated** | 2025-12-04 |
| **Review Cycle** | Quarterly |
| **Classification** | Program Internal |

---

## Change Log

| Version | Date | Author | Changes |
|:--------|:-----|:-------|:--------|
| 2.0 | 2025-12-04 | Architecture WG | Major revision: enhanced diagrams, governance, templates |
| 1.1 | 2025-11-15 | Architecture WG | Added LC mapping, cross-channel dependencies |
| 1.0 | 2025-11-01 | Architecture WG | Initial release |

---

<div align="center">

---

**IDLE01 — Design, Architecture and System Engineering**
*Establishing the foundation for integrated digital living ecosystems*

---

[[IDLE_Standard_Channels\|← Back to IDLE Standard Channels]] | [[IDLE02_Testing_Certification_and_Authorities\|IDLE02 →]]

---

© 2025 AMPEL360 / IDEALE-EU Program — All rights reserved. 

</div>