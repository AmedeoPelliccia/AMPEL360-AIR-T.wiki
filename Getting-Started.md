<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>This guide helps you navigate and contribute to the AMPEL360 Q100 repository.</p>
<hr>
<h2>Prerequisites</h2>
<pre><code class="language-bash"># Python 3.9+ required
python --version

# Install dependencies
pip install -r requirements.txt
</code></pre>
<hr>
<h2>Repository Layout</h2>
<pre><code class="language-mermaid">flowchart TD
    Root["AMPEL360-BWB-H2-Hy-E/"]
    
    Root --&gt; OPT["OPT-IN_FRAMEWORK/"]
    Root --&gt; Tools["tools/"]
    Root --&gt; GH[".github/"]
    Root --&gt; Docs["*.md files"]
    
    OPT --&gt; O["O-ORGANIZATION/"]
    OPT --&gt; P["P-PROGRAM/"]
    OPT --&gt; T["T-TECHNOLOGY/"]
    OPT --&gt; I["I-INFRASTRUCTURES/"]
    OPT --&gt; N["N-NEURAL_NETWORKS/"]
    
    T --&gt; ATA["ATA_XX-DESCRIPTION/&lt;br/&gt;83 chapters"]
</code></pre>
<hr>
<h2>Navigation Flow</h2>
<h3>Step 1: Identify the Axis</h3>

If you need... | Go to Axis
-- | --
Policies, limitations, maintenance | O - Organization
Aircraft geometry, servicing | P - Program
On-board systems (most content) | T - Technology
Airports, H₂ infrastructure | I - Infrastructures
AI, DPP, traceability | N - Neural Networks


<hr>
<h2>Common Tasks</h2>
<h3>Add a New Subsystem Document</h3>
<ol>
<li>Navigate to correct bucket (e.g., <code>XX-20_Subsystems/</code>)</li>
<li>Create folder: <code>XX-20-NN_Subsystem_Name/</code></li>
<li>Add <code>README.md</code> with standard header</li>
<li>Update parent README if needed</li>
</ol>
<h3>Add Software Documentation</h3>
<ol>
<li>Go to <code>XX-40_Software/</code></li>
<li>Follow band structure (00-95)</li>
<li>See [[Software Documentation]] for band definitions</li>
</ol>
<h3>Add Certification Evidence</h3>
<ol>
<li>Go to <code>XX-00-10_Certification/</code></li>
<li>Organize by standard (DO-178C, DO-254, etc.)</li>
<li>Maintain traceability to requirements in <code>XX-00-03_Requirements/</code></li>
</ol>
<hr>
<h2>Getting Help</h2>
<ul>
<li><strong>Questions</strong>: <a href="https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/discussions">GitHub Discussions</a></li>
<li><strong>Issues</strong>: <a href="https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/issues">GitHub Issues</a></li>
<li><strong>Wiki</strong>: You're here!</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>[[OPT-IN Framework]] — Understand the structure</li>
<li>[[ATA Chapter Guide]] — Find your chapter</li>
<li>[[Technology Subsystems]] — Explore T-axis</li>
<li>[[Glossary]] — Learn the terminology</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

This guide helps you navigate and contribute to the AMPEL360 Q100 repository.

---

## Prerequisites

```bash
# Python 3.9+ required
python --version

# Install dependencies
pip install -r requirements.txt
```

---

## Repository Layout

```mermaid
flowchart TD
    Root["AMPEL360-BWB-H2-Hy-E/"]
    
    Root --> OPT["OPT-IN_FRAMEWORK/"]
    Root --> Tools["tools/"]
    Root --> GH[".github/"]
    Root --> Docs["*.md files"]
    
    OPT --> O["O-ORGANIZATION/"]
    OPT --> P["P-PROGRAM/"]
    OPT --> T["T-TECHNOLOGY/"]
    OPT --> I["I-INFRASTRUCTURES/"]
    OPT --> N["N-NEURAL_NETWORKS/"]
    
    T --> ATA["ATA_XX-DESCRIPTION/<br/>83 chapters"]
```

---

## Navigation Flow

### Step 1: Identify the Axis

| If you need... | Go to Axis |
|----------------|------------|
| Policies, limitations, maintenance | **O** - Organization |
| Aircraft geometry, servicing | **P** - Program |
| On-board systems (most content) | **T** - Technology |
| Airports, H₂ infrastructure | **I** - Infrastructures |
| AI, DPP, traceability | **N** - Neural Networks |

### Step 2: Find the ATA Chapter

Within each axis, chapters are organized by ATA number:

```
T-TECHNOLOGY/
├── A-AIRFRAME/
│   ├── ATA_50-CARGO/
│   ├── ATA_51-STANDARD_PRACTICES/
│   ├── ATA_52-DOORS/
│   ├── ATA_53-FUSELAGE/
│   └── ...
├── M-MECHANICS/
│   ├── ATA_27-FLIGHT_CONTROLS/
│   ├── ATA_29-HYDRAULIC_POWER/
│   └── ...
└── ...
```

→ See [[ATA Chapter Guide]] for complete index.

### Step 3: Choose Content Type

```mermaid
flowchart LR
    Q{"What do you need?"}
    Q -->|Lifecycle docs| G["XX-00_GENERAL/<br/>14 folders"]
    Q -->|System design| S["XX-20_Subsystems/"]
    Q -->|Software| SW["XX-40_Software/"]
    Q -->|Sustainability| A["XX-30_ANCHORS/"]
    Q -->|Data schemas| D["XX-90_Tables/"]
```

---

## First Contribution

### 1. Clone the Repository

```bash
git clone https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E.git
cd AMPEL360-BWB-H2-Hy-E
```

### 2. Install Pre-commit Hooks

```bash
bash .github/hooks/setup-hooks.sh
```

### 3. Read the Standards

Essential reading before contributing:

| Document | Time | Content |
|----------|------|---------|
| [[OPT-IN Framework]] | 15 min | Structure rules |
| [[Naming Conventions]] | 10 min | File/folder naming |
| [[Certification Standards]] | 10 min | DO-178C basics |

### 4. Find Your Work Area

```bash
# Navigate to your ATA chapter
cd OPT-IN_FRAMEWORK/T-TECHNOLOGY_AMEDEOPELLICCIA-ON_BOARD_SYS/

# List available subsystems
ls -la
```

### 5. Create Content

Follow the document template:

```markdown
---
document_id: ATA-XX-YY-ZZ-NN
title: Your Document Title
version: 1.0
status: DRAFT
classification: UNCLASSIFIED
author: Your Name
date: 2025-12-02
---

# Document Title

## Purpose
[Brief description]

## Scope
[What's covered]

## Content
[Your content here]

## References
- [List applicable documents]

## Revision History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-02 | Name | Initial release |
```

### 6. Validate

```bash
# Check structure compliance
python tools/validators/structure_validator.py .

# Check documentation
python tools/validate_documentation_structure.py
```

### 7. Commit

```bash
git add .
git commit -m "ATA-XX: Add [description]"
git push origin your-branch
```

---

## Validation Tools

| Tool | Purpose | Command |
|------|---------|---------|
| Structure Validator | OPT-IN compliance | `python tools/validators/structure_validator.py .` |
| Drawing Validator | Q100 drawing names | `python tools/validators/drawing_validator.py <file>` |
| CI Validator | Component ID format | `python tools/validators/ci_validator.py <CI-XX-XXX>` |
| Doc Validator | Metadata & links | `python tools/validate_documentation_structure.py` |

---

## Common Tasks

### Add a New Subsystem Document

1. Navigate to correct bucket (e.g., `XX-20_Subsystems/`)
2. Create folder: `XX-20-NN_Subsystem_Name/`
3. Add `README.md` with standard header
4. Update parent README if needed

### Add Software Documentation

1. Go to `XX-40_Software/`
2. Follow band structure (00-95)
3. See [[Software Documentation]] for band definitions

### Add Certification Evidence

1. Go to `XX-00-10_Certification/`
2. Organize by standard (DO-178C, DO-254, etc.)
3. Maintain traceability to requirements in `XX-00-03_Requirements/`

---

## Getting Help

- **Questions**: [[GitHub Discussions](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/discussions)](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/discussions)
- **Issues**: [[GitHub Issues](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/issues)](https://github.com/AmedeoPelliccia/AMPEL360-BWB-H2-Hy-E/issues)
- **Wiki**: You're here!

---

## Next Steps

- [[OPT-IN Framework]] — Understand the structure
- [[ATA Chapter Guide]] — Find your chapter
- [[Technology Subsystems]] — Explore T-axis
- [[Glossary]] — Learn the terminology