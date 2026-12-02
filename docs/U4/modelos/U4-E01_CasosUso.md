# U4-E01: Diagrama de Casos de Uso — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rama:** `u4-jonnatan-martinez`

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07 | [PENDIENTE: completar con docs/U3] |
| **RNF (restricción, no caso de uso)** | RNF-01: No exponer datos personales (RG-03) | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno en centros de salud (3 carriles: Paciente/familiar, Personal recepción/admin, Sistema XALTIL) | [PENDIENTE: completar con docs/U2] |
| **Épica** | EP-01: Consultar centros de salud y gestionar solicitudes de turno | [PENDIENTE: completar con docs/U3] |
| **Capacidades** | CAP-01 Búsqueda, CAP-02 Consulta información, CAP-03 Solicitud turno | [PENDIENTE: completar con docs/U3] |

> **Nota:** RNF-01 **no es un caso de uso** (no describe un objetivo del actor). Es una restricción transversal que se menciona en las fichas de UC-01 y UC-02.

---

## 2. Justificación de casos de uso (uno por objetivo de usuario)

| UC | Objetivo del actor | RF cubiertos | Por qué existe |
|---|---|---|---|
| **UC-01** | **Buscar y ver centros de salud** — El paciente quiere encontrar centros cercanos según su ubicación y especialidad, y ver su saturación y tiempo de espera para comparar y decidir. | RF-01 (búsqueda + validación), RF-02 (lista ≥3 o aviso), RF-03 (saturación), RF-04 (tiempo espera), RF-05 (tiempo traslado, P2) | Corresponde al **Estado 01 → Estado 02** del boceto U3 (Prototipo). El actor ingresa datos, el sistema valida (CA-RF-01a/b), busca y muestra resultados con la información para decisión. |
| **UC-02** | **Solicitar turno en un centro** — El paciente selecciona un centro con disponibilidad y solicita su turno, recibiendo confirmación con folio. | RF-06 (solicitud solo si hay disponibilidad, RG-01), RF-07 (confirmación con folio) | Corresponde al **Estado 02 → Estado 03A/03B** del boceto U3. Incluye la alternativa de error cuando no hay disponibilidad (CA-RF-06b → regresa a resultados). |

> **Personal Recepción** no es actor de estos casos de uso. En el TO-BE (U2) está en un carril separado y su rol es **actualizar datos de ocupación/disponibilidad** (RG-02), lo cual es una operación de mantenimiento del sistema, no un objetivo del paciente.

---

## 3. Diagrama de Casos de Uso (Mermaid)

### Diagrama: Casos de uso — Paciente y sistema XALTIL

Enlace al original: https://github.com/usuario/fis-2026-e03-XALTIL/blob/u4-jonnatan-martinez/docs/U4/modelos/U4-E01_CasosUso.md

```mermaid
flowchart LR
    %% ACTOR (fuera del subgraph del sistema)
    actor_paciente[("Paciente / Familiar")]

    %% SISTEMA XALTIL
    subgraph sistema["XALTIL"]
        UC01(("UC-01: Buscar y ver centros de salud"))
        UC02(("UC-02: Solicitar turno en centro"))
    end

    %% RELACIONES ACTOR - CASO DE USO
    actor_paciente --> UC01
    actor_paciente --> UC02

    %% NOTAS CON RF Y CRITERIOS
    note1[["RF-01: validacion entrada -> CA-RF-01a/b\nRF-02: lista >=3 o aviso -> CA-RF-02a/b\nRF-03: saturacion Bajo/Medio/Alto -> CA-RF-03\nRF-04: tiempo espera o No disponible -> CA-RF-04a/b\nRF-05: tiempo traslado (P2) -> CA-RF-05a/b\nRNF-01: resultados SIN datos personales (RG-03)"]]
    note2[["RF-06: solo si hay disponibilidad (RG-01)\nCA-RF-06a (exito) -> confirmacion con folio (RF-07)\nCA-RF-06b (sin disp.) -> alternativa: elegir otro -> vuelve a resultados\nRF-07: confirmacion con folio -> CA-RF-07"]]
    
    UC01 -.-> note1
    UC02 -.-> note2

    %% ESTILOS (sin colores personalizados, solo estructura)
    classDef nota fill:none,stroke:none,color:inherit;
    class note1,note2 nota;
```

---

## 4. Fichas de Casos de Uso (detalle)

### UC-01: Buscar y ver centros de salud

| Campo | Descripción |
|---|---|
| **Objetivo** | El paciente encuentra centros cercanos según ubicación y especialidad, y visualiza su saturación y tiempo de espera para decidir a cuál ir. |
| **Actor principal** | Paciente / Familiar |
| **RF cubiertos** | RF-01, RF-02, RF-03, RF-04, RF-05 |
| **Restricción** | RNF-01: No exponer datos personales (RG-03) |
| **Antes de comenzar** | Sistema tiene centros registrados con datos actualizados (RG-02) |
| **Camino principal** | 1. Actor ingresa ubicación y especialidad médica<br>2. Actor presiona "Buscar centros"<br>3. Sistema valida que ambos datos estén presentes (CA-RF-01a)<br>4. Sistema consulta centros que coinciden<br>5. Sistema muestra lista con: nombre, ubicación, saturación (Bajo/Medio/Alto), tiempo espera estimado (o "No disponible"), tiempo traslado estimado (P2), disponibilidad<br>6. Actor ve resultados y puede seleccionar uno |
| **Alternativa de error (validación)** | **CA-RF-01b:** Falta ubicación o especialidad → Sistema no busca, muestra texto indicando qué dato falta → Actor corrige y vuelve a paso 2 |
| **Alternativa (pocos resultados)** | **CA-RF-02b:** Menos de 3 centros coinciden → Sistema muestra los existentes + texto "Pocos resultados disponibles" |
| **Resultado** | Actor tiene información para decidir a qué centro ir (o saber que no hay opciones) |

### UC-02: Solicitar turno en centro

| Campo | Descripción |
|---|---|
| **Objetivo** | El paciente solicita un turno en un centro con disponibilidad y recibe confirmación con folio. |
| **Actor principal** | Paciente / Familiar |
| **RF cubiertos** | RF-06, RF-07 |
| **Restricción** | RNF-01: Confirmación sin datos personales (RG-03) |
| **Antes de comenzar** | Actor ha ejecutado UC-01 y ve al menos un centro con disponibilidad (precondición práctica) |
| **Camino principal** | 1. Actor selecciona un centro con disponibilidad (botón "Solicitar turno")<br>2. Actor confirma solicitud<br>3. Sistema verifica disponibilidad del centro (RG-01)<br>4. Sistema genera folio único<br>5. Sistema registra solicitud de turno con estado CONFIRMADA<br>6. Sistema muestra confirmación con folio |
| **Alternativa de error (sin disponibilidad)** | **CA-RF-06b (RG-01):** Centro seleccionado no tiene disponibilidad → Sistema muestra "Este centro no tiene disponibilidad" + botón "Elegir otro centro" → Actor elige otro centro y repite desde UC-01 (flujo alternativo, no extend) |
| **Resultado** | Solicitud de turno registrada con folio, estado CONFIRMADA |

---

## 5. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 6. Pendientes de validar

- [ ] **UC-01 incluye RF-03, RF-04, RF-05:** ¿Son parte del mismo objetivo "ver centros" o casos de uso separados? Justificación: el boceto U3 Estado 02 muestra TODO junto (saturación, espera, traslado, botón). Un solo objetivo de usuario = un solo UC.
- [ ] **Personal Recepción:** Confirmar que NO es actor de UC-01/UC-02. Su rol (actualizar ocupación) es mantenimiento del sistema, no objetivo del paciente. ¿Requiere UC propio en modelo de análisis? (Probablemente no, es actor externo que alimenta datos vía RG-02).
- [ ] **RNF-01:** Mencionada como restricción en ambas fichas. No es UC. Confirmar.
- [ ] **Multiplicidad:** ¿Un paciente puede tener múltiples búsquedas activas? ¿Múltiples turnos solicitados? (Pendiente validar con stakeholders).
- [ ] **RF-05 (P2) fuera de MVP:** Confirmar si tiempo de traslado se pospone. Si sí, UC-01 lo menciona como opcional.
- [ ] Consultar docs/U3 sección B4 (P-01 a P-06) para resolver supuestos.