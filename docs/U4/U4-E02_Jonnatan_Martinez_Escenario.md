# U4-E02 · Escenario Individual de Secuencia — Búsqueda y Validación de Centros (`RF-01` y `RF-02`)

- **Institución:** Instituto Tecnológico de San Pedro Coahuila · Ingeniería en Sistemas Computacionales
- **Asignatura:** Fundamentos de Ingeniería de Software (`SCC-1007`) · Unidad 4: Modelo de análisis
- **Proyecto:** XALTIL · **Equipo:** Webtons
- **Estudiante:** Jonnatan Martínez Aquino · **Rol U4:** Análisis
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Lugar:** San Pedro, Coahuila · **Fecha original:** 29 de noviembre de 2026 · **Actualización:** 12 de diciembre de 2026
- **Tarjeta Trello:** `[ACT-64][U4-E02]` — [Tablero del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)

---

## A. Requisito de U3, actor y objetivo

Este escenario individual forma parte del proceso prioritario TO-BE «Consultar disponibilidad y solicitar turno en centros de salud» (U2) y corresponde al primer objetivo de usuario del alcance `U4-E01` (`UC-01: Buscar y ver centros de salud`). Se enfoca exclusivamente en la obtención, validación de entrada y presentación inicial de resultados para la búsqueda de centros de salud (`RF-01` y `RF-02`), definidos en `U3-E02` y consolidados en `U3-E01`.

**Tabla 1.** *Identificación de requisitos de origen (`U3-E02` / `U3-E01`), actor y objetivo del escenario*

| Elemento | Especificación trazable |
|---|---|
| **Requisito principal (`U3-E02`)** | **RF-01** (`P1`, fuente `F-01 / N-02`): «El sistema debe permitir al usuario ingresar una ubicación y una especialidad médica para buscar centros de salud, y avisar con texto cuando falte alguno de los dos datos.» |
| **Requisito de salida del mismo flujo (`U3-E02`)** | **RF-02** (`P1`, fuente `F-01 / N-02`): «El sistema debe mostrar una lista de centros de salud que coincidan con la búsqueda (al menos tres cuando existan) e informar si hay menos resultados.» |
| **Criterios de aceptación** | `CA-RF-01a` (búsqueda válida y visualización de resultados), `CA-RF-01b` (validación fallida indicando qué dato falta), `CA-RF-02a` (tres o más centros mostrados), `CA-RF-02b` (menos de tres centros con aviso informativo). |
| **Restricción y regla del dominio** | `RNF-01 / RG-03` (los resultados públicos no exponen datos personales de pacientes) y `RG-02` (los datos de ocupación y disponibilidad provienen de los centros de salud). |
| **Capacidad, TO-BE y boceto** | `CAP-01: Búsqueda de centros` · Proceso TO-BE (U2): carriles `Paciente / Familiar` → `Sistema XALTIL` · Boceto U3: Estado 01 (Inicio) → Estado 02 (Resultados). |
| **Actor principal** | `Paciente / Familiar` |
| **Objetivo** | Obtener una lista de centros de salud que coincidan con la ubicación y especialidad médica ingresadas, mostrando nivel de saturación, tiempo estimado de espera y disponibilidad, para decidir a cuál acudir. |
| **Precondición** | Existen centros registrados en el sistema con datos de ocupación y disponibilidad provistos o actualizados conforme a `RG-02`. |
| **Disparador** | El actor presiona «Buscar centros» tras ingresar su ubicación y seleccionar la especialidad médica requerida. |

*Nota.* El criterio `CA-RF-01a` establece explícitamente que una búsqueda válida «ejecuta la búsqueda y muestra la lista de resultados», cuyo formato detalla `RF-02`. Por esta razón, `RF-02` no se modela como un caso aislado sino como la salida observable del mismo flujo de `RF-01`.

---

## B. Escenario principal y alternativa de error

**Tabla 2.** *Flujo principal — búsqueda válida con tres o más centros (`CA-RF-01a` + `CA-RF-02a`)*

| Paso | Participante | Acción | Respuesta observable | Mensaje en el diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` | Ingresa su ubicación y elige una especialidad médica; presiona «Buscar centros». | Datos capturados en la interfaz de inicio (Estado 01). | `1: buscarCentros(ubicacion, especialidad)` |
| 2 | `Sistema XALTIL` | Valida que ambos datos estén presentes y que la ubicación tenga formato válido. | Validación exitosa (`CA-RF-01a`). | `2: validarEntrada(ubicacion, especialidad)` |
| 3 | `Sistema XALTIL` | Consulta los centros coincidentes con la ubicación y la especialidad solicitada. | Coinciden 3 o más centros (`CA-RF-02a`). | `4: consultarCentros(ubicacion, especialidad)` |
| 4 | `Sistema XALTIL` | Devuelve la lista de centros con nombre, ubicación, saturación (`Bajo`/`Medio`/`Alto`), espera estimada y disponibilidad (sin datos personales, `RNF-01`). | Estado 02 del boceto U3 visible para comparar centros y habilitar solicitud de turno. | `5: mostrarListaCentros(resultados)` |

*Nota.* Flujo correspondiente a la rama `Datos válidos (CA-RF-01a)` y subrama `Existen 3 o más centros coincidentes (CA-RF-02a)`.

**Tabla 3.** *Alternativa 1 (error) — validación fallida por dato faltante o inválido (`CA-RF-01b`)*

| Paso | Participante | Acción | Respuesta observable | Mensaje en el diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` | Omite la ubicación, omite la especialidad médica o captura una ubicación inválida y presiona «Buscar centros». | Solicitud recibida con datos incompletos o inválidos. | `1: buscarCentros(ubicacion, especialidad)` |
| 2 | `Sistema XALTIL` | Valida los parámetros de entrada y detecta qué dato falta o es inválido. | Validación fallida (`CA-RF-01b`); no se ejecuta la consulta de centros. | `2: validarEntrada(ubicacion, especialidad)` |
| 3 | `Sistema XALTIL` | Retorna un aviso específico indicando con texto qué dato debe completarse o corregirse. | Texto visible en Estado 01 («Debe ingresar una ubicación», «Debe seleccionar una especialidad» o ambos). | `3: mostrarAvisoDatoFaltante(mensajeError)` |
| 4 | `Paciente / Familiar` | Corrige el dato faltante y puede reiniciar la búsqueda desde el paso 1. | El actor permanece en Estado 01 (Inicio). | Reintento del actor |

*Nota.* Esta alternativa cumple exactamente el criterio `CA-RF-01b` al evitar la ejecución de la consulta y especificar qué dato falta.

**Tabla 4.** *Alternativa 2 — coincidencia de menos de tres centros (`CA-RF-02b`)*

| Paso | Participante | Acción | Respuesta observable | Mensaje en el diagrama |
|---|---|---|---|---|
| 1–3 | `Paciente / Familiar` / `Sistema XALTIL` | Ejecuta el ingreso, la validación exitosa y la consulta de centros (pasos 1 a 3 del flujo principal). | La consulta encuentra menos de 3 centros coincidentes (`CA-RF-02b`). | Mensajes `1`, `2` y `4` |
| 4 | `Sistema XALTIL` | Muestra los centros existentes que coinciden junto con un mensaje que informa que hay pocos resultados. | Estado 02 del boceto U3 con la lista reducida y texto informativo («Solo se encontraron X centros para su búsqueda»). | `6: mostrarListaConAvisoPocosResultados(resultados, aviso)` |

*Nota.* Esta alternativa corresponde a la subrama `Coinciden menos de 3 centros (CA-RF-02b)`.

---

## C. Diagrama de secuencia (UML)

El diagrama de secuencia utiliza numeración automática secuencial (`autonumber`) y dos fragmentos combinados `alt` / `else` anidados para representar condiciones mutuamente excluyentes: primero el resultado de la validación (`CA-RF-01b` frente a `CA-RF-01a`) y, solo cuando la entrada es válida, la cardinalidad de resultados (`CA-RF-02a` frente a `CA-RF-02b`). No se emplean fragmentos `loop` ni `opt` porque en este escenario individual no hay iteración de cálculo de traslado (`RF-05`, prioridad `P2`, fuera de este alcance) ni pasos opcionales.

```mermaid
sequenceDiagram
    autonumber
    actor P as Paciente / Familiar
    participant S as Sistema XALTIL

    P->>S: buscarCentros(ubicacion, especialidad)
    S->>S: validarEntrada(ubicacion, especialidad)
    alt Datos incompletos o inválidos (CA-RF-01b)
        S-->>P: mostrarAvisoDatoFaltante(mensajeError)
    else Datos válidos (CA-RF-01a)
        S->>S: consultarCentros(ubicacion, especialidad)
        alt Existen 3 o más centros coincidentes (CA-RF-02a)
            S-->>P: mostrarListaCentros(resultados)
        else Coinciden menos de 3 centros (CA-RF-02b)
            S-->>P: mostrarListaConAvisoPocosResultados(resultados, aviso)
        end
    end
```

![Diagrama de secuencia U4-E02](modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png)

- **Enlace al archivo fuente editable (GitHub):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Enlace a la imagen exportada (GitHub):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>

---

## D. Diccionario de clases y responsabilidades

Para preservar la trazabilidad del modelo de análisis sin mezclar diseño prematuro en el diagrama individual, el participante `Sistema XALTIL` agrupa la interacción de entrada/salida y sus mensajes se corresponden uno a uno con las operaciones del diccionario de clases consolidado en `U4-E01` (`BuscadorCentros`, `Busqueda`, `CentroSalud`, `Ubicacion`, `EspecialidadMedica`, `NivelSaturacion` y los DTOs `CentroSaludDTO` y `ResultadoValidacion`).

**Tabla 5.** *Correspondencia entre los mensajes del diagrama de secuencia y las operaciones del diccionario de clases*

| # | Mensaje en el diagrama | Tipo de mensaje | Clase receptora y operación del diccionario | Trazabilidad (`RF` / `CA` / `RG`) |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Llamada síncrona del actor al sistema | `BuscadorCentros.buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` (operación principal que origina la instancia de `Busqueda`) | `RF-01`, `RF-02` |
| 2 | `validarEntrada(ubicacion, especialidad)` | Auto-llamada de validación en el sistema | `BuscadorCentros.validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` (apoyada en `Ubicacion.esValida(): Boolean`) | `RF-01`, `CA-RF-01a`, `CA-RF-01b` |
| 3 | `mostrarAvisoDatoFaltante(mensajeError)` | Respuesta de error hacia el actor | Retorno observable del objeto `ResultadoValidacion` (`valido = false`, `mensajeError` específico) | `CA-RF-01b` |
| 4 | `consultarCentros(ubicacion, especialidad)` | Auto-llamada de consulta interna | Consulta sobre `CentroSalud` (`obtenerSaturacion()`, `hayDisponibilidad()`, atributos de espera y especialidad) registrada en `Busqueda.getResultados(): List<CentroSaludDTO>` | `RF-02`, `RF-03`, `RF-04`, `RG-02`, `RNF-01` |
| 5 | `mostrarListaCentros(resultados)` | Respuesta principal hacia el actor | Retorno observable de `List<CentroSaludDTO>` con 3 o más centros coincidentes y sin datos personales | `CA-RF-02a`, `RNF-01`, `RG-03` |
| 6 | `mostrarListaConAvisoPocosResultados(resultados, aviso)` | Respuesta alternativa hacia el actor | Retorno observable de `List<CentroSaludDTO>` con menos de 3 centros coincidentes acompañado del aviso informativo | `CA-RF-02b`, `RNF-01`, `RG-03` |

*Nota.* Cada operación listada en la columna de diccionario corresponde a las clases definidas en `U4-E01_XALTIL_ModeloAnalisis.pdf` (secciones 4.1 y 4.2), manteniendo coherencia entre los nombres usados en la secuencia individual y el modelo de clases del equipo.

**Tabla 6.** *Diccionario de clases, conceptos del dominio y objetos de transferencia del escenario*

| Clase / tipo | Responsabilidad en el escenario | Atributos y operaciones (`+` público / `-` privado) | Origen / trazabilidad |
|---|---|---|---|
| **BuscadorCentros** (`Control`) | Valida la ubicación y especialidad ingresadas, consulta centros coincidentes y devuelve `ResultadoValidacion` o una lista de `CentroSaludDTO`. | `+ validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion`<br>`+ buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | `U4-E01` Clases / `RF-01`, `RF-02` |
| **Busqueda** (`Entidad / Evento`) | Registra la búsqueda realizada por el paciente con fecha y hora y agrupa los resultados producidos. | `- id: String`, `- fechaHora: DateTime`<br>`+ getResultados(): List<CentroSaludDTO>` | Dominio y Clases / `RF-01`, `RF-02` |
| **Ubicacion** (`Entidad`) | Representa la ubicación geográfica ingresada para buscar y la dirección física de cada centro de salud; verifica validez de coordenadas o texto. | `- latitud: Double`, `- longitud: Double`, `- direccionTexto: String`<br>`+ esValida(): Boolean` | Dominio y Clases / `RF-01`, `RF-05` |
| **EspecialidadMedica** (`Entidad`) | Identifica la especialidad médica requerida en la búsqueda y el catálogo ofrecido por cada centro de salud. | `- codigo: String`, `- nombre: String`, `- descripcion: String` | Dominio / `RF-01`, `RF-02` |
| **CentroSalud** (`Entidad`) | Representa cada hospital o clínica evaluada; expone saturación, tiempo de espera estimado y disponibilidad actualizados por el centro. | `- id: String`, `- nombre: String`, `- tieneDisponibilidad: Boolean`, `- tiempoEsperaEstimado: Integer`, `- ultimaActualizacion: DateTime`<br>`+ hayDisponibilidad(): Boolean`, `+ obtenerSaturacion(): NivelSaturacion` | Dominio y Clases / `RF-02`–`RF-04`, `RG-02` |
| **NivelSaturacion** (`Enumeración`) | Define de manera controlada el grado de ocupación mostrado en la lista de resultados. | Valores: `BAJO`, `MEDIO`, `ALTO` | Dominio / `RF-03`, `CA-RF-03` |
| **CentroSaludDTO** (`DTO`) | Proyecta exclusivamente los datos públicos del centro mostrados al usuario en la lista de resultados, excluyendo cualquier dato personal de pacientes. | `- id: String`, `- nombre: String`, `- direccion: String`, `- nivelSaturacion: NivelSaturacion`, `- tiempoEsperaEstimado: Integer?`, `- tieneDisponibilidad: Boolean` | Clases / `RNF-01`, `RG-03`, `RF-02`–`RF-04` |
| **ResultadoValidacion** (`DTO`) | Encapsula el resultado de la validación de entrada y el mensaje específico cuando falta la ubicación, la especialidad o ambas. | `- valido: Boolean`, `- mensajeError: String?` | Clases / `RF-01`, `CA-RF-01b` |

*Nota.* `ResultadoValidacion` y `CentroSaludDTO` son objetos de transferencia del diagrama de clases y no conceptos del dominio conceptual, con el fin de proteger los datos personales de pacientes conforme a `RNF-01` y `RG-03`.

---

## E. Decisión individual, correcciones y enlace al PR

**Tabla 7.** *Decisiones individuales de análisis y justificación*

| Decisión individual | Justificación | Estado |
|---|---|---|
| **Tratar `RF-02` como salida observable de `RF-01`** | `CA-RF-01a` establece que la búsqueda exitosa «ejecuta la búsqueda y muestra la lista de resultados» y `RF-02` define su contenido; modelarlos en el mismo flujo evita duplicar diagramas y refleja el paso del Estado 01 al Estado 02 del boceto U3. | Aplicada |
| **Centralizar la validación de entrada en el sistema** | `RF-01` exige avisar en texto cuando falte alguno de los dos datos; asignar `validarEntrada()` al sistema asegura consistencia antes de consultar centros. | Aplicada |
| **Excluir `RF-05` (`CalculadorTraslado`) del escenario individual** | `RF-05` tiene prioridad `P2` y corresponde al escenario individual de Calidad (`U4-E02` de Emmanuel Obregón), por lo que mantenerlo fuera respeta la asignación por integrante. | Aplicada |
| **Usar participante único `Sistema XALTIL` en el diagrama de análisis** | Mantiene la abstracción propia del análisis en el diagrama individual mientras la Tabla 5 y la Tabla 6 trazan sus operaciones hacia las clases `BuscadorCentros`, `Busqueda` y `CentroSalud` de `U4-E01`. | Aplicada |
| **Emitir mensaje de error específico según el dato faltante** | Atiende literalmente `CA-RF-01b` («aparece un texto que indica qué dato falta») mediante `ResultadoValidacion.mensajeError`, evitando avisos genéricos. | Aplicada |

*Nota.* Las cinco decisiones conservan el diseño de análisis definido durante la Unidad 4 sin alterar el alcance original del escenario.

**Tabla 8.** *Registro de correcciones aplicadas al escenario individual `U4-E02`*

| Fase / Pull Request | Corrección aplicada | Respaldo verificable |
|---|---|---|
| **Versión inicial y depuración de alcance (`PR #6` → `PR #7`)** | Se retiraron `RF-05` (`CalculadorTraslado`) y las clases técnicas prematuras del escenario individual, alineando la salida con `CA-RF-01a` y `CA-RF-02a/b`. | [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6), [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7) (`310db3e`) |
| **Atención a revisión de Calidad (`PR #8`)** | En respuesta al comentario de Emmanuel Obregón Estrada (`@Emmanuel604`) en PR #7 sobre la visualización de diagramas, se reconstruyó el diagrama de secuencia con `alt`/`else` UML limpios (sin `rect rgb`) y se completaron las secciones del documento. | [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8) (`14e7235`, `149f52c`, `b59d91c`) |
| **Exportación PNG y enlaces en `main` (`PR #9` → `PR #10`)** | Se exportó la imagen PNG del diagrama, se limpiaron archivos temporales de trabajo y se actualizaron los enlaces hacia `main`. | [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9), [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) (`56ab829`, `7acd5e0`) |
| **Cierre formal contra rúbrica (12/12/2026)** | Se incorporó portada institucional, se reordenaron las secciones exactamente de `A` a `E`, se unificaron los mensajes del diagrama con las operaciones de la Tabla 5 y la Tabla 6, se eliminó la conversión accidental del símbolo «menor que 3» a emoji en el PDF, se corrigió el enlace relativo roto `../img/` en el editable, se normalizó la nomenclatura `Jonnatan_Martinez` y se integraron los enlaces verificables a los PRs y a Trello. | Rama `main` (`docs/U4/U4-E02_Jonnatan_Martinez_Escenario.pdf` y editable en `individuales/`) |

*Nota.* Todos los PRs referenciados se encuentran fusionados y verificables en el repositorio del proyecto.

### Enlaces verificables en GitHub y Trello

- **Pull Request principal del escenario `U4-E02` (revisado por `@Emmanuel604`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8>
- **Pull Requests complementarios de la Unidad 4:** [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6), [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7), [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9), [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) y [PR #15 de integración](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15).
- **Fuente editable del diagrama de secuencia:** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Imagen exportada del diagrama de secuencia:** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>
- **Seguimiento en Trello (`[ACT-64][U4-E02]`):** [Tablero del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)

**Alcance y supuestos abiertos heredados de U3/U4:** Este documento cubre exclusivamente `RF-01` (validación y búsqueda) y `RF-02` (lista de resultados). Quedan fuera los flujos de cálculo de traslado (`RF-05`, `P2`), consulta detallada de saturación y espera (`RF-03` y `RF-04`) y solicitud de turno con folio (`RF-06` y `RF-07`, modelados en el escenario integrado de `U4-E01`). Asimismo, permanecen documentados como decisiones abiertas del equipo en `U4-E01` (§6.3) el manejo explícito de cero resultados coincidentes en `CA-RF-02b`, el criterio de ordenamiento y paginación de la lista, el carácter fijo o extensible del catálogo `EspecialidadMedica` y la confirmación operativa de actualización de datos (`RG-02`).

### Referencias

Chávez Rodríguez, R. A. (2026). *Material de clase SCC-1007, Unidad 4: Modelo de análisis* [Apuntes de asignatura]. Fundamentos de Ingeniería de Software.

Equipo Webtons. (2026a). *U2-E01: Inicio del modelado del negocio — Proyecto XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U2/U2-E01_Webtons_ModeloNegocio.md>

Equipo Webtons. (2026b). *U3-E01: Especificación de requisitos — XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md>

Equipo Webtons. (2026c). *U4-E01: Modelo de análisis — XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf>

Martínez Aquino, J. (2026). *U3-E02: Obtención y redacción de requisitos* [Evidencia individual]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf>

**Herramientas utilizadas:** Git y GitHub (control de versiones y Pull Requests), Trello (seguimiento de actividades), Mermaid (especificación editable del diagrama de secuencia UML) y Markdown/HTML-PDF (documentación y exportación formal).

**Declaración de uso de IA:** Se empleó apoyo de inteligencia artificial (Claude de Anthropic y asistente automatizado de edición documental) para verificar la trazabilidad contra los repositorios de la Unidad 3 y la Unidad 4, estructurar las secciones en formato institucional APA 7, depurar la sintaxis del diagrama UML y generar la versión final en PDF. El alcance funcional (`RF-01` y `RF-02`), las decisiones de modelado y la revisión final del contenido fueron validados por el estudiante.
