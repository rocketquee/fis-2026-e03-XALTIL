# U3-E02 · OBTENCIÓN Y REDACCIÓN DE REQUISITOS

Estudiante: Martínez Aquino Jonnatan · Ingeniería en Sistemas Computacionales
Rol U3: Desarrollo / prototipo · Equipo: Webtons · Proyecto: XALTIL
Materia: Fundamentos de Ingeniería de Software (SCC-1007) · Unidad 3
Docente: Ruth Aivi Chávez Rodríguez · Fecha original: 16/11/2026 · Actualización: 12/12/2026

---

## 1. Identificación

**Tabla 1.** *Identificación del proyecto y alcance asignado en la Unidad 3*

<!-- cols: 2.2, 5.3 -->
| Elemento | Contenido |
|---|---|
| **Proyecto** | XALTIL: plataforma web para consultar disponibilidad y saturación de centros de salud. |
| **Proceso TO-BE** | Consulta de disponibilidad y solicitud de turno en centros de salud. |
| **Parte estudiada** | Búsqueda de centros (CAP-01 de la épica EP-01): ingreso de ubicación y especialidad, y lista de resultados. |
| **Requisitos propios** | RF-01 y RF-02 |

*Nota.* Elaboración propia alineada con el documento integrado del equipo (`docs/U3/U3-E01_XALTIL_Requisitos.md`, sección A).

## 2. Método y fuentes

**Técnica usada hasta ahora:** análisis documental del documento `U2-E01` del equipo (`F-01`). **Técnica planeada:** encuesta corta a pacientes o familiares; está **pendiente** y no se presenta como realizada. El 12/12/2026 se realizó además un análisis documental de fuentes normativas oficiales mexicanas y documentación técnica pública (`F-02` a `F-06`) para sustentar las reglas de disponibilidad de espacios, el catálogo oficial de centros, la confidencialidad de datos y el método de estimación del traslado sin inventar entrevistas.

**Tabla 2.** *Fuentes realmente consultadas (antecedente del equipo, normativa oficial y documentación técnica)*

<!-- cols: 0.7, 2.3, 1.2, 1.8, 1.5 -->
| ID | Fuente | Fecha | Respaldo | Estado |
|---|---|---|---|---|
| **F-01** | Documento `U2-E01`: Inicio del modelado del negocio, Equipo Webtons | 2026-10-07 | `docs/U2/U2-E01_Webtons_ModeloNegocio.md` | Documentado; pendiente de validar con usuarios |
| **F-02** | Reglamento de Prestaciones Médicas del Instituto Mexicano del Seguro Social (Arts. 5, 6, 8, 10, 55, 65 y 90) | 2006-11-30 (consultado 2026-12-12) | Orden Jurídico Nacional / DOF (IMSS) | Confirmada (marco normativo oficial) |
| **F-03** | Reglamento de la Ley General de Salud en Materia de Prestación de Servicios de Atención Médica (Arts. 20, 43, 46 y 71–74) | Vigente (consultado 2026-12-12) | Secretaría de Salud | Confirmada (marco normativo oficial) |
| **F-04** | Acuerdo por el que se emiten los Lineamientos de la Clave Única de Establecimientos de Salud — Catálogo CLUES (Arts. 2, 4, 6, 17–19, 25 y 29–31) | 2025-06-25 (consultado 2026-12-12) | Secretaría de Salud / DOF (SIDOF) | Confirmada (marco normativo oficial) |
| **F-05** | `NOM-024-SSA3-2012` (numeral 6.6) y `LFPDPPP` / `LGPDPPSO` (datos personales sensibles de salud) | 2012-11-30 y 2025-03-20 (consultado 2026-12-12) | Secretaría de Salud / DOF | Confirmada (marco legal y técnico) |
| **F-06** | OSRM HTTP API Documentation (`Table` y `Route` services) | Consultado 2026-12-12 | Project OSRM (documentación oficial) | Confirmada (método técnico documental) |

*Nota.* `F-01` es la fuente base citada en `U3-E01` v0.2 (16/11/2026); `F-02` a `F-06` son fuentes documentales oficiales verificadas el 12/12/2026 para sustentar reglas sin inventar entrevistas.

**Plan de consulta pendiente:** (1) qué datos ingresan los pacientes y qué errores cometen al buscar un centro; (2) cuántos centros coinciden normalmente con una búsqueda en la localidad; (3) acuerdos operativos y frecuencia real de actualización en un centro de salud piloto. Cuando se realicen se registrarán con fecha y respaldo.

## 3. Hallazgos, necesidades y reglas del proceso

**Hallazgo confirmado en F-01:** `U2-E01` identifica la falta de información centralizada sobre saturación, disponibilidad y tiempos de espera de los centros de salud.

**Necesidad:** `N-02`, los usuarios necesitan consultar centros distintos desde una misma plataforma (respaldo `F-01`).

**Sin confirmar:** qué datos ingresa realmente el usuario, cómo se captura la ubicación, cuántos resultados necesita ver y qué errores son frecuentes. Estas dudas quedan pendientes de validar con usuarios.

**Hallazgos confirmados en fuentes documentales oficiales (`F-02`–`F-06`):** en consulta externa del sector público mexicano, el acceso ocurre en días y horarios establecidos y preferentemente previa cita o concertación de turno (`F-02`, Arts. 5, 55 y 65; `F-03`, Art. 20), mientras que los servicios de urgencias que comprometen la vida, un órgano o una función exigen atención inmediata obligatoria sin condicionarse a cita ni adscripción (`F-02`, Arts. 5 y 90; `F-03`, Arts. 71–74). Asimismo, ante suspensión de servicios o falta de capacidad resolutiva, las unidades deben canalizar o transferir al usuario a otra unidad médica (`F-02`, Art. 10; `F-03`, Art. 74), lo cual respalda ofrecer centros alternativos cuando no exista disponibilidad. El Catálogo CLUES (`F-04`, Arts. 2, 4, 17–19, 25 y 29–31) constituye la fuente oficial de establecimientos con ubicación, georreferencia y estatus operativo («En operación» o «Fuera de operación») y obliga a mantener actualizadas las bajas para no reportar recursos inactivos; la `NOM-024-SSA3-2012` y las leyes vigentes de protección de datos de 2025 (`F-05`) exigen interoperabilidad y confidencialidad de los datos sensibles de salud. Por último, la documentación de OSRM (`F-06`) confirma que el tiempo estimado de traslado puede calcularse con el servicio HTTP `/table/v1/{profile}/{coordinates}?annotations=duration,distance` a partir de coordenadas `{longitud},{latitud}`.

**Tabla 3.** *Reglas y condiciones del proceso: fuente real, responsable de confirmación local y estado*

<!-- cols: 1.9, 1.8, 2.1, 1.7 -->
| Regla o condición | Fuente real consultada | Quién o qué fuente confirmará la operación local | Estado |
|---|---|---|---|
| **Disponibilidad para turno en consulta externa (`RG-01`) y excepción de urgencias:** solo se confirma turno programable cuando el centro reporta disponibilidad en horario vigente; urgencias vitales no se bloquean. | `F-02` (RPM-IMSS, Arts. 5, 55, 65 y 90) y `F-03` (RLGSMPSAM, Arts. 20 y 71–74). | Personal de recepción o administrativo, dirección del centro piloto y su reglamento interno de admisión y citas. | Confirmada (marco normativo) / Pendiente (validación local) |
| **Estatus operativo, suspensión y actualización de ocupación (`RG-02`, `P-01`–`P-03`):** los centros informan si operan o suspenden servicio y proveen o actualizan su ocupación y disponibilidad. | `F-04` (CLUES, Arts. 6, 17–19 y 31), `F-02` (Art. 10), `F-03` (Art. 43) y `F-05` (NOM-024-SSA3-2012). | Directivos del hospital (`P-01`), personal de recepción (`P-02`, frecuencia real) y área de TI (`P-03`, integración). | Confirmada (marco normativo) / Pendiente (acuerdos locales) |
| **Datos obligatorios de búsqueda y captura de ubicación (`RF-01`, `CA-RF-01a/b`):** exigir ubicación y especialidad, avisar si falta alguno y definir captura manual o GPS. | `F-01` (`U2-E01`) y georreferencia de centros en `F-04` (CLUES, Art. 4). | Pacientes y familiares mediante encuesta corta o entrevista (plan B1 del E01). | Pendiente |
| **Umbral mínimo de tres centros en resultados (`RF-02`, `CA-RF-02a/b`, `P-05`):** mostrar al menos tres centros coincidentes cuando existan e informar si hay menos. | Inventario consultable en Consulta Pública del Catálogo CLUES (`F-04`, Art. 29-I). | Pacientes o familiares (preferencia de comparación) y verificación del catálogo CLUES en el municipio objetivo (`P-05`). | Pendiente |
| **Método y datos para estimar el tiempo de traslado (B1 del E01):** calcular duración de ruta desde la ubicación del usuario hasta cada centro listado. | `F-06` (OSRM HTTP API, servicio `/table/v1/{profile}` con `{longitud},{latitud}`). | Equipo de Desarrollo (`U3-E01`, B1) en pruebas con ubicaciones reales y evaluación de proveedor o cuotas. | Confirmada (método técnico documental) / Pendiente (prueba local) |
| **Confidencialidad y no exposición pública de datos de pacientes (`RG-03`, `P-04`):** publicar únicamente información del centro; proteger datos sensibles de salud. | `F-05` (LFPDPPP 2025, LGPDPPSO 2025 y NOM-024-SSA3-2012, numeral 6.6) y `F-02` (Art. 8). | Directivos del centro de salud y su aviso de privacidad institucional (`P-04`). | Confirmada (marco legal) / Pendiente (aviso y roles locales) |

*Nota.* El estado «Confirmada (marco normativo/técnico)» corresponde a respaldo documental oficial verificado en `F-02` a `F-06` y no sustituye entrevistas ni pruebas de campo con pacientes o centros de salud piloto.

## 4. Dos requisitos propios

**Tabla 4.** *Especificación de los requisitos propios `RF-01` y `RF-02` (alineados con `U3-E01`, sección E)*

<!-- cols: 1.6, 2.95, 2.95 -->
| Campo | RF-01 | RF-02 |
|---|---|---|
| **Tipo** | Funcional | Funcional |
| **Enunciado** | El sistema debe permitir al usuario ingresar una ubicación y una especialidad médica para buscar centros de salud, y avisar con texto cuando falte alguno de los dos datos. | El sistema debe mostrar una lista de centros de salud que coincidan con la búsqueda (al menos tres cuando existan) e informar si hay menos resultados. |
| **Fuente** | F-01 / N-02 | F-01 / N-02 |
| **Prioridad y motivo** | P1: es el punto de inicio del proceso; sin él no hay consulta. | P1: permite comparar opciones; sin lista no se puede elegir centro. |
| **Estado** | Por validar | Por validar |

*Nota.* Elaboración propia. Los enunciados, el origen (`F-01 / N-02`), la prioridad (`P1`) y el estado coinciden textualmente con el catálogo priorizado de `docs/U3/U3-E01_XALTIL_Requisitos.md` (sección E).

## 5. Criterios de aceptación

**Tabla 5.** *Criterios de aceptación de `RF-01` y `RF-02` (formato Dado–Cuando–Entonces)*

<!-- cols: 1.4, 2.0, 1.5, 2.6 -->
| ID | Condición (Dado) | Acción (Cuando) | Resultado esperado (Entonces) |
|---|---|---|---|
| **CA-RF-01a (éxito)** | El usuario escribe una ubicación y elige una especialidad. | Presiona «Buscar centros». | El sistema ejecuta la búsqueda y muestra la lista de resultados. |
| **CA-RF-01b (alternativa)** | Falta la ubicación o la especialidad. | Presiona «Buscar centros». | No se ejecuta la búsqueda y aparece un texto que indica qué dato falta. |
| **CA-RF-02a (éxito)** | Existen al menos tres centros que coinciden con la búsqueda. | El usuario realiza la búsqueda. | Se muestran al menos tres centros. |
| **CA-RF-02b (alternativa)** | Coinciden menos de tres centros. | El usuario realiza la búsqueda. | Se muestran los centros existentes y un texto indica que hay pocos resultados. |

*Nota.* Elaboración propia. Los cuatro criterios coinciden con la sección F de `docs/U3/U3-E01_XALTIL_Requisitos.md`.

## 6. Conclusiones, pendientes y referencias

**Limitaciones:** los requisitos parten del documento interno del equipo (`U2-E01`) y las reglas normativas y técnicas de disponibilidad, catálogo, privacidad y traslado quedaron respaldadas documentalmente con `F-02` a `F-06`; sin embargo, todavía no hay consulta directa con usuarios locales ni con centros de salud piloto. El número mínimo de tres resultados es una propuesta y depende de la pendiente `P-05` del `E01`. Los requisitos pueden ajustarse al integrarse con nuevas validaciones de campo en `U3-E01`, dejando registro del cambio.

**Pendiente de validación:** encuesta o entrevista a pacientes o familiares; validación operativa y acuerdos de actualización con un centro de salud piloto; aviso de privacidad institucional (`P-04`); pruebas técnicas locales de estimación de traslado con coordenadas reales.

### Referencias

Cámara de Diputados del H. Congreso de la Unión. (2025a). *Ley Federal de Protección de Datos Personales en Posesión de los Particulares*. Diario Oficial de la Federación, 20 de marzo de 2025. <https://www.ordenjuridico.gob.mx/Documentos/Federal/pdf/wo125102.pdf>

Cámara de Diputados del H. Congreso de la Unión. (2025b). *Ley General de Protección de Datos Personales en Posesión de Sujetos Obligados*. Diario Oficial de la Federación, 20 de marzo de 2025. <https://datos-personales.scjn.gob.mx/sites/default/files/normativa-materia/LGPDPPSO-DOF-20Mar2025.pdf>

Chávez Rodríguez, R. A. (2026). *Material de clase SCC-1007, Unidad 3: Ingeniería de Requisitos* [Apuntes de asignatura]. Fundamentos de Ingeniería de Software.

Equipo Webtons. (2026). *U2-E01: Inicio del modelado del negocio — Proyecto XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U2/U2-E01_Webtons_ModeloNegocio.md>

Presidencia de la República. (1986). *Reglamento de la Ley General de Salud en Materia de Prestación de Servicios de Atención Médica*. Secretaría de Salud. <https://salud.gob.mx/unidades/cdi/nom/compi/rlgsmpsam.html>

Presidencia de la República. (2006). *Reglamento de Prestaciones Médicas del Instituto Mexicano del Seguro Social*. Diario Oficial de la Federación, 30 de noviembre de 2006. <http://www.ordenjuridico.gob.mx/Documentos/Federal/html/wo88593.html>

Project OSRM. (s. f.). *OSRM HTTP server — API Documentation*. <https://project-osrm.org/docs/v26.4.0/http>

Secretaría de Salud. (2012). *Norma Oficial Mexicana NOM-024-SSA3-2012, Sistemas de información de registro electrónico para la salud. Intercambio de información en salud*. Diario Oficial de la Federación, 30 de noviembre de 2012. <https://dof.gob.mx/normasOficiales/4956/SALUD1/SALUD1.html>

Secretaría de Salud. (2025). *Acuerdo por el que se emiten los Lineamientos para la asignación, actualización, difusión y uso de la Clave Única de Establecimientos de Salud*. Diario Oficial de la Federación, 25 de junio de 2025. <https://sidof.segob.gob.mx/notas/5761090>

<!-- /refs -->

**Herramientas utilizadas:** Git y GitHub (control de versiones), Trello (gestión de tareas) y Markdown (documentación).

**Uso de IA:** se utilizó inteligencia artificial (Claude, de Anthropic) como apoyo para redactar bien el documento y revisar la coherencia con el material de clase, así como apoyo automatizado para la búsqueda documental de fuentes oficiales y el formateo del PDF. Según lo indicado por el estudiante, la IA se empleó para mejorar la redacción del texto; el documento conserva el alcance, los requisitos `RF-01` y `RF-02`, y los criterios de aceptación del proyecto XALTIL alineados con `U2-E01` y `U3-E01`, distinguiendo las reglas respaldadas en fuentes documentales oficiales de las consultas locales que siguen pendientes.
