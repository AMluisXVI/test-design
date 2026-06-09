# EC-02 — Equivalence Classes: Speed by Departure Time
## Test Design: Urban Routes Carpool

**Feature:** Carpool — Cálculo de Velocidad por Hora de Salida  
**Lógica analizada:** Selección de velocidad promedio según horario del viaje  
**Sprint:** 2  
**Analyst:** Luis Manco  

---

## 🇪🇸 Español

### Sistema de Velocidad por Franja Horaria

El sistema utiliza **5 rangos horarios** con velocidades distintas:

| Rango | Velocidad | Clase |
|------|-----------|-------|
| 00:01 – 08:00 | 45 km/h | VEC-T1 |
| 08:01 – 12:00 | 30 km/h | VEC-T2 |
| 12:01 – 18:00 | 40 km/h | VEC-T3 |
| 18:01 – 22:00 | 25 km/h | VEC-T4 |
| 22:01 – 00:00 | 45 km/h | VEC-T5 |

### Valores Límite por Rango

| Rango | Límite Inferior | Límite Superior | Valores a Probar |
|-------|-----------------|-----------------|-----------------|
| 00:01–08:00 | 00:01 | 08:00 | 00:00, 00:01, 08:00, 08:01 |
| 08:01–12:00 | 08:01 | 12:00 | 08:00, 08:01, 12:00, 12:01 |
| 12:01–18:00 | 12:01 | 18:00 | 12:00, 12:01, 18:00, 18:01 |
| 18:01–22:00 | 18:01 | 22:00 | 18:00, 18:01, 22:00, 22:01 |
| 22:01–00:00 | 22:01 | 00:00 | 22:00, 22:01, 00:00, 00:01 |

### Notas

- **00:00** aparece en dos rangos (zona gris GA-01)
- Los límites compartidos se prueban en ambos extremos para evitar duplicación
- La tarifa puede cambiarse durante el viaje (zona gris GA-03)

---

---

## 🇺🇹 English

### Speed by Time Range System

The system uses **5 time ranges** with different speeds:

| Range | Speed | Class |
|-------|-------|-------|
| 00:01 – 08:00 | 45 km/h | VEC-T1 |
| 08:01 – 12:00 | 30 km/h | VEC-T2 |
| 12:01 – 18:00 | 40 km/h | VEC-T3 |
| 18:01 – 22:00 | 25 km/h | VEC-T4 |
| 22:01 – 00:00 | 45 km/h | VEC-T5 |

### Boundary Values by Range

| Range | Lower Boundary | Upper Boundary | Values to Test |
|-------|--------------|---------------|---------------|
| 00:01–08:00 | 00:01 | 08:00 | 00:00, 00:01, 08:00, 08:01 |
| 08:01–12:00 | 08:01 | 12:00 | 08:00, 08:01, 12:00, 12:01 |
| 12:01–18:00 | 12:01 | 18:00 | 12:00, 12:01, 18:00, 18:01 |
| 18:01–22:00 | 18:01 | 22:00 | 18:00, 18:01, 22:00, 22:01 |
| 22:01–00:00 | 22:01 | 00:00 | 22:00, 22:01, 00:00, 00:01 |

### Notes

- **00:00** appears in two ranges (gray area GA-01)
- Shared boundaries are tested at both ends to avoid duplication
- Rate may change during trip (gray area GA-03)

---

> 🧪 Sprint 2 · TripleTen QA Engineering Bootcamp · Test Design