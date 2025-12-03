```yaml
---
title: XX-00-01 — Overview
document_id: XX-00-01_Overview
version: 1.0
status: BASELINE
axis: [O, P, T, I, N]
lifecycle_folder: XX-00-01_Overview
applicability: [LC-01, LC-02, LC-03, LC-05]
audience_type: cross_lifecycle_baseline
confidentiality: INTERNAL_ENGINEERING
system_type: PDDDDS
business_view: DPP&P
---
```

# XX-00-01 — Overview

**Purpose:**  
La carpeta `XX-00-01_Overview` establece la **visión común, límites y contexto** de cualquier capítulo ATA `XX` dentro del marco OPT-IN.  
Es el **punto de entrada oficial** para entender:

- Qué cubre el capítulo
- Qué no cubre
- Cómo se relaciona con el resto del avión, infraestructuras y mundo digital
- Qué variantes, configuraciones y estados de programa aplican

Esta página define el **patrón general** que se aplica a **todos los capítulos ATA** (`XX` = 02, 06, 21, 27, 53, 95, etc.).

---

## 1. Rol de XX-00-01_Overview en el ciclo de vida

`XX-00-01_Overview` responde a la pregunta:

> “Antes de entrar en Safety, Requirements, Design o V&V de `ATA_XX`,  
> ¿qué necesito saber para entender **de qué sistema estamos hablando** y en qué contexto?”

Su rol principal:

- Proveer **una narrativa única** del sistema / dominio `ATA_XX`
- Alinear **todos los LC channels** en:
  - alcance,
  - límites físicos y funcionales,
  - variantes,
  - supuestos de programa.
- Actuar como **“portada”** del capítulo ATA dentro del PDDDDS.

---

## 2. Audiencias y canales (LC)

### 2.1 Canales principales

| Canal | Rol en XX-00-01_Overview                                         |
|-------|-------------------------------------------------------------------|
| LC-01 – Design & Systems Engineering   | Entender sistema, límites y contexto técnico                     |
| LC-02 – Certification & Authorities    | Ver alcance y interfaces para definir basis y safety context      |
| LC-03 – Operations & MRO               | Entender el sistema desde la perspectiva operativa y de MRO       |
| LC-05 – Org & Management               | Obtener una visión clara y sintetizada del sistema ATA_XX         |
| LC-04 – Data, AI & DPP                 | Identificar qué datos y modelos describen el sistema              |
| LC-06 – Resources & Finance            | Contextualizar costes y esfuerzos asociados al dominio ATA_XX     |

### 2.2 Metadatos de aplicabilidad

En todos los documentos dentro de `XX-00-01_Overview` se recomienda usar:

```yaml
applicability: [LC-01, LC-02, LC-03, LC-05]
lifecycle_folder: XX-00-01_Overview
axis: <O|P|T|I|N>
ata: XX
````

Esto permite que el CSDB y la UI de PDDDDS muestren el documento como **“Overview slot”** en la programación documental de todos los canales relevantes.

---

## 3. Contenido esperado en XX-00-01_Overview

La carpeta `XX-00-01_Overview` debe contener **contenido estable, sin ruido**, que cambie solo cuando cambie de verdad el sistema.

### 3.1 Documentos mínimos recomendados

Se recomienda al menos:

1. **XX-00-01-001_System_Overview.md**

   * Descripción textual del sistema / dominio `ATA_XX`
   * Objetivos principales y funciones
   * Ubicación física y lógica en el avión / infraestructura / red digital
   * Resumen de variantes y configuraciones relevantes

2. **XX-00-01-002_Scope_and_Boundaries.md**

   * Límites del sistema:

     * Qué está **dentro** del alcance de `ATA_XX`
     * Qué está **fuera** y se trata en otros ATA
   * Diagrama de alto nivel (bloques, interfaces con otros ATA)
   * Tabla de “inclusiones/exclusiones”

3. **XX-00-01-003_Stakeholders_and_Use_Cases.md**

   * Stakeholders clave:

     * diseño, certificación, operaciones, MRO, pasajeros, proveedores, agentes
   * Use-cases principales (operacionales, de mantenimiento, de datos, de AI)
   * Relación con LC channels (qué rol juega cada audiencia en este ATA)

4. **XX-00-01-004_Program_and_Variant_Context.md**

   * Relación del sistema con los **variants** (Q80/Q100/Q120)
   * Diferencias de alcance/función según variante
   * Dependencias de programa (hitos, readiness, entregables clave)

5. **ASSETS/** (subcarpeta)

   * Diagramas de alto nivel:

     * System overview block diagram
     * Context diagram (interfaces con otros ATA)
   * Imágenes o esquemas de overview (no detallados, pero claros)

Estructura ejemplo:

```text
XX-00-01_Overview/
├── XX-00-01-001_System_Overview.md
├── XX-00-01-002_Scope_and_Boundaries.md
├── XX-00-01-003_Stakeholders_and_Use_Cases.md
├── XX-00-01-004_Program_and_Variant_Context.md
└── ASSETS/
    ├── XX-00-01-A-001_System_Overview_Diagram.svg
    └── XX-00-01-A-002_Context_Diagram.svg
```

---

## 4. Estructura recomendada de “System Overview”

### 4.1 Secciones clave para XX-00-01-001_System_Overview.md

Se recomienda que cada documento de overview de sistema siga este patrón:

1. **System Identity**

   * Nombre del sistema
   * Código ATA `XX`
   * Eje(s) OPT-IN relevantes (`O/P/T/I/N`)
   * Versión / estado de programa

2. **Mission & Role**

   * ¿Qué función cumple el sistema en el avión / infraestructura / ecosistema?
   * ¿Cómo contribuye a seguridad, eficiencia, confort, sostenibilidad?

3. **Functional Description (High Level)**

   * Funciones principales (bullets claros, sin entrar en diseño detallado)
   * Modos de operación principales (normal, degradado, emergencia)
   * Interacciones principales con otros sistemas (sin detallar señales)

4. **Physical & Logical Location**

   * Dónde está localizado el sistema:

     * Zonas del avión, secciones de fuselaje/bwb, racks, infraestructuras externas
   * Cómo se organiza lógicamente:

     * bloques funcionales, segmentos físicos, nodos de red, etc.

5. **Variants & Configurations**

   * Cómo cambia el sistema entre Q80/Q100/Q120
   * Diferencias de capacidad, arquitectura, performance, equipamiento

6. **High-Level Interfaces**

   * Lista resumida de interfaces con otros ATA / infraestructuras:

     * “Interactúa con ATA 24 para energía”
     * “Interactúa con ATA 27 para comandos de control”
   * El detalle se desarrolla luego en `XX-00-05_Interfaces` y buckets 20/40/50/etc.

---

## 5. Relación con el resto de lifecycle folders

`XX-00-01_Overview` es el **punto de entrada** que alimenta al resto de carpetas:

* **Hacia Safety (XX-00-02_Safety)**
  Proporciona:

  * Descripción funcional de alto nivel
  * Limitaciones y supuestos clave
  * Modos de operación para FHA/PSSA

* **Hacia Requirements (XX-00-03_Requirements)**
  La descripción de overview se refina en requisitos:

  * Lo que aquí se enuncia como “funciones clave”
  * Allí se codifica como requisitos medibles y trazables

* **Hacia Design (XX-00-04_Design)**
  El overview fija:

  * El vocabulario de subsistemas y bloques
  * Los conceptos que luego se detallan en arquitecturas y esquemas

* **Hacia V&V (XX-00-07_V_AND_V)**
  El overview define:

  * El contexto operativo contra el que se planifican escenarios y casos de test

* **Hacia Ops & Sustain (XX-00-14_Ops_Std_Sustain)**
  El overview establece:

  * La forma en que el sistema debe ser entendido por operaciones y MRO

---

## 6. Integración con OPT-IN y ATA

Cada `XX-00-01_Overview` debe dejar claro:

1. **Eje(s) OPT-IN relevantes**

   * `O`: si el dominio define políticas, procedimientos u organización
   * `P`: si impacta en geometría, dimensiones, general data de programa
   * `T`: si es un sistema de a bordo (Technology)
   * `I`: si depende de infraestructuras externas (aeropuertos, H₂, redes)
   * `N`: si tiene fuerte componente digital/NN/DPP

2. **ATA Chapter Position**

   * `ATA_XX-<DESCRIPTION>` con enlace a:

     * [[ATA_XX_<Description>]] correspondiente
   * Relación con otros ATA:

     * upstream/downstream, dependencias clave

Ejemplo de bloque dentro de un overview específico:

```markdown
**OPT-IN Axes:** T, I  
**ATA Position:** ATA_21 — Air Conditioning & Pressurization  
**Key Dependencies:** ATA_24 (Electrical Power), ATA_36 (Pneumatics), ATA_02 (Infrastructures)
```

---

## 7. Reglas de calidad y validación

Para todos los documentos en `XX-00-01_Overview` se aplican las siguientes reglas:

1. **Estabilidad**

   * El contenido debe cambiar pocas veces; se actualiza solo cuando cambia

     * el alcance del sistema,
     * la arquitectura de alto nivel,
     * el contexto de programa.

2. **Claridad para múltiples audiencias**

   * Debe ser entendible por:

     * ingenieros de sistema,
     * certificación,
     * operaciones/MRO,
     * gestión de programa.
   * Sin jerga innecesaria; las definiciones específicas se remiten a [[Glossary]].

3. **Coherencia con metadatos**

   * `axis`, `ata`, `lifecycle_folder` y `applicability` deben estar siempre presentes
   * Debe enlazar a:

     * [[Lifecycle_Folders]],
     * [[Cross-ATA_Buckets]],
     * el ATA específico (`ATA_XX_*`) del sistema.

4. **Validación automática**

   El `Structure_Validator` debe comprobar para `XX-00-01_Overview`:

   * Existencia de:

     * `XX-00-01-001_System_Overview.md`
     * `XX-00-01-002_Scope_and_Boundaries.md`
   * Presencia de metadatos mínimos en cada `.md`
   * Estructura de `ASSETS/` consistente con naming rules

---

## 8. Ejemplo de instanciación (ATA 21)

Para `ATA_21-AIR_CONDITIONING_AND_PRESSURIZATION`:

```text
T-TECHNOLOGY_AMEDEOPELLICCIA-ON_BOARD_SYSTEMS/
└── M-MECHANICS/
    └── ATA_21-AIR_CONDITIONING_AND_PRESSURIZATION/
        └── 21-00_GENERAL/
            └── 21-00-01_Overview/
                ├── 21-00-01-001_System_Overview.md
                ├── 21-00-01-002_Scope_and_Boundaries.md
                ├── 21-00-01-003_Stakeholders_and_Use_Cases.md
                ├── 21-00-01-004_Program_and_Variant_Context.md
                └── ASSETS/
                    ├── 21-00-01-A-001_ECS_System_Overview_Diagram.svg
                    └── 21-00-01-A-002_ECS_Context_Diagram.svg
```

En los metadatos de `21-00-01-001_System_Overview.md`:

```yaml
---
document_id: 21-00-01-001
title: ATA 21 — ECS System Overview
axis: [T]
ata: 21
lifecycle_folder: 21-00-01_Overview
applicability: [LC-01, LC-02, LC-03, LC-05, LC-04]
confidentiality: INTERNAL_ENGINEERING
system_type: PDDDDS
business_view: DPP&P
---
```

---

## 9. Quick Reference

| Tema                      | Entrada                                                                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Lifecycle folders (01–14) | [[Lifecycle_Folders]]                                                                                                            |
| Buckets (10–90)           | [[Cross-ATA_Buckets]]                                                                                                            |
| OPT-IN axes               | [[OPT-IN_Framework]]                                                                                                             |
| ATA chapter navigation    | [[ATA_Chapter_Guide]]                                                                                                            |
| Glossario / terminología  | [[Glossary]]                                                                                                                     |
| Ejemplo de mass/geometry  | [[Mass_and_Geometry_Baselines]]                                                                                                  |
| Canales LC                | [[LC-01_Design_Engineering_Home]] · [[LC-02_Certification_Home]] · [[LC-03_Operations_MRO_Home]] · [[LC-05_Org_Management_Home]] |

---

← [[Lifecycle_Folders]] · [[OPT-IN_Framework]] · [[ATA_Chapter_Guide]]

```
::contentReference[oaicite:0]{index=0}
```
