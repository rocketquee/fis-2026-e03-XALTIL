# U4-E01: Diagrama de Secuencia (Escenario Principal) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-12-01  
**Autor:** Ortiz Saucedo Jesús Adan (Desarrollo) 
**Rama:** `u4-Jesus-Ortiz`

> **NOTA:** Este archivo es una **plantilla mínima**. El contenido completo lo elaborará Desarrollo (Jesús) en su rama `u4-jesus-ortiz`. Ver borrador guardado en `~/borradores-u4/desarrollo/U4-E01_Secuencia.md`.

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07 | Documentado en `docs/U3` |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles: Paciente/familiar, Personal recepción/admin, Sistema XALTIL) | Documentado en `docs/U2` |
| **Boceto U3 (Prototipo)** | Estados 01 → 02 → 03A(éxito con folio) /03B(sin disponibilidad → elegir otro centro) | Documentado en `docs/U3/Prototipo` |
| **Clases (U4-E01_Clases.md)** | `GestorTurnos.solicitarTurno()`, `CentroSalud.hayDisponibilidad()`, `SolicitudTurno.confirmar()`, `SolicitudTurno.rechazarSinDisponibilidad()` | Alineado |

---

## 2. Diagrama de Secuencia (Mermaid) — PLANTILLA MÍNIMA

```mermaid
sequenceDiagram
    autonumber
    actor Paciente as Paciente / Familiar
    participant UI as Interfaz XALTIL
    participant GT as GestorTurnos
    participant CS as CentroSalud
    participant ST as SolicitudTurno

    loop Mientras el usuario seleccione un centro o reintente tras falta de disponibilidad
        Paciente->>UI: Presiona "Solicitar turno" en centro seleccionado
        UI->>GT: solicitarTurno(pacienteId, centroSaludId)
        GT->>CS: hayDisponibilidad()
        CS-->>GT: disponible (Boolean)

        alt disponible == true (CA-RF-06a / RG-01)
            GT->>ST: new SolicitudTurno()
            GT->>GT: generarFolio()
            GT->>ST: confirmar(folioGenerado)
            ST-->>GT: solicitudConfirmada (folio, CONFIRMADA)
            GT-->>UI: confirmacionTurno(folio, centroNombre, estado=CONFIRMADA)
            UI-->>Paciente: Muestra confirmación con folio (RF-07, sin datos sensibles)
        else disponible == false (CA-RF-06b / RG-01)
            GT->>ST: new SolicitudTurno()
            GT->>ST: rechazarSinDisponibilidad()
            GT-->>UI: errorSinDisponibilidad("Este centro no tiene disponibilidad")
            UI-->>Paciente: Muestra aviso + opción "Elegir otro centro"
        end
    end

```

---

## 3. Enlace al original

**Enlace al original:** [https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/u4-Jesus-Ortiz/docs/U4/modelos/U4-E01_Secuencia.md]

---

## 4. Pendientes de validar

- [x] Completar escenario principal con todos los mensajes numerados
- [x] Verificar coherencia con Clases (cada mensaje = operación existente)
- [x] Validar alt/loop según reglas UML
- [ ] Confirmar si Estado 04 (consulta folio) se incluye (provisional en U3)
- [ ] Modelar actualización de datos por Personal Recepción (RG-02) si aplica
