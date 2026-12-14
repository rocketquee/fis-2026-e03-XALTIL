# TRASPASO_U4.md — Contexto completo para retomar la Unidad 4 (XALTIL)

**Fecha:** 2026-11-30  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rama:** `u4-jonnatan-martinez`  
**PR vigente:** #6 (u4-jonnatan-martinez → main, abierto, sin merge)

---

## 1. Contexto

| Elemento | Detalle |
|---|---|
| **Materia** | FIS · SCC-1007 |
| **Proyecto** | XALTIL |
| **Equipo** | Webtons |
| **Unidad** | 4 — Modelo de análisis |

### Integrantes y roles U4

| Integrante | Rol U4 | Rama (cuando se cree) |
|---|---|---|
| Jorge García Villegas | Coordinación | `u4-jorge-garcia` |
| Jonnatan Martínez Aquino | Análisis | `u4-jonnatan-martinez` (actual) |
| Jesús Adán Ortiz Saucedo | Desarrollo | `u4-jesus-ortiz` |
| Emmanuel Obregón Estrada | Calidad y Documentación | `u4-emmanuel-obregon` |

---

## 2. Qué pide U4 (Evidencias y calendario)

| Evidencia | Descripción | Peso | Responsable principal | Formato |
|---|---|---|---|---|
| **E01** | Modelo de análisis de equipo (Casos de Uso, Dominio, Clases, Secuencia) | 40 | Equipo (Documentación arma PDF final) | PDF único `U4-E01_XALTIL_ModeloAnalisis.pdf` |
| **E02** | Escenario individual de secuencia (un RF por integrante) | 30 | Individual | PDF `U4-E02_Nombre_Apellido_Escenario.pdf` |
| **E03** | Examen individual (escrito) | 20 | Individual | Según indicaciones |
| **E04** | Bitácora individual (9 campos, entradas reales) | 10 | Individual | PDF `U4-E04_Nombre_Apellido_Bitacora.pdf` |

### Calendario (cierre 1–3 dic)

- **26 nov (miércoles):** Límite para cerrar PR #6, merge a main, crear ramas de los otros 3
- **27–30 nov:** Trabajo en paralelo en cada rama (E01 completo, E02, E04)
- **1–3 dic:** Exportar Mermaid a imágenes, generar PDFs, subir enlaces a Trello, entrega en Classroom

### Diagramas (regla obligatoria)

- **Herramienta editable:** Mermaid (`.md` en GitHub, se ve y edita ahí)
- **UML correcto:** Casos de uso (actor, UC, límite sistema, sin include/extend salvo justificación), Dominio (clases de conceptos, asociaciones con multiplicidad justificada), Clases (atributos tipados, visibilidad, operaciones), Secuencia (participantes, mensajes, alt/loop correctos)
- **Integrados en PDF:** El PDF final de E01 incluye las imágenes exportadas de los 4 diagramas
- **Original en GitHub:** Los `.md` con Mermaid quedan en el repo (rama de cada quien → main tras PR)
- **Enlace en PDF y Trello:** Cada PDF incluye la URL del archivo `.md` en GitHub; en Trello ([ACT-49], [ACT-51], [ACT-64]) se pegan los enlaces a los PDFs y a los `.md`

---

## 3. Reglas de GitHub (no negociables)

1. **Una rama por persona:** `u4-nombre-apellido` (minúsculas, guiones). Ej: `u4-jorge-garcia`.
2. **PR a main:** Cada rama abre PR hacia `main`. **Nadie hace merge propio**; otra persona revisa y aprueba.
3. **Nadie aprueba su propio PR.** Revisión asignada por rol (ver README.md líneas 43-47).
4. **Commits pequeños** con prefijo `docs:` (documentación) o `fix:` (corrección). Un tema por commit.
5. **PDFs de Classroom idénticos a main:** Lo que se entrega en Classroom es exactamente lo que está en `main` tras merge de los 4 PRs.
6. **NO tocar `docs/U1`, `docs/U2`, `docs/U3`.** Solo `docs/U4/` y `gestion/Bitacoras/U4/`.
7. **Diagramas en Mermaid** (UML correcto), editables en GitHub.
8. **Respetar mayúsculas/minúsculas:** `docs/U4/modelos/`, `gestion/Bitacoras/`.
9. **Usar `.gitkeep`** en carpetas vacías.
10. **No crear PDF vacíos** (se generan al final, tras merge a main).

---

## 4. Decisiones tomadas y por qué

| # | Decisión | Justificación (cita U2/U3) |
|---|---|---|
| 1 | **Dos casos de uso (UC-01, UC-02)** | Boceto U3: Estado 01→02 (búsqueda+lista) = UC-01; Estado 02→03A/03B (solicitud+confirmación/alternativa sin disp.) = UC-02. Un objetivo de usuario = un UC. |
| 2 | **RNF-01 como restricción transversal (no UC)** | U3 Sección D: "RNF-01 expresa la condición verificable de RG-03, no un comportamiento repetido". No describe objetivo de actor → no es UC. Se cita en fichas UC-01 y UC-02. |
| 3 | **Sin `include` / `extend` entre UC-01 y UC-02** | UC-01 es precondición práctica de UC-02 (se documenta en ficha UC-02). La alternativa "sin disponibilidad → elegir otro" es flujo alternativo de UC-02 (alt), no `extend`. |
| 4 | **8 conceptos de dominio** (6 entidades + 2 enumeraciones): Paciente, CentroSalud, Ubicación, EspecialidadMedica, NivelSaturacion (enum), Busqueda, SolicitudTurno, EstadoSolicitud (enum). Criterio: identidad propia + reglas/asociaciones con multiplicidad + no es solo dato de otro. |
| 5 | **Folio = atributo `String` de SolicitudTurno** | U3 RF-07: "mostrar un mensaje de confirmación con un folio". No menciona "Folio" como entidad persistente separada. No hay regla ni multiplicidad sobre Folio. |
| 6 | **PersonalRecepcion FUERA del dominio modelado** | U2 TO-BE: carril separado (actor que actualiza datos vía RG-02). U3 RG-02: "información... proporcionada o actualizada por los centros". El escenario modelado (búsqueda + solicitud por paciente) no lo usa. Es operación de mantenimiento, no flujo del paciente. |
| 7 | **E02 individual (Análisis) = solo RF-01** | Mi rol es Análisis; mi E02 cubre RF-01 (búsqueda y validación). RF-02 es la **salida** de RF-01 (CA-RF-01a: "ejecuta la búsqueda y **muestra la lista de resultados**"; CA-RF-02a/b detallan formato). No incluyo RF-05 (P2), CalculadorTraslado, loop, ni clases técnicas (BuscadorCentros, etc.). |

---

## 5. Estado real verificado con git/GitHub (honesto, sin porcentajes inflados)

### Qué EXISTE en la rama `u4-jonnatan-martinez` (PR #6)

| Archivo | Estado | Qué contiene |
|---|---|---|
| `docs/U4/modelos/U4-E01_CasosUso.md` | **Completo (borrador validable)** | 2 UC con fichas, diagrama Mermaid, 6 pendientes con quién decide. Sin include/extend. RNF-01 como restricción. |
| `docs/U4/modelos/U4-E01_Dominio.md` | **Completo (borrador validable)** | 8 conceptos justificados con citas U2/U3, tabla multiplicidades, diagrama Mermaid con 8 conceptos, 6 pendientes con quién decide. Folio=atributo, PersonalRecepcion fuera. |
| `docs/U4/modelos/individuales/U4-E02_Martinez_Jonnatan_Secuencia.md` | **Completo (borrador validable)** | E02 = RF-01. Flujo principal + 2 alternativas (validación fallida, pocos resultados). Diagrama Mermaid con `alt` correcto. Propuestas de operaciones para Clases. Diccionario datos. 8 decisiones documentadas. 10 pendientes. |
| `docs/U4/modelos/U4-E01_Clases.md` | **Plantilla mínima** | Estructura vacía con referencias. Contenido completo en borrador local `~/borradores-u4/desarrollo/` para Jesús. |
| `docs/U4/modelos/U4-E01_Secuencia.md` | **Plantilla mínima** | Estructura vacía con referencias. Contenido completo en borrador local `~/borradores-u4/desarrollo/` para Jesús. |
| `README.md` | **Actualizado** | Estructura U4 + reglas GitHub + integrantes (roles actualizados a U4). |
| Carpetas + `.gitkeep` | **Creadas** | `docs/U4/modelos/individuales/`, `gestion/Bitacoras/U4/` |

### Qué NO EXISTE (pendiente de crear tras merge PR #6)

| Qué falta | Quién lo hace | En qué rama |
|---|---|---|
| Clases completo (atributos tipados, operaciones, multiplicidades) | Jesús (Desarrollo) | `u4-jesus-ortiz` |
| Secuencia de equipo completo (escenario principal con alt, loop, todos los mensajes) | Jesús (Desarrollo) | `u4-jesus-ortiz` |
| E02 de Jorge (RF-04) | Jorge (Coordinación) | `u4-jorge-garcia` |
| E02 de Jesús (RF-03) | Jesús (Desarrollo) | `u4-jesus-ortiz` |
| E02 de Emmanuel (RF-05) | Emmanuel (Calidad) | `u4-emmanuel-obregon` |
| E04 de los 4 (bitácoras con trabajo real) | Cada quien | Su rama |
| PDF de E01 (arma Documentación) | Emmanuel (Calidad) | `u4-emmanuel-obregon` |
| PDFs de E02 y E04 | Cada quien | Su rama |
| Exportación Mermaid → imágenes | Equipo | Al final |
| Enlaces en Trello ([ACT-49], [ACT-51], [ACT-64]) | Equipo | Al final |

### Estado del PR #6 (verificado)

- **Estado:** Abierto (OPEN)
- **Mergeable:** Sí (sin conflictos con main)
- **Revisor asignado:** **Pendiente** (Emmanuel debe ser agregado como revisor en GitHub)
- **Reviews:** 0 (ninguna aún)
- **Commits en PR:** 7 (desde `6028166` hasta `9d18eb7`), todos `fix:` o `docs:` por mí (Análisis)

---

## 6. Los 6 pendientes de validar y quién decide cada uno

| # | Pendiente | Quién decide | Dónde está documentado |
|---|---|---|---|
| 1 | **Búsqueda → CentroSalud: ¿0..\* o 1..\*?** (RF-02 "≥3 cuando existan"; CA-RF-02b permite <3, ¿permite 0?) | **Equipo** (ver CA-RF-02b) | `U4-E01_Dominio.md` §6, `U4-E01_CasosUso.md` §6 |
| 2 | **RG-01: ¿invariante o precondición?** (`CentroSalud.tieneDisponibilidad` ¿invariante del dominio o precondición en `SolicitudTurno`?) | **Análisis + Desarrollo** | `U4-E01_Dominio.md` §6 |
| 3 | **EspecialidadMedica: ¿enum o clase?** (¿Catálogo fijo o extensible? U2/U3 no lo dicen) | **Análisis + Desarrollo** | `U4-E01_Dominio.md` §6 |
| 4 | **Ubicación del paciente: ¿en Búsqueda o en Paciente?** (RF-05 necesita ubicación paciente para traslado) | **Análisis** | `U4-E01_Dominio.md` §6 |
| 5 | **¿RF-05 y RF-07 (P2) entran al MVP?** (Son prioridad 2 en U3) | **Coordinación** (Jorge) | `U4-E01_Dominio.md` §6, `U4-E01_CasosUso.md` §6 |
| 6 | **Estado 04 del boceto sin RF** (consulta folio provisional, sin RF propio en U3) | **Coordinación** (Jorge) | `U4-E01_Dominio.md` §6 |

> **Regla:** Estos NO se deciden en los archivos. Se dejan como "pendiente de validar" con quién decide. La decisión se toma en reunión/acuerdo y luego se refleja en el modelo.

---

## 7. Errores ya cometidos y cómo evitarlos

| Error | Qué pasó | Cómo evitarlo |
|---|---|---|
| **Nombre de rama invertido** | Usé `u4-martinez-jonnatan` en vez de `u4-jonnatan-martinez` | Siempre `u4-nombre-apellido` (nombre de pila, luego apellido). Verificar antes de `git push`. |
| **Trabajo de otros roles** | Metí clases técnicas (BuscadorCentros, CalculadorTraslado) en Análisis; modelé RF-05/RF-07 que son P2 | Análisis = conceptos de dominio, casos de uso, secuencia con "Sistema" genérico. Desarrollo decide clases técnicas. Mi E02 = solo RF-01. |
| **Clases técnicas en Análisis** | Diagrama de Secuencia de equipo con `BuscadorCentros`, `GestorTurnos`, `CalculadorTraslado` | En análisis: participante "Sistema XALTIL". Desarrollo (Jesús) descompone en clases de control en su rama. |
| **Mezclar RF en E02** | Incluí RF-02, RF-05, loop traslado en mi E02 | Mi E02 = **un solo RF principal** (RF-01). RF-02 es salida del mismo flujo (CA-RF-01a lo dice). RF-05 es P2. |
| **Autoevaluarse con "PASS"** | Puse "PASS" en bitácora sin revisión de otro | Bitácora = registro de lo que **realmente hice** (commits, PR, revisiones). No autoevaluación. Lo valida el revisor del PR. |
| **Afirmar cosas no verificadas** | Dije "PR mergeado" sin verificarlo; di por hecho que Emmanuel revisó | **Siempre verificar:** `git log`, `gh pr view`, `git status`. No asumir. |
| **Suplantar a otros integrantes** | Escribí bitácora/revisión a nombre de Jorge/Jesús/Emmanuel | **Nunca** escribo a nombre de otro. Cada quien sube su trabajo desde su cuenta. Yo solo dejo borradores guía en `~/borradores-u4/`. |

---

## 8. Enlaces

| Enlace | Descripción |
|---|---|
| **PR #6** | `https://github.com/<owner>/fis-2026-e03-XALTIL/pull/6` (u4-jonnatan-martinez → main) |
| **Archivos en rama** | `docs/U4/modelos/U4-E01_CasosUso.md`, `U4-E01_Dominio.md`, `U4-E01_Clases.md`, `U4-E01_Secuencia.md`, `individuales/U4-E02_Martinez_Jonnatan_Secuencia.md` |
| **Trello** | [ACT-49] E01 Modelo análisis equipo, [ACT-51] E02 Escenarios individuales, [ACT-64] E02 Jonnatan (RF-01) |
| **Classroom** | https://classroom.google.com/u/1/c/ODc1NzMxODg4OTkw?hl=es |

---

## Prompt de arranque para sesión nueva

> **Copia y pega esto al iniciar una sesión nueva:**
>
> ```
> Lee AGENTS.md, ESTADO_U4.md, docs/U4/TRASPASO_U4.md y PENDIENTES_U4.md, haz git status y dime dónde quedamos.
> ```