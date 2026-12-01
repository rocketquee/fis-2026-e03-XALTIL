# BORRADOR — Plantilla E04 Bitácora Individual (9 campos)

**⚠️ BORRADOR — Cada quien lo revisa, adapta y sube desde su cuenta**  
**Fecha:** 2026-11-30  
**Para:** Los 4 integrantes (Jorge, Jonnatan, Jesús, Emmanuel)  
**Archivo final:** `gestion/Bitacoras/U4/U4-E04_Nombre_Apellido_Bitacora.pdf` (uno por integrante)  
**Regla:** **SOLO trabajo real** — commits, PR, revisiones, reuniones que **realmente hiciste**. No inventes hallazgos.

---

## 9 campos obligatorios (uno por entrada)

| Campo | Descripción | Ejemplo (reemplaza con lo tuyo) |
|---|---|---|
| **1. Fecha** | Día de la actividad | 2026-11-25 |
| **2. Actividad** | Qué hiciste (verbo: creó, revisó, corrigió, validó, exportó, escribió) | Creó diagrama de Casos de Uso (Mermaid) en `U4-E01_CasosUso.md` |
| **3. Evidencia** | Archivo, commit, PR, enlace concreto | Commit `9d18eb7` · `docs/U4/modelos/U4-E01_CasosUso.md` · PR #6 |
| **4. Rol** | Tu rol en U4 (Coordinación / Análisis / Desarrollo / Calidad y Documentación) | Análisis |
| **5. Tiempo (h)** | Horas dedicadas (aprox.) | 2.5 h |
| **6. Decisiones tomadas** | Qué decidiste y por qué (cita U2/U3 si aplica) | Decidí 2 UC (UC-01 Buscar, UC-02 Solicitar) basado en boceto U3 Estados 01→02 y 02→03A/03B. RNF-01 como restricción (U3 Sección D). Sin include/extend. |
| **7. Pendientes generados** | Qué quedó "pendiente de validar" y quién decide | Pendiente #1: Búsqueda→CentroSalud 0..* vs 1..* (Equipo). Pendiente #5: RF-05 P2 en MVP (Coordinación). |
| **8. Bloqueos / Riesgos** | Qué te impide avanzar / qué riesgo ves | PR #6 sin revisor asignado (Emmanuel). Merge bloquea creación de 3 ramas. |
| **9. Próximos pasos** | Qué harás tú en los próximos días | Esperar merge PR #6 → generar PDF E02 RF-01 → E04 bitácora → revisar PR de Jesús. |

---

## Entradas de ejemplo por integrante (REEMPLAZA con tu trabajo real)

### Jonnatan (Análisis) — Entradas reales de mi trabajo

| Fecha | Actividad | Evidencia | Rol | Tiempo | Decisiones | Pendientes | Bloqueos | Próximos |
|---|---|---|---|---|---|---|---|---|
| 2026-11-28 | Creó estructura carpetas U4 + README | Commit `6028166` · `docs/U4/`, `README.md` | Análisis | 1 h | Estructura según especificación; reglas GitHub en README | — | — | Avanzar Casos de Uso |
| 2026-11-28 | Creó Casos de Uso v1 (2 UC, RNF-01 restricción) | Commit `d481145` · `U4-E01_CasosUso.md` | Análisis | 3 h | 2 UC por objetivos usuario (boceto U3). RNF-01 no es UC (U3 Sección D). | UC-01 incluye RF-03/04/05 ¿un UC o varios? | — | Validar con equipo |
| 2026-11-29 | Corrigió Casos de Uso: quitó include/extend, fichas completas | Commit `2f2b2be` · `U4-E01_CasosUso.md` | Análisis | 2 h | Sin include/extend (precondición práctica + alt en UC-02). Fichas con CA. | PersonalReception ¿actor? | — | Dominio |
| 2026-11-29 | Creó Dominio v1 (10 conceptos) | Commit `d481145` · `U4-E01_Dominio.md` | Análisis | 3 h | 10 conceptos con justificación U2/U3. RG citadas. | — | — | Reducir a 8 |
| 2026-11-29 | Corrigió Dominio: 8 conceptos, Folio=atributo, PersonalRecepcion fuera | Commit `310db3e`, `bccb5d3`, `9d18eb7` · `U4-E01_Dominio.md` | Análisis | 4 h | Criterio: identidad + reglas + no dato de otro. Folio: RF-07 no dice entidad. PersonalRecep: carril separado TO-BE. | 6 pendientes con quién decide | — | E02 individual |
| 2026-11-29 | Creó E02 individual RF-01 (búsqueda + validación + lista) | Commit `9d18eb7` · `U4-E02_Martinez_Jonnatan_Secuencia.md` | Análisis | 3 h | RF-02 = salida de RF-01 (CA-RF-01a). Validación en sistema. Sin RF-05, CalculadorTraslado, loop. Participante "Sistema XALTIL". | Coherencia con Clases (Jesús). Multiplicidad resultados. Catálogo especialidades. | — | PDF E02 |
| 2026-11-29 | Plantillas mínimas Clases y Secuencia equipo | Commit `9d18eb7` · `U4-E01_Clases.md`, `U4-E01_Secuencia.md` | Análisis | 1 h | Plantillas para Jesús (Desarrollo). Referencias a Dominio/CasosUso. | Jesús completa en su rama | — | Revisar PR de Jesús |
| 2026-11-30 | Creó TRASPASO_U4.md, PENDIENTES_U4.md, borradores equipo | Commits actuales | Análisis | 3 h | Documentar TODO para traspaso. Borradores guía (no trabajo de otros). | Merge PR #6 pendiente | PR #6 sin revisor | Verificar merge → PDFs |

### Jorge (Coordinación) — [COMPLETAR CON LO QUE REALMENTE HICE]

| Fecha | Actividad | Evidencia | Rol | Tiempo | Decisiones | Pendientes | Bloqueos | Próximos |
|---|---|---|---|---|---|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Coordinación | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Coordinación | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

### Jesús (Desarrollo) — [COMPLETAR CON LO QUE REALMENTE HICE]

| Fecha | Actividad | Evidencia | Rol | Tiempo | Decisiones | Pendientes | Bloqueos | Próximos |
|---|---|---|---|---|---|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Desarrollo | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Desarrollo | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

### Emmanuel (Calidad) — [COMPLETAR CON LO QUE REALMENTE HICE]

| Fecha | Actividad | Evidencia | Rol | Tiempo | Decisiones | Pendientes | Bloqueos | Próximos |
|---|---|---|---|---|---|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Calidad y Documentación | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | Calidad y Documentación | [h] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

---

## Instrucciones para generar el PDF final

1. **Copia esta plantilla** a tu carpeta local (fuera de git si quieres, o en tu rama).
2. **Borra las filas de ejemplo** y **escribe SOLO tus entradas reales** (mínimo 5-8 entradas por persona).
3. **Cada entrada = una actividad concreta** (commit, PR, revisión, reunión, decisión, exportación, escritura).
4. **No inventes hallazgos** ni "PASS". Si no hiciste algo, no lo pongas.
5. **Evidencia = trazable:** commit hash, archivo, PR #, enlace Trello, acta reunión.
6. **Exporta a PDF** (VS Code: Print to PDF / Pandoc / Markdown PDF extension).
7. **Guarda en:** `gestion/Bitacoras/U4/U4-E04_TuNombre_TuApellido_Bitacora.pdf`
8. **Sube en tu rama** (`u4-tu-nombre-apellido`) y abre PR a main.
9. **Enlace en Trello** [ACT-51] y en PDF E01 (anexo).

---

## Checklist antes de entregar

- [ ] Todas las entradas son trabajo **real** que yo hice (commits, PR, revisiones, decisiones)
- [ ] No hay entradas de trabajo de otros integrantes
- [ ] No hay "PASS", "OK", "aprobado" sin evidencia de revisión ajena
- [ ] Cada entrada tiene: fecha, actividad, evidencia (commit/PR/archivo), rol, tiempo, decisión, pendiente, bloqueo, próximo paso
- [ ] PDF generado y legible
- [ ] Archivo en `gestion/Bitacoras/U4/` con nombre correcto (mayúsculas: Bitacoras, U4-E04_Nombre_Apellido_Bitacora.pdf)
- [ ] PR abierto a main, revisor asignado según README