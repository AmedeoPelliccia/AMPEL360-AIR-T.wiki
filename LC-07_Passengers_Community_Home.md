## *Applicability: [LC-07]*

### 🧑‍✈️🧑‍🦽🌍 **Channel for passengers, community, public-facing safety & sustainability, and stakeholder perception of the AMPEL360 program**

---

## Your Mission

Design, communicate, and continuously improve the **passenger experience** and the **community impact** of the AMPEL360 BWB Q100 fleet by:

* Shaping the **end-to-end passenger journey** (information, guidance, comfort, accessibility, inclusion)  
* Managing **community and noise impact** around airports and corridors, with transparent communication  
* Building and maintaining the **public sustainability narrative** (carbon-negative aviation, circularity, hydrogen)  
* Translating technical and operational content from LC-01/02/03/06 into **clear, trustworthy public-facing material**  

LC-07 consumes engineering, certification, operations, finance and sustainability content from other LC channels and turns it into **passenger information, community materials, sustainability reports and public narratives**.

---

## 0. LC-07 Sub-audiences

LC-07 is structured in three sub-audiences:

| Subchannel                                          | Focus                                                                 | Typical Roles                                                                                       |
| --------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [[LC-07A_Passenger_Information_and_Journey]]        | Passenger journey, cabin experience, signage, accessibility, UX       | Passenger experience teams, UX designers, cabin product, airline marketing, accessibility experts   |
| [[LC-07B_Community_and_Noise_Impact]]               | Community impact, noise, flight corridors, local engagement           | Community relations, airport relations, noise specialists, local authorities, environmental bodies  |
| [[LC-07C_Public_Sustainability_Communication]]      | Public sustainability story, metrics, reports, certifications         | Sustainability officers, ESG teams, communications, PR, investor relations                          |

Front-matter for LC-07 documents should, at minimum, include:

```yaml
applicability: [LC-07]
lc07_subaudience: LC-07A   # or LC-07B / LC-07C
public_scope:
  - PassengerJourney
  - CommunityImpact
  - SustainabilityNarrative
````

---

## 1. Primary Content Areas

### 1.1 Lifecycle Folders (XX-00)

From an LC-07 perspective, the most used lifecycle folders are:

| Folder                       | Content                                                                | Typical Artifacts                                                   |
| ---------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [[XX-00-01_Overview]]        | High-level program and aircraft overview used in public explanations   | “What is AMPEL360?” documents, simple diagrams, FAQ-style overviews |
| [[XX-00-02_Safety]]          | High-level safety principles suitable for public-facing explanations   | Safety summary pages, “how safety is ensured” narratives            |
| [[XX-00-12_Services]]        | Passenger services and community-facing service concepts               | Service concepts, information services, special assistance programs |
| [[XX-00-14_Ops_Std_Sustain]] | Operational standards and sustainability policies, public-facing layer | Sustainability standards, noise standards, community commitments    |

LC-07 **derives** its passenger and community products from these lifecycle folders, which are authored primarily by LC-01 (technical), LC-02 (safety/certification), LC-03 (operations/MRO), and LC-06 (finance/ESG reporting).

### 1.2 Cross-ATA Buckets

LC-07 uses a specific subset of buckets:

| Bucket                   | Purpose for LC-07                                       | Examples                                                           |
| ------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------ |
| [[XX-10_Operations]]     | Passenger-facing procedural views and flow descriptions | Boarding concepts, turnaround experience from passenger standpoint |
| [[XX-30_ANCHORS]]        | Circularity and community-relevant infrastructure views | CO₂ capture units, visible circularity assets, educational content |
| [[XX-80_Energy]]         | Public explanation of energy and climate aspects        | “How hydrogen-electric propulsion works” for the general public    |
| [[XX-90_Tables_Schemas]] | Public KPI schemas and metrics definitions              | Noise metrics, emissions metrics, sustainability KPIs              |

---

## 2. LC-07A — Passenger Information & Journey

Core content for **passenger information and journey**:

* End-to-end **journey mapping**: booking → airport → boarding → in-flight → arrival
* Cabin experience: layout, services, accessibility, comfort, information systems
* Clear, non-technical explanations of safety and sustainability features relevant to passengers
* Accessibility, inclusivity and special-assistance procedures (reduced mobility, medical needs, families, etc.)

Key references:

* [[LC-07A_Passenger_Information_and_Journey]]
* [[ATA_25_Equipment_and_Furnishings]] (cabin equipment)
* [[ATA_44_Cabin_Systems]] (IFE, passenger information, cabin management)
* [[ATA_21_Air_Conditioning_and_Pressurization]] / [[ATA_38_Water_and_Waste]] (comfort and hygiene aspects)

Typical document locations:

* `XX-00-12_Services/` for passenger services and information concepts
* `XX-10_Operations/` for passenger-facing aspects of operational procedures
* `XX-00-01_Overview/` and `XX-00-02_Safety/` for summarised explanations of safety and architecture

---

## 3. LC-07B — Community & Noise Impact

Core content for **community and noise impact**:

* **Noise footprint and corridor descriptions** for BWB Q100 operations
* Community impact views: overflight corridors, approach/departure profiles, curfews, mitigation strategies
* Information packs for **airports, local authorities and communities**
* Reporting on **local environmental impact** and mitigations (noise, air quality, visual/land use aspects)

Key references:

* [[LC-07B_Community_and_Noise_Impact]]
* [[ATA_02_Ground_Operations_Information]] (for airport interface and operations)
* [[ATA_06_Dimensions_and_Areas]] (geometric constraints relevant for airport integration)
* [[ATA_85_Circularity_Infrastructure]] / [[ATA_86_Hydrogen_Infrastructure]] (visible circular & H₂ assets around airports)

Relevant axes and links:

* I-Axis:

  * [[ATA_10_Parking_and_Mooring]] (how aircraft sit at gates/stands)
  * [[ATA_87_Logistics_Infrastructure]] (flows of containers, ground equipment)

* T-Axis and performance hooks (via performance and noise models)

---

## 4. LC-07C — Public Sustainability Communication

Core content for **public sustainability communication**:

* High-level narrative on **carbon-negative aviation** and hydrogen-electric operations
* Explanation of **circular flows** (CO₂ capture, battery containers, materials reuse)
* Sustainability dashboards and **ESG reporting views** derived from LC-06 and LC-04 data
* Alignment with standards/labels for green finance and sustainable aviation, explained in public language

Key references:

* [[LC-07C_Public_Sustainability_Communication]]
* [[ATA_85_Circularity_Infrastructure]]
* [[ATA_86_Hydrogen_Infrastructure]]
* [[ATA_88_Thermal_and_Energy_Infrastructure]]
* [[ATA_89_Digital_and_AI_Infrastructure]] (data and AI as enablers of sustainability monitoring)
* [[LC-06_Resources_Finance_Home]] for ESG and financial sustainability hooks

---

## 5. Experience & Impact Flow (Conceptual)

```mermaid
flowchart LR
    Design[Design & Safety\nLC-01 / LC-02]
    Ops[Operations & Services\nLC-03 / XX-00-12]
    Passenger[Passenger Journey & Information\nLC-07A]
    Community[Community & Noise Impact\nLC-07B]
    Sustain[Public Sustainability Narrative\nLC-07C]
    Feedback[Feedback & Improvement\nLC-05 / LC-07]

    Design --> Ops
    Ops --> Passenger
    Ops --> Community
    Ops --> Sustain
    Passenger --> Feedback
    Community --> Feedback
    Sustain --> Feedback
    Feedback --> Design
```

* **Design & Safety:** LC-01/LC-02 define envelopes, safety principles and constraints.
* **Ops & Services:** LC-03 and XX-00-12 define how the system is operated and serviced.
* **Passenger / Community / Sustainability:** LC-07 turns technical and operational content into public-facing materials.
* **Feedback:** Passenger feedback, community input and public perception feed back into design, operations and strategy.

---

## 6. Key ATA Chapters for LC-07

### Passenger Experience & Information

| ATA                                            | System / Domain | LC-07 Focus                                              |
| ---------------------------------------------- | --------------- | -------------------------------------------------------- |
| [[ATA_25_Equipment_and_Furnishings]]           | Cabin equipment | Seats, monuments, cabin layout and comfort               |
| [[ATA_44_Cabin_Systems]]                       | Cabin systems   | IFE, cabin information systems, panels, lighting control |
| [[ATA_33_Lighting]]                            | Lighting        | Cabin and external lighting for comfort and safety cues  |
| [[ATA_38_Water_and_Waste]]                     | Water & waste   | Hygiene, amenities, passenger comfort explanatory layer  |
| [[ATA_21_Air_Conditioning_and_Pressurization]] | ECS             | Cabin comfort explanation (temperature, air quality)     |

### Community & Sustainability

| ATA                                          | System / Domain  | LC-07 Focus                                            |
| -------------------------------------------- | ---------------- | ------------------------------------------------------ |
| [[ATA_02_Ground_Operations_Information]]     | Ground ops info  | How operations appear to airports and communities      |
| [[ATA_06_Dimensions_and_Areas]]              | Geometry         | Airport compatibility, visual footprint                |
| [[ATA_85_Circularity_Infrastructure]]        | Circularity      | Visible circular infrastructure, educational narrative |
| [[ATA_86_Hydrogen_Infrastructure]]           | Hydrogen infra   | H₂ safety & sustainability explanations for the public |
| [[ATA_88_Thermal_and_Energy_Infrastructure]] | Thermal & energy | Energy flows and climate impact narrative              |
| [[ATA_89_Digital_and_AI_Infrastructure]]     | Digital & AI     | Transparency, data-driven reporting, public dashboards |

---

## 7. AI, Transparency & Communication Style

LC-07 leverages LC-04 (Data/AI) and LC-06 (Resources/Finance) to generate:

* **Public dashboards**: noise, emissions, circularity, energy use
* **Plain-language explanations** of complex AI/NN systems and automation
* **Transparent communication** about data usage, privacy, and AI-assisted decision making

Key references:

* [[LC-04_Data_AI_DPP_Home]]
* [[AI_ML_Safety_and_Lifecycle_ATA_95-98]]
* [[CSDB_UI_Views_and_Dashboards]]

When documenting AI/NN from an LC-07 perspective, ensure:

* Avoid technical jargon that is not explained.
* Clearly separate **facts**, **targets**, and **aspirations**.
* Be honest about limitations, uncertainties and ongoing research.

---

## 8. Cross-Channel Interfaces

| Channel                              | Interface with LC-07                                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | Design choices affecting passenger comfort and community impacts                                         |
| [[LC-02_Certification_Home]]         | Certified information, safety messages, and operational limitations shared with passengers and community |
| [[LC-03_Operations_MRO_Home]]        | Operational procedures that shape the passenger journey and community footprint                          |
| [[LC-04_Data_AI_DPP_Home]]           | Data and AI used for dashboards, apps and public reporting                                               |
| [[LC-05_Org_Management_Home]]        | Governance of public communication, ESG reporting, commitments and policies                              |
| [[LC-06_Resources_Finance_Home]]     | Cost and value of passenger experience and community initiatives                                         |
| [[LC-08_Crew_Medical_Home]]          | Crew and medical procedures that impact passenger and community information                              |
| [[LC-09_Agentic_Manufacturing_Home]] | Visible automation and robotics aspects that may require public explanation                              |

---

## 9. Tools & Validators for LC-07

| Tool                         | Purpose                                                          |
| ---------------------------- | ---------------------------------------------------------------- |
| [[Structure_Validator]]      | Check LC-07 documents follow OPT-IN + LC structure               |
| [[Documentation_Validator]]  | Validate metadata, links, applicability and LC tags              |
| Public-Message Checker (TBD) | Check for consistency with safety, certification and ESG wording |

Recommended front-matter additions for LC-07 artefacts:

```yaml
applicability: [LC-07]
lc07_subaudience: LC-07C
audience_type: [Passengers, Community, Public]
linked_ata:
  - ATA_25
  - ATA_44
  - ATA_85
linked_sources:
  - Sustainability_Report
  - Noise_Study
  - Community_Engagement_Plan
```

---

← [[Home]] · [[LC-07A_Passenger_Information_and_Journey]] · [[LC-07B_Community_and_Noise_Impact]] · [[LC-07C_Public_Sustainability_Communication]]

```
```
