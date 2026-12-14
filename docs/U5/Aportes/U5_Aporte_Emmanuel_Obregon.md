# Aporte Unidad 5 | OBREGÓN ESTRADA Emmanuel

Rol en Unidad 5: Documentación

Rama de trabajo: u5-emmanuel-obregon

PR: https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/26

# A. Estado real del proyecto

XALTIL propone una plataforma web para que pacientes y familiares comparen centros de salud por ubicación y especialidad, consulten saturación, espera y disponibilidad, y soliciten turno si hay cupo. U1-U3 documentaron el problema, el alcance y ocho requisitos; U4 presenta casos de uso y modelos de dominio, clases y secuencia. El paquete incluye documentos y prototipos, pero no software implementado ni resultados de pruebas. Quedan por validar las necesidades con pacientes y centros, resolver decisiones del MVP y privacidad, y alinear los editables de U4 con su PDF integrado (Equipo Webtons, 2026a, 2026b, 2026d).

Evidencia del paquete: U2-E01, secciones A y C; U3-E01, secciones A-F; U4-E01 integrado, pp. 3-18; fuentes editables U4. Las referencias están en I.

# B. Plan de calidad

ISO/IEC 25010:2023 aporta el modelo de calidad del producto usado para seleccionar adecuación funcional y fiabilidad (International Organization for Standardization [ISO], 2023). Las pruebas se diseñan a partir de criterios reales de U3; métricas y metas son propuestas, no resultados medidos. Su alcance se limita a los escenarios descritos (Equipo Webtons, 2026b).

## Cadena 1 · RF-01, validación de la búsqueda

Tabla 1. Cadena de calidad para RF-01. Fuente: U3-E01, RF-01 y CA-RF-01b.

| Campo | Definición |
| --- | --- |
| Requisito y criterio | RF-01; CA-RF-01b: si falta ubicación o especialidad, no se ejecuta la búsqueda y se informa qué dato falta (Equipo Webtons, 2026b, sección F). |
| Factor de calidad | Adecuación funcional, en particular corrección funcional: aplicar la regla de entrada incompleta y devolver el aviso correspondiente (ISO, 2023). |
| Riesgo | Si una entrada incompleta inicia la consulta o recibe un mensaje genérico, el usuario no sabrá qué corregir; podrían mostrarse resultados sin el filtro requerido. |
| Prueba diseñada (aceptación) | Preparar tres casos: falta ubicación, falta especialidad y faltan ambas. En cada uno presionar «Buscar centros». Esperado: no se invoca la búsqueda y el texto identifica el dato faltante; con ambos datos presentes se permite continuar. |
| Métrica y meta propuesta | Rechazos correctos (%) = casos incompletos sin consulta y con aviso específico ÷ total de casos incompletos ejecutados × 100. Meta: 100% en el conjunto de casos de aceptación; cualquier fallo bloquea la aceptación de RF-01. |

Nivel propuesto: aceptación del requisito; en una futura implementación se puede añadir una prueba unitaria de validación. La meta es un criterio de salida, no una medición obtenida (International Software Testing Qualifications Board [ISTQB], 2024).

## Cadena 2 · RF-06, solicitud sin disponibilidad

Tabla 2. Cadena de calidad para RF-06. Fuente: U3-E01, RF-06, CA-RF-06a/b y RG-01.

| Campo | Definición |
| --- | --- |
| Requisito y criterio | RF-06; CA-RF-06b: sin disponibilidad, no se registra la solicitud, se informa la falta de cupo y se ofrece elegir otro centro (Equipo Webtons, 2026b, sección F; RG-01). |
| Factor de calidad | Adecuación funcional y fiabilidad: evitar confirmar una atención que el centro no puede ofrecer (ISO, 2023). |
| Riesgo | Una disponibilidad desactualizada o una validación tardía podría crear una solicitud inválida, provocar un traslado innecesario y reducir la confianza en la plataforma. |
| Prueba diseñada (integración / aceptación) | Preparar un centro seleccionado sin cupo y al menos otro centro elegible. Enviar «Solicitar turno» y revisar respuesta y persistencia: no debe existir solicitud para el primer centro, debe aparecer «Este centro no tiene disponibilidad» y «Elegir otro centro». Activar la alternativa, comprobar que vuelve a la lista, elegir el otro centro y completar la solicitud si tiene cupo. Repetir sin centro alternativo para comprobar que la interfaz informa que no hay otra opción y no ofrece una acción imposible. Con cupo en el centro original, comprobar CA-RF-06a. |
| Métrica y meta propuesta | Alternativa de centro comprobada (%) = intentos sin cupo con alternativa disponible que (1) no crean solicitud para el centro sin cupo, (2) muestran el aviso de CA-RF-06b, (3) ofrecen «Elegir otro centro» y (4) permiten volver a resultados y seleccionar otra opción ÷ total de intentos sin cupo con un centro alternativo disponible × 100. Meta: 100% y cero solicitudes indebidas. Los casos sin alternativa se reportan aparte. |

Nivel propuesto: integración entre gestor, consulta de disponibilidad y persistencia, más aceptación contra CA-RF-06a/b. Es una prueba diseñada; no se ejecutó porque el paquete no incluye un sistema funcional (ISTQB, 2024).

# C. Seguridad, protección de información y mantenimiento

## C.1 Seguridad y protección de información

El activo protegido comprende nombre y contacto del paciente, así como el vínculo entre una persona y sus solicitudes. Son permisos propuestos, no una autorización legal validada: U3 P-04 sigue pendiente y el equipo debe acordar verificación de identidad, responsables del centro, retención y excepciones antes de implementar.

| Perfil | Datos permitidos | Restricciones de acceso | Trazabilidad y bitácora |
| --- | --- | --- | --- |
| Visitante (sin iniciar sesión) | Solo datos públicos del centro (nombre, ubicación, saturación, espera, traslado, disponibilidad) | No recibe identificadores, contacto ni folios vinculados a una persona | Consultas públicas sin exposición de datos personales (RNF-01 / RG-03) |
| Paciente autenticado | Únicamente sus propias solicitudes y los datos mínimos para gestionarlas | Bloqueado para consultar solicitudes o datos de otros pacientes | Lecturas y cambios asociados a la cuenta; errores sin copiar datos personales |
| Personal autenticado de un centro | Solo solicitudes asignadas a su propio centro y campos necesarios para atenderlas | Sin acceso a solicitudes de otros centros ni a historial ajeno | Acciones registradas por cuenta autorizada del centro |
| Administración técnica | Gestión de cuentas, roles y permisos del sistema | Sin acceso ordinario al contenido de las solicitudes | Bitácoras técnicas con identificador de evento, sin datos personales de pacientes |

La prueba futura usará cuentas por perfil e intentará accesos permitidos y prohibidos, incluida la consulta de solicitudes ajenas y datos desde resultados públicos (Equipo Webtons, 2026b, RNF-01/P-04; Souppaya et al., 2022).

## C.2 Mantenimiento de la propuesta

Un cambio probable es que un centro modifique cómo reporta saturación, espera o disponibilidad. Se detectaría mediante una comunicación del centro; su representante confirmaría la regla y frecuencia nuevas. El equipo actualizaría RG-02, RF-03/RF-04, criterios y modelos de dominio, clases y secuencia. La revisión del PR cotejaría esos cambios con U3 y el U4 integrado; se cerraría al coincidir requisitos, fuentes editables y PDF, con la revisión registrada (Equipo Webtons, 2026b, 2026d).

# D. Aseguramiento del proceso y asignación real

El README registra para U5 a Emmanuel Obregón en Documentación, Jonnatan Martínez en Análisis, Jesús Ortiz en Desarrollo y Jorge García en Coordinación; no asigna formalmente un rol independiente de QA para esta unidad. Las aportaciones recogidas en el informe integrado indican que Jonnatan redactó las dos cadenas de calidad; Jesús y Jorge documentaron observaciones del proyecto cruzado InscribeTEC; y Emmanuel coordinó la preparación del informe, organizó aportaciones y cotejó el PDF U4 con sus fuentes editables. Esto documenta trabajo declarado, no ejecución de pruebas de software. El flujo propuesto para futuros cambios es que Análisis coteje requisitos y modelos, Desarrollo mantenga la correspondencia entre operaciones y mensajes y una persona distinta del autor revise alternativas, permisos y trazabilidad antes de integrar. En el paquete recibido no hay una revisión QA del informe con revisor identificado, checklist completada y decisión o aprobación registrada. Por ello, el cierre de QA no se puede marcar como comprobado. El PR #26 está identificado como PR individual de Emmanuel, pero su existencia no demuestra una revisión independiente ni el cierre de QA. Una CI futura podría comprobar enlaces, archivos requeridos y sintaxis Mermaid; el historial debería conservar comentarios, correcciones y aprobación (Equipo Webtons, s. f.; GitHub, s. f.-a, s. f.-b).

| Paso 1 | Paso 2 | Paso 3 | Paso 4 | Paso 5 |
| --- | --- | --- | --- | --- |
| Rama individual Cambios | Pull request Evidencias | Revisión Correcciones | Integración | Verificación |

**Figura 1. Flujo propuesto de revisión e integración.**

# E. Observaciones cruzadas y autocomprobación

No se encontró en la carpeta la hoja escaneada de revisión cruzada U5-E03 ni una observación de otro equipo. Conforme a la guía, se registran dos aspectos autocomprobados, sin atribuirlos a un revisor externo. Se cotejaron U3-E01, su prototipo y U4-E01 (Equipo Webtons, 2026b, 2026c, 2026d).

Tabla 3. Autocomprobación del proyecto. Fuente: revisión de los archivos U3 y U4 disponibles.

| Aspecto comprobado | Ubicación | Resultado / decisión | Acción y comprobación |
| --- | --- | --- | --- |
| Trazabilidad de búsqueda | U3-E01 RF-01/RF-02 y CA-RF-01a/b, CA-RF-02a/b; U4-E01 integrado, pp. 4-6. | Los requisitos de búsqueda se reflejan en UC-01; no se detectó discrepancia en los elementos cotejados. | Al actualizar U4, conservar los ID y verificar que cada rama de UC-01 corresponda con el criterio respectivo. |
| Alcance del prototipo y versión vigente de U4 | U3, prototipo vigente (`U3_Prototipo_XALTIL_Recorrido.png` y `.drawio`); U4-E01 integrado, pp. 14-17; fuentes editables U4, Clases y Secuencia. | El PDF obsoleto de prototipo con inicio de sesión e historial fue retirado en favor del recorrido vigente en `.png`/`.drawio`, alineado con `01 → 02 → 03A/03B → 04`. En U4, los editables y el PDF requieren mantener sincronización continua. | Conservar el recorrido `.png`/`.drawio` como fuente vigente y cotejar que cada ajuste en U3-E01 o en U4 mantenga coincidencia entre fuentes editables y PDF antes de publicar. |

La segunda fila documenta una discrepancia de versiones, no una función implementada.

# F. Continuidad: pendientes para quien continúe

Tabla 4. Pendientes para continuidad. Fuente: U3-E01, U4-E01 y editables del paquete recibido.

| Pendiente y punto de partida | Acción del siguiente equipo | Criterio de cierre |
| --- | --- | --- |
| Reconciliar modelos U4 y fuentes editables. PDF integrado U4-E01, pp. 14-17; (https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf) docs/U4/modelos/U4-E01_Clases.md y U4-E01_Secuencia.md. (https://github.com/rocketquee/fis-2026-e03-XALTIL/tree/main/docs/U4/modelos) | Comparar las fuentes editables con el PDF integrado; completar Clases/Secuencia o regenerar el PDF desde los editables vigentes. Registrar la revisión en PR. | Los diagramas fuente y el PDF corresponden a una misma versión; cada mensaje de Secuencia tiene operación en Clases y CA-RF-06b no crea una solicitud. |
| Resolver supuestos de usuarios, centros y privacidad. U3-E01, B1/B4 (P-01 a P-06), D (RG-01 a RG-03); (https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md) U4-E01, pp. 15-16. (https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf) | Consultar pacientes/familiares y representantes de centros; definir quién puede ver cada dato personal, cómo se verifica identidad, reglas de actualización y prioridades del MVP; registrar fuente, fecha y decisión. | Las decisiones quedan registradas con fuente, fecha y responsable; permisos, RF/RNF y criterios actualizados mantienen correspondencia con U4. |
| Validar el estado 04 provisional del prototipo vigente. U3-E01 A.4 y G.2; prototipo en PNG/drawio (https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Prototipo/U3_Prototipo_XALTIL_Recorrido.png) | Revisar si el estado 04 («Consulta de solicitud») requiere un RF propio o se retira del MVP; confirmar con usuarios que el flujo `01 → 02 → 03A/03B` no exponga datos personales. | El recorrido coincide con los requisitos vigentes, y una inspección documentada confirma que los datos personales no aparecen en vistas públicas. |

# G. Análisis individual (U5-E02)

## Emmanuel Obregón Estrada

### Análisis del proyecto propio

En este informe (E, Tabla 4, y F, pendiente 1) documenté una discrepancia verificable entre el PDF integrado de U4 y las fuentes editables `U4-E01_Clases.md` y `U4-E01_Secuencia.md`. Referencias al PDF integrado y a las dos fuentes editables disponibles en el repositorio del proyecto.

PDF integrado: https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf Clases: https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/U4-E01_Clases.md Secuencia: https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/U4-E01_Secuencia.md

El riesgo es que el PDF y las fuentes no representen la misma versión y los cambios siguientes carezcan de trazabilidad. Propongo reconciliar los editables con el PDF mediante PR y verificar que cada mensaje de Secuencia tenga operación pública equivalente en Clases antes de integrar.

### Comparación de enfoques de proceso

PSP ofrece métodos para planear, medir y administrar el trabajo individual; TSP organiza el trabajo y la calidad del equipo (Humphrey, 2000a, 2000b). Para XALTIL combinaría una comprobación personal previa con una revisión cruzada en PR y responsables identificados. La evidencia futura sería un checklist del PR que coteje requisito, modelo y criterio, junto con la aprobación de otra persona. Es una práctica propuesta; no afirmo que ya se haya ejecutado.

# H. Bitácora, retrospectiva y transferencia (U5-E04)

## Emmanuel Obregón Estrada

### Aportación real en U5

En U5 coordiné la preparación del informe `U5-E01_XALTIL_CalidadYCierre.pdf`, revisé la presentación, organicé las aportaciones individuales G/H recibidas y cotejé la diferencia entre el PDF U4 y sus fuentes editables. Evidencia de mi cambio individual: PR #26 (https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/26).

### Aprendizaje y transferencia

Aprendí que cada decisión debe apoyarse en evidencia verificable. Quien continúe debe completar los enlaces pendientes y comprobar que el PDF integrado en main corresponda con los editables. Comprendí la importancia de tener una coherencia entre los diagramas al momento de implementar la información.

# I. Declaración de IA y referencias

## Declaración de uso de IA

Se utilizó ChatGPT para localizar y sintetizar materiales, redactar el borrador, proponer pruebas y métricas y ordenar el formato. Se cotejaron las afirmaciones del proyecto con los documentos U2-U4 disponibles y las referencias externas con páginas de ISO, NIST, ISTQB y GitHub. La revisión independiente y el cierre de QA del informe no se acreditan en los materiales recibidos. No se ejecutaron pruebas de software.

## Fuentes del proyecto

Equipo Webtons. (2026a). U2-E01: Inicio del modelado del negocio - Proyecto XALTIL. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U2/U2-E01_XALTIL_ModeloNegocio.md

Equipo Webtons. (2026b). U3-E01: Especificación de requisitos - XALTIL. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md

Equipo Webtons. (2026c). Prototipo XALTIL: recorrido de baja fidelidad [PNG / draw.io]. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Prototipo/U3_Prototipo_XALTIL_Recorrido.png

Equipo Webtons. (2026d). U4-E01: Modelo de análisis de equipo - XALTIL [PDF]. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf

Equipo Webtons. (s. f.). README del proyecto: reglas de revisión e integración, y fuentes editables U4 de casos de uso, dominio, clases y secuencia. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/README.md

## Referencias

GitHub. (s. f.-a). About continuous integration with GitHub Actions. GitHub Docs. https://docs.github.com/en/actions/get-started/continuous-integration

GitHub. (s. f.-b). Reviewing proposed changes in a pull request. GitHub Docs. https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request

Humphrey, W. (2000a, 1 de noviembre). The Personal Software Process (PSP) (CMU/SEI-2000-TR-022). Carnegie Mellon University, Software Engineering Institute. https://doi.org/10.1184/R1/6585197.v1

Humphrey, W. (2000b, 1 de noviembre). The Team Software Process (TSP) (CMU/SEI-2000-TR-023). Carnegie Mellon University, Software Engineering Institute. https://www.sei.cmu.edu/library/the-team-software-process-tsp/

International Organization for Standardization. (2023). ISO/IEC 25010:2023: Systems and software engineering-Systems and software Quality Requirements and Evaluation (SQuaRE)-Product quality model. https://www.iso.org/standard/78176.html

International Software Testing Qualifications Board. (2024). Certified Tester Foundation Level syllabus (v4.0.1). https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf

Souppaya, M., Scarfone, K., & Dodson, D. (2022). Secure software development framework (SSDF) version 1.1: Recommendations for mitigating the risk of software vulnerabilities (NIST SP 800-218). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-218
