# EC-01 — Equivalence Classes: Name & Last Name Fields
## Diseño de Pruebas: Urban Routes Carpool

**Feature:** Carpool — Formulario de Licencia de Conducir  
**Campos analizados:** `Nombre`, `Apellido`  
**Sprint:** 2  
**Analista:** Luis Manco  

---

## 🇪🇸 Español

### Clases Válidas (Positivas)

| ID Clase | Descripción | Valor Representativo | Valores Límite |
|---------|------------|-------------------|----------------|
| VEC-01 | Longitud válida (2–14 caracteres) | "Ana" | 2, 3, 13, 14 |
| VEC-02 | Nombre con guión permitido | "Anne-Marie" | — |

### Clases Inválidas (Negativas)

| ID Clase | Descripción | Valor Representativo | Valores Límite |
|---------|------------|-------------------|----------------|
| IEC-01 | Longitud < 2 | "A" | 1, 2 |
| IEC-02 | Longitud ≥ 15 | "Alejandrina-Maria" | 14, 15 |
| IEC-03 | Dígitos en el campo | "Ana1" | — |
| IEC-04 | Caracteres especiales | "Ana@" | — |
| IEC-05 | Alfabeto no latino | "Анна" | — |

### Notas

- El guión (-) está permitido según los requisitos.
- El comportamiento para espacios al inicio/final es una zona gris (ver documento de zonas grises).

---

---

## 🇺🇸 English

### Valid Classes (Positive)

| Class ID | Description | Representative Value | Boundary Values |
|----------|------------|----------------------|-----------------|
| VEC-01 | Valid length (2–14 characters) | "Ana" | 2, 3, 13, 14 |
| VEC-02 | Hyphenated name allowed | "Anne-Marie" | — |

### Invalid Classes (Negative)

| Class ID | Description | Representative Value | Boundary Values |
|----------|------------|----------------------|-----------------|
| IEC-01 | Length < 2 | "A" | 1, 2 |
| IEC-02 | Length ≥ 15 | "Alejandrina-Maria" | 14, 15 |
| IEC-03 | Digits in field | "Ana1" | — |
| IEC-04 | Special characters | "Ana@" | — |
| IEC-05 | Non-latin alphabet | "Анна" | — |

### Notes

- Hyphen (-) is permitted per requirements.
- Behavior for leading/trailing spaces is a gray area (see gray-areas documentation).

---

> 🧪 Sprint 2 · TripleTen QA Engineering Bootcamp · Test Design