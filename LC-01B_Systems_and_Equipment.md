## **Sub-Environment:** Design & Systems Engineering
## **Primary Audience:** Systems & Equipment Engineering (ATA 2X–3X)

*Canal dedicado al diseño, integración y verificación de **sistemas y equipos de a bordo** del AMPEL360 Q100 en el contexto de la OPT-IN Framework.*

---

## 1. Your Mission

Definir, integrar y demostrar la idoneidad de los **sistemas y equipos** (ATA 2X–3X + asociados) para que:

* Cumplan requisitos funcionales y de seguridad
* Sean integrables en la arquitectura BWB H₂ Hy-E
* Sean mantenibles y operacionalmente viables para LC-03
* Sean trazables hacia certificación (LC-02) y DPP/NN (LC-04)

---

## 2. Primary Content Areas

### 2.1 Lifecycle Folders (XX-00) dominantes para Systems & Equipment

| Folder                             | Propósito en LC-01B                                          | Contenido típico                                                    |
| ---------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------- |
| [[XX-00-01_Overview]]              | Contexto, límites de sistema, relaciones con otros ATA       | System scope, block diagrams de alto nivel                          |
| [[XX-00-03_Requirements]]          | Requisitos de sistema, allocation y trazabilidad             | Functional & performance reqs, NFRs, mats de trazabilidad           |
| [[XX-00-04_Design]]                | Arquitecturas de sistema, esquemas, layouts                  | P&IDs, wiring diagrams, functional architecture, modos de operación |
| [[XX-00-05_Interfaces]]            | Interfaces internas/externas (físicas, eléctricas, de datos) | ICDs, harness interfaces, data contracts, timing, protocolos        |
| [[XX-00-06_Engineering]]           | Análisis y trade-offs                                        | Thermal, reliability, redundancy, FMEA, análisis de capacidad       |
| [[XX-00-07_V_AND_V]]               | V&V de sistema                                               | VVPs, test procedures, test reports, coverage vs requisitos         |
| [[XX-00-13_Subsystems_Components]] | Catálogo de equipos, LRU, SRU                                | Listas de equipos, kits, variantes, BOM de sistema                  |

Estos folders se combinan con **buckets** para estructurar el detalle de cada ATA de sistemas.

---

## 3. Cross-ATA Buckets relevantes para LC-01B

| Bucket                   | Uso en Systems & Equipment                                   | Ejemplos                                                                |
| ------------------------ | ------------------------------------------------------------ | ----------------------------------------------------------------------- |
| [[XX-20_Subsystems]]     | Definición de sistemas funcionales y sus variantes           | “21-20-01_ECS_Core_System”, “24-20-03_DC_Distribution_System”           |
| [[XX-40_Software]]       | SW embebido, control, BITE, diagnósticos                     | Controladores ECS, control H₂, FCS/brakes integration, FADEC-equivalent |
| [[XX-50_Structures]]     | Soportes, racks, carenados donde van equipos                 | Equipment racks, avionics bays, mounting brackets                       |
| [[XX-60_Storages]]       | Volúmenes que contienen medios o fluídos de sistema          | Tanques H₂, tanques agua/waste, reservoirs hidráulicos                  |
| [[XX-80_Energy]]         | Interfaces energía-sistemas (HVDC, LVDC, térmica)            | Conversores, buses, alimentación de equipos                             |
| [[XX-30_ANCHORS]]        | Sostenibilidad, reparabilidad y LCA de equipos y subsistemas | Reparación módulo vs reemplazo, rutas de reciclaje, circularidad        |
| [[XX-90_Tables_Schemas]] | Tablas, catálogos, schemas de datos y de equipos             | Catálogo de equipos, SDS, schemas de parámetros de sistema              |

---

## 4. Key ATA Chapters for LC-01B

### 4.1 Core Systems & Equipment (T-axis)

| ATA                                            | Sistema                                                 | Foco LC-01B                                                          |
| ---------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------- |
| [[ATA_21_Air_Conditioning_and_Pressurization]] | ECS, presión cabina, calidad aire                       | Arquitectura ECS, packs, ducting, válvulas, control ECS              |
| [[ATA_22_Auto_Flight]]                         | Auto Flight / AP / AT                                   | Leyes de control a nivel sistema, modos, lógica, integración con FCS |
| [[ATA_23_Communications]]                      | COM (VHF, satcom, intercom, PA)                         | Sistemas de audio, antennas, routing, equipos de cabina              |
| [[ATA_24_Electrical_Power]]                    | Generación, distribución, conversión eléctrica          | HVDC/LVDC, conversores, PDBs, celdas H₂ → bus eléctrico              |
| [[ATA_25_Equipment_and_Furnishings]]           | Equipamiento cabina, galleys, monuments                 | Configs de equipos, integración con ECS, energía, safety             |
| [[ATA_26_Fire_Protection]]                     | Detec/extinción incendios                               | Lógica de zonas, sensores, botellas, routing de tuberías             |
| [[ATA_27_Flight_Controls]]                     | FCS (sistemas y equipos, no control laws SW detallados) | Actuadores, PCUs, sensores, hidráulica/electro-actuación             |
| [[ATA_28_Fuel_and_Hydrogen_Systems]]           | Fuel/H₂ sistemas                                        | BOP H₂, válvulas, piping, sensores, seguridad                        |
| [[ATA_29_Hydraulic_Power]]                     | Potencia hidráulica                                     | Bombas, manifolds, acumuladores, routing                             |
| [[ATA_30_Ice_and_Rain_Protection]]             | Anti-ice, de-ice, protección lluvia                     | Lógica de zonas, equipos de anti-ice, consumo energético             |
| [[ATA_31_Indicating_and_Recording]]            | Instrumentación, registrar datos                        | Displays, sensores, data concentrators                               |
| [[ATA_32_Landing_Gear]]                        | Gear y sistemas asociados                               | Actuación gear, steering, brakes a nivel system/equipment            |
| [[ATA_33_Lighting]]                            | Luz externa/interna                                     | Circuitos, equipos, drivers, integración con PAX & crew              |
| [[ATA_34_Navigation]]                          | NAV systems                                             | IRS, GNSS, radios navegación, integrated nav systems                 |
| [[ATA_35_Oxygen]]                              | O₂ tripulación y pax                                    | Botellas, generadores, masks, routing                                |
| [[ATA_36_Pneumatics]]                          | Sistemas neumáticos                                     | Redes, válvulas, interfaces ECS/H₂                                   |
| [[ATA_38_Water_and_Waste]]                     | Agua limpia/waste                                       | Tanques, bombas, válvulas, routing                                   |
| [[ATA_49_APU]]                                 | APU / fuente auxiliar (si aplica)                       | Integración energética y de servicios con el resto del sistema       |

Otros ATA de estructura (53, 57, etc.) interactúan con LC-01B a través de:

* Soportes de equipos
* Routing de ductos, harness, piping
* Interfaces físicas definidas en [[XX-00-05_Interfaces]] y [[XX-50_Structures]]

---

## 5. Typical Engineering Flow in LC-01B

### 5.1 Requirements → Architecture → Interfaces → V&V

1. **Requirements (XX-00-03)**

   * Recoger requisitos de programa, certificación (LC-02) y operaciones (LC-03)
   * Definir requisitos de sistema (funcionales, performance, safety inputs)

2. **Architecture & Design (XX-00-04 + XX-20_Subsystems)**

   * Definir arquitectura funcional y física para cada sistema
   * Describir modos de operación, degradación, redundancia

3. **Interfaces (XX-00-05)**

   * Definir ICDs eléctricos, de datos, mecánicos, térmicos
   * Alinear con LC-04 (data schemas, NN inputs/outputs) y LC-09 (manufacturing)

4. **Engineering Analyses (XX-00-06)**

   * Thermal, reliability, availability, loads de sistema, trade-offs
   * Evaluaciones de impacto energético (con [[Performance_Framework]])

5. **V&V (XX-00-07)**

   * VVPs, procedimientos, resultados
   * Asegurar trazabilidad Requirements ↔ Tests ↔ Evidencias (LC-02 cruzado)

---

## 6. Cross-Channel Interfaces

| Canal                                | Interacción con LC-01B                                                                                   |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| [[LC-01_Design_Engineering_Home]]    | LC-01B es sub-bloque central (Systems & Equipment)                                                       |
| [[LC-02_Certification_Home]]         | Usa arquitecturas y análisis de LC-01B para FHA/PSSA/SSA y MoC                                           |
| [[LC-03_Operations_MRO_Home]]        | Recibe características de operabilidad, mantenibilidad y tareas MRO                                      |
| [[LC-04_Data_AI_DPP_Home]]           | Consume interfaces de datos, estados del sistema, sensores y actuadores como fuentes/targets de NN y DPP |
| [[LC-05_Org_Management_Home]]        | Usa hitos de diseño de sistemas & readiness de equipos para status PMO                                   |
| [[LC-06_Resources_Finance_Home]]     | Usa mass/cost de equipos, opciones de proveedor y configuraciones                                        |
| [[LC-09_Agentic_Manufacturing_Home]] | Define restricciones de diseño para manufactura, routing, test rigs                                      |

---

## 7. Artefacts & Templates

Recomendado para LC-01B:

* Plantillas de:

  * **System Design Specification** por ATA (21, 24, 28, etc.)
  * **ICD** (físico, eléctrico, de datos)
  * **System V&V Plan**
  * **System FMEA / RBD**

* Ubicación típica:

  * `XX-20_Subsystems/<ATA-specific>/SPEC/`
  * `XX-00-05_Interfaces/ICD/`
  * `XX-00-07_V_AND_V/`

Herramientas de validación:

* [[Structure_Validator]] — cumplimiento estructura OPT-IN
* [[Documentation_Validator]] — headers, metadatos, links
* [[CI_Component_ID_Validator]] — IDs de equipos/CI coherentes con naming rules

---

## 8. Quick Reference

| Tema                     | Entrada                                            |
| ------------------------ | -------------------------------------------------- |
| Contexto LC-01           | [[LC-01_Design_Engineering_Home]]                  |
| Mass & geometry baseline | [[Mass_and_Geometry_Baselines]]                    |
| Performance              | [[Performance_Framework]]                          |
| ATA systems core         | ATA 21–38, 49 (ver lista arriba)                   |
| Interfaces de datos      | [[XX-00-05_Interfaces]] · [[XX-90_Tables_Schemas]] |
| Software de sistemas     | [[XX-40_Software]]                                 |
| MRO & tasks              | [[MRO_Tasks_and_Workcards]]                        |

---

← [[LC-01_Design_Engineering_Home]] · [[Technology_Subsystems_Index]] · [[ATA_21_Air_Conditioning_and_Pressurization]]

---

**AMPEL360 Q100 — OPT-IN Framework Documentation**
This document is part of the AMPEL360-BWB-H2-Hy-E structured documentation system.
All content complies with the OPT-IN axes (O–P–T–I–N), ATA/iSpec hierarchy, and the mandatory XX-00 lifecycle skeleton.

© AMPEL360 Program — All rights reserved.
Use of this document is restricted to authorized stakeholders and governed by the AMPEL360 Documentation Management Policy.
