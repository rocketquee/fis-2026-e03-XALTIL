# U4-E01: Diagrama de Casos de Uso — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rama:** `u4-martinez-jonnatan`

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RNF-01 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno en centros de salud (3 carriles: Paciente/familiar, Personal recepción/admin, Sistema XALTIL) | [PENDIENTE: completar con docs/U2] |
| **Épica** | EP-01: Consultar centros de salud y gestionar solicitudes de turno | [PENDIENTE: completar con docs/U3] |
| **Capacidades** | CAP-01 Búsqueda, CAP-02 Consulta información, CAP-03 Solicitud turno, CAP-04 Protección información | [PENDIENTE: completar con docs/U3] |

---

## 2. Diagrama de Casos de Uso (Mermaid)

```mermaid
useCaseDiagram
    %% ACTORES (fuera del límite del sistema)
    actor "Paciente / Familiar" as Paciente
    actor "Personal Recepción / Admin" as Recepcion
    actor "Sistema XALTIL" as Sistema

    %% LÍMITE DEL SISTEMA
    package "XALTIL" {
        %% CASOS DE USO - CAP-01: Búsqueda de centros
        usecase "UC-01: Buscar centros por ubicación y especialidad" as UC01
        usecase "UC-02: Ver lista de centros con saturación y tiempos" as UC02

        %% CASOS DE USO - CAP-02: Consulta de información
        usecase "UC-03: Consultar nivel de saturación (Bajo/Medio/Alto)" as UC03
        usecase "UC-04: Consultar tiempo estimado de espera" as UC04
        usecase "UC-05: Consultar tiempo estimado de traslado" as UC05

        %% CASOS DE USO - CAP-03: Solicitud de turno
        usecase "UC-06: Solicitar turno en centro con disponibilidad" as UC06
        usecase "UC-07: Recibir confirmación con folio" as UC07

        %% CASOS DE USO - CAP-04: Protección de información
        usecase "UC-08: Acceder solo a datos de centro (sin datos personales)" as UC08
    }

    %% RELACIONES ACTOR - CASO DE USO
    Paciente --> UC01
    Paciente --> UC02
    Paciente --> UC03
    Paciente --> UC04
    Paciente --> UC05
    Paciente --> UC06
    Paciente --> UC07
    Paciente --> UC08

    Recepcion --> UC02  %% Actualiza datos de ocupación/disponibilidad
    Recepcion --> UC03
    Recepcion --> UC04

    Sistema --> UC01
    Sistema --> UC02
    Sistema --> UC03
    Sistema --> UC04
    Sistema --> UC05
    Sistema --> UC06
    Sistema --> UC07
    Sistema --> UC08

    %% RELACIONES ENTRE CASOS DE USO (include/extend solo si expresan comportamiento real)
    %% UC01 incluye validación de datos obligatorios (RF-01 alternativa)
    UC01 ..> UC02 : <<include>>\n(si búsqueda exitosa)
    
    %% UC06 extendido por caso sin disponibilidad (RF-06 alternativa)
    UC06 ..> UC02 : <<extend>>\n(sin disponibilidad → elegir otro)
    
    %% UC07 incluido tras UC06 exitoso
    UC06 ..> UC07 : <<include>>\n(registro correcto)

    %% NOTAS
    note right of UC01 : RF-01: Validar ubicación y especialidad\nCA-RF-01a (éxito), CA-RF-01b (falta dato)
    note right of UC02 : RF-02: Lista ≥3 centros o aviso de pocos resultados\nCA-RF-02a, CA-RF-02b
    note right of UC03 : RF-03: Saturación Bajo/Medio/Alto\nCA-RF-03
    note right of UC04 : RF-04: Tiempo espera o \"No disponible\"\nCA-RF-04a, CA-RF-04b
    note right of UC05 : RF-05: Tiempo traslado (P2)\nCA-RF-05a, CA-RF-05b
    note right of UC06 : RF-06: Solo si hay disponibilidad (RG-01)\nCA-RF-06a (éxito), CA-RF-06b (sin disp.)
    note right of UC07 : RF-07: Confirmación con folio (P2)\nCA-RF-07
    note right of UC08 : RNF-01: No exponer datos personales (RG-03)\nCA-RNF-01
```

---

## 3. Fichas de Casos de Uso (resumen)

| UC | Nombre | Actor principal | RF asociado | Flujo principal | Alternativa de error | Resultado |
|---|---|---|---|---|---|---|
| UC-01 | Buscar centros por ubicación y especialidad | Paciente | RF-01 | Ingresa ubicación + especialidad → Buscar → Lista resultados | Falta dato → Texto indicando qué falta | Búsqueda ejecutada / Error validación |
| UC-02 | Ver lista de centros con saturación y tiempos | Paciente | RF-02 | Recibe lista → Ve saturación, espera, traslado | <3 centros → Texto "pocos resultados" | Lista mostrada |
| UC-03 | Consultar nivel de saturación | Paciente | RF-03 | Ve cada centro con Badge: Bajo/Medio/Alto | — | Saturación visible |
| UC-04 | Consultar tiempo estimado de espera | Paciente | RF-04 | Ve tiempo estimado por centro | Sin datos → "No disponible" | Tiempo o aviso visible |
| UC-05 | Consultar tiempo estimado de traslado | Paciente | RF-05 | Ve tiempo traslado por centro | Ubicación inválida → Texto corrección | Tiempo o aviso visible |
| UC-06 | Solicitar turno en centro con disponibilidad | Paciente | RF-06 | Selecciona centro → Solicitar → Registra | Sin disponibilidad → Aviso + "Elegir otro" | Turno solicitado / Error |
| UC-07 | Recibir confirmación con folio | Paciente | RF-07 | Registro correcto → Muestra folio | — | Confirmación con folio |
| UC-08 | Acceder solo a datos de centro | Paciente (no autorizado) | RNF-01 | Consulta resultados/solicitud ajena | — | Solo datos de centro, sin datos personales |

---

## 4. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-martinez-jonnatan]

---

## 5. Pendientes de validar

- [ ] Confirmar que **UC-01** y **UC-02** son casos de uso separados o si UC-01 incluye a UC-02 (depende de si la validación es paso separado o parte del mismo flujo).
- [ ] Validar si **Personal Recepción** es actor del sistema XALTIL o actor externo que alimenta datos (en TO-BE está en carril separado).
- [ ] Verificar multiplicidad: ¿un paciente puede tener múltiples búsquedas activas? ¿Múltiples turnos solicitados?
- [ ] Confirmar si **UC-08** (RNF-01) se modela como caso de uso o como restricción transversal (no es un caso de uso funcional).
- [ ] Revisar si faltan casos de uso para: actualización de datos por parte del centro (RF-03, RF-04 dependen de RG-02).
- [ ] Validar regla RG-01: "Un paciente solo podrá solicitar turno cuando exista disponibilidad" — ¿se modela como precondición de UC-06 o como regla de negocio en el dominio?
- [ ] Confirmar alcance de **UC-05** (RF-05, P2): ¿es parte del MVP o se pospone?
- [ ] Consultar docs/U3 sección B4 (P-01 a P-06) para resolver supuestos que afectan multiplicidades y actores.