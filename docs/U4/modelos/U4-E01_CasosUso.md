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
| **UC-01** | **Buscar y ver centros de salud** — El paciente quiere encontrar centros cercanos según su ubicación y especialidad, y ver su saturación, tiempos de espera y traslado para comparar y decidir. | RF-01 (búsqueda + validación), RF-02 (lista ≥3 o aviso), RF-03 (saturación), RF-04 (tiempo espera), RF-05 (tiempo traslado, P2) | Corresponde al **Estado 01 → Estado 02** del boceto U3 (Prototipo). El actor ingresa datos, el sistema valida (CA-RF-01a/b), busca y muestra resultados con toda la información para decisión. |
| **UC-02** | **Solicitar turno en un centro** — El paciente selecciona un centro con disponibilidad y solicita su turno, recibiendo confirmación con folio. | RF-06 (solicitud solo si hay disponibilidad, RG-01), RF-07 (confirmación con folio) | Corresponde al **Estado 02 → Estado 03A/03B** del boceto U3. Incluye la alternativa de error cuando no hay disponibilidad (CA-RF-06b → regresa a UC-01). |

> **Personal Recepción** no es actor de estos casos de uso. En el TO-BE (U2) está en un carril separado y su rol es **actualizar datos de ocupación/disponibilidad** (RG-02), lo cual es una operación de mantenimiento del sistema, no un objetivo del paciente.

---

## 3. Diagrama de Casos de Uso (Mermaid)

```mermaid
useCaseDiagram
    %% ACTORES (fuera del límite del sistema)
    actor "Paciente / Familiar" as Paciente

    %% LÍMITE DEL SISTEMA
    package "XALTIL" {
        %% CASOS DE USO - Objetivos de usuario
        usecase "UC-01: Buscar y ver centros de salud" as UC01
        usecase "UC-02: Solicitar turno en centro" as UC02
    }

    %% RELACIONES ACTOR - CASO DE USO
    Paciente --> UC01
    Paciente --> UC02

    %% RELACIONES ENTRE CASOS DE USO (include/extend solo si expresan comportamiento real)
    %% UC-02 incluye UC-01 como precondición práctica (para solicitar, primero hay que buscar y ver)
    UC02 ..> UC01 : <<include>>\n(precondición: buscar y seleccionar centro)
    
    %% UC-02 extendido por alternativa sin disponibilidad (RF-06 CA-RF-06b)
    UC02 .> UC01 : <<extend>>\n(sin disponibilidad → elegir otro centro)

    %% NOTAS CON RF Y CRITERIOS
    note right of UC01 : RF-01: validarEntrada() → CA-RF-01a/b\nRF-02: lista ≥3 o aviso → CA-RF-02a/b\nRF-03: saturación Bajo/Medio/Alto → CA-RF-03\nRF-04: tiempo espera o "No disponible" → CA-RF-04a/b\nRF-05: tiempo traslado (P2) → CA-RF-05a/b\nRNF-01: resultados SIN datos personales (RG-03)
    note right of UC02 : RF-06: solo si hayDisponibilidad() (RG-01)\nCA-RF-06a (éxito) → UC-02 incluye confirmación\nCA-RF-06b (sin disp.) → extend: elegir otro → UC-01\nRF-07: confirmación con folio → CA-RF-07
```

---

## 4. Fichas de Casos de Uso (detalle)

### UC-01: Buscar y ver centros de salud

| Campo | Descripción |
|---|---|
| **Actor principal** | Paciente / Familiar |
| **RF cubiertos** | RF-01, RF-02, RF-03, RF-04, RF-05 |
| **Restricción** | RNF-01: No exponer datos personales (RG-03) |
| **Precondición** | Sistema tiene centros registrados con datos actualizados (RG-02) |
| **Flujo principal** | 1. Actor ingresa ubicación y especialidad médica<br>2. Actor presiona "Buscar centros"<br>3. Sistema valida que ambos datos estén presentes (CA-RF-01a)<br>4. Sistema consulta centros que coinciden<br>5. Sistema calcula tiempo de traslado por centro (RF-05, P2)<br>6. Sistema muestra lista con: nombre, ubicación, saturación (Bajo/Medio/Alto), tiempo espera estimado (o "No disponible"), tiempo traslado estimado, disponibilidad<br>7. Actor ve resultados y puede seleccionar uno |
| **Alternativa de error (validación)** | **CA-RF-01b:** Falta ubicación o especialidad → Sistema no busca, muestra texto indicando qué dato falta → Actor corrige y vuelve a paso 2 |
| **Alternativa (pocos resultados)** | **CA-RF-02b:** Menos de 3 centros coinciden → Sistema muestra los existentes + texto "Pocos resultados disponibles" |
| **Postcondición** | Actor tiene información para decidir a qué centro ir (o saber que no hay opciones) |

### UC-02: Solicitar turno en centro

| Campo | Descripción |
|---|---|
| **Actor principal** | Paciente / Familiar |
| **RF cubiertos** | RF-06, RF-07 |
| **Restricción** | RNF-01: Confirmación sin datos personales (RG-03) |
| **Precondición** | Actor ha ejecutado UC-01 y ve al menos un centro con disponibilidad |
| **Flujo principal** | 1. Actor selecciona un centro con disponibilidad (botón "Solicitar turno")<br>2. Actor confirma solicitud<br>3. Sistema verifica que el centro tenga disponibilidad (RG-01: `hayDisponibilidad()`)<br>4. Sistema genera folio único<br>5. Sistema registra SolicitudTurno con estado CONFIRMADA<br>6. Sistema muestra confirmación con folio |
| **Alternativa de error (sin disponibilidad)** | **CA-RF-06b (RG-01):** Centro seleccionado no tiene disponibilidad → Sistema muestra "Este centro no tiene disponibilidad" + botón "Elegir otro centro" → **Extend:** regresa a UC-01 (actor elige otro centro) |
| **Postcondición** | SolicitudTurno registrada con folio, estado CONFIRMADA |

---

## 5. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 6. Pendientes de validar

- [ ] **UC-01 incluye RF-03, RF-04, RF-05:** ¿Son parte del mismo objetivo "ver centros" o casos de uso separados? Justificación: el boceto U3 Estado 02 muestra TODO junto (saturación, espera, traslado, botón). Un solo objetivo de usuario = un solo UC.
- [ ] **Personal Recepción:** Confirmar que NO es actor de UC-01/UC-02. Su rol (actualizar ocupación) es mantenimiento del sistema, no objetivo del paciente. ¿Requiere UC propio en modelo de análisis? (Probablemente no, es actor externo que alimenta datos vía RG-02).
- [ ] **Include UC-02 → UC-01:** ¿Es correcto? Para solicitar turno, el paciente DEBE haber buscado y seleccionado un centro. Es precondición práctica, no necesariamente include UML estricto. Validar con material de clase.
- [ ] **Extend UC-02 → UC-01 (sin disponibilidad):** Expresa comportamiento real: el actor elige otro centro y repite la búsqueda. Correcto.
- [ ] **RNF-01:** Mencionada como restricción en ambas fichas. No es UC. Confirmar.
- [ ] **Multiplicidad:** ¿Un paciente puede tener múltiples búsquedas activas? ¿Múltiples turnos solicitados? (Pendiente validar con stakeholders).
- [ ] **UC-05 (RF-05, P2) fuera de MVP:** Confirmar si tiempo de traslado se pospone. Si sí, UC-01 lo menciona como opcional.
- [ ] Consultar docs/U3 sección B4 (P-01 a P-06) para resolver supuestos.