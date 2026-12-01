# MENSAJE PARA EL GRUPO (copia y pega en WhatsApp / Teams / Trello)

---

**Equipo Webtons — U4: Estado actual y siguientes pasos**  
**Fecha:** 2026-11-30  
**De:** Jonnatan (Análisis)

---

## 📍 DÓNDE ESTAMOS

**PR #6 (u4-jonnatan-martinez → main) ABIERTO, SIN MERGE**  
🔗 `https://github.com/<owner>/fis-2026-e03-XALTIL/pull/6`

**Contenido del PR (mi rama, trabajo de Análisis):**
- `U4-E01_CasosUso.md` — 2 UC (Buscar y ver centros / Solicitar turno). RNF-01 restricción. Sin include/extend.
- `U4-E01_Dominio.md` — 8 conceptos (Paciente, CentroSalud, Ubicación, EspecialidadMedica, NivelSaturacion enum, Busqueda, SolicitudTurno, EstadoSolicitud enum). Folio = atributo String. PersonalRecepción FUERA.
- `U4-E02_Martinez_Jonnatan_Secuencia.md` — Mi E02 = RF-01 completo (flujo principal + 2 alternativas). Secuencia con `alt` correcto.
- `U4-E01_Clases.md` y `U4-E01_Secuencia.md` — Plantillas mínimas (contenido completo en borradores locales para Jesús).
- `README.md` — Estructura U4 + reglas GitHub actualizadas.

---

## ⏳ QUÉ FALTA PARA DESBLOQUEAR AL EQUIPO

### 1. REVISIÓN PR #6 (BLOQUEANTE) — **Emmanuel**
- Emmanuel debe ser **agregado como revisor en GitHub** y hacer review.
- Checklist coherencia (CasosUso ↔ Dominio ↔ Clases ↔ Secuencia) en borrador `borradores-u4/calidad/U4-E01_Calidad_Emmanuel_Obregon.md`.
- **Sin review → no hay merge → no se crean las 3 ramas → nadie puede avanzar.**

### 2. DECIDIR 2 PENDIENTES CLAVE (antes 26 nov) — **Jorge (Coordinación)**
- **Pendiente #5:** ¿RF-05 (traslado) y RF-07 avanzado (P2) entran al MVP? (Recomendación: NO, MVP mínimo).
- **Pendiente #6:** ¿Estado 04 del boceto (consulta folio) se incluye? (Recomendación: NO, sin RF propio en U3).
- Decisión se documenta en acta/comentario PR y actualiza modelos si cambia alcance.

### 3. MERGE PR #6 — **Jonnatan (tras approve de Emmanuel)**
- Merge a main → main actualizado.
- **SOLO DESPUÉS** creo las 3 ramas: `u4-jorge-garcia`, `u4-jesus-ortiz`, `u4-emmanuel-obregon`.

---

## 📋 BORRADORES LISTOS PARA CADA QUIEN (en `~/borradores-u4/`)

| Integrante | Rol | Archivo guía | Qué contiene |
|---|---|---|---|
| **Jorge** | Coordinación | `borradores-u4/coordinacion/U4-E01_Coordinacion_Jorge_Garcia.md` | Antecedentes, revisión boceto, trazabilidad, decisiones MVP/Estado 04, E02 RF-04 |
| **Jesús** | Desarrollo | `borradores-u4/desarrollo/U4-E01_Desarrollo_Jesu_Ortiz.md` | Clases completo (entidades, control, DTOs), objeto concreto, diccionario, Secuencia equipo completa (alt RF-06/07), E02 RF-03 |
| **Emmanuel** | Calidad | `borradores-u4/calidad/U4-E01_Calidad_Emmanuel_Obregon.md` | Checklist coherencia 4 modelos, estructura PDF E01, E02 RF-05, exportación Mermaid |
| **Todos** | — | `borradores-u4/plantilla-bitacora.md` | Plantilla E04 con 9 campos + ejemplos reales (Jonnatan) + filas [COMPLETAR] |

> **⚠️ IMPORTANTE:** Son **borradores guía**. Cada quien **revisa, adapta, completa con su trabajo real** y sube **desde su propia cuenta** en su rama. **Yo no subo trabajo de otros.**

---

## 🗓️ FECHAS CLAVE

| Fecha | Hito | Responsable |
|---|---|---|
| **26 nov (MIÉ)** | Review PR #6 + Decidir pendientes #5 y #6 + Merge PR #6 | Emmanuel + Jorge + Jonnatan |
| **27 nov** | Crear 3 ramas desde main | Jonnatan |
| **27-28 nov** | Jorge: antecedentes, trazabilidad, E02 RF-04 / Jesús: Clases, Secuencia equipo, E02 RF-03 / Emmanuel: Review PRs, checklist, E02 RF-05 | Cada quien en su rama |
| **29 nov** | E04 bitácoras (4) | Cada quien |
| **30 nov** | Estructura PDF E01 (Emmanuel) | Emmanuel |
| **1 dic** | Exportar Mermaid → imágenes + PDF E01 final | Equipo (coord. Emmanuel) |
| **2 dic** | PDFs E02 (4) + E04 (4) listos + Enlaces en Trello | Emmanuel + cada quien |
| **3 dic** | Entrega Classroom (PDFs idénticos a main) | Emmanuel |

---

## ✅ ACCIONES INMEDIATAS (HOY)

1. **Emmanuel:** Entra a GitHub → PR #6 → "Add reviewer" → @emmanuel-obregon → Haz review con checklist.
2. **Jorge:** Decide pendientes #5 y #6 (MVP y Estado 04) → comenta en PR #6 o en Trello [ACT-49].
3. **Jesús:** Revisa borrador `borradores-u4/desarrollo/U4-E01_Desarrollo_Jesu_Ortiz.md` — avísame dudas.
4. **Todos:** Revisa `borradores-u4/plantilla-bitacora.md` — prepara tus entradas reales.

---

## 🔗 ENLACES ÚTILES

- **PR #6:** `https://github.com/<owner>/fis-2026-e03-XALTIL/pull/6`
- **Repo:** `https://github.com/<owner>/fis-2026-e03-XALTIL`
- **Trello:** [ACT-49] E01 Modelo análisis, [ACT-51] E02 Escenarios, [ACT-64] E02 Jonnatan (RF-01)
- **Classroom:** https://classroom.google.com/u/1/c/ODc1NzMxODg4OTkw?hl=es
- **Borradores locales:** `~/borradores-u4/` (fuera de git, cada quien copia a su máquina)

---

## ⚠️ REGLAS QUE NO SE ROMPEN (recordatorio)

- Una rama por persona: `u4-nombre-apellido` (minúsculas, guiones).
- **NO merge propio**, **NO force push**, **NO apruebo mi PR**.
- **NO escribo** revisiones/bitácoras/commits a nombre de otros.
- **NO invento requisitos**: lo no respaldado en U2/U3 → "pendiente de validar".
- Commits `docs:` / `fix:` pequeños, un tema por commit.
- Diagramas Mermaid (UML correcto), editables en GitHub.
- PDFs de Classroom = idénticos a main (se generan al final).

---

**Cualquier duda, avísenme. Vamos a cerrar esto esta semana.** 🚀

**Jonnatan (Análisis)**  
Rama: `u4-jonnatan-martinez`