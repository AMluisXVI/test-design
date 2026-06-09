# 🧪 Test Design — Carpool Feature

**TripleTen QA Engineering Bootcamp**
👤 Luis Manco

[![Test Design](https://img.shields.io/badge/Test%20Design-Equivalence%20%26%20BVA-2E5FA3?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Complete-green?style=flat-square)](.)
[![Test Cases](https://img.shields.io/badge/Test%20Cases%20Designed-7-blue?style=flat-square)](.)
[![Gray Areas](https://img.shields.io/badge/Gray%20Areas%20Found-3-orange?style=flat-square)](.)

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

---

## 🇺🇸 English

### Project Description

This project focuses on **test design** — not test execution. The goal was to analyze the functional requirements for the **Carpool** feature of Urban Routes, apply industry-standard design techniques, and produce professional test documentation before a single test is run.

The most significant output beyond the test cases is the identification of **3 requirement ambiguities (gray areas)** — gaps in the specification that would cause inconsistent behavior if left unaddressed.

### Techniques Applied

| Technique | Applied To |
|---|---|
| **Equivalence Partitioning** | `Name` and `Last Name` fields — driver's license form |
| **Boundary Value Analysis** | 5 speed ranges by departure time |
| **Gray Area Identification** | Requirement gaps requiring clarification before testing |

### Artifacts Produced

| Artifact | Count | Details |
|---|---|---|
| Equivalence class analyses | 2 | Name/Last Name fields · Speed ranges by time |
| Valid (positive) classes | 4 | 2 per field group |
| Invalid (negative) classes | 10 | 5 per field group |
| Test cases designed | 7 | p-1 to p-7, with explicit cost calculations |
| Gray areas documented | 3 | GA-01 to GA-03 |

### Test Cases Overview

| TC | Scenario | Time Range | Speed | Calculation |
|---|---|---|---|---|
| p-1 | Carpool trip cost | 18:01–22:00 | 25 km/h | 1.4 km ÷ 25 = 3.36 min · × $2.00 = **$6.72** |
| p-2 | Carpool trip cost | 00:01–08:00 | 45 km/h | 2.4 km ÷ 45 = 3.20 min · × $1.50 = **$4.80** |
| p-3 | Carpool trip cost | 08:01–12:00 | 30 km/h | 1.4 km ÷ 30 = 2.80 min · × $2.00 = **$5.60** |
| p-4 | Carpool trip cost | 12:01–18:00 | 40 km/h | 2.6 km ÷ 40 = 3.90 min · × $2.00 = **$7.80** |
| p-5 | Switch transport type to Carpool | 08:01–12:00 | 30 km/h | 2.9 km ÷ 30 = 5.80 min · × $2.00 = **$11.60** |
| p-6 | Distance = 0 km (same origin & destination) | 08:01–12:00 | — | 0 km → **gray area** |
| p-7 | Carpool trip cost | 22:01–00:00 | 45 km/h | 1.3 km ÷ 45 = 1.73 min · × $1.50 = **$2.60** |

### Gray Areas Identified

| ID | Ambiguity | Risk |
|---|---|---|
| GA-01 | `00:00` appears in both range A (00:01–08:00) and range B (22:01–00:00) | Undefined boundary owner |
| GA-02 | No requirement defines behavior when origin = destination (0 km trip) | Booking flow undefined |
| GA-03 | Requirements don't specify if fare is locked at departure or recalculated if trip crosses time ranges | Cost discrepancy risk |

### Project Files

| File | Description |
|---|---|
| `test-cases/sprint2_test_design_bilingual.xlsx` | Full workbook: Index · EC Part 1 (Name/Last Name) · EC Part 2 (Speed ranges) · Test Cases · Gray Areas — all bilingual EN/ES |
| `test-cases/analysis/` | Markdown documents: equivalence class analyses and gray area breakdown |

### Skills Demonstrated

- ✅ Requirements analysis and breakdown
- ✅ Equivalence partitioning — valid and invalid classes
- ✅ Boundary value analysis — lower and upper boundaries per class
- ✅ Explicit test calculations (distance · speed · cost)
- ✅ Gray area identification and formal documentation
- ✅ Proactive communication of requirement gaps

---

## 🇪🇸 Español

### Descripción del Proyecto

Este proyecto se centra en el **diseño de pruebas** — no en la ejecución. El objetivo fue analizar los requisitos funcionales de la función **Compartir un automóvil** de Urban Routes, aplicar técnicas de diseño estándar de la industria, y producir documentación profesional antes de ejecutar una sola prueba.

El resultado más significativo, más allá de los casos de prueba, es la identificación de **3 ambigüedades en los requisitos (zonas grises)** — brechas en la especificación que causarían comportamiento inconsistente si no se abordan.

### Técnicas Aplicadas

| Técnica | Aplicada en |
|---|---|
| **Clases de Equivalencia** | Campos `Nombre` y `Apellido` — formulario de licencia de conducir |
| **Análisis de Valores Límite** | 5 rangos de velocidad según hora de salida |
| **Identificación de Zonas Grises** | Brechas en los requisitos que requieren clarificación |

### Artefactos Producidos

| Artefacto | Cantidad | Detalles |
|---|---|---|
| Análisis de clases de equivalencia | 2 | Campos Nombre/Apellido · Rangos de velocidad por hora |
| Clases válidas (positivas) | 4 | 2 por grupo de campos |
| Clases inválidas (negativas) | 10 | 5 por grupo de campos |
| Casos de prueba diseñados | 7 | p-1 a p-7, con cálculos explícitos de costo |
| Zonas grises documentadas | 3 | GA-01 a GA-03 |

### Resumen de Casos de Prueba

| Caso | Escenario | Franja horaria | Velocidad | Cálculo |
|---|---|---|---|---|
| p-1 | Costo del viaje compartido | 18:01–22:00 | 25 km/h | 1.4 km ÷ 25 = 3.36 min · × $2.00 = **$6.72** |
| p-2 | Costo del viaje compartido | 00:01–08:00 | 45 km/h | 2.4 km ÷ 45 = 3.20 min · × $1.50 = **$4.80** |
| p-3 | Costo del viaje compartido | 08:01–12:00 | 30 km/h | 1.4 km ÷ 30 = 2.80 min · × $2.00 = **$5.60** |
| p-4 | Costo del viaje compartido | 12:01–18:00 | 40 km/h | 2.6 km ÷ 40 = 3.90 min · × $2.00 = **$7.80** |
| p-5 | Cambiar transporte a Compartir | 08:01–12:00 | 30 km/h | 2.9 km ÷ 30 = 5.80 min · × $2.00 = **$11.60** |
| p-6 | Distancia = 0 km (mismo origen y destino) | 08:01–12:00 | — | 0 km → **zona gris** |
| p-7 | Costo del viaje compartido | 22:01–00:00 | 45 km/h | 1.3 km ÷ 45 = 1.73 min · × $1.50 = **$2.60** |

### Zonas Grises Identificadas

| ID | Ambigüedad | Riesgo |
|---|---|---|
| GA-01 | `00:00` aparece en la franja A (00:01–08:00) y en la franja B (22:01–00:00) | Propietario del límite indefinido |
| GA-02 | Ningún requisito define el comportamiento cuando origen = destino (viaje de 0 km) | Flujo de reserva indefinido |
| GA-03 | Los requisitos no especifican si la tarifa se bloquea al inicio o se recalcula si el viaje cruza franjas horarias | Riesgo de discrepancia en el costo |

### Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `test-cases/sprint2_test_design_bilingual.xlsx` | Libro completo: Índice · EC Parte 1 · EC Parte 2 · Casos de prueba · Zonas grises — bilingüe EN/ES |
| `test-cases/analysis/` | Documentos markdown: análisis de clases de equivalencia y zonas grises |

### Habilidades Demostradas

- ✅ Análisis y desglose de requisitos
- ✅ Clases de equivalencia — clases válidas e inválidas
- ✅ Análisis de valores límite — límites inferior y superior por clase
- ✅ Cálculos explícitos en casos de prueba (distancia · velocidad · costo)
- ✅ Identificación y documentación formal de zonas grises
- ✅ Comunicación proactiva de brechas en los requisitos

---

> 📚 Project developed as part of the **TripleTen QA Engineering Bootcamp**
