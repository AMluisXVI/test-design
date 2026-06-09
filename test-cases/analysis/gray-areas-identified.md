# Gray Areas Identified — Zonas Grises Identificadas
## Test Design: Urban Routes Carpool

**Proyecto:** Urban Routes · Función Carpool  
**Analista:** Luis Manco  
**Sprint:** 2  

---

## 🇪🇸 Español

> **Nota:** Las zonas grises son ambigüedades o inconsistencias encontradas en los requisitos que requieren clarificación del equipo de producto. Documentarlas demuestra madurez analítica y capacidad de comunicación con el equipo de desarrollo.

---

### GA-01 — Límite de Medianoche (00:00)

**Texto del requisito:** Dos rangos comparten este valor:
- Rango A: 00:01 – 08:00 → 45 km/h
- Rango B: 22:01 – 00:00 → 45 km/h

**Ambigüedad:** No está claro a qué rango pertenece exactamente 00:00 (medianoche).

**Impacto:** Un viaje que sale exactamente a medianoche podría ser asignado a cualquier rango. Como ambos usan 45 km/h aquí el costo es el mismo, pero la brecha lógica es un riesgo si las velocidades cambian en requisitos futuros.

**Clarificación necesaria:** Confirmar si 00:00 pertenece al rango A o B.

---

### GA-02 — Distancia = 0 km (origen igual a destino)

**Ambigüedad:** Los requisitos no definen el comportamiento del sistema cuando el origen es igual al destino.

**Suposición realizada:** Costo = $0 y la reserva es bloqueada.

**Clarificación necesaria:** ¿Debería el sistema permitir un viaje de 0km? Si es así, ¿cuál es el costo esperado y el comportamiento de UX?

---

### GA-03 — Timing de cálculo de tarifa

**Ambigüedad:** Los requisitos mencionan diferentes tarifas por faixa horaria pero no especifican: ¿la tarifa se bloquea al inicio del viaje, o se recalcula si el viaje cruza a una faixa horaria diferente?

**Impacto:** Un viaje que comienza a las 07:50 (45 km/h) y termina a las 08:20 podría ser priced entirely at 45 km/h o parcialmente a 30 km/h.

**Clarificación necesaria:** Confirmar comportamiento de bloqueo de tarifa.

---

---

## 🇺🇸 English

> **Note:** Gray areas are ambiguities or inconsistencies found in requirements that require clarification from the product team. Documenting them demonstrates analytical maturity and communication ability with the development team.

---

### GA-01 — Midnight Boundary (00:00)

**Requirement text:** Two ranges share this value:
- Range A: 00:01 – 08:00 → 45 km/h
- Range B: 22:01 – 00:00 → 45 km/h

**Ambiguity:** It's unclear which range 00:00 (midnight) exactly belongs to.

**Impact:** A trip departing at exactly midnight could be assigned to either range. Since both use 45 km/h here the cost is the same, but the logic gap is a risk if speeds change in future requirements.

**Clarification needed:** Confirm whether 00:00 belongs to range A or B.

---

### GA-02 — Distance = 0 km (Same Origin and Destination)

**Ambiguity:** Requirements do not define system behavior when origin equals destination.

**Assumption made:** Cost = $0 and booking is blocked.

**Clarification needed:** Should the system allow a 0km trip? If so, what is the expected cost and UX behavior?

---

### GA-03 — Fare Calculation Timing

**Ambiguity:** Requirements mention different rates per time slot but do not specify: is the rate locked at trip start, or does it recalculate if the trip crosses into a different time range?

**Impact:** A trip starting at 07:50 (45 km/h) and ending at 08:20 could be priced entirely at 45 km/h or partially at 30 km/h.

**Clarification needed:** Confirm rate locking behavior.

---

> 🧪 Sprint 2 · TripleTen QA Engineering Bootcamp · Test Design