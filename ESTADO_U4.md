# ESTADO_U4.md — Estado de la Unidad 4 (Modelo de análisis)

**Última actualización:** 2026-11-29  
**Rama actual:** `u4-jonnatan-martinez`

---

## 1. QUIÉN SOY

- **Nombre:** Jonnatan Martínez Aquino
- **Rol en U4:** Análisis
- **Rama:** `u4-jonnatan-martinez`
- **Equipo Webtons:**
  - Jorge García Villegas — Coordinación
  - Jonnatan Martínez Aquino — Análisis
  - Jesús Adán Ortiz Saucedo — Desarrollo
  - Emmanuel Obregón Estrada — Calidad y Documentación

---

## 2. ESTADO ACTUAL

### PR #6 (u4-jonnatan-martinez → main)
- **Estado:** Abierto, sin merge
- **Revisor asignado:** Emmanuel (Calidad) — **pendiente asignación real en GitHub**
- **Archivos en el PR:**
  - `docs/U4/modelos/U4-E01_CasosUso.md` — 2 UC (UC-01 Buscar y ver centros, UC-02 Solicitar turno). RNF-01 como restricción. Sin include/extend.
  - `docs/U4/modelos/U4-E01_Dominio.md` — 8 conceptos (Paciente, CentroSalud, Ubicación, EspecialidadMedica, NivelSaturacion enum, Busqueda, SolicitudTurno, EstadoSolicitud enum). Folio = atributo String. PersonalRecepcion fuera (actor externo RG-02). 6 pendientes con quién decide.
  - `docs/U4/modelos/individuales/U4-E02_Martinez_Jonnatan_Secuencia.md` — E02 solo RF-01. RF-02 citando CA-RF-01a y CA-RF-02a/b. Secuencia con `alt` para error. Sin RF-05, CalculadorTraslado, loop.
  - `docs/U4/modelos/U4-E01_Clases.md` — Plantilla mínima (contenido en borrador local).
  - `docs/U4/modelos/U4-E01_Secuencia.md` — Plantilla mínima (contenido en borrador local).
  - `README.md` — Estructura U4 + reglas GitHub.
  - Carpetas + `.gitkeep`.

### Clases y Secuencia de equipo
- **Plantilla mínima** en esta rama (Análisis).
- **Contenido completo** en borradores locales `~/borradores-u4/desarrollo/` para Jesús.
- Jesús los completa en su rama `u4-jesus-ortiz` (pendiente crear tras merge PR #6).

### Borradores de los otros 3 (fuera de git, en `~/borradores-u4/`)
- `coordinacion/U4-E01_Coordinacion_Jorge_Garcia.md` — Jorge: antecedentes, revisión boceto, trazabilidad, E02 RF-04.
- `desarrollo/U4-E01_Desarrollo_Jesu_Ortiz.md` — Jesús: clases, objeto concreto, diccionario, secuencia equipo "Solicitar turno" (alt hay/no hay disponibilidad RF-06/RF-07), E02 RF-03.
- `calidad/U4-E01_Calidad_Emmanuel_Obregon.md` — Emmanuel: checklist coherencia 4 modelos, estructura PDF E01, E02 RF-05.
- `plantilla-bitacora.md` — E04 9 campos + ejemplos [COMPLETAR CON LO QUE REALMENTE HICE].

---

## 3. REGLAS QUE NO SE ROMPEN

- Una rama por persona: `u4-nombre-apellido` (minúsculas, guiones).
- NO tocar `docs/U1`, `docs/U2`, `docs/U3`.
- NO merge, NO aprobar PR propio. El PR lo revisa otra persona.
- NO escribir revisiones ni bitácoras a nombre de otras personas.
- NO inventar requisitos: lo no respaldado en U2/U3 → "pendiente de validar".
- NO usar ejemplos de Factura/Partida/340 USD (son solo del material de clase).
- Commits pequeños con prefijo `docs:` o `fix:`. Un tema por commit.
- Diagramas en Mermaid (UML correcto), editables en GitHub.
- Respetar mayúsculas/minúsculas: `docs/U4/modelos/`, `gestion/Bitacoras/`.
- Usar `.gitkeep` en carpetas vacías.
- No crear PDF vacíos (se generan al final).

---

## 4. PENDIENTES DE VALIDAR (sin decidir)

| # | Pendiente | Quién decide |
|---|---|---|
| 1 | **Búsqueda → CentroSalud: ¿0..* o 1..*?** (RF-02 "≥3 cuando existan"; CA-RF-02b permite <3, ¿permite 0?) | Equipo (ver CA-RF-02b) |
| 2 | **RG-01: ¿invariante o precondición?** (¿`CentroSalud.tieneDisponibilidad` es invariante o precondición en `SolicitudTurno`?) | Análisis + Desarrollo |
| 3 | **EspecialidadMedica: ¿enum o clase?** (¿Catálogo fijo o extensible? U2/U3 no lo dicen) | Análisis + Desarrollo |
| 4 | **Ubicación del paciente: ¿en Búsqueda o en Paciente?** (RF-05 necesita ubicación paciente para traslado) | Análisis |
| 5 | **¿RF-05 y RF-07 (P2) entran al MVP?** (Son prioridad 2 en U3) | Coordinación |
| 6 | **Estado 04 del boceto sin RF** (consulta folio provisional, sin RF propio en U3) | Coordinación |

---

## 5. SIGUIENTES PASOS

| Orden | Acción |
|---|---|
| a | **Revisar diff del README en PR #6** (10 líneas borradas; confirmar que no se perdió contenido de U1-U3, integrantes, seguimiento). |
| b | **Decidir si Ubicación y EspecialidadMedica son concepto o atributo** (según criterio: identidad propia + reglas/asociaciones con multiplicidad). |
| c | **Agregar a Emmanuel como revisor real en GitHub** y esperar su revisión. |
| d | **Tras el merge en main:** crear ramas `u4-jorge-garcia`, `u4-jesus-ortiz`, `u4-emmanuel-obregon` desde main actualizado, **solo si yo lo indico**. |
| e | **Después:** E04 (bitácora con trabajo real, commits, PR), PDFs (E01 por Documentación, E02/E04 individual), exportar diagramas Mermaid a imágenes, enlaces en Trello ([ACT-49], [ACT-51], [ACT-64]). |

---

## 6. AL EMPEZAR UNA SESIÓN NUEVA

1. Leer este archivo (`ESTADO_U4.md`) y `AGENTS.md`.
2. Ejecutar `git status` y `git log --oneline -5`.
3. Resumir dónde quedamos antes de hacer nada.
4. **NO asumir** que algo cambió; verificar estado actual.