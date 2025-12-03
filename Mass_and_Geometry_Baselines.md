```yaml
---
title: Mass & Geometry Baselines
document_id: P-06-08-01
version: 1.0
status: DRAFT
applicability: [LC-01, LC-02, LC-03, LC-06]
audience_type: cross_lifecycle_baseline
linked_axes: [P, T, I]
linked_ata:
  - ATA_06_Dimensions_and_Areas
  - ATA_08_Leveling_and_Weighing
  - ATA_51_Standard_Practices_Structures
  - ATA_53_Fuselage
  - ATA_57_Wings
linked_lc_channels:
  - LC-01
  - LC-02
  - LC-03
  - LC-04
  - LC-05
  - LC-06
confidentiality: INTERNAL_ENGINEERING
system_type: PDDDDS
business_view: DPP&P
---
```

# Mass & Geometry Baselines

**Purpose:** definir la **single source of truth** para las **mass properties** y los **geometry baselines** de la familia AMPEL360 Q100 dentro del marco OPT-IN, y describir cómo estos baselines se gestionan, etiquetan y consumen por todos los canales LC.

Este documento conecta:

- **P-axis:** geometry & weight statements a nivel programa  
- **T-axis:** implementación estructural y de sistemas de la geometría  
- **I-axis:** compatibilidad con infraestructuras y envelopes operacionales  
- **N-axis:** digital twins, modelos y entradas DPP que refieren a masa/geometría  

---

## 1. Mission & Scope

### 1.1 Mission

Proporcionar baselines de programa para:

- **Geometría** de la aeronave (forma externa, layout interno, stationing)  
- **Propiedades de masa** (desglose de pesos, rangos de CG, inercias)  

de forma que:

- Todos los canales LC usen **números y sistemas de referencia coherentes**  
- Estructuras, sistemas y performance trabajen sobre **los mismos baselines**  
- Certificación, operaciones y finanzas tomen decisiones con **referencias alineadas**  

### 1.2 In / Out of Scope

**In scope:**

- Baselines de masa y geometría para:
  - Configuración core Q100  
  - Otros miembros de la familia (Q80, Q120) cuando se definan  
- Sistemas de coordenadas y stationing de referencia  
- Definición de baselines y su **versionado / etiquetado**  
- Reglas de programa sobre cómo se consumen y modifican los baselines  

**Out of scope (referenciado):**

- Diseño estructural detallado (ver [[LC-01A_Airframe_and_Structures]])  
- Asignaciones de masa de sistemas detalladas (LC-01B / contenido ATA 2X–4X)  
- Resultados de performance detallados (ver [[Performance_Framework]])  

---

## 2. Program Variants & Configurations

Los baselines de masa y geometría se definen **por variant** y **por configuration**.

### 2.1 Variant family

Familia actual AMPEL360 BWB H₂ Hy-E:

| Variant | Description                                 | Nominal Capacity | Reference                          |
|---------|---------------------------------------------|------------------|------------------------------------|
| Q80     | Miembro de familia de menor tamaño / alcance | ~80 pax          | [[Variant_Families_Q80_Q100_Q120]] |
| Q100    | Configuración baseline                      | ~100 pax         | [[AMPEL360_Q100_Overview]]         |
| Q120    | Miembro extendido / mayor capacidad         | ~120 pax         | [[Variant_Families_Q80_Q100_Q120]] |

Cada variante tiene:

- Un **geometry baseline ID** (p.ej. `GEOM-Q100-BL01`)  
- Un **mass baseline ID** (p.ej. `MASS-Q100-BL01`)  

Estos IDs se referencian desde:

- Weight statement files  
- Geometry exports (OML, CAD/BIM, meshes)  
- Conjuntos de datos de performance y loads  
- Entradas DPP (ATA 96) y registros de trazabilidad (ATA 98)  

---

## 3. Coordinate Systems & Stationing

Toda la información de masa y geometría debe usar los **reference frames estándar** definidos aquí.

### 3.1 Aircraft body axes

- **X-axis:** longitudinal, positivo hacia delante  
- **Y-axis:** lateral, positivo hacia el ala derecha  
- **Z-axis:** vertical, positivo hacia arriba  

Estos ejes se usan de forma consistente para:

- Modelos CAD / BIM / FEM  
- Análisis de loads y aeroelasticidad  
- Localización de CG e inercias  
- Modelos de dinámica de vuelo y performance  

### 3.2 Stations, waterlines, buttock lines

Stationing estándar de programa:

- **Fuselage Station (FS):** a lo largo de X, origen y paso definidos en ATA 06  
- **Buttock Line (BL):** a lo largo de Y, simetría en BL0  
- **Water Line (WL):** a lo largo de Z  

Definiciones detalladas (orígenes, incrementos, convenciones de signo) se mantienen en:

- [[ATA_06_Dimensions_and_Areas]] — referencias geométricas  
- `ATA_06/06-00_GENERAL/06-00-01_Overview/` — stationing y reference planes  

Todos los drawings, modelos y weight reports deben declarar explícitamente el **reference frame y stationing** utilizados. Cualquier desviación se documenta y justifica.

---

## 4. Geometry Baselines

### 4.1 Baseline components

Cada **geometry baseline** incluye:

1. **Outer Mold Line (OML)**  
   - Forma externa BWB: planforma, camber, thickness distributions  
   - Contornos de ala y centro, leading/trailing edges  

2. **Internal Structural Layout**  
   - Spars, ribs, frames, floor beams, pressure bulkheads  
   - Grandes aperturas (doors, windows, emergency exits)  

3. **Cabin & Payload Layout**  
   - Grid de asientos y mix de clases  
   - Aisles, galleys, lavatories, monuments  
   - Compartimentos de carga y underfloor  

4. **Systems Routing Corridors**  
   - Espacios reservados para sistemas (ductos ECS, harnesses, líneas de H₂, etc.)  

5. **Interfaces con Infraestructuras y GSE**  
   - Altura y posición de puertas vs. suelo  
   - Puntos de parking, mooring y jacking  
   - Clearances para pasarelas, H₂ refueling, rutas de GSE  

### 4.2 Directory structure & assets

Para cada geometry baseline ID, los assets de referencia viven bajo **P-axis + T-axis**:

```text
OPT-IN_FRAMEWORK/
└── P-PROGRAM/
    └── ATA_06-DIMENSIONS_AND_AREAS/
        └── 06-00_GENERAL/
            └── 06-00-04_Design/
                └── ASSETS/
                    ├── OML/
                    │   ├── GEOM-Q100-BL01_OML_SurfaceExport.step
                    │   ├── GEOM-Q100-BL01_OML_Mesh.stl
                    │   └── ...
                    ├── LAYOUTS/
                    │   ├── GEOM-Q100-BL01_Cabin_Layout.dxf
                    │   └── GEOM-Q100-BL01_Doors_Windows.svg
                    └── REFS/
                        ├── GEOM-Q100-BL01_Stationing_Definition.md
                        └── GEOM-Q100-BL01_Change_Log.md
````

Los detalles de implementación estructural se refinan en:

* [[ATA_51_Standard_Practices_Structures]]
* [[ATA_53_Fuselage]]
* [[ATA_57_Wings]]

con sus propios `XX-00-04_Design` y `XX-00-06_Engineering`.

### 4.3 Geometry baseline change control

Cualquier cambio a un geometry baseline:

* Debe seguir la **Documentation_Management_Policy** de programa
* Requiere:

  * Impact analysis (LC-01E performance, LC-02 safety, LC-03 operations)
  * Actualización de ficheros en `ASSETS/` y referencias en [[Performance_Framework]]
  * Nuevo o actualizado tag `GEOM-*` en `XX-00-11_EIS_Versions_Tags`

---

## 5. Mass Properties Baselines

### 5.1 Definitions

El mass baseline define:

* **Global weight points**

  * Minimum Operating Weight (MOW)
  * Operational Empty Weight (OEW)
  * Maximum Zero Fuel Weight (MZFW)
  * Maximum Take-Off Weight (MTOW)
  * Maximum Landing Weight (MLW)

* **Mass breakdown** por:

  * Structure
  * Systems
  * Propulsión y energy storage
  * Furnishings & equipment
  * Operating items
  * Payload

* **Rangos de CG** para:

  * OEW
  * Configuraciones operativas típicas
  * Límites de despacho

* **Inercias** (Ixx, Iyy, Izz, Ixy, Ixz, Iyz) en condiciones de referencia.

### 5.2 Weight statement structure

Los weight statements de programa se almacenan en formatos machine-readable y human-readable, por variante y baseline ID.

Estructura típica:

```text
OPT-IN_FRAMEWORK/
└── P-PROGRAM/
    └── MASS_PROPERTIES/
        ├── MASS-Q100-BL01_Weight_Statement.parquet
        ├── MASS-Q100-BL01_Weight_Statement.csv
        ├── MASS-Q100-BL01_Weight_Statement.md
        └── MASS-Q100-BL01_Change_Log.md
```

El `.md` debe incluir como mínimo:

* Definiciones y referencias (sistemas de coordenadas, loading conditions)
* Tablas de mass breakdown
* Envolventes de CG y gráficos (plots en `ASSETS/`)
* Enlaces a artefactos de **loads, performance y certification**

### 5.3 Link to loads, performance & certification

Los mass baselines se usan por:

* LC-01E (Integration & Performance) vía [[Performance_Framework]]
* LC-02 (Certification) para:

  * Definición de loads y safety assessments
  * Cumplimiento de weight limits, controllability y performance
* LC-03 (Operations) para:

  * Limitaciones de despacho y políticas de masa operativa

Este documento es el **anchor de programa** para estos usos downstream.

---

## 6. Consumption by LC Channels

### 6.1 LC-01 — Design & Systems Engineering

* LC-01A usa los baselines para:

  * Sizing estructural, modelos FEM, distribuciones de masa/rigidez
* LC-01B usa los baselines para:

  * Mass budgets de sistemas y envelopes de routing
* LC-01E usa los baselines para:

  * Cases de performance, definición de misiones, sizing de fuel/H₂

Los cambios de geometría/masa disparan bucles de **re-validación** en estos subcanales.

### 6.2 LC-02 — Certification & Authorities

* Usa los baselines de masa y geometría como **assumptions** en:

  * FHA/PSSA/SSA (masa y geometría en el contexto de hazards)
  * Performance de vuelo, despegue/aterrizaje, climb requirements
  * Cumplimiento de resistencia estructural y flutter

Cualquier actualización de baseline debe reflejarse en:

* [[XX-00-02_Safety]]
* [[XX-00-10_Certification]]
* [[LC-02_Certification_Home]]

### 6.3 LC-03 — Operations & MRO

* Flight ops (LC-03A) usan:

  * Rangos de Weight & Balance y procedimientos derivados de los baselines
* Ground ops (LC-03B) usan:

  * Geometry envelope para compatibilidad de stand, turnarounds, rutas GSE
* MRO (LC-03C) usan:

  * Masas de componentes y localizaciones para accesos, jacking, tooling

Enlaces:

* [[LC-03_Operations_MRO_Home]]
* [[MRO_Tasks_and_Workcards]]

### 6.4 LC-06 — Resources & Finance

* Usa los baselines de masa y geometría para:

  * Estimar coste estructural y de sistemas (masa como proxy de coste)
  * Evaluar impacto de decisiones de diseño en **industrialización y coste recurrente**

Los baselines alimentan:

* [[LC-06A_Costing_and_Business_Cases]]
* [[LC-06B_Supply_Chain_and_Industrialization]]

---

## 7. Digital Twins, DPP & Traceability

Los baselines de masa y geometría son inputs **core** del ecosistema digital:

* **Digital twins**

  * Sets de parámetros de masa y geometría en modelos de simulación
  * Referenciados desde assets de [[LC-04_Data_AI_DPP_Home]]

* **Entradas DPP (ATA 96)**

  * Cada aeronave / asset mayor referencia:

    * `geometry_baseline_id: GEOM-Q100-BL01`
    * `mass_baseline_id: MASS-Q100-BL01`

* **Traceability & audit (ATA 98)**

  * Cambios de baselines se registran como:

    * Entradas de versión en `XX-00-11_EIS_Versions_Tags`
    * Eventos en logs de trazabilidad vinculados a impactos en LC-02/03/06

---

## 8. Governance & Change Management

Cualquier propuesta de cambio en un mass o geometry baseline debe:

1. Levantarse como **formal change proposal** (ECR/ECO-style)
2. Incluir impact assessment para:

   * LC-01 (design/performance)
   * LC-02 (certification)
   * LC-03 (operations & MRO)
   * LC-06 (cost & industrialisation)
3. Documentarse en:

   * Baseline change logs (GEOM/MASS `*_Change_Log.md`)
   * [[Versioning_and_EIS_Tagging]]
   * Dashboards de programa (vistas LC-05/LC-06)

Policies de referencia:

* [[Documentation_Management_Policy]]
* [[Classification_and_Metadata_Rules]]

### 8.1 Automated Guardrails (CI Watchdogs)

El preanálisis de consistencia entre baselines y documentos de ingeniería se implementa mediante **dos watchdogs de CI** que actúan como guardarraíles automáticos:

#### 8.1.1 Mass Properties Watchdog

* Script: `tools/ci/mass_properties_watchdog.py`

* Baseline de referencia:

  ```text
  OPT-IN_FRAMEWORK/
  └── I-INFRASTRUCTURES/
      └── ATA_02-OPERATIONS_INFORMATION/
          └── 02-10-00_AIRCRAFT_GENERAL_DATA/
              └── 01_OVERVIEW/
                  └── baseline_mass_properties.json
  ```

* Fuentes actuales (engineering docs):

  ```text
  OPT-IN_FRAMEWORK/
  └── I-INFRASTRUCTURES/
      └── ATA_02-OPERATIONS_INFORMATION/
          └── 02-10-00_AIRCRAFT_GENERAL_DATA/
              └── 06_ENGINEERING/
                  └── ANALYSIS_REPORTS/
                      └── MASS/
                          ├── Mass_Breakdown_Analysis.md
                          └── CG_Envelope_Analysis.md
  ```

* Parámetros vigilados (extraídos vía regex):

  * `mtow_kg`, `oew_kg`, `mzfw_kg`, `mlw_kg`
  * `max_fuel_mass_kg`, `max_payload_kg`
  * `cg_forward_limit_percent_mac`, `cg_aft_limit_percent_mac`

* Comportamiento:

  * Compara cada valor con `baseline_mass_properties.json` con `TOLERANCE_ABS = 1e-6`

  * Ignora claves de metadata (`version`, `last_updated`)

  * Si detecta desviaciones:

    * Hace `exit(1)` → **falla el job de CI**

    * Genera `cd/mass/mass_properties_deviations_report.md` con tabla:

      ```markdown
      | Parameter | Baseline | Current | Δ |
      ```

    * Incluye sección **Next Actions** orientada a ECR para 02-10-00

  * En caso de error (fichero faltante, regex no matchea) genera una fila `INTERNAL_ERROR:*` para hacer visible el problema de configuración.

#### 8.1.2 Geometry Baseline Watchdog

* Script: `tools/ci/geometry_baseline_watchdog.py`

* Baseline de referencia:

  ```text
  OPT-IN_FRAMEWORK/
  └── I-INFRASTRUCTURES/
      └── ATA_02-OPERATIONS_INFORMATION/
          └── 02-11-00_AIRCRAFT_DIMENSIONS_GEOMETRY/
              └── 01_OVERVIEW/
                  └── baseline_dimensions.json
  ```

* Fuentes actuales (engineering docs):

  ```text
  OPT-IN_FRAMEWORK/
  └── I-INFRASTRUCTURES/
      └── ATA_02-OPERATIONS_INFORMATION/
          └── 02-11-00_AIRCRAFT_DIMENSIONS_GEOMETRY/
              └── 06_ENGINEERING/
                  └── ANALYSIS_REPORTS/
                      ├── AERODYNAMIC/
                      │   └── Lift_Distribution_Analysis.md
                      ├── STRUCTURAL/
                      │   └── Pressure_Vessel_Analysis.md
                      └── CLEARANCE/
                          └── Ground_Clearance_Calculations.md
  ```

* Parámetros vigilados:

  * De `Lift_Distribution_Analysis.md`:

    * `wingspan_m`, `wing_area_m2`, `aspect_ratio`, `cruise_sweep_deg`
  * De `Pressure_Vessel_Analysis.md`:

    * `pressure_vessel_equiv_radius_m`, `overall_length_m`, `center_body_depth_m`
  * De `Ground_Clearance_Calculations.md`:

    * `mlg_height_m`, `nlg_height_m`, `wheelbase_m`, `mlg_track_m`

* Comportamiento:

  * Compara contra `baseline_dimensions.json` con `TOLERANCE_ABS = 1e-6`
  * Ignora `version`, `last_updated` y objetos anidados como `coordinate_system`
  * En caso de desviación:

    * `exit(1)` → fallo de CI
    * Escribe `cd/geometry/geometry_deviations_report.md` con tabla de deltas
  * En errores de lectura/parsing, genera igualmente un informe con `INTERNAL_ERROR:*` y falla CI.

#### 8.1.3 Integración en CI (ejemplo)

```yaml
jobs:
  baseline-watchdogs:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Mass Properties Baseline Watchdog
        run: python tools/ci/mass_properties_watchdog.py

      - name: Geometry Baseline Watchdog
        run: python tools/ci/geometry_baseline_watchdog.py
```

**Resultado del preanálisis:**

* El **conjunto mínimo** de parámetros críticos de masa y geometría está formalmente enlazado a sus fuentes (`baseline_*.json` + reports `.md`).
* Cualquier modificación “silenciosa” en los reports dispara CI, obliga a **ECR**, y documenta la desviación en `cd/mass` o `cd/geometry`.
* Se garantiza coherencia entre:

  * Baselines de programa (P-axis/I-axis)
  * Documentos de ingeniería (LC-01)
  * Artefactos de certification, ops y finance (LC-02, LC-03, LC-06).

---

## 9. Quick Reference

| Topic               | Entry                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| Program overview    | [[AMPEL360_Q100_Overview]]                                              |
| Family variants     | [[Variant_Families_Q80_Q100_Q120]]                                      |
| Geometry references | [[ATA_06_Dimensions_and_Areas]]                                         |
| Mass references     | MASS-QXX-BL** files under `P-PROGRAM/MASS_PROPERTIES`                   |
| Performance         | [[Performance_Framework]]                                               |
| Structures          | [[LC-01A_Airframe_and_Structures]]                                      |
| Operations & MRO    | [[LC-03_Operations_MRO_Home]]                                           |
| DPP & traceability  | [[ATA_96_Digital_Product_Passport]] · [[ATA_98_Traceability_and_Audit]] |

---

← [[AMPEL360_Q100_Overview]] · [[Performance_Framework]] · [[LC-01_Design_Engineering_Home]]

```
::contentReference[oaicite:0]{index=0}
```
