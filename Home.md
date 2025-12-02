# AMPEL360 Q100 Wiki

Welcome to the **AMPEL360 Q100** documentation wiki—the knowledge base for the revolutionary blended-wing-body hydrogen-electric aircraft program.

## Quick Links

| Section | Description |
|---------|-------------|
| [[Getting Started]] | Setup, navigation, first steps |
| [[OPT-IN Framework]] | Documentation topology (O-P-T-I-N axes) |
| [[ATA Chapter Guide]] | Navigate the 83 ATA chapters |
| [[Technology Subsystems]] | T-axis: 15 on-board system domains |
| [[Software Documentation]] | XX-40 bucket structure |
| [[Naming Conventions]] | Files, folders, drawings, CI numbers |
| [[Certification Standards]] | DO-178C, CS-25, ARP4754A |
| [[Glossary]] | Terms, abbreviations, definitions |

---

## Aircraft Overview

```mermaid
flowchart LR
    subgraph Identity
        M["Q100<br/>Quantum 100"]
        C["BWB Configuration"]
        P["100 Passengers"]
    end
    
    subgraph Performance
        R["3,500 km Range"]
        S["Mach 0.78"]
        W["65,000 kg MTOW"]
    end
    
    subgraph Propulsion
        H["LH₂ 3,000 kg"]
        F["20 MW Fuel Cells"]
        E["16 MW DEP"]
    end
    
    Identity --> Performance --> Propulsion
```

| Parameter | Value |
|-----------|-------|
| **Model** | Q100 (Quantum 100) |
| **Configuration** | Blended Wing Body |
| **Capacity** | 100 pax (single) / 90 pax (dual) |
| **Range** | 3,500 km (1,890 nm) |
| **Cruise** | Mach 0.78 |
| **MTOW** | 65,000 kg |
| **Propulsion** | Distributed Electric (4×4 MW) |
| **Primary Energy** | Liquid Hydrogen @ -253°C |
| **Target EIS** | 2029-Q2 |

---

## Repository Structure

The repository implements **OPT-IN Framework v1.1**:

```
OPT-IN_FRAMEWORK/
├── O-ORGANIZATION/           ← Policies, limitations, governance
├── P-PROGRAM/                ← Geometry, handling, servicing
├── T-TECHNOLOGY/             ← 15 on-board system subsystems
├── I-INFRASTRUCTURES/        ← Airports, H₂ value chains
└── N-NEURAL_NETWORKS/        ← DPP, AI, traceability
```

Each ATA chapter contains:
- **XX-00_GENERAL/** — 14 mandatory lifecycle folders
- **XX-10 to XX-90** — 9 cross-ATA buckets

→ See [[OPT-IN Framework]] for complete specification.

---

## Key Documents

| Document | Purpose |
|----------|---------|
| [README.md](../README.md) | Project overview |
| [OPT-IN_FRAMEWORK_STANDARD.md](../OPT-IN_FRAMEWORK_STANDARD.md) | Mandatory structure rules |
| [AMPEL360_DOCUMENTATION_STANDARD.md](../AMPEL360_DOCUMENTATION_STANDARD.md) | Writing conventions |
| [AI-ASI-TP.md](../AI-ASI-TP.md) | AI integration strategy |

---

## Contributing

1. Read [[Getting Started]]
2. Follow [[OPT-IN Framework]] structure
3. Apply [[Naming Conventions]]
4. Run validation tools before commit
5. Update traceability matrices

---

## Support

- **Issues**: [GitHub Issues](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/issues)
- **Discussions**: [GitHub Discussions](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/discussions)

---

*AMPEL360 — Aviation Model by Proactive Engineering Leaders*