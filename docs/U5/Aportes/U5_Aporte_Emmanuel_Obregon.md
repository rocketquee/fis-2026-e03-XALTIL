# Aporte Unidad 5 | OBREGÓN ESTRADA Emmanuel

- **Rol en Unidad 5:** Documentación
- **Rama de trabajo:** `u5-emmanuel-obregon`
- **PR:**

# A. Estado real del proyecto

XALTIL propone una plataforma web para que pacientes y familiares comparen centros de salud por ubicación y especialidad, consulten saturación, espera y disponibilidad, y soliciten turno si hay cupo. U1-U3 documentaron el problema, el alcance y ocho requisitos; U4 presenta casos de uso y modelos de dominio, clases y secuencia. El paquete incluye documentos y prototipos, pero no software implementado ni resultados de pruebas. Quedan por validar las necesidades con pacientes y centros, resolver decisiones del MVP y privacidad, y alinear los editables de U4 con su PDF integrado (Equipo Webtons, 2026a, 2026b, 2026d).

Evidencia local enlazada en I: U2-E01, secciones A y C; U3-E01, secciones A-F; U4-E01 integrado, pp. 3-18; fuentes editables U4. El paquete no contiene .git, por lo que no se pudieron comprobar main, PR, Trello ni ejecuciones de CI.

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
| Prueba diseñada (integración / aceptación) | Con el centro configurado sin cupo, enviar «Solicitar turno» y revisar la respuesta y el registro persistente. Esperado: no existe solicitud registrada, aparece el aviso exacto y está disponible «Elegir otro centro». Repetir con cupo para verificar el camino exitoso de CA-RF-06a. |
| Métrica y meta propuesta | Rechazo seguro (%) = intentos sin cupo que no dejan solicitud registrada y muestran el aviso ÷ total de intentos de prueba sin cupo × 100. Meta: 100% en los casos de aceptación y cero registros indebidos. |

Nivel propuesto: integración entre gestor, consulta de disponibilidad y persistencia, más aceptación contra CA-RF-06a/b. Es una prueba diseñada; no se ejecutó porque el paquete no incluye un sistema funcional (ISTQB, 2024).

# C. Seguridad y protección de información

El activo son los datos personales de pacientes: nombre, contacto y vínculo con solicitudes. Una persona no autorizada podría consultar solicitudes ajenas o esos datos podrían aparecer en resultados públicos. Para una implementación futura, se propone control de acceso por identidad y rol, mínimo privilegio y respuestas públicas limitadas a datos del centro. Se comprobaría con cuentas autorizadas y no autorizadas que respuestas, errores y registros no revelen datos personales. U3 P-04 aún debe precisar quién se considera autorizado (Equipo Webtons, 2026b, RNF-01/P-04; Souppaya et al., 2022).

# C. Mantenimiento de la propuesta

Un cambio probable es que un centro modifique cómo reporta saturación, espera o disponibilidad. Se detectaría mediante una comunicación del centro; su representante confirmaría la regla y frecuencia nuevas. El equipo actualizaría RG-02, RF-03/RF-04, criterios y modelos de dominio, clases y secuencia. La revisión del PR cotejaría esos cambios con U3 y el U4 integrado; se cerraría al coincidir requisitos, fuentes editables y PDF, con la revisión registrada (Equipo Webtons, 2026b, 2026d).

# D. Aseguramiento del proceso

Análisis coteja requisitos, reglas y criterios con los modelos; Desarrollo verifica operaciones y mensajes; Calidad revisa alternativas, privacidad y trazabilidad. El autor abre un PR y otra persona revisa el cambio, solicita correcciones o aprueba; PR cerrado y archivo visible en main acreditarían la integración. El paquete no permite confirmar ejecuciones. Como mejora, una CI futura comprobaría enlaces, archivos requeridos y sintaxis Mermaid en cada PR; el historial guardaría los comentarios y decisiones de revisión (Equipo Webtons, s. f.; GitHub, s. f.-a, s. f.-b).

| Paso 1 | Paso 2 | Paso 3 | Paso 4 |
| --- | --- | --- | --- |
| Rama individual<br>Cambios | Pull request<br>Evidencias | Revisión<br>Correcciones | Integración<br>Verificación |

Figura 1. Flujo propuesto de revisión e integración.

Nota. El paquete recibido no permite verificar que este flujo se haya ejecutado.

# E. Observaciones cruzadas y autocomprobación

No se encontró en la carpeta la hoja escaneada de revisión cruzada U5-E03 ni una observación de otro equipo. Conforme a la guía, se registran dos aspectos autocomprobados, sin atribuirlos a un revisor externo. Se cotejaron U3-E01, su prototipo y U4-E01 (Equipo Webtons, 2026b, 2026c, 2026d).

Tabla 3. Autocomprobación del proyecto. Fuente: revisión de los archivos U3 y U4 disponibles.

| Aspecto comprobado | Ubicación | Resultado / decisión | Acción y comprobación |
| --- | --- | --- | --- |
| Trazabilidad de búsqueda | U3-E01 RF-01/RF-02 y CA-RF-01a/b, CA-RF-02a/b; U4-E01 integrado, pp. 4-6. | Los requisitos de búsqueda se reflejan en UC-01; no se detectó discrepancia en los elementos cotejados. | Al actualizar U4, conservar los ID y verificar que cada rama de UC-01 corresponda con el criterio respectivo. |
| Alcance del prototipo y versión vigente de U4 | U3, prototipo; U4-E01 integrado, pp. 14-17; fuentes editables U4, Clases y Secuencia. | El prototipo muestra inicio de sesión, historial y datos clínicos no especificados en U3. El PDF incluye modelos de clases y secuencia; las fuentes editables recibidas aún son plantillas. | Confirmar la fuente vigente. Ajustar el prototipo al alcance acordado o aprobar requisitos adicionales; cotejar fuentes editables y PDF antes de publicar. |

La segunda fila documenta una discrepancia de versiones, no una función implementada.

# F. Continuidad: pendientes para quien continúe

Tabla 4. Pendientes para continuidad. Fuente: U3-E01, U4-E01 y editables del paquete recibido.

| Pendiente y punto de partida | Acción del siguiente equipo | Criterio de cierre |
| --- | --- | --- |
| Reconciliar modelos U4 y fuentes editables. U4-E01 integrado, pp. 14-17; docs/U4/modelos/U4-E01_Clases.md y U4-E01_Secuencia.md. Pon enlace aquí de U4-E01_XALTIL_ModeloAnalisis.pdf (PDF integrado). | Comparar las fuentes editables con el PDF integrado; completar Clases/Secuencia o regenerar el PDF desde los editables vigentes. Registrar la revisión en PR. | Los diagramas fuente y el PDF corresponden a una misma versión; cada mensaje de Secuencia tiene operación en Clases y CA-RF-06b no crea una solicitud. |
| Resolver supuestos de usuarios, centros y privacidad. U3-E01, B1/B4 (P-01 a P-06), D (RG-01 a RG-03); U4-E01, pp. 15-16. Pon enlace aquí de U3-E01_XALTIL_Requisitos.md (secciones B1/B4 y reglas). | Consultar pacientes/familiares y representantes de centros; confirmar manejo de autorización, actualización de datos y prioridades del MVP; registrar fuente, fecha y decisión. | Las decisiones quedan registradas con fuente, fecha y responsable; RF/RNF y criterios actualizados mantienen correspondencia con U4. |
| Cerrar diferencia de alcance en el prototipo. U3-E01 A.4 y G.2. Pon enlace aquí de U3_Prototipo_Xaltil_Recorrido.pdf (boceto y recorrido visual). | Revisar cada pantalla; quitar funciones fuera de alcance o acordar requisitos y criterios nuevos; verificar que no se expongan datos personales. | El recorrido coincide con los requisitos vigentes, y una inspección documentada confirma que los datos personales no aparecen en vistas públicas. |

# G. Análisis individual (U5-E02)

## Emmanuel Obregón Estrada

### Análisis del proyecto propio

En el PDF integrado de U4 (pp. 14–17), los diagramas aparecen completos, pero los editables U4-E01_Clases.md y U4-E01_Secuencia.md aún se declaran plantillas mínimas y mantienen pendientes. Referencias: “pon dicho enlace aqui de U4-E01_XALTIL_ModeloAnalisis.pdf (PDF integrado)”, “pon dicho enlace aqui de U4-E01_Clases.md” y “pon dicho enlace aqui de U4-E01_Secuencia.md”. Esta diferencia puede llevar al equipo a continuar desde fuentes incompletas o integrar cambios que no coincidan con el PDF. Propongo reconciliar ambos editables mediante un PR; antes de integrarlo, una persona revisora comprobaría que cada mensaje de Secuencia tenga una operación pública equivalente en Clases y que el PDF se genere desde esas mismas fuentes. Esta verificación atiende el riesgo registrado en F y daría al siguiente equipo una base reproducible para mantener alineados los requisitos, los modelos y el entregable integrado.

### Comparación de enfoques de proceso

PSP ofrece métodos para planear, medir y administrar el trabajo individual; TSP organiza el trabajo y la calidad del equipo (Humphrey, 2000a, 2000b). Para XALTIL combinaría una comprobación personal previa con una revisión cruzada en PR y responsables identificados. La evidencia futura sería un checklist del PR que coteje requisito, modelo y criterio, junto con la aprobación de otra persona. Es una práctica propuesta; no afirmo que ya se haya ejecutado.

# H. Bitácora, retrospectiva y transferencia (U5-E04)

## Emmanuel Obregón Estrada

### Aportación real en U5

En U5 coordiné el informe E01: revisé las instrucciones, organicé las aportaciones individuales recibidas y cotejé el PDF U4 con sus fuentes editables. Evidencia: `U5-E01_XALTIL_CalidadYContinuidad`, apartados E y F; PR de integración: (https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/26). 

### Aprendizaje y transferencia

Aprendí que cada decisión debe vincularse con evidencia. En una próxima integración revisaré enlaces y versiones antes de cerrar el PR. Quien continúe debe completar los enlaces pendientes y confirmar que el PDF en `main` coincida con las fuentes editables.

# I. Declaración de IA y referencias

## Declaración de uso de IA

Se utilizó ChatGPT para localizar y sintetizar materiales, redactar el borrador, proponer pruebas y métricas y ordenar el formato. Se cotejaron las afirmaciones del proyecto con los documentos U2-U4 disponibles y las referencias externas con páginas oficiales de ISO, NIST, ISTQB y GitHub. El equipo debe hacer la revisión final y verificar que el repositorio integre esta versión. No se ejecutaron pruebas de software.

## Fuentes del proyecto

Equipo Webtons. (2026a). U2-E01: Inicio del modelado del negocio - Proyecto XALTIL. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U2/U2-E01_Webtons_ModeloNegocio.md

Equipo Webtons. (2026b). U3-E01: Especificación de requisitos - XALTIL. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md

Equipo Webtons. (2026c). Prototipo XALTIL: recorrido [PDF]. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf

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
