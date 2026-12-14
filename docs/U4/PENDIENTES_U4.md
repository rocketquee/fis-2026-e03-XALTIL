# PENDIENTES_U4.md — Lista completa de tareas pendientes (Unidad 4)

**Fecha:** 2026-11-30  
**Rama base:** `main` (tras merge PR #6)  
**Regla:** **Merge PR #6 ANTES de crear las otras 3 ramas**. Orden y dependencias abajo.

---

## Tabla maestra de pendientes

| # | Tarea | Responsable | Evidencia | Dependencia | Fecha límite | Estado |
|---|---|---|---|---|---|---|
| **A1** | Cerrar PR #6: revisar diff README, agregar a Emmanuel como revisor, esperar approve, merge a main | Jonnatan (Análisis) | PR #6 merged | — | **26 nov** | 🔴 Pendiente |
| **A2** | Resolver 6 pendientes de validar (reunión/acuerdo) | Jonnatan + Equipo | Decisiones en acta / comentarios PR | A1 (merge) | **26 nov** | 🔴 Pendiente |
| **A3** | Mejorar diagramas Mermaid (CasosUso, Dominio) si hay feedback de revisión | Jonnatan (Análisis) | `U4-E01_CasosUso.md`, `U4-E01_Dominio.md` | A1, A2 | **27 nov** | ⏳ Espera |
| **A4** | Exportar 4 diagramas Mermaid a imágenes (PNG/SVG) | Jonnatan (Análisis) | Imágenes en `docs/U4/imagenes/` | A3 + Jesús termina Clases/Secuencia | **1 dic** | ⏳ Espera |
| **A5** | Generar PDF de mi E02 (RF-01) desde `U4-E02_Martinez_Jonnatan_Secuencia.md` | Jonnatan (Análisis) | `U4-E02_Martinez_Jonnatan_Escenario.pdf` | A3 | **28 nov** | ⏳ Espera |
| **A6** | Mi E04 (bitácora): 9 campos con trabajo real (commits, PR, revisiones) | Jonnatan (Análisis) | `gestion/Bitacoras/U4/U4-E04_Martinez_Jonnatan_Bitacora.pdf` | A1 | **29 nov** | ⏳ Espera |
| **A7** | Repaso E03 (examen individual) | Jonnatan (Análisis) | — | — | **3 dic** | ⏳ Espera |
| **A8** | Revisar PR de Jesús (Clases + Secuencia equipo) | Jonnatan (Análisis) | PR de `u4-jesus-ortiz` | Jesús abre PR | **2 dic** | ⏳ Espera |

| # | Tarea | Responsable | Evidencia | Dependencia | Fecha límite | Estado |
|---|---|---|---|---|---|---|
| **B1** | Antecedentes y alcance (E01) | Jorge (Coordinación) | Sección en `U4-E01_CasosUso.md` o archivo aparte | A1 (merge) | **27 nov** | ⏳ Espera |
| **B2** | Revisión del boceto U3 (Estados 01–04 ↔ RF/UC) | Jorge (Coordinación) | Tabla trazabilidad boceto → modelos | A1 | **27 nov** | ⏳ Espera |
| **B3** | Trazabilidad completa (RF → UC → Dominio → Clases → Secuencia) | Jorge (Coordinación) | Matriz en E01 | A1, B1, B2 | **28 nov** | ⏳ Espera |
| **B4** | Decisiones de MVP y Estado 04 (Pendientes #5 y #6) | Jorge (Coordinación) | Decisión documentada | A2 | **26 nov** | 🔴 Pendiente |
| **B5** | E02 individual: RF-04 (Tiempo espera estimado) | Jorge (Coordinación) | `U4-E02_Garcia_Jorge_Secuencia.md` + PDF | A1 | **28 nov** | ⏳ Espera |
| **B6** | E04 (bitácora) | Jorge (Coordinación) | `gestion/Bitacoras/U4/U4-E04_Garcia_Jorge_Bitacora.pdf` | A1 | **29 nov** | ⏳ Espera |

| # | Tarea | Responsable | Evidencia | Dependencia | Fecha límite | Estado |
|---|---|---|---|---|---|---|
| **C1** | Diagrama de Clases completo (atributos tipados, visibilidad, operaciones, multiplicidades desde Dominio) | Jesús (Desarrollo) | `docs/U4/modelos/U4-E01_Clases.md` | A1 (rama desde main) | **28 nov** | ⏳ Espera |
| **C2** | Objeto concreto (instancia ejemplo) para validar Clases | Jesús (Desarrollo) | Sección en Clases o archivo aparte | C1 | **28 nov** | ⏳ Espera |
| **C3** | Diccionario de datos (atributos, tipos, reglas) | Jesús (Desarrollo) | `docs/U4/modelos/U4-E01_Diccionario.md` | C1 | **28 nov** | ⏳ Espera |
| **C4** | Diagrama de Secuencia de equipo completo: "Solicitar turno" con `alt` (hay/no hay disponibilidad RF-06/RF-07) | Jesús (Desarrollo) | `docs/U4/modelos/U4-E01_Secuencia.md` | C1 | **28 nov** | ⏳ Espera |
| **C5** | E02 individual: RF-03 (Saturación Bajo/Medio/Alto) | Jesús (Desarrollo) | `U4-E02_Ortiz_Jesus_Secuencia.md` + PDF | A1 | **28 nov** | ⏳ Espera |
| **C6** | E04 (bitácora) | Jesús (Desarrollo) | `gestion/Bitacoras/U4/U4-E04_Ortiz_Jesus_Bitacora.pdf` | A1 | **29 nov** | ⏳ Espera |
| **C7** | Alinear Secuencia con Clases (cada mensaje = operación pública +) | Jesús (Desarrollo) | Verificación cruzada | C1, C4 | **29 nov** | ⏳ Espera |

| # | Tarea | Responsable | Evidencia | Dependencia | Fecha límite | Estado |
|---|---|---|---|---|---|---|
| **D1** | Revisar PR #6 (Calidad) — coherencia, UML, trazabilidad | Emmanuel (Calidad) | Review en GitHub PR #6 | A1 (asignado revisor) | **26 nov** | 🔴 Pendiente |
| **D2** | Checklist coherencia 4 modelos (CasosUso ↔ Dominio ↔ Clases ↔ Secuencia) | Emmanuel (Calidad) | Checklist en `U4-E01_Checklist_Coherencia.md` | D1, C1, C4 | **29 nov** | ⏳ Espera |
| **D3** | Estructura del PDF de E01 (portada, índice, 4 diagramas con imágenes, enlaces GitHub, glosario) | Emmanuel (Calidad) | `docs/U4/U4-E01_Estructura_PDF.md` | D2, A4 | **30 nov** | ⏳ Espera |
| **D4** | E02 individual: RF-05 (Tiempo traslado, P2) | Emmanuel (Calidad) | `U4-E02_Obregon_Emmanuel_Secuencia.md` + PDF | A1 | **28 nov** | ⏳ Espera |
| **D5** | E04 (bitácora) | Emmanuel (Calidad) | `gestion/Bitacoras/U4/U4-E04_Obregon_Emmanuel_Bitacora.pdf` | A1 | **29 nov** | ⏳ Espera |
| **D6** | Armar PDF final E01 (Documentación) | Emmanuel (Calidad) | `docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf` | D3, A4 | **1 dic** | ⏳ Espera |
| **D7** | Subir PDFs E02 y E04 de los 4 a Classroom (idénticos a main) | Emmanuel (Calidad) | Classroom | Todos los PDFs listos | **2–3 dic** | ⏳ Espera |

| # | Tarea | Responsable | Evidencia | Dependencia | Fecha límite | Estado |
|---|---|---|---|---|---|---|
| **Z1** | Exportar todos los Mermaid a imágenes (PNG 1920px) | Equipo (coordinado por Emmanuel) | `docs/U4/imagenes/*.png` | A3, C1, C4 | **1 dic** | ⏳ Espera |
| **Z2** | Generar PDFs E02 (4) y E04 (4) | Cada quien | `docs/U4/*.pdf`, `gestion/Bitacoras/U4/*.pdf` | A5, B5, C5, D4, A6, B6, C6, D5 | **1–2 dic** | ⏳ Espera |
| **Z3** | Pegar enlaces GitHub (`.md` y PDFs) en Trello: [ACT-49], [ACT-51], [ACT-64] | Emmanuel (Calidad) | Tarjetas Trello actualizadas | Z2 | **2 dic** | ⏳ Espera |
| **Z4** | Entrega en Classroom (PDFs idénticos a main) | Emmanuel (Calidad) | Classroom | Z2, Z3 | **3 dic** | ⏳ Espera |

---

## Orden y dependencias (crítico)

```
┌─────────────────────────────────────────────────────────────┐
│ 1. MERGE PR #6 (A1) → main actualizado                       │
│    └─ Emmanuel revisa → approve → Jonnatan mergea           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. CREAR 3 RAMAS DESDE main (solo si Jonnatan lo indica)    │
│    u4-jorge-garcia  |  u4-jesus-ortiz  |  u4-emmanuel-obregon│
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  COORDINACIÓN  │     │  DESARROLLO   │     │  CALIDAD    │
   │   (Jorge)     │     │   (Jesús)     │     │ (Emmanuel)  │
   ├─────────────┤     ├─────────────┤     ├─────────────┤
   │ B1, B2, B3  │     │ C1, C2, C3  │     │ D1 (review  │
   │ B4 (decide  │     │ C4 (alt     │     │  PR #6),    │
   │  pend #5,6) │     │  RF-06/07)  │     │ D2, D3, D6  │
   │ B5 (E02    │     │ C5 (E02     │     │ D4 (E02     │
   │  RF-04)     │     │  RF-03)     │     │  RF-05)     │
   │ B6 (E04)    │     │ C6 (E04)    │     │ D5 (E04)    │
   └─────────────┘     │ C7 (alineal)│     │ D7 (Classroom)│
                       └─────────────┘     └─────────────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. CIERRE (paralelo, coordinado por Emmanuel)               │
│    Z1: Exportar Mermaid → imágenes                          │
│    Z2: PDFs E02 (4) + E04 (4)                               │
│    Z3: Enlaces en Trello [ACT-49], [ACT-51], [ACT-64]       │
│    Z4: Entrega Classroom                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Notas clave para cada responsable

### Jonnatan (Análisis) — Rama `u4-jonnatan-martinez` (actual)
- **No crear nueva rama.** Trabajo en esta rama hasta merge PR #6.
- Tras merge: **NO sigo en esta rama**. Mi E02 y E04 ya están aquí. Solo esperar merge y luego generar PDFs.
- Mi revisión: PR de Jesús (Clases + Secuencia) — asignado en README.

### Jorge (Coordinación) — Rama `u4-jorge-garcia` (crear tras merge)
- **Decide pendientes #5 y #6** (MVP y Estado 04) **antes del 26 nov** (A2).
- B1–B3 alimentan la trazabilidad del PDF E01 (que arma Emmanuel).
- E02 = RF-04 (tiempo espera). Usa mismo dominio: `CentroSalud.tiempoEsperaEstimado`, `NivelSaturacion`.

### Jesús (Desarrollo) — Rama `u4-jesus-ortiz` (crear tras merge)
- **Clases y Secuencia de equipo son TU responsabilidad completa.**
- Usa borrador en `~/borradores-u4/desarrollo/` como base.
- Dominio → Clases → Secuencia **deben ser coherentes**: mismos conceptos, mismas multiplicidades, cada mensaje = operación pública en Clases.
- Secuencia equipo: escenario "Solicitar turno" con `alt` (CA-RF-06a éxito / CA-RF-06b sin disp.).
- E02 = RF-03 (saturación). Conceptos: `CentroSalud.nivelSaturacion : NivelSaturacion`.

### Emmanuel (Calidad) — Rama `u4-emmanuel-obregon` (crear tras merge)
- **Revisa PR #6 YA** (D1). Es bloqueante para todo.
- Checklist coherencia (D2): CasosUso ↔ Dominio (conceptos, multiplicidades), Dominio ↔ Clases (atributos, asociaciones), Clases ↔ Secuencia (mensajes = operaciones).
- PDF E01 estructura (D3): portada, índice, 4 diagramas (imágenes + enlace .md), glosario, trazabilidad, decisiones.
- E02 = RF-05 (traslado, P2). Conceptos: `Ubicacion` (paciente), `CentroSalud.ubicacion`, `CalculadorTraslado` (clase de control en Clases).
- Arma PDF final E01 (D6) y sube a Classroom (D7).

---

## Fechas límite resumen

| Fecha | Hitos |
|---|---|
| **26 nov (mié)** | Merge PR #6 (A1), Decidir pendientes #5 y #6 (B4), Review PR #6 (D1) |
| **27 nov** | Jorge: B1, B2 | Jonnatan: A3 si hay feedback |
| **28 nov** | Jorge: B5 | Jesús: C1–C5 | Emmanuel: D4 | Jonnatan: A5 |
| **29 nov** | Jonnatan: A6 | Jorge: B6 | Jesús: C6, C7 | Emmanuel: D2, D5 |
| **30 nov** | Emmanuel: D3 |
| **1 dic** | Jonnatan: A4 | Emmanuel: D6, Z1 |
| **2 dic** | Jonnatan: A8 | Emmanuel: Z3 |
| **3 dic** | Jonnatan: A7 | Emmanuel: Z4 (Classroom) |