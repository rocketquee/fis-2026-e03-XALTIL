# U4-E04 · BITÁCORA INDIVIDUAL DE TRABAJO — UNIDAD 4

- **Institución:** Instituto Tecnológico de San Pedro Coahuila · Ingeniería en Sistemas Computacionales
- **Asignatura:** Fundamentos de Ingeniería de Software (`SCC-1007`) · Unidad 4: Modelo de análisis
- **Proyecto:** XALTIL · **Equipo:** Webtons
- **Estudiante:** Jonnatan Martínez Aquino · **Rol U4:** Análisis
- **Evidencias atendidas:** `U4-E01` (modelo de análisis del equipo), `U4-E02` (escenario individual de secuencia) y `U4-E04` (bitácora individual)
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Lugar:** San Pedro, Coahuila · **Fecha original:** 02 de diciembre de 2026 · **Actualización:** 12 de diciembre de 2026

---

## 1. Registro de actividades de la Unidad 4

Esta bitácora documenta cronológicamente las actividades realizadas durante la Unidad 4 en el proyecto XALTIL con los nueve campos obligatorios (`Fecha`, `Actividad (ACT-XX)`, `Actividad evaluada (U#-E0#)`, `Caso`, `Responsabilidad`, `Hallazgo`, `Decisión`, `Siguiente paso` y `Evidencia`), empleando exclusivamente los códigos `ACT-XX` y enlaces verificables del repositorio y del tablero de Trello.

**Tabla 1.** *Registro 1 — Estructura de Unidad 4, Casos de Uso y Modelo de Dominio*

| Campo | Registro |
|---|---|
| **Fecha** | 29/11/2026 |
| **Actividad (ACT-XX)** | `ACT-49`: Definir estructura de carpetas U4 y elaborar modelos base de Casos de Uso y Dominio del equipo (`U4-E01`). |
| **Actividad evaluada (U#-E0#)** | `U4-E01` |
| **Caso** | `C01 — XALTIL: estructura U4, casos de uso y modelo de dominio` |
| **Responsabilidad** | Creé la estructura de carpetas bajo `docs/U4/` y `gestion/Bitacoras/U4/`, actualicé el `README.md`, elaboré `U4-E01_CasosUso.md` con dos casos de uso (`UC-01` buscar y ver centros; `UC-02` solicitar turno) y `U4-E01_Dominio.md` con las reglas `RG-01` a `RG-03`, y dejé plantillas base para Clases y Secuencia de equipo. |
| **Hallazgo** | El borrador inicial incluía requisitos no funcionales como si fueran casos de uso y mezclaba conceptos técnicos con el dominio; además, el análisis de Unidad 3 exigía conservar `RNF-01` como restricción transversal y reducir el alcance a objetivos reales del actor `Paciente / Familiar`. |
| **Decisión** | Reducir el diagrama de Casos de Uso a dos objetivos (`UC-01` y `UC-02`) sin relaciones `include` ni `extend` artificiales, consolidar ocho conceptos en el modelo de dominio (seis entidades y dos enumeraciones) y abrir PR #6 hacia `main` para revisión de Calidad. |
| **Siguiente paso** | Someter el avance a revisión en GitHub y depurar cualquier nombre técnico restante antes de que Desarrollo y Coordinación trabajen en paralelo. |
| **Evidencia** | [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6) · Commits [`6028166`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/6028166f35551bd6e28aeec9363d26d27bce38bb), [`181b230`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/181b23049a767fc28f85fc9c2af2d5082d0396b1), [`d481145`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/d4811451abd3d334aac9ff9e89885f421de6010d), [`2f2b2be`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/2f2b2be655c8f4f39cff9aaf545983f7041bd05f) y [`3c3b825`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/3c3b8252016b5f9b83b60a8677872fda630e9b9a) · [Trello (`ACT-49`)](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* Primer bloque de trabajo en la rama `u4-jonnatan-martinez` integrado mediante PR #6.

**Tabla 2.** *Registro 2 — Depuración de Casos de Uso, Dominio y documentos de traspaso*

| Campo | Registro |
|---|---|
| **Fecha** | 30/11/2026 – 01/12/2026 |
| **Actividad (ACT-XX)** | `ACT-49`: Depurar modelos de Casos de Uso y Dominio y coordinar pendientes del equipo para `U4-E01`. |
| **Actividad evaluada (U#-E0#)** | `U4-E01` |
| **Caso** | `C01 — XALTIL: depuración de Casos de Uso, Dominio y coordinación` |
| **Responsabilidad** | Retiré nombres técnicos prematuros (`hayDisponibilidad`, `validarEntrada`) de `U4-E01_CasosUso.md`, aseguré la coincidencia exacta de ocho conceptos entre texto, tabla y diagrama en `U4-E01_Dominio.md` justificando `Ubicacion`, `EspecialidadMedica`, `NivelSaturacion` y `EstadoSolicitud`, y publiqué `TRASPASO_U4.md` y `PENDIENTES_U4.md`. |
| **Hallazgo** | Al fusionar PR #7, Emmanuel Obregón Estrada (`@Emmanuel604`) observó por comentario en GitHub que los diagramas Mermaid aún no se visualizaban correctamente en el repositorio; además, subsistían seis supuestos abiertos (`P-01` a `P-06` y alcance de `RF-05`/`RF-07` en MVP) por resolver entre Análisis, Desarrollo y Coordinación. |
| **Decisión** | Mantener únicamente conceptos de dominio en `U4-E01_CasosUso.md` y `U4-E01_Dominio.md`, listar explícitamente los seis pendientes con su responsable y corregir la sintaxis Mermaid de los diagramas en un siguiente PR. |
| **Siguiente paso** | Completar el escenario individual `U4-E02` y resolver los errores de renderización Mermaid señalados por Calidad. |
| **Evidencia** | [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7) · Commits [`bccb5d3`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/bccb5d3a5da8d695df16da19a0171fd0093ca88a), [`9d18eb7`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/9d18eb70cade7bcfa786f24c1b06824dc86dee16), [`854af21`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/854af21e4ff8e352684f6a1e91878cf6c28b59af) y [`0514377`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/0514377184f558c0d060832da2f86ce1a40addef) · [Trello (`ACT-49`)](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* PR #7 recibió revisión explícita de `@Emmanuel604` solicitando corregir la visualización de los diagramas.

**Tabla 3.** *Registro 3 — Escenario individual de búsqueda y validación (`RF-01` / `RF-02`)*

| Campo | Registro |
|---|---|
| **Fecha** | 30/11/2026 – 01/12/2026 |
| **Actividad (ACT-XX)** | `ACT-64` (respaldado en `ACT-51`): Elaborar el escenario individual de secuencia `U4-E02` sobre `RF-01` y `RF-02`. |
| **Actividad evaluada (U#-E0#)** | `U4-E02` |
| **Caso** | `C01 — XALTIL: escenario individual de búsqueda y validación (RF-01 / RF-02)` |
| **Responsabilidad** | Depuré `U4-E02` retirando `RF-05` (`P2`) y la clase técnica `CalculadorTraslado`, justifiqué `RF-02` como salida observable de `RF-01` conforme a `CA-RF-01a`, reconstruí el diagrama de secuencia UML con bloques `alt`/`else` anidados sin `rect rgb` y completé las secciones de escenario, diccionario y decisiones. |
| **Hallazgo** | Incluir `RF-05` y un bloque `loop` de traslado duplicaba el escenario individual asignado a Calidad (`U4-E02` de Emmanuel Obregón), y el bloque `rect rgb` anterior rompía la legibilidad UML en GitHub. |
| **Decisión** | Acotar `U4-E02` exclusivamente a `RF-01` y `RF-02` (`CA-RF-01a/b` y `CA-RF-02a/b`), utilizar el participante genérico `Sistema XALTIL` en el análisis y enviar PR #8 para verificación de Calidad. |
| **Siguiente paso** | Exportar los diagramas Mermaid a PNG de alta resolución y corregir la compatibilidad de `U4-E01_CasosUso.md` para su renderización en GitHub. |
| **Evidencia** | [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8) (con comentario de recepción de `@Emmanuel604`) · Commits [`310db3e`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/310db3e3ed4658f4cd56f3bf24a74dbc5cf9fb92), [`14e7235`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/14e72352e61ff94253091fa0459a62d3d78a1380), [`149f52c`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/149f52ce4867dce950924ff862d07fc797f00f86) y [`b59d91c`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/b59d91c430db9b1ca4ba6b09a6a850db2109e052) · [Trello (`ACT-64` / `ACT-51`)](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* El alcance individual respeta la asignación de requisitos `RF-01` y `RF-02` de `U3-E02`.

**Tabla 4.** *Registro 4 — Corrección de sintaxis Mermaid, exportación PNG y enlaces a `main`*

| Campo | Registro |
|---|---|
| **Fecha** | 02/12/2026 – 03/12/2026 |
| **Actividad (ACT-XX)** | `ACT-64` y `ACT-49`: Corregir diagramas Mermaid, exportar imágenes PNG y actualizar enlaces al original hacia `main`. |
| **Actividad evaluada (U#-E0#)** | `U4-E01` y `U4-E02` |
| **Caso** | `C01 — XALTIL: corrección de sintaxis Mermaid, exportación PNG y enlaces a main` |
| **Responsabilidad** | Atendí la observación de Calidad (PR #7) retirando `note` y `classDef` de `U4-E01_CasosUso.md` para migrarlo a `flowchart LR`, exporté las imágenes PNG (`U4-E01_CasosUso.png`, `U4-E01_Dominio.png` y el PNG individual de secuencia) en `docs/U4/modelos/img/`, limpié archivos temporales del repositorio (`borradores-u4/`, `AGENTS.md`, `package.json`) y actualicé los enlaces al original hacia `main`. |
| **Hallazgo** | Los enlaces previos apuntaban a la rama temporal `u4-jonnatan-martinez` y los archivos temporales de trabajo y `node_modules` contaminaban la raíz del repositorio tras pruebas locales de exportación. |
| **Decisión** | Estandarizar todas las rutas de enlace al original hacia `main`, conservar únicamente las fuentes `.md` y sus imágenes PNG en `docs/U4/modelos/` y fusionar PR #9 y PR #10. |
| **Siguiente paso** | Crear la bitácora `U4-E04`, integrar las ramas del equipo en `u4-integracion` y exportar los documentos finales en PDF. |
| **Evidencia** | [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9) y [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) · Commits [`9048559`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/90485598c8b79abdd64a1d080852674b2c9297e2), [`7b25203`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/7b25203065b18aa636eef7e88ae334ee72e6519f), [`efc5b98`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/efc5b98e733996c29d38d6d5e96a753ffcf045f7), [`ec408e1`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/ec408e19d5fab7eaab41807ca95309a7ebd8d8fc), [`56ab829`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/56ab829ef9d2f190879623abe04b7c89f80b55f5), [`7acd5e0`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/7acd5e0611e6f568b39d6dae5c7ab1bc87359efd) y [`af2aad9`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/af2aad9711fe8472ceb9f5b1d0eb651248be7f1f) · [Trello (`ACT-64` / `ACT-49`)](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* Con PR #9 y PR #10 quedaron depurados los archivos auxiliares y validados los diagramas en GitHub.

**Tabla 5.** *Registro 5 — Bitácora inicial, integración del equipo y carga de PDFs en `main`*

| Campo | Registro |
|---|---|
| **Fecha** | 03/12/2026 |
| **Actividad (ACT-XX)** | `ACT-65` y `ACT-49`: Estructurar bitácora `U4-E04`, integrar aportes de equipo (`PR #15`) y publicar PDFs de cierre U4. |
| **Actividad evaluada (U#-E0#)** | `U4-E01`, `U4-E02` y `U4-E04` |
| **Caso** | `C01 — XALTIL: bitácora inicial, integración de equipo y carga de PDFs` |
| **Responsabilidad** | Creé el archivo inicial `U4-E04` en `gestion/Bitacoras/U4/` (`8710960`), integré los PRs de equipo hacia `main` (`PR #15`, `e1b5d79`) y cargué los PDFs de `U4-E01`, `U4-E02` y `U4-E04` mediante carga directa (`a0e7370`). |
| **Hallazgo** | La carga directa de archivos en `a0e7370` sobrescribió en `main` `U4-E01_Clases.md` y `U4-E01_Secuencia.md` con las plantillas mínimas respecto a `u4-integracion`; además, en `U4-E02` faltó portada, enlace al PR, correspondencia 1 a 1 con el diccionario de clases y el símbolo de «menor que 3» se convirtió en un emoji de corazón, mientras `U4-E04` quedó de una sola página sin portada ni reflexión y con su `.md` vacío. |
| **Decisión** | Conservar intactos los archivos de equipo (`U4-E01`) para reportar la desalineación sin editar trabajo ajeno, y programar la reconstrucción completa de `U4-E02` y `U4-E04` contra la rúbrica oficial. |
| **Siguiente paso** | Auditar ambos entregables individuales frente a la rúbrica de Unidad 4 y corregir todos los defectos de estructura, trazabilidad, formato y enlaces. |
| **Evidencia** | [PR #15](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15) · Commits [`8710960`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/87109602bc546450dd5498a520d581b059516d40), [`e1b5d79`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/e1b5d791758737e12572aca2ff8d514de92318a2) y [`a0e7370`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/a0e7370879d748a895cecaffc9cfc3afca327f91) · [Trello (`ACT-65` / `ACT-49`)](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* Se documenta con transparencia el efecto del commit `a0e7370` sobre `main` sin ocultar incidencias del cierre original.

**Tabla 6.** *Registro 6 — Auditoría contra rúbrica y corrección integral de `U4-E02` y `U4-E04`*

| Campo | Registro |
|---|---|
| **Fecha** | 12/12/2026 |
| **Actividad (ACT-XX)** | `ACT-64` y `ACT-65`: Corregir integralmente `U4-E02` y `U4-E04` contra la rúbrica oficial y verificar consistencia con `U4-E01` sin editarlo. |
| **Actividad evaluada (U#-E0#)** | `U4-E02` y `U4-E04` |
| **Caso** | `C01 — XALTIL: auditoría contra rúbrica y corrección integral de entregables individuales U4` |
| **Responsabilidad** | Reestructuré `U4-E02` en el orden exacto `A`–`E` con portada institucional, diagrama UML vectorial sincronizado con el editable Mermaid (`U4-E02_Jonnatan_Martinez_Secuencia.md`), correspondencia mensaje–operación con `BuscadorCentros`, `Busqueda` y `CentroSalud`, eliminación del defecto tipográfico de conversión a emoji, corrección de ruta relativa `../img/` y enlaces a PRs; además reconstruí `U4-E04` con portada, seis registros de nueve campos, revisión cruzada real, reporte de `U4-E01` y reflexión final, normalizando los nombres a `Jonnatan_Martinez`. |
| **Hallazgo** | La auditoría previa confirmó que los mensajes del diagrama de `U4-E02` no coincidían con las firmas propuestas en su sección D, la imagen del editable tenía ruta rota (`../../img/`), los nombres de archivo estaban invertidos (`Martinez_Jonnatan`) y la bitácora `.md` en `main` seguía siendo una plantilla sin completar. |
| **Decisión** | Dejar cero marcadores sin completar, conservar los códigos `ACT-XX` verificados en el repositorio (`ACT-49`, `ACT-51`, `ACT-64`, `ACT-65`), mantener la carpeta vigente `gestion/Bitacoras/U4/` sin duplicarla y reportar las desalineaciones de `U4-E01` sin modificar ningún archivo de equipo. |
| **Siguiente paso** | Notificar al equipo la desalineación de `U4-E01_Clases.md` y `U4-E01_Secuencia.md` en `main` respecto a `u4-integracion` y cerrar los PRs residuales abiertos (#17, #18 y #20) en GitHub. |
| **Evidencia** | Commit [`40da432`](https://github.com/rocketquee/fis-2026-e03-XALTIL/commit/40da43263c868125809e04b227fe284f70f55870) (`U4-E02`) · [U4-E02_Jonnatan_Martinez_Escenario.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E02_Jonnatan_Martinez_Escenario.pdf) · [U4-E02_Jonnatan_Martinez_Secuencia.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md) · [U4-E04_Jonnatan_Martinez_Bitacora.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U4/U4-E04_Jonnatan_Martinez_Bitacora.pdf) · [Tablero Trello](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil) |

*Nota.* Registro de cierre de la Unidad 4 actualizado al 12/12/2026 sobre la rama `main`.

---

## 2. Evidencia verificable de la aportación (GitHub y Trello)

Los entregables individuales y aportes de análisis de la Unidad 4 son verificables en la rama `main` del repositorio y en el tablero del equipo:

- **Escenario individual `U4-E02` (PDF con portada y secciones A–E):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E02_Jonnatan_Martinez_Escenario.pdf>
- **Fuente Markdown del escenario `U4-E02`:** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E02_Jonnatan_Martinez_Escenario.md>
- **Editable Mermaid de secuencia `U4-E02`:** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Imagen PNG exportada del diagrama `U4-E02`:** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>
- **Bitácora individual `U4-E04` (PDF y fuente Markdown):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U4/U4-E04_Jonnatan_Martinez_Bitacora.pdf> y <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/gestion/Bitacoras/U4/U4-E04_Jonnatan_Martinez_Bitacora.md>
- **Aportes individuales en modelos de equipo (`U4-E01`):** [U4-E01_CasosUso.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/U4-E01_CasosUso.md), [U4-E01_CasosUso.png](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E01_CasosUso.png), [U4-E01_Dominio.md](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/U4-E01_Dominio.md), [U4-E01_Dominio.png](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E01_Dominio.png) y [U4-E01_XALTIL_ModeloAnalisis.pdf](https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf).
- **Pull Requests de Unidad 4:** [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6), [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7), [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8), [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9), [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) y [PR #15](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15).
- **Tablero Trello (`ACT-49`, `ACT-51`, `ACT-64`, `ACT-65`):** <https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil>

---

## 3. Revisión cruzada

- **Revisión recibida:** **Emmanuel Obregón Estrada (`@Emmanuel604`)** dejó comentarios escritos en [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6) (validando la estructura inicial), en [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7) (solicitando corregir la visualización de los diagramas Mermaid en el repositorio, observación atendida en los PRs #8, #9 y #10) y en [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8) (confirmando la recepción de las actualizaciones). Cabe precisar que la integración se realizó sin registrar una aprobación formal (*Approve*) mediante la función *GitHub Reviews*.
- **Revisión otorgada / integración de equipo:** Ejecuté la fusión e integración en GitHub de los PRs [#11](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/11), [#12](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/12), [#13](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/13), [#14](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/14) y [#15](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15); sin embargo, en el historial de GitHub no consta una revisión escrita con observaciones línea por línea emitida hacia los PRs individuales de los compañeros durante la Unidad 4.

---

## 4. Desalineaciones reportadas sobre `U4-E01` (equipo — sin editar)

Conforme al alcance de esta bitácora, no se modificó ningún archivo del entregable de equipo `U4-E01`; la Tabla 7 documenta las desalineaciones verificadas para seguimiento del equipo.

**Tabla 7.** *Desalineaciones detectadas entre las fuentes en `main` y el documento integrado `U4-E01`*

| Hallazgo en `U4-E01` | Comparación verificada | Acción recomendada al equipo |
|---|---|---|
| **Sobrescritura de `U4-E01_Clases.md` y `U4-E01_Secuencia.md` en `main`** | El commit `a0e7370` (03/12/2026) reemplazó ambos archivos en `main` con las plantillas mínimas del 29/11, mientras la versión completa de Desarrollo sí existe en la rama `u4-integracion` y fue usada en `U4-E01_XALTIL_ModeloAnalisis.pdf`. | Restaurar en `main` la versión de `u4-integracion` (pendiente ya registrado en `README.md` §6 y `U5`). |
| **Estado de sintaxis en `U4-E01_CasosUso.md`** | El PDF `U4-E01` (§6.2 y §6.5.1) reporta sintaxis PlantUML (`useCaseDiagram`), pero `U4-E01_CasosUso.md` en `main` ya fue migrado a Mermaid `flowchart LR` (`ec408e1`). | Actualizar la nota de estado al reconciliar los modelos editables con el PDF integrado. |
| **Marcadores y atributo `tiempoTrasladoEstimado` en fuentes de equipo** | `U4-E01_CasosUso.md` y `U4-E01_Dominio.md` conservan etiquetas de marcador por completar en §1 y casillas abiertas; además, `U4-E01` (§6.2) señala revisar si `tiempoTrasladoEstimado` debe residir solo en `CentroSaludDTO` en lugar de `CentroSalud`. | Cerrar las referencias de §1 y confirmar la ubicación del atributo de traslado en la reunión de reconciliación U4/U5. |

*Nota.* El escenario individual `U4-E02` ya quedó alineado con el diccionario de clases (`BuscadorCentros`, `Busqueda`, `CentroSalud`, `CentroSaludDTO`, `ResultadoValidacion`) reflejado en `U4-E01_XALTIL_ModeloAnalisis.pdf`.

---

## 5. Reflexión final (aportaciones, correcciones y aprendizajes)

- **Aportaciones:** En la Unidad 4 aporté la base del modelo de análisis del equipo (`U4-E01_CasosUso.md` y `U4-E01_Dominio.md`, además de sus exportaciones PNG) conectando las necesidades y requisitos de la Unidad 3 con el proceso TO-BE de la Unidad 2, y desarrollé el escenario individual de secuencia `U4-E02` para `RF-01` y `RF-02`. Asimismo, organicé el tablero de tareas y documentos de traspaso (`TRASPASO_U4.md` y `PENDIENTES_U4.md`) para dividir el trabajo paralelo entre Análisis, Desarrollo, Coordinación y Calidad.
- **Correcciones:** La revisión crítica de mis entregables mostró que no basta con generar un diagrama correcto en contenido: también es indispensable asegurar la coherencia nominal entre los mensajes de secuencia y las operaciones del diccionario de clases, cuidar que la exportación a PDF no introduzca defectos tipográficos (como la conversión accidental del símbolo «menor que 3» en emoji o la ausencia de portada institucional), verificar que las rutas relativas de imágenes en Markdown no queden rotas y mantener respaldadas todas las afirmaciones de la bitácora con enlaces reales y completos a GitHub y Trello.
- **Aprendizajes:** Comprendí la cadena de trazabilidad del modelo de análisis (*Caso de uso → Dominio → Clases → Secuencia*): los casos de uso definen qué objetivo persigue el actor, el modelo de dominio fija los conceptos y reglas del negocio sin detalles técnicos prematuros, el diagrama de clases asigna responsabilidades y firmas concretas (`BuscadorCentros`, `Busqueda`, `CentroSalud`, DTOs de salida por privacidad `RNF-01`), y el diagrama de secuencia demuestra en qué orden colaboran esas operaciones ante flujos normales y alternativos. En el plano operativo con Git y GitHub, aprendí que las cargas manuales directas sobre `main` pueden revertir trabajo integrado en otras ramas, por lo que toda integración debe validarse por Pull Request revisando el diff completo antes de fusionar.

---

## 6. Nota sobre el uso de IA

Para elaborar los borradores iniciales de la Unidad 4, revisar su coherencia con los requisitos de la Unidad 3 y realizar la auditoría y reestructuración documental del 12/12/2026 se utilizó apoyo de inteligencia artificial (Claude de Anthropic y asistente automatizado de edición documental). La IA apoyó la verificación cruzada de hashes, Pull Requests y correspondencia mensaje–operación, la redacción formal y la generación de los PDFs en formato institucional; todas las decisiones de alcance, la interpretación de evidencias y la validación final del contenido corresponden al estudiante.
