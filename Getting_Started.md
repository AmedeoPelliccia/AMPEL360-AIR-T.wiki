```
\ \  / /  | |  | |  
 \ \/ / __ _ _ __   ___   | |  | |  
  \  / / _` | '_ \ / _ \  | |  | |  
  /  \| (_| | | | | (_) | | |__| |  
 /_/\_\\__,_|_| |_|\___/   \____/
```


## **`Welcome`** to the **AMPEL360 Q100** documentation and development environment.
This page explains how to set up your environment, navigate the repository, and contribute safely.

---

## 1. Prerequisites

You need:

* A working **Git** installation
* **Python 3.9+**
* Access to the main repository

```bash
python --version
pip --version
```

> **Note**
> If `python --version` does not report **3.9+**, install or activate a compatible environment (e.g. `pyenv`, `conda`, `venv`).

Install Python dependencies:

```bash
pip install -r requirements.txt
```

---

## 2. Clone the Repository

```bash
git clone https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E.git
cd AMPEL360-BWB-H2-Hy-E
```

---

## 3. Repository Layout (High-Level)

A very simplified view:

```text
AMPEL360-BWB-H2-Hy-E/
├── OPT-IN_FRAMEWORK/          # O–P–T–I–N documentation trees
├── tools/                     # Validators and utilities
├── .github/                   # CI/CD, hooks
└── *.md                       # Wiki-aligned docs and overviews
```

* `OPT-IN_FRAMEWORK/` → core documentation, structured by **axes** (O, P, T, I, N).
* `tools/` → Python scripts for **structure**, **docs**, and **naming** validation.
* Top-level `*.md` → landing pages, guides, and indexes.

---

## 4. Understand the OPT-IN Axes

Short reminder:

* **O** — Organization (policies, limitations, maintenance philosophy)
* **P** — Program (geometry, handling, servicing)
* **T** — Technology (on-board systems)
* **I** — Infrastructures (airports, H₂, supply chains)
* **N** — Neural Networks (AI, DPP, traceability)

> **Rule of thumb**
> If you are unsure where to place content, ask:
> *“Is this about people & policies (O), aircraft & variants (P), onboard systems (T), ground/infra (I), or AI & DPP (N)?”*

---

## 5. Life-Cycle and Buckets

Each ATA chapter has:

1. A **lifecycle layer** (`XX-00_GENERAL/`) with **14 folders** (01 Overview, 02 Safety, 03 Requirements, …, 14 Ops/Sustain).
2. **Cross-ATA buckets** (`XX-10` … `XX-90`) for operations, subsystems, ANCHORS, software, structures, storages, propulsion, energy, and schemas.

You will see paths like:

```text
ATA_53-FUSELAGE/
├── 53-00_GENERAL/
│   ├── 53-00-01_Overview/
│   ├── 53-00-02_Safety/
│   └── ...
└── 53-20_Subsystems/
    └── 53-20-01_Specific_Subsystem/
```

---

## 6. Install Pre-Commit Hooks

From the repo root:

```bash
bash .github/hooks/setup-hooks.sh
```

> **Why this matters**
> Hooks prevent you from committing structures or filenames that break the OPT-IN rules, and they run key validators before your code or docs land in the main branch.

---

## 7. First Navigation Steps

1. Open the **wiki**:
   `https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/wiki`
2. Choose your **LC channel** (example: `LC-01_Design_Engineering` for system design).
3. From your LC landing page, follow:

   * `OPT-IN Framework`
   * `ATA Chapter Guide`
   * `Lifecycle Folders`
   * `Cross-ATA Buckets`

Example for a technology subsystem:

```text
OPT-IN_FRAMEWORK/
└── T-TECHNOLOGY_AMEDEOPELLICCIA-ON_BOARD_SYS/
    └── A-AIRFRAME/
        └── ATA_53-FUSELAGE/
            └── 53-00_GENERAL/
```

---

## 8. Creating a New Document

When you create a new document under any `XX-00` or bucket folder, use the standard **YAML-like header** and structure:

```markdown
---
document_id: ATA-XX-YY-ZZ-NN
title: Example Document Title
version: 1.0
status: DRAFT
classification: UNCLASSIFIED
author: Your Name
date: 2025-12-02
applicability: [LC-01, LC-02]  # Example
---

# Example Document Title

## Purpose
Short paragraph explaining *why* this document exists.

## Scope
Clarify what is **included** and **excluded**.

## Content
Main content sections go here.

## References
- [Ref 1] Internal spec or standard
- [Ref 2] External document (e.g. DO-178C, CS-25)

## Revision History
| Version | Date       | Author     | Changes          |
|---------|------------|------------|------------------|
| 1.0     | 2025-12-02 | Your Name  | Initial release  |
```

---

## 9. Validating Your Changes

From the repository root, run:

```bash
# 1. Check structural compliance with OPT-IN
python tools/validators/structure_validator.py .

# 2. Check documentation metadata and links
python tools/validate_documentation_structure.py

# 3. Validate drawing names (if you added drawings)
python tools/validators/drawing_validator.py path/to/file.svg

# 4. Validate CI component IDs (if applicable)
python tools/validators/ci_validator.py CI-XX-123
```

> **Tip**
> If a validator fails, read the error message carefully. Most of them will tell you **which path**, **which rule**, and often suggest **how to fix it**.

---

## 10. Commit and Push

A typical workflow:

```bash
git status
git add path/to/your/changes

git commit -m "ATA-XX: Add <short description>"
git push origin <your-branch-name>
```

Then:

1. Open a **Pull Request** on GitHub.
2. Link the relevant **LC channel** (e.g. mention `LC-01_Design_Engineering`).
3. Ensure CI checks (structure, docs, etc.) are green before requesting review.

---

## 11. When in Doubt

* Use **[[Getting_Started]]** and the **LC pages** as orientation.
* Check **[[OPT-IN_Framework]]** for structural rules.
* Ask questions or provide context in **GitHub Discussions**.
* Always include **`applicability: [LC-..]`** when documenting new content.

---

*AMPEL360 Q100 — Start here, stay within OPT-IN, and keep every artefact traceable.*
