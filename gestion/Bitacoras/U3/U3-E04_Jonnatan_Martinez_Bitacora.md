# BITÁCORA INDIVIDUAL DE TRABAJO — UNIDAD 3

Ingeniería de Requisitos
Estudiante: Martínez Aquino Jonnatan · Ingeniería en Sistemas Computacionales
Equipo: Webtons · Proyecto: XALTIL · Docente: Ruth Aivi Chávez Rodríguez
Materia: Fundamentos de Ingeniería de Software (SCC-1007) · Rol U3: Desarrollo / prototipo
Evidencia: U3-E04 · Fecha original: 17/11/2026 · Actualización: 12/12/2026
Evidencias atendidas: U3-E02 (obtención y redacción de requisitos, individual) y U3-E01 (especificación de requisitos, en equipo)

---

## 1. Registro de actividades

Esta bitácora documenta las aportaciones individuales de la Unidad 3 y su relación con las evidencias del equipo. Se utiliza el formato obligatorio de nueve campos: `Fecha`, `Actividad (ACT-XX)`, `Actividad evaluada (U#-E0#)`, `Caso`, `Responsabilidad`, `Hallazgo`, `Decisión`, `Siguiente paso` y `Evidencia`. Los seis registros iniciales se restauran desde el respaldo `fb52469^` dentro de `gestion/Bitacoras/U3/` (carpeta vigente de bitácoras en `main`), conservando los hallazgos y decisiones originales e incorporando los enlaces verificables en GitHub.

**Tabla 1.** *Registro 1 — Obtención: plan de consulta y fuentes*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E02 |
| **Caso** | XALTIL, búsqueda de centros (CAP-01) |
| **Responsabilidad** | Revisé la fuente disponible (F-01, documento U2-E01 del 07/10/2026) y planteé las preguntas de mi parte: qué datos ingresa el paciente al buscar un centro, cuántos resultados coinciden normalmente y con qué método se estimaría el tiempo de traslado. |
| **Hallazgo** | F-01 es un antecedente del equipo, no una confirmación por usuarios. Las consultas a pacientes, personal de recepción y directivos aún no se realizan. |
| **Decisión** | Registrar esas consultas como plan (B1) y no como fuentes con ID, para no presentar entrevistas inexistentes; marcar lo no confirmado como «Pendiente». |
| **Siguiente paso** | Realizar una encuesta corta con el equipo y registrarla con fecha y respaldo reales. |
| **Evidencia** | `docs/U3/Aportes/Martinez_Jonnatan_Aporte.md` (secciones 1 y 2) y `docs/U3/U3-E01_XALTIL_Requisitos.md` (secciones B1 y B2): PR #2 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>), commits `7c9b60b` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/7c9b60b3e7a30b97eef36bfdd5f25565d392cf44>), `1f5948a` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/1f5948ad3cdf8993cc4d9f4809d1a7f26b349aa5>) y `533e459` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/533e4590d337d16ff024067a6758efde01670558>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con enlace real de GitHub; clave de Trello pendiente de confirmar.

**Tabla 2.** *Registro 2 — Redacción de RF-01 y RF-02*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E02 |
| **Caso** | XALTIL, CAP-01 |
| **Responsabilidad** | Redacté mis dos requisitos: RF-01 (ingreso de ubicación y especialidad, con aviso en texto cuando falte un dato) y RF-02 (lista de al menos tres centros coincidentes, con aviso cuando hay menos), con fuente F-01 / N-02 y prioridad P1 con su motivo. |
| **Hallazgo** | La versión inicial no cubría errores de captura ni pocos resultados; además, el origen solo se apoya en F-01. |
| **Decisión** | Incluir esos casos en el enunciado, dejar ambos requisitos en estado «Por validar» y justificar P1 por ser el inicio del proceso y la base para comparar centros. |
| **Siguiente paso** | Ajustar enunciados y estado cuando se obtengan resultados de la consulta real. |
| **Evidencia** | `docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf` (sección 4) y `docs/U3/U3-E01_XALTIL_Requisitos.md` (sección E): PR #2 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>), commits `7c9b60b` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/7c9b60b3e7a30b97eef36bfdd5f25565d392cf44>) y `e4ced7c` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/e4ced7c28152e62bdb0750e15c4af71e7ca8da17>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con enlace real de GitHub; clave de Trello pendiente de confirmar.

**Tabla 3.** *Registro 3 — Criterios de aceptación*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E02 |
| **Caso** | XALTIL, CAP-01 |
| **Responsabilidad** | Definí cuatro criterios en formato Dado, Cuando, Entonces: CA-RF-01a y CA-RF-01b, CA-RF-02a y CA-RF-02b, con caso de éxito y alternativa. |
| **Hallazgo** | Sin la alternativa, los requisitos del recorrido principal no tenían forma de comprobarse ante datos faltantes o resultados insuficientes. |
| **Decisión** | Cada criterio describe una condición, una acción y un resultado observable, y no se cuenta como requisito adicional. |
| **Siguiente paso** | Verificar con QA que los criterios sean comprobables y coincidan con el boceto. |
| **Evidencia** | `docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf` (sección 5) y `docs/U3/U3-E01_XALTIL_Requisitos.md` (sección F): PR #2 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>), commits `7c9b60b` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/7c9b60b3e7a30b97eef36bfdd5f25565d392cf44>) y `e4ced7c` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/e4ced7c28152e62bdb0750e15c4af71e7ca8da17>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con enlace real de GitHub; clave de Trello pendiente de confirmar.

**Tabla 4.** *Registro 4 — Boceto del recorrido prioritario*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E01 |
| **Caso** | XALTIL |
| **Responsabilidad** | Identifiqué los cuatro momentos del recorrido (01 Inicio, 02 Acción, 03 Respuesta con 03A éxito y 03B error, 04 Consulta) y preparé el boceto con flechas e identificadores de los requisitos. |
| **Hallazgo** | El recorrido necesitaba un estado de error cuando el centro no tiene disponibilidad (RF-06, RG-01), y el estado 04 no tiene un requisito propio. |
| **Decisión** | Mostrar el error con texto y la opción de elegir otro centro; marcar el estado 04 como provisional, pendiente de validar, para no inventar un requisito. |
| **Siguiente paso** | Subir el PNG a docs/U3/prototipo/ desde mi rama y abrir el PR para revisión. |
| **Evidencia** | Archivo vigente `docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf>, que sustituyó el PNG inicial citado en la sección G del E01): commits `3d8e731` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/3d8e731687589e8beefe063cd261af155a6ed9dc>) y `5dbb0c1` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/5dbb0c1663be7bf1c5534e7d298dd9c1b1c094ca>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con la ruta final vigente del prototipo y commits reales en `main`; clave de Trello pendiente de confirmar.

**Tabla 5.** *Registro 5 — Borrador de aporte y PDF individual*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E02 |
| **Caso** | XALTIL |
| **Responsabilidad** | Elaboré el borrador Martinez_Jonnatan_Aporte.md y el PDF individual con las seis partes: identificación, método y fuentes, hallazgos, dos requisitos, aceptación y cierre. |
| **Hallazgo** | Tengo una fuente documentada y tres preguntas pendientes; el documento debe distinguir lo confirmado de lo pendiente. |
| **Decisión** | Trabajar en mi rama individual y no editar el archivo integrado del equipo al mismo tiempo que otra persona. |
| **Siguiente paso** | Abrir el PR hacia main, solicitar revisión a otro integrante y enlazar el PR integrado. |
| **Evidencia** | `docs/U3/Aportes/Martinez_Jonnatan_Aporte.md` y `docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf`: PR #2 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>, commits `7c9b60b` y `1f5948a`) y PR #3 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/3>, commits `1c7c7a8` <https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/1c7c7a8ff8cced9cab34d47120ea047929878b21> y `8364a1d` <https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/8364a1dabae79ae1d315144bf77ab56be3f9ac3c>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con enlaces reales a PR #2 y PR #3 en GitHub; clave de Trello pendiente de confirmar.

**Tabla 6.** *Registro 6 — Revisión de coherencia del E01*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 16/11/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E01 |
| **Caso** | XALTIL |
| **Responsabilidad** | Contrasté el E01 con el material de clase y apliqué las correcciones: B1 a B4, IDs de necesidades, autores por requisito, criterios con alternativa, RNF-01 verificable, prioridades, backlog, trazabilidad y boceto. |
| **Hallazgo** | Las consultas F-02 a F-04 figuraban como fuentes sin haberse realizado, había 7 de 8 requisitos en P1 y los autores estaban sin asignar. |
| **Decisión** | Pasar las consultas a plan, bajar RF-05 a P2, asignar dos requisitos por integrante y registrar la versión 0.2 en el historial. |
| **Siguiente paso** | Integrar el E01 en main mediante PR revisado por otra persona. |
| **Evidencia** | `docs/U3/U3-E01_XALTIL_Requisitos.md` (historial H.2, versión 0.2): commits `5799c79` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/5799c794858c664ab1f7f5acd7473be89beec7b3>), `e4ced7c` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/e4ced7c28152e62bdb0750e15c4af71e7ca8da17>) y `533e459` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/533e4590d337d16ff024067a6758efde01670558>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro restaurado de `fb52469^` con commits verificados en `main`; clave de Trello pendiente de confirmar.

**Tabla 7.** *Registro 7 — Atención de observaciones docentes de U3 y restauración de bitácora en `main`*

<!-- cols: 2.4, 5.1 -->
| Campo | Registro |
|---|---|
| **Fecha** | 12/12/2026 |
| **Actividad (ACT-XX)** | PENDIENTE: ACT-XX |
| **Actividad evaluada (U#-E0#)** | U3-E02 y U3-E04 |
| **Caso** | XALTIL, corrección integral de evidencias individuales de la Unidad 3 |
| **Responsabilidad** | Reconstruí `U3-E02` con fuente editable `.md` y PDF en formato oficial, incorporando fuentes documentales reales (`F-02` a `F-06`: Reglamento de Prestaciones Médicas del IMSS, Reglamento de la LGS en Materia de Prestación de Servicios de Atención Médica, Lineamientos CLUES, `NOM-024-SSA3-2012`, `LFPDPPP`/`LGPDPPSO` 2025 y OSRM HTTP API), tabla de reglas/condiciones con responsable de confirmación local y estado, y declaración de uso de IA sin marcadores. Además, restauré y reconstruí esta bitácora `U3-E04` en `gestion/Bitacoras/U3/` a partir de `fb52469^` con los nueve campos por registro y enlaces reales en GitHub. |
| **Hallazgo** | En `main`, la bitácora `U3-E04` había sido eliminada en el commit `fb52469` (18/11/2026), los registros originales carecían del campo `Actividad (ACT-XX)` y conservaban marcadores `[pegar...]`, y PR #2 y PR #3 se habían fusionado sin comentarios ni revisión de otro integrante. En `U3-E02` permanecía `[completar antes de entregar]` y faltaba especificar quién confirmaría cada regla de disponibilidad y sus fuentes reales. |
| **Decisión** | Restaurar `U3-E04` en `gestion/Bitacoras/U3/` sin duplicar la carpeta por mayúsculas, dejar `PENDIENTE: ACT-XX` y `PENDIENTE` en revisión cruzada sin inventar datos, publicar `.md` y `.pdf` de ambas evidencias, y reportar al equipo las referencias desactualizadas de `U3-E01` sin modificar documentos ajenos. |
| **Siguiente paso** | Consultar el tablero de Trello para reemplazar los `PENDIENTE: ACT-XX` y URLs de tarjeta en los siete registros, confirmar el estado de la revisión cruzada y ejecutar las consultas pendientes con pacientes y centro piloto. |
| **Evidencia** | `docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf` y `docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.md` en commit `c6492d7` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/c6492d7c33e3a81a83b766525f907d6674019946>); restauración de `gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.pdf` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.pdf>) y `gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.md` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.md>) en `main` (respaldo previo a eliminación en `fb52469`: <https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/fb52469734f58377de78f9e4acdbac25a23d31cc>). Trello: PENDIENTE: URL de la tarjeta. |

*Nota.* Registro de cierre de correcciones de la Unidad 3 al 12/12/2026; claves `ACT-XX` pendientes de obtener desde Trello.

## 2. Evidencia de la aportación

El trabajo realizado se respalda en los siguientes entregables verificables en `main`:

- [docs/U3/Aportes/Martinez_Jonnatan_Aporte.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Aportes/Martinez_Jonnatan_Aporte.md): borrador con preguntas, fuentes, necesidad `N-02`, requisitos `RF-01` y `RF-02`, y criterios de aceptación.
- [docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf) y su fuente editable [docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.md): investigación individual, fuentes oficiales `F-02` a `F-06`, tabla de reglas/condiciones, requisitos `RF-01` y `RF-02`, criterios y referencias APA 7.
- [docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf): wireframes del recorrido con las pantallas de inicio, acceso, reserva de turno, historial y confirmación.
- [docs/U3/U3-E01_XALTIL_Requisitos.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md): especificación integrada del equipo.
- [gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.pdf) y su fuente editable [gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U3/U3-E04_Jonnatan_Martinez_Bitacora.md): bitácora individual restaurada con los nueve campos por registro.
- [Tablero de Trello del equipo XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil): tarjetas de `U3-E01` y `U3-E02` (PENDIENTE: códigos `ACT-XX` y URLs específicas de cada tarjeta).

## 3. Revisión cruzada

**Revisión recibida:** PENDIENTE. Los Pull Requests PR #2 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>) y PR #3 (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/3>) se integraron directamente sin comentarios ni revisiones registradas por otro integrante en GitHub; no existe evidencia de revisión por parte de otro compañero.

**Revisión otorgada:** PENDIENTE. No consta revisión registrada por escrito en Pull Requests de otros integrantes durante la Unidad 3.

## 4. Seguimiento y correcciones

Correcciones realizadas en la versión inicial (conservadas de `fb52469^`):

- Las consultas planeadas se movieron de fuentes (B2) a plan de obtención (B1), sin ID de fuente.
- Se asignaron dos requisitos por integrante y se reformuló RNF-01 para que sea verificable.
- Se bajó RF-05 a P2 y se añadieron casos alternativos en los criterios de aceptación.
- Se simplificó la tabla de aportaciones del apartado A.6 del E01 y se alineó el backlog con las tarjetas reales de Trello.

**Tabla 8.** *Estado actualizado de correcciones y pendientes de la Unidad 3*

<!-- cols: 2.2, 1.4, 3.9 -->
| Elemento | Estado | Seguimiento y evidencia |
|---|---|---|
| **Integración de aportes individuales en `main` (PR #2 y PR #3)** | Completado | Fusionados en `main` mediante `1f5948a` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/2>) y `8364a1d` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/3>), sin revisión cruzada registrada. |
| **Fuentes reales, reglas, declaración de IA y formato de `U3-E02`** | Completado | Actualizado con fuente `.md` y PDF en commit `c6492d7` (<https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/c6492d7c33e3a81a83b766525f907d6674019946>). |
| **Restauración, 9 campos, enlaces y formato de `U3-E04`** | Completado | Restaurada en `gestion/Bitacoras/U3/` desde `fb52469^` con actualización al 12/12/2026 en `main`. |
| **Códigos `ACT-XX` y URLs de Trello (Registros 1 a 7)** | Pendiente | PENDIENTE: ACT-XX en los 7 registros de la Tabla 1 a la Tabla 7; falta consultar el tablero de Trello del equipo. |
| **Revisión cruzada (recibida y otorgada)** | Pendiente | PENDIENTE: no existe evidencia en PR #2, PR #3 ni en otros PR de la Unidad 3. |
| **Consultas de campo (pacientes/familiares y centro piloto)** | Pendiente | PENDIENTE: faltan encuesta/entrevista local, prueba de traslado y acuerdos operativos de actualización (B1 y B4 del E01). |
| **Examen `U3-E03` y exposición del equipo** | Pendiente | PENDIENTE: confirmar fecha y estado final de la exposición y de las capturas finales fuera de GitHub. |
| **Desalineaciones detectadas en `U3-E01` (equipo)** | Reportado al equipo | Reportado sin editar el archivo de equipo: `U3-E01` enlaza el PNG borrado en lugar de `U3_Prototipo_Xaltil_Recorrido.pdf`, mantiene `[pegar]` en URLs de Trello y `Pendiente` en enlaces de PR, y el prototipo muestra historial médico pese a quedar fuera del alcance en A.4. |

*Nota.* Elaboración propia a partir del historial de la rama `main` y la comparación con `fb52469^` al 12/12/2026.

## 5. Nota sobre el uso de IA

Para elaborar los borradores de esta unidad, revisar su coherencia con el material de clase y generar la imagen del boceto mediante un script se utilizó Claude (Anthropic) como apoyo. La IA generó borradores; las fuentes, los estados de validación y los autores se contrastaron con los documentos del equipo antes de incluirlos, y no se registraron entrevistas ni enlaces inexistentes. En la restauración del 12/12/2026 se empleó apoyo automatizado para verificar los hashes y PR en el historial de Git, estructurar la fuente en Markdown y generar el PDF en formato oficial bajo revisión del estudiante. Las decisiones sobre alcance, prioridades y requisitos fueron revisadas por el estudiante. El uso de IA se documenta para mantener la transparencia académica.
