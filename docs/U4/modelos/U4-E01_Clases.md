# U4-E01: Diagrama de Clases — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis) — *Plantilla mínima; completa Desarrollo (Jesús)*  
**Rama:** `u4-jonnatan-martinez`

> **NOTA:** Este archivo es una **plantilla mínima**. El contenido completo lo elaborará Desarrollo (Jesús) en su rama `u4-jesus-ortiz`. Ver borrador guardado en `~/borradores-u4/desarrollo/U4-E01_Clases.md`.

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01 a RF-07, RNF-01 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles) | [PENDIENTE: completar con docs/U2] |
| **Dominio (U4-E01_Dominio.md)** | Conceptos, asociaciones, multiplicidades | [PENDIENTE: alinear con Dominio] |
| **Secuencia (U4-E01_Secuencia.md)** | Mensajes ↔ Operaciones | [PENDIENTE: alinear con Secuencia] |

---

## 2. Diagrama de Clases (Mermaid) — PLANTILLA MÍNIMA

```mermaid
classDiagram
    %% PLANTILLA MÍNIMA - Completar en rama u4-jesus-ortiz
    %% Clases de entidad (desde Dominio):
    %% Paciente, CentroSalud, Ubicacion, EspecialidadMedica, 
    %% NivelSaturacion, SolicitudTurno, EstadoSolicitud, Folio
    %% 
    %% Clases de control/servicio:
    %% BuscadorCentros, GestorTurnos, CalculadorTraslado
    %% 
    %% DTOs:
    %% CentroSaludDTO, ResultadoValidacion
    %% 
    %% Reglas:
    %% - Atributos con tipo, visibilidad (-/+)
    %% - Operaciones con visibilidad (+)
    %% - Multiplicidades desde Dominio
    %% - Cada mensaje de Secuencia = operación pública en Clases
```

---

## 3. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jesus-ortiz]

---

## 4. Pendientes de validar

- [ ] Completar todas las clases con atributos tipados y operaciones con visibilidad
- [ ] Alinear con Dominio (multiplicidades, asociaciones)
- [ ] Alinear con Secuencia (cada mensaje = operación existente)
- [ ] RG-01 implementado en GestorTurnos.solicitarTurno()
- [ ] RNF-01 respetado en CentroSaludDTO (sin datos de Paciente)
- [ ] RF-05 (P2) opcional en CalculadorTraslado