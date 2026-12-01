<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Test Design — Carpool Feature"/>

[![Test Design](https://img.shields.io/badge/Test%20Design-Equivalence%20%26%20BVA-2E5FA3?style=flat-square&labelColor=000000)](.) [![Status](https://img.shields.io/badge/Status-Complete-3fb950?style=flat-square&labelColor=000000)](.) [![Test Cases Designed](https://img.shields.io/badge/Test%20Cases-7-58a6ff?style=flat-square&labelColor=000000)](.) [![Gray Areas](https://img.shields.io/badge/Gray%20Areas-3-ffb86c?style=flat-square&labelColor=000000)](.)

</div>

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

<a id="-at-a-glance--en-resumen"></a>
<img src=".github/readme/s01.svg" width="100%" alt="At a glance · En resumen"/>

| Field · Campo | Detail · Detalle |
|---|---|
| **Type · Tipo** | Test design (pre-development) · Diseño de pruebas (antes del desarrollo) |
| **Context · Contexto** | TripleTen QA Engineering bootcamp, Sprint 2 |
| **Tools · Herramientas** | Excel, Markdown |
| **Scope · Alcance** | Carpool feature requirements · Requisitos de la función Carpool |
| **Result · Resultado** | 7 test cases, 14 equivalence classes, 3 gray areas found · 7 casos, 14 clases de equivalencia, 3 zonas grises detectadas |
| **Skills · Habilidades** | Equivalence partitioning, boundary value analysis, requirements review · Clases de equivalencia, valores límite, revisión de requisitos |

<a id="-english"></a>
<img src=".github/readme/s02.svg" width="100%" alt="English"/>


### The Problem

**Urban Routes** was building a Carpool feature — but the requirements had holes.

The spec defined speed ranges by departure time, but midnight (`00:00`) belonged to two different ranges. It defined trip cost calculations, but didn't say what happens when origin and destination are the same (a 0 km trip). And it never answered whether the fare is locked at pickup or recalculated if the trip crosses time boundaries.

These aren't edge cases you catch during execution. **These are specification failures that guarantee bugs before a single line of code is written.**

This project is about finding those holes *before* development, not after.

### Why This Matters

Ambiguous requirements don't just cause bugs — they cause **inconsistent behavior across users**. Two developers implement the same feature two different ways because the spec is unclear. One charges $4.80, another charges $7.80 for the same trip at the same time. Users compare prices, see inconsistency, and trust is gone.

The cost of fixing a requirement ambiguity after release is **10–100x** more than catching it during design.

### The Approach — Scope & Cuts

I applied three test design techniques to the Carpool requirements — no test execution, no browser, no automation. Pure analysis:

| Technique | Applied To | What It Found |
|---|---|---|
| **Equivalence Partitioning** | `Name` and `Last Name` fields (driver's license form) | 4 valid classes · 10 invalid classes |
| **Boundary Value Analysis** | 5 speed ranges by departure time | Overlapping boundary at `00:00` |
| **Gray Area Identification** | Full requirement spec | 3 ambiguities requiring clarification |

**What was cut:**
- No test execution — this is pre-code design, not post-code validation
- No UI — the design applies to the backend logic, not the interface
- No automation — automation comes after the design is validated

> 7 test cases, 3 gray areas. If this looks small, it's because the real value is in what wasn't tested yet — the ambiguities that need to be resolved first.

### Tools — Chosen by Need

| Technique | Why, Not Just What |
|---|---|
| **Equivalence Partitioning** | Chosen because `Name` and `Last Name` have defined length/character rules — a textbook case for partitioning valid vs. invalid inputs. |
| **Boundary Value Analysis** | Chosen because the spec defines 5 discrete speed ranges with exact time boundaries — the classic BVA scenario. |
| **Gray Area Analysis** | Chosen because ambiguous specs are the #1 source of bugs in features with calculation logic. Active requirement critique prevents downstream defects. |

No fancy test management tool. No framework. Just the techniques that matched the problem.

### How It Was Broken Down

3 independent analysis sessions, each completable in one sitting:

1. **Name/Last Name equivalence classes** — analyze field rules, partition valid/invalid, document reasoning
2. **Speed boundary analysis + test case calculations** — identify boundary overlaps, calculate costs for 7 scenarios
3. **Gray area documentation** — review the full spec for ambiguities, formalize 3 findings with risks

Each session produced a standalone artifact (`test-cases/analysis/`). No dependency between them — they could be done in any order.

### The Results

| Metric | Value |
|---|---|
| Valid equivalence classes | 4 |
| Invalid equivalence classes | 10 |
| Test cases designed (with calculations) | 7 |
| Requirement ambiguities (gray areas) | 3 |
| Bugs prevented by catching these pre-development | Unknown, but each gray area = a potential production bug |

**The 3 Gray Areas That Matter Most:**

| ID | Ambiguity | If Unaddressed |
|---|---|---|
| **GA-01** | `00:00` appears in range A (00:01–08:00) AND range B (22:01–00:00) | Two different fares depending on which developer implemented the logic |
| **GA-02** | No definition for origin = destination (0 km trip) | User books a trip that can't be priced — app shows $0.00 or errors out |
| **GA-03** | Fare lock at departure vs. recalculation across time ranges | User sees one price at booking, another at trip end |

All documented in `test-cases/analysis/` with full reasoning.

### Project Files

| File | What It Contains |
|---|---|
| `test-cases/sprint2_test_design_bilingual.xlsx` | Full workbook: Index, EC analyses, 7 test cases with cost calculations, gray area documentation — all bilingual EN/ES |
| `test-cases/analysis/` | Markdown documents: equivalence class breakdowns and gray area deep dives |

<a id="-español"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Español"/>


### El Problema

**Urban Routes** estaba construyendo una función de viaje compartido — pero los requisitos tenían agujeros.

La especificación definía rangos de velocidad según la hora de salida, pero la medianoche (`00:00`) pertenecía a dos rangos distintos. Definía cálculos de costo del viaje, pero no decía qué pasa cuando el origen y el destino son el mismo (un viaje de 0 km). Y nunca respondía si la tarifa se congela al iniciar el viaje o se recalcula si cruza franjas horarias.

Estos no son casos límite que se atrapan durante la ejecución. **Son fallas en la especificación que garantizan bugs antes de escribir una sola línea de código.**

Este proyecto es sobre encontrar esos agujeros *antes* del desarrollo, no después.

### Por Qué Importa

Los requisitos ambiguos no solo causan bugs — causan **comportamiento inconsistente entre usuarios**. Dos desarrolladores implementan la misma funcionalidad de dos maneras porque la especificación no es clara. Uno cobra $4.80, otro cobra $7.80 por el mismo viaje a la misma hora. Los usuarios comparan precios, ven inconsistencias, y la confianza se pierde.

El costo de corregir una ambigüedad en los requisitos después del lanzamiento es **10–100x** mayor que detectarla durante el diseño.

### El Enfoque — Alcance y Recortes

Apliqué tres técnicas de diseño de pruebas a los requisitos de viaje compartido — sin ejecución de pruebas, sin navegador, sin automatización. Análisis puro:

| Técnica | Aplicada a | Lo que encontró |
|---|---|---|
| **Clases de Equivalencia** | Campos `Nombre` y `Apellido` (formulario de licencia) | 4 clases válidas · 10 clases inválidas |
| **Análisis de Valores Límite** | 5 rangos de velocidad por hora de salida | Límite superpuesto en `00:00` |
| **Identificación de Zonas Grises** | Especificación completa | 3 ambigüedades que requieren aclaración |

**Lo que se recortó:**
- Sin ejecución de pruebas — esto es diseño previo al código, no validación posterior
- Sin UI — el diseño aplica a la lógica del backend, no a la interfaz
- Sin automatización — la automatización viene después de validar el diseño

> 7 casos de prueba, 3 zonas grises. Si parece poco, es porque el valor real está en lo que aún no se probó — las ambigüedades que deben resolverse primero.

### Stack — Elegido por Necesidad

| Técnica | Por Qué, No Solo Qué |
|---|---|
| **Clases de Equivalencia** | Elegida porque `Nombre` y `Apellido` tienen reglas definidas de longitud/caracteres — un caso clásico para particionar entradas válidas e inválidas. |
| **Análisis de Valores Límite** | Elegida porque la especificación define 5 rangos de velocidad con límites de tiempo exactos — el escenario BVA por excelencia. |
| **Análisis de Zonas Grises** | Elegida porque las especificaciones ambiguas son la fuente #1 de bugs en funciones con lógica de cálculo. La crítica activa de requisitos previene defectos posteriores. |

Sin herramienta fancy de gestión de pruebas. Sin framework. Solo las técnicas que coincidían con el problema.

### Cómo se Fragmentó

3 sesiones de análisis independientes, cada una completable en una sentada:

1. **Clases de equivalencia de Nombre/Apellido** — analizar reglas del campo, particionar válido/inválido, documentar razonamiento
2. **Análisis de valores límite + cálculos de casos de prueba** — identificar superposiciones de límites, calcular costos para 7 escenarios
3. **Documentación de zonas grises** — revisar la especificación completa en busca de ambigüedades, formalizar 3 hallazgos con riesgos

Cada sesión produjo un artefacto independiente (`test-cases/analysis/`). Sin dependencias entre ellas.

### Los Resultados

| Métrica | Valor |
|---|---|
| Clases de equivalencia válidas | 4 |
| Clases de equivalencia inválidas | 10 |
| Casos de prueba diseñados (con cálculos) | 7 |
| Ambigüedades en requisitos (zonas grises) | 3 |
| Bugs prevenidos por detectarlos pre-desarrollo | Desconocido, pero cada zona gris = un bug potencial en producción |

**Las 3 Zonas Grises que Más Importan:**

| ID | Ambigüedad | Si No se Aborda |
|---|---|---|
| **GA-01** | `00:00` aparece en el rango A (00:01–08:00) Y en el rango B (22:01–00:00) | Dos tarifas diferentes según qué desarrollador implementó la lógica |
| **GA-02** | No hay definición para origen = destino (viaje de 0 km) | El usuario reserva un viaje que no puede tener precio — la app muestra $0.00 o da error |
| **GA-03** | Tarifa bloqueada al inicio vs. recálculo al cruzar franjas horarias | El usuario ve un precio al reservar y otro al terminar el viaje |

Todo documentado en `test-cases/analysis/` con razonamiento completo.

### Archivos del Proyecto

| Archivo | Qué Contiene |
|---|---|
| `test-cases/sprint2_test_design_bilingual.xlsx` | Libro completo: Índice, análisis EC, 7 casos con cálculos, zonas grises — bilingüe EN/ES |
| `test-cases/analysis/` | Documentos markdown: desglose de clases de equivalencia y análisis de zonas grises |

<a id="-deliverables--entregables"></a>
<img src=".github/readme/s04.svg" width="100%" alt="Deliverables · Entregables"/>


| File · Archivo | What it contains · Qué contiene |
|---|---|
| [`test-cases/sprint2_test_design_bilingual.xlsx`](test-cases/sprint2_test_design_bilingual.xlsx) | Bilingual workbook: analyses, 7 test cases with fare calculations, gray areas · Libro bilingüe: análisis, 7 casos con cálculo de tarifa, zonas grises |
| [`test-cases/analysis/EC-name-lastname-field.md`](test-cases/analysis/EC-name-lastname-field.md) | Equivalence classes for Name and Last Name · Clases de equivalencia de Nombre y Apellido |
| [`test-cases/analysis/EC-speed-by-departure-time.md`](test-cases/analysis/EC-speed-by-departure-time.md) | Speed ranges by departure time and boundaries · Rangos de velocidad por hora de salida y límites |
| [`test-cases/analysis/gray-areas-identified.md`](test-cases/analysis/gray-areas-identified.md) | The 3 requirement ambiguities · Las 3 ambigüedades de los requisitos |

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
