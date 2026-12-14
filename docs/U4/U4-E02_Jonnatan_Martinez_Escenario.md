# U4-E02 · Escenario Individual de Secuencia — Búsqueda y Validación de Centros (`RF-01` y `RF-02`)

- **Institución:** Instituto Tecnológico de San Pedro Coahuila · Ingeniería en Sistemas Computacionales
- **Asignatura:** Fundamentos de Ingeniería de Software (`SCC-1007`) · Unidad 4: Modelo de análisis
- **Evidencia:** `U4-E02` — Escenario individual de secuencia
- **Proyecto:** XALTIL · **Equipo:** Webtons
- **Estudiante:** Jonnatan Martínez Aquino · **Rol U4:** Análisis
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Lugar:** San Pedro, Coahuila · **Fecha original:** 29 de noviembre de 2026 · **Actualización:** 13 de diciembre de 2026
- **Tablero Trello:** [Tablero del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)

---

## A. Requisito de U3, actor y objetivo

Este escenario individual forma parte del proceso prioritario TO-BE «Consultar disponibilidad y solicitar turno en centros de salud» (U2) y corresponde al primer objetivo de usuario del alcance `U4-E01` (`UC-01: Buscar y ver centros de salud`). Se enfoca exclusivamente en la obtención, validación de entrada y presentación inicial de resultados para la búsqueda de centros de salud (`RF-01` y `RF-02`), definidos en `U3-E02` y consolidados en `U3-E01`.

**Tabla 1.** *Identificación de requisitos de origen (`U3-E02` / `U3-E01`), actor y objetivo del escenario*

<!-- cols: 2.3, 5.2 -->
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

<!-- cols: 0.5, 1.5, 2.0, 1.8, 1.7 -->
| Paso | Participante(s) | Acción | Respuesta observable | Mensajes en el diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` → `BuscadorCentros` | Ingresa su ubicación y elige una especialidad médica; presiona «Buscar centros». | Datos capturados en la interfaz de inicio (`Estado 01`). | `1: buscar(ubicacion, especialidad)` |
| 2 | `BuscadorCentros` → `Ubicacion` | Valida que ambos datos estén presentes y comprueba la validez de la ubicación. | Validación exitosa (`Boolean = true`, `CA-RF-01a`). | `2: validarEntrada(ubicacion, especialidad)`, `3: esValida()`, `4: Boolean` |
| 3 | `BuscadorCentros` → `CentroSalud`, `Busqueda` | Consulta la saturación y disponibilidad de los centros coincidentes y obtiene los resultados de la búsqueda. | Colección de `3 o más` objetos `CentroSaludDTO` (`CA-RF-02a`). | `6: obtenerSaturacion()`, `8: hayDisponibilidad()`, `10: getResultados()` |
| 4 | `BuscadorCentros` → `Paciente / Familiar` | Devuelve la lista con nombre, saturación (`BAJO`/`MEDIO`/`ALTO`), espera estimada y disponibilidad (sin datos personales, `RNF-01`). | `Estado 02` visible para comparar centros y habilitar solicitud de turno. | `12: List<CentroSaludDTO> (3 o más centros)` |

*Nota.* Flujo correspondiente a la rama `Datos válidos (CA-RF-01a)` y subrama `Existen 3 o más centros coincidentes (CA-RF-02a)`.

**Tabla 3.** *Alternativa 1 (error) — validación fallida por dato faltante o inválido (`CA-RF-01b`)*

<!-- cols: 0.5, 1.5, 2.0, 1.8, 1.7 -->
| Paso | Participante(s) | Acción | Respuesta observable | Mensajes en el diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` → `BuscadorCentros` | Omite la ubicación, omite la especialidad médica o captura una ubicación inválida y presiona «Buscar centros». | Solicitud recibida con datos incompletos o inválidos. | `1: buscar(ubicacion, especialidad)` |
| 2 | `BuscadorCentros` → `Ubicacion` | Ejecuta `validarEntrada(ubicacion, especialidad)` y consulta `Ubicacion.esValida()`, detectando qué dato falta o es inválido (`Boolean = false`). | Validación fallida (`CA-RF-01b`); no se consulta `CentroSalud` ni `Busqueda`. | `2: validarEntrada(ubicacion, especialidad)`, `3: esValida()`, `4: Boolean` |
| 3 | `BuscadorCentros` → `Paciente / Familiar` | Retorna `ResultadoValidacion` con `valido = false` y el mensaje específico de qué dato falta. | Texto visible en `Estado 01` («Debe ingresar una ubicación», «Debe seleccionar una especialidad» o ambos). | `5: ResultadoValidacion(valido=false, mensajeError)` |
| 4 | `Paciente / Familiar` | Corrige el dato faltante y puede reiniciar la búsqueda desde el paso 1. | El actor permanece en `Estado 01` (Inicio). | Reintento del actor |

*Nota.* Esta alternativa cumple exactamente el criterio `CA-RF-01b` al evitar la ejecución de la consulta y especificar qué dato falta.

**Tabla 4.** *Alternativa 2 — coincidencia de menos de tres centros (`CA-RF-02b`)*

<!-- cols: 0.5, 1.5, 2.0, 1.8, 1.7 -->
| Paso | Participante(s) | Acción | Respuesta observable | Mensajes en el diagrama |
|---|---|---|---|---|
| 1–3 | `Paciente / Familiar`, `BuscadorCentros`, `Ubicacion`, `CentroSalud`, `Busqueda` | Ejecuta el ingreso, la validación exitosa y la consulta de centros (pasos 1 a 3 del flujo principal). | La consulta encuentra menos de 3 centros coincidentes (`CA-RF-02b`). | Mensajes `1`–`4` y `6`–`11` |
| 4 | `BuscadorCentros` → `Paciente / Familiar` | Devuelve los centros existentes que coinciden junto con el aviso informativo de pocos resultados. | `Estado 02` con la lista reducida y aviso textual («Solo se encontraron menos de 3 centros para su búsqueda»). | `13: List<CentroSaludDTO> + aviso pocos resultados` |

*Nota.* Esta alternativa corresponde a la subrama `Coinciden menos de 3 centros (CA-RF-02b)`.

---

## C. Diagrama de secuencia (UML)

El diagrama de secuencia utiliza numeración automática secuencial (`autonumber`), cinco participantes (`Paciente / Familiar`, `BuscadorCentros`, `Ubicacion`, `CentroSalud` y `Busqueda`) y dos fragmentos combinados `alt` / `else` anidados para condiciones mutuamente excluyentes: primero la validación de entrada (`CA-RF-01b` frente a `CA-RF-01a`) y, solo con entrada válida, la cardinalidad de resultados (`CA-RF-02a` frente a `CA-RF-02b`). No se emplean `loop` ni `opt` porque en este escenario individual no hay iteración de cálculo de traslado (`RF-05`, prioridad `P2`, fuera de este alcance).

```mermaid
sequenceDiagram
    autonumber
    actor P as Paciente / Familiar
    participant B as BuscadorCentros
    participant U as Ubicacion
    participant C as CentroSalud
    participant BU as Busqueda

    P->>B: buscar(ubicacion, especialidad)
    B->>B: validarEntrada(ubicacion, especialidad)
    B->>U: esValida()
    U-->>B: Boolean
    alt Datos incompletos o inválidos (CA-RF-01b)
        B-->>P: ResultadoValidacion(valido=false, mensajeError)
    else Datos válidos (CA-RF-01a)
        B->>C: obtenerSaturacion()
        C-->>B: NivelSaturacion
        B->>C: hayDisponibilidad()
        C-->>B: Boolean
        B->>BU: getResultados()
        BU-->>B: List<CentroSaludDTO>
        alt Existen 3 o más centros coincidentes (CA-RF-02a)
            B-->>P: List<CentroSaludDTO> (3 o más centros)
        else Coinciden menos de 3 centros (CA-RF-02b)
            B-->>P: List<CentroSaludDTO> + aviso pocos resultados
        end
    end
```

![Diagrama de secuencia U4-E02](modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png)

- **Enlace directo al archivo fuente editable Mermaid (GitHub, rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Enlace directo a la imagen exportada (GitHub, rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>

---

## D. Diccionario de clases y responsabilidades

### Colaboración entre clases del diccionario en el escenario

1. **Recepción de la solicitud:** La clase de control `BuscadorCentros` recibe la llamada `buscar(ubicacion, especialidad)` iniciada por `Paciente / Familiar` desde el Estado 01.
2. **Validación de entrada y manejo de error:** `BuscadorCentros` ejecuta `validarEntrada(ubicacion, especialidad)` y delega la verificación geográfica en la entidad `Ubicacion` mediante `esValida(): Boolean`. Cuando falta la especialidad o la ubicación es incompleta o inválida (`CA-RF-01b`), `BuscadorCentros` construye el DTO `ResultadoValidacion` (`valido = false` y `mensajeError` específico) y lo devuelve directamente al actor sin consultar centros.
3. **Consulta de centros y proyección de resultados:** Si los datos son válidos (`CA-RF-01a`), `BuscadorCentros` consulta sobre `CentroSalud` su nivel de saturación (`obtenerSaturacion(): NivelSaturacion`) y su disponibilidad (`hayDisponibilidad(): Boolean`), y recupera desde la entidad `Busqueda` la lista proyectada `getResultados(): List<CentroSaludDTO>`. Cada elemento `CentroSaludDTO` transporta únicamente los datos públicos del centro (excluyendo datos personales de `Paciente` conforme a `RNF-01` / `RG-03`) y `BuscadorCentros` la entrega al actor con formato normal (`CA-RF-02a`) o con aviso de pocos resultados (`CA-RF-02b`).

**Tabla 5.** *Correspondencia exacta entre los mensajes del diagrama de secuencia y las operaciones del diccionario*

<!-- cols: 0.45, 2.0, 1.35, 2.3, 1.4 -->
| # | Mensaje en el diagrama | Tipo de mensaje | Clase receptora y operación del diccionario | Trazabilidad |
|---|---|---|---|---|
| 1 | `buscar(ubicacion, especialidad)` | Llamada síncrona | `BuscadorCentros.buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | `RF-01`, `RF-02` |
| 2 | `validarEntrada(ubicacion, especialidad)` | Auto-llamada de control | `BuscadorCentros.validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` | `RF-01`, `CA-RF-01a/b` |
| 3–4 | `esValida()` / `Boolean` | Llamada y retorno | `Ubicacion.esValida(): Boolean` | `RF-01`, `CA-RF-01a/b` |
| 5 | `ResultadoValidacion(valido=false, mensajeError)` | Retorno de error | Retorno del DTO `ResultadoValidacion` hacia `Paciente / Familiar` | `CA-RF-01b` |
| 6–7 | `obtenerSaturacion()` / `NivelSaturacion` | Llamada y retorno | `CentroSalud.obtenerSaturacion(): NivelSaturacion` | `RF-03`, `CA-RF-03` |
| 8–9 | `hayDisponibilidad()` / `Boolean` | Llamada y retorno | `CentroSalud.hayDisponibilidad(): Boolean` | `RF-02`, `RG-02` |
| 10–11 | `getResultados()` / `List<CentroSaludDTO>` | Llamada y retorno | `Busqueda.getResultados(): List<CentroSaludDTO>` | `RF-02`, `RNF-01` |
| 12 | `List<CentroSaludDTO> (3 o más centros)` | Retorno principal | Salida de `BuscadorCentros.buscar(ubicacion, especialidad)` con 3 o más centros públicos | `CA-RF-02a`, `RNF-01` |
| 13 | `List<CentroSaludDTO> + aviso pocos resultados` | Retorno alternativo | Salida de `BuscadorCentros.buscar(ubicacion, especialidad)` con menos de 3 centros y aviso | `CA-RF-02b`, `RNF-01` |

*Nota.* Todas las operaciones corresponden literalmente al diagrama de clases `U4-E01_Clases.md` (rama `u4-integracion`) y al documento integrado `U4-E01_XALTIL_ModeloAnalisis.pdf` (§4.2).

**Tabla 6.** *Especificación completa de operaciones del diccionario requeridas en el escenario*

<!-- cols: 1.25, 1.15, 1.55, 1.25, 2.3 -->
| Clase | Operación | Parámetros | Tipo de retorno | Qué hace en el escenario |
|---|---|---|---|---|
| **BuscadorCentros** | `+ buscar` | `ubicacion: Ubicacion`, `especialidad: EspecialidadMedica` | `List<CentroSaludDTO>` | Recibe la solicitud del actor, coordina la validación y la consulta de centros y devuelve los resultados públicos coincidentes. |
| **BuscadorCentros** | `+ validarEntrada` | `ubicacion: Ubicacion`, `especialidad: EspecialidadMedica` | `ResultadoValidacion` | Comprueba que ubicación y especialidad no falten y valida la ubicación mediante `Ubicacion.esValida()`; genera `ResultadoValidacion`. |
| **Ubicacion** | `+ esValida` | Ninguno | `Boolean` | Verifica que la ubicación capturada contenga dirección en texto o coordenadas geográficas válidas para buscar. |
| **CentroSalud** | `+ obtenerSaturacion` | Ninguno | `NivelSaturacion` | Retorna el nivel de saturación vigente del centro (`BAJO`, `MEDIO` o `ALTO`) para la tabla de resultados. |
| **CentroSalud** | `+ hayDisponibilidad` | Ninguno | `Boolean` | Indica si el centro reporta cupo disponible en ese momento conforme a los datos actualizados (`RG-02`). |
| **Busqueda** | `+ getResultados` | Ninguno | `List<CentroSaludDTO>` | Entrega la lista de objetos `CentroSaludDTO` resultantes de la búsqueda sin incluir datos personales de `Paciente` (`RNF-01`). |

*Nota.* En `U4-E01_Clases.md` (`u4-integracion`) existe también `CentroSalud.actualizarOcupacion(NivelSaturacion nivel, Boolean disponible, Integer esperaEstimada): void`, destinada al flujo de actualización por el personal (`RG-02`) y no invocada por el paciente en este escenario.

**Tabla 7.** *Diccionario de clases, conceptos del dominio y objetos de transferencia del escenario*

<!-- cols: 1.3, 2.2, 2.5, 1.5 -->
| Clase / tipo | Responsabilidad en el escenario | Atributos y operaciones (`+` público / `-` privado) | Origen / trazabilidad |
|---|---|---|---|
| **BuscadorCentros** (`Control`) | Coordina la búsqueda, valida los parámetros de entrada y devuelve `ResultadoValidacion` o `List<CentroSaludDTO>`. | `+ validarEntrada(Ubicacion ubicacion, EspecialidadMedica especialidad): ResultadoValidacion`<br>`+ buscar(Ubicacion ubicacion, EspecialidadMedica especialidad): List<CentroSaludDTO>` | `U4-E01` Clases / `RF-01`, `RF-02` |
| **Busqueda** (`Entidad`) | Registra el evento de búsqueda del paciente con fecha/hora y conserva los resultados públicos obtenidos. | `- id: String`, `- fechaHora: DateTime`<br>`+ getResultados(): List<CentroSaludDTO>` | Dominio y Clases / `RF-01`, `RF-02` |
| **Ubicacion** (`Entidad`) | Modela la ubicación ingresada por el usuario o la del centro y verifica su validez geográfica. | `- latitud: Double`, `- longitud: Double`, `- direccionTexto: String`<br>`+ esValida(): Boolean` | Dominio y Clases / `RF-01`, `RF-05` |
| **EspecialidadMedica** (`Entidad`) | Identifica la especialidad médica requerida en la búsqueda y el catálogo ofrecido por cada centro. | `- codigo: String`, `- nombre: String`, `- descripcion: String` | Dominio / `RF-01`, `RF-02` |
| **CentroSalud** (`Entidad`) | Representa cada centro evaluado y expone su saturación, espera estimada y disponibilidad. | `- id: String`, `- nombre: String`, `- tieneDisponibilidad: Boolean`, `- tiempoEsperaEstimado: Integer`, `- tiempoTrasladoEstimado: Integer`, `- ultimaActualizacion: DateTime`<br>`+ hayDisponibilidad(): Boolean`, `+ obtenerSaturacion(): NivelSaturacion` | Dominio y Clases / `RF-02`–`RF-04`, `RG-02` |
| **NivelSaturacion** (`Enumeración`) | Define de manera controlada el grado de ocupación mostrado al paciente. | Valores: `BAJO`, `MEDIO`, `ALTO` | Dominio / `RF-03`, `CA-RF-03` |
| **CentroSaludDTO** (`DTO`) | Proyecta exclusivamente los datos públicos del centro en la lista de resultados (`RNF-01 / RG-03`). | `- id: String`, `- nombre: String`, `- direccion: String`, `- nivelSaturacion: NivelSaturacion`, `- tiempoEsperaEstimado: Integer`, `- tiempoTrasladoEstimado: Integer`, `- tieneDisponibilidad: Boolean` | Clases / `RNF-01`, `RG-03`, `RF-02`–`RF-04` |
| **ResultadoValidacion** (`DTO`) | Encapsula el resultado de la validación de entrada y el mensaje específico de qué dato falta. | `- valido: Boolean`, `- mensajeError: String` | Clases / `RF-01`, `CA-RF-01b` |

*Nota.* `ResultadoValidacion` y `CentroSaludDTO` son objetos de transferencia del modelo de clases para desacoplar la salida y evitar la exposición de datos personales de `Paciente` (`RNF-01`, `RG-03`).

---

## E. Decisión individual, correcciones y enlace al PR

**Tabla 8.** *Decisiones individuales de análisis y justificación*

<!-- cols: 2.0, 4.3, 1.2 -->
| Decisión individual | Justificación | Estado |
|---|---|---|
| **Tratar `RF-02` como salida observable de `RF-01`** | `CA-RF-01a` establece que la búsqueda exitosa «ejecuta la búsqueda y muestra la lista de resultados» y `RF-02` define su contenido; modelarlos en el mismo flujo evita duplicar diagramas y refleja el paso del `Estado 01` al `Estado 02` del boceto U3. | Aplicada |
| **Centralizar la validación de entrada en `BuscadorCentros`** | `RF-01` exige avisar en texto cuando falte alguno de los dos datos; asignar `validarEntrada()` a `BuscadorCentros` apoyado en `Ubicacion.esValida()` asegura consistencia antes de consultar centros. | Aplicada |
| **Excluir `RF-05` (`CalculadorTraslado`) del escenario individual** | `RF-05` tiene prioridad `P2` y corresponde al escenario individual de Calidad (`U4-E02` de Emmanuel Obregón), por lo que mantenerlo fuera respeta la asignación por integrante. | Aplicada |
| **Mostrar las clases colaboradoras del diccionario en el diagrama** | Explicita en el diagrama de secuencia cómo colaboran `BuscadorCentros`, `Ubicacion`, `CentroSalud` y `Busqueda`, manteniendo correspondencia 1 a 1 con `U4-E01_Clases.md` (`u4-integracion`). | Aplicada |
| **Emitir mensaje de error específico según el dato faltante** | Atiende literalmente `CA-RF-01b` («aparece un texto que indica qué dato falta») mediante `ResultadoValidacion`, evitando avisos genéricos. | Aplicada |

*Nota.* Las decisiones conservan el alcance original de `RF-01` y `RF-02` durante la Unidad 4.

**Tabla 9.** *Registro de correcciones y estado verificable de Pull Requests en GitHub*

<!-- cols: 1.7, 3.6, 2.2 -->
| Fase / Pull Request | Corrección aplicada | Estado y respaldo en GitHub |
|---|---|---|
| **Versión inicial y alcance (`PR #6` y `PR #7`)** | Se retiraron `RF-05` (`CalculadorTraslado`) y clases ajenas al escenario individual (`310db3e`, `14e7235`). En `PR #7` (01/12/2026, `2026-12-02T00:02:47Z` y `04:13:07Z`), `@Emmanuel604` comentó: «Muy bien, acabo de aceptar el PR, sin embargo, hay que corregir los diagramas, que aun siguen sin mostrarlos en el repositorio.» | [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6) · [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7) — **Integrados en `main` (sin «Approve» formal de GitHub Reviews)** |
| **Ajuste UML y estructura (`PR #8`)** | Se rehízo el diagrama de secuencia (`149f52c`) y se completaron las secciones faltantes del escenario (`b59d91c`). En `PR #8` (02/12/2026, `2026-12-02T14:08:26Z`), `@Emmanuel604` registró: «Acabo de recibir tus actualizaciones» (sin observaciones adicionales). | [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8) (`149f52c`, `b59d91c`) — **Integrado en `main` (sin «Approve» formal de GitHub Reviews)** |
| **Atención a visualización de diagramas (`PR #9` y `PR #10`)** | Atendiendo la observación de `@Emmanuel604` en `PR #7`, desde la cuenta `@rocketquee` (`jonnatanm20@gmail.com`) se corrigió la sintaxis Mermaid, se apuntaron enlaces a `main` y se exportaron imágenes PNG (`9048559`, `7b25203`, `ec408e1`, `56ab829`, `7acd5e0`). | [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9) · [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) — **Integrados en `main` (sin «Approve» formal de GitHub Reviews)** |
| **Cierre contra observaciones docentes (13/12/2026)** | En la rama `u4-jonnatan-martinez` se actualizó el diagrama UML a cinco participantes (`BuscadorCentros`, `Ubicacion`, `CentroSalud`, `Busqueda`), se redactó la colaboración entre clases, se completó la tabla de operaciones con parámetros y retornos, se completó la portada institucional en tamaño Carta y se acreditó la revisión verificada en GitHub. | Rama `u4-jonnatan-martinez` — **Lista para abrir Pull Request hacia `main` para revisión** |

*Nota.* Las citas textuales, fechas y commits de `PR #7`, `PR #8`, `PR #9` y `PR #10` corresponden al historial verificado en GitHub (pestañas Conversation y Commits); en ninguno de estos PRs existe un «Approve» formal en GitHub Reviews.

### Enlaces verificables en GitHub y Trello

- **Pull Request principal previo de `U4-E02` (integrado en `main`, sin «Approve» formal):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8>
- **Pull Requests relacionados en Unidad 4 (integrados en `main`, sin «Approve» formal):** [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6), [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7), [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9), [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) y [PR #15](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15).
- **Fuente editable del diagrama de secuencia (Mermaid en rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Imagen exportada del diagrama de secuencia (rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>
- **Tablero Trello del proyecto:** <https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil>

**Alcance y supuestos abiertos heredados de U3/U4:** Este documento cubre exclusivamente `RF-01` (validación y búsqueda) y `RF-02` (lista de resultados). Quedan fuera los flujos de cálculo de traslado (`RF-05`, `P2`), consulta detallada de saturación y espera (`RF-03` y `RF-04`) y solicitud de turno con folio (`RF-06` y `RF-07`, modelados en el escenario integrado de `U4-E01`). Asimismo, permanecen documentados como decisiones abiertas del equipo en `U4-E01` (§6.3) el manejo explícito de cero resultados coincidentes en `CA-RF-02b`, el criterio de ordenamiento y paginación de la lista, el carácter fijo o extensible del catálogo `EspecialidadMedica` y la confirmación operativa de actualización de datos (`RG-02`).

### Referencias

Chávez Rodríguez, R. A. (2026). *Material de clase SCC-1007, Unidad 4: Modelo de análisis* [Apuntes de asignatura]. Fundamentos de Ingeniería de Software.

Equipo Webtons. (2026a). *U2-E01: Inicio del modelado del negocio — Proyecto XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U2/U2-E01_Webtons_ModeloNegocio.md>

Equipo Webtons. (2026b). *U3-E01: Especificación de requisitos — XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md>

Equipo Webtons. (2026c). *U4-E01: Modelo de análisis — XALTIL* [Documento interno del proyecto]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf>

Martínez Aquino, J. (2026). *U3-E02: Obtención y redacción de requisitos* [Evidencia individual]. Repositorio GitHub `fis-2026-e03-XALTIL`. <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E02_Jonnatan_Martinez_ObtencionYRedaccion.pdf>

<!-- /refs -->

**Herramientas utilizadas:** Git y GitHub (control de versiones y Pull Requests), Trello (seguimiento de actividades), Mermaid (especificación editable del diagrama de secuencia UML) y Markdown/PDF en formato institucional.

**Declaración de uso de IA:** Se empleó apoyo de inteligencia artificial (Claude de Anthropic y asistente automatizado de edición documental) para verificar la trazabilidad contra `U4-E01` (`u4-integracion` y PDF integrado), redactar la explicación de colaboración entre clases, generar el diagrama de secuencia de cinco participantes y exportar el PDF institucional en tamaño Carta. El alcance funcional (`RF-01` y `RF-02`), las decisiones de modelado y la revisión final fueron supervisados por el estudiante.
