# U4-E02 · Diagrama de Secuencia Individual — Búsqueda y Validación de Centros (`RF-01` / `RF-02`)

- **Proyecto:** XALTIL (Equipo Webtons)
- **Institución:** Instituto Tecnológico de San Pedro Coahuila · Ingeniería en Sistemas Computacionales
- **Asignatura:** Fundamentos de Ingeniería de Software (`SCC-1007`) · Unidad 4: Modelo de análisis
- **Estudiante:** Jonnatan Martínez Aquino · **Rol U4:** Análisis
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Fecha original:** 29/11/2026 · **Actualización:** 13/12/2026
- **Tablero Trello:** [Tablero de Trello del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)
- **Documento PDF asociado:** [U4-E02_Jonnatan_Martinez_Escenario.pdf](../../U4-E02_Jonnatan_Martinez_Escenario.pdf)

---

## A. Requisito de U3, actor y objetivo

| Elemento | Especificación trazable |
|---|---|
| **Requisito principal (`U3-E02` / `U3-E01`)** | **RF-01** (`P1`, fuente `F-01 / N-02`): «El sistema debe permitir al usuario ingresar una ubicación y una especialidad médica para buscar centros de salud, y avisar con texto cuando falte alguno de los dos datos.» |
| **Requisito de salida del flujo (`U3-E02` / `U3-E01`)** | **RF-02** (`P1`, fuente `F-01 / N-02`): «El sistema debe mostrar una lista de centros de salud que coincidan con la búsqueda (al menos tres cuando existan) e informar si hay menos resultados.» |
| **Criterios de aceptación** | `CA-RF-01a` (búsqueda válida), `CA-RF-01b` (validación fallida por dato faltante), `CA-RF-02a` (lista de 3 o más centros), `CA-RF-02b` (lista de menos de 3 centros con aviso). |
| **Reglas y restricción aplicables** | `RG-02` (datos actualizados por los centros) y `RNF-01 / RG-03` (sin exposición pública de datos personales de pacientes). |
| **Capacidad y trazabilidad U2/U3** | `CAP-01: Búsqueda de centros` · Proceso TO-BE (U2): carriles `Paciente / Familiar` → `Sistema XALTIL` · Boceto U3: Estado 01 (Inicio) → Estado 02 (Resultados). |
| **Actor principal** | `Paciente / Familiar` |
| **Objetivo del escenario** | Obtener una lista de centros cercanos que coincidan con la ubicación y especialidad ingresadas, mostrando nivel de saturación, tiempo estimado de espera y disponibilidad, para decidir a cuál acudir. |
| **Precondición y disparador** | Existen centros registrados con datos actualizados (`RG-02`). El escenario inicia cuando el usuario presiona «Buscar centros». |

---

## B. Escenario principal y alternativa de error

### Flujo principal — Búsqueda válida con tres o más centros (`CA-RF-01a` + `CA-RF-02a`)

| Paso | Participante | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` → `BuscadorCentros` | Ingresa ubicación y especialidad médica y presiona «Buscar centros». | Datos recibidos por el control de búsqueda (`Estado 01`). | `1: buscar(ubicacion, especialidad)` |
| 2 | `BuscadorCentros` → `Ubicacion` | Verifica que ambos parámetros estén presentes y valida la ubicación ingresada. | Validación exitosa (`Boolean = true`, `CA-RF-01a`). | `2: validarEntrada(ubicacion, especialidad)`, `3: esValida()`, `4: Boolean` |
| 3 | `BuscadorCentros` → `CentroSalud` y `Busqueda` | Consulta saturación y disponibilidad de los centros coincidentes y obtiene los resultados de la búsqueda. | Lista con 3 o más `CentroSaludDTO` (`CA-RF-02a`, sin datos de pacientes por `RNF-01`). | `6: obtenerSaturacion()`, `8: hayDisponibilidad()`, `10: getResultados()` |
| 4 | `BuscadorCentros` → `Paciente / Familiar` | Devuelve la lista de centros coincidentes para comparar opciones en `Estado 02`. | Lista visible con nombre, saturación, espera estimada y disponibilidad. | `12: List<CentroSaludDTO> (3 o más centros)` |

### Alternativa 1 (error) — Validación fallida por dato faltante o inválido (`CA-RF-01b`)

| Paso | Participante | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` → `BuscadorCentros` | Omite ubicación, especialidad o ingresa una ubicación inválida y presiona «Buscar centros». | Solicitud recibida con datos incompletos o inválidos. | `1: buscar(ubicacion, especialidad)` |
| 2 | `BuscadorCentros` → `Ubicacion` | Ejecuta validación y detecta dato faltante o ubicación inválida (`Boolean = false`). | Validación fallida (`CA-RF-01b`); no se consultan centros. | `2: validarEntrada(ubicacion, especialidad)`, `3: esValida()`, `4: Boolean` |
| 3 | `BuscadorCentros` → `Paciente / Familiar` | Devuelve `ResultadoValidacion` con `valido = false` y el mensaje específico de qué dato falta. | Aviso en pantalla («Debe ingresar una ubicación» / «Debe seleccionar una especialidad» / ambos). | `5: ResultadoValidacion(valido=false, mensajeError)` |
| 4 | `Paciente / Familiar` | Corrige el dato faltante y puede reiniciar desde el paso 1. | Permanece en el `Estado 01` (Inicio). | Reintento del actor |

### Alternativa 2 — Coincidencia de menos de tres centros (`CA-RF-02b`)

| Paso | Participante | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1–3 | `Paciente / Familiar`, `BuscadorCentros`, `Ubicacion`, `CentroSalud`, `Busqueda` | Ejecuta ingreso, validación exitosa y consulta coincidente (pasos 1 a 3 del flujo principal). | Coinciden menos de 3 centros (`CA-RF-02b`). | Mensajes `1`–`4` y `6`–`11` |
| 4 | `BuscadorCentros` → `Paciente / Familiar` | Devuelve los centros existentes junto con un aviso informativo de pocos resultados. | Lista visible en `Estado 02` con los centros encontrados y el aviso textual. | `13: List<CentroSaludDTO> + aviso pocos resultados` |

---

## C. Diagrama de secuencia (UML)

Se emplea `autonumber`, cinco lifelines (`Paciente / Familiar` y las clases del diccionario `BuscadorCentros`, `Ubicacion`, `CentroSalud` y `Busqueda`) y dos bloques `alt` / `else` anidados para ramas mutuamente excluyentes (`CA-RF-01b` frente a `CA-RF-01a`, y `CA-RF-02a` frente a `CA-RF-02b`). Todas las operaciones corresponden a `U4-E01_Clases.md` (`u4-integracion` / PDF `U4-E01`, §4.2).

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

![Diagrama de secuencia U4-E02](../img/U4-E02_Jonnatan_Martinez_Secuencia.png)

- **Enlace al archivo fuente editable (GitHub, rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Enlace a la imagen exportada (GitHub, rama `main`):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>

---

## D. Diccionario de clases y responsabilidades

### Colaboración entre clases en el escenario

1. **Recepción de la solicitud:** `BuscadorCentros` (control) recibe `buscar(ubicacion, especialidad)` desde `Paciente / Familiar`.
2. **Validación de entrada:** `BuscadorCentros` ejecuta `validarEntrada(ubicacion, especialidad)` y consulta a la entidad `Ubicacion` mediante `esValida()` para comprobar formato y presencia de datos. Si falta algún dato o la ubicación no es válida (`CA-RF-01b`), construye `ResultadoValidacion` (`valido = false`, `mensajeError` específico) y lo devuelve al actor sin consultar centros.
3. **Consulta y obtención de resultados:** Si la validación es exitosa (`CA-RF-01a`), `BuscadorCentros` consulta en `CentroSalud` su saturación (`obtenerSaturacion()`) y disponibilidad (`hayDisponibilidad()`), recupera desde `Busqueda` los resultados proyectados mediante `getResultados()` en formato `List<CentroSaludDTO>` (excluyendo cualquier dato personal de `Paciente` por `RNF-01` / `RG-03`) y devuelve la lista al usuario según `CA-RF-02a` o `CA-RF-02b`.

### Operaciones del diccionario utilizadas en el escenario

| Clase | Operación | Parámetros | Tipo de retorno | Qué hace en el escenario |
|---|---|---|---|---|
| `BuscadorCentros` | `buscar` | `ubicacion: Ubicacion, especialidad: EspecialidadMedica` | `List<CentroSaludDTO>` | Coordina la búsqueda completa: valida entrada, consulta centros coincidentes y devuelve la lista de resultados públicos. |
| `BuscadorCentros` | `validarEntrada` | `ubicacion: Ubicacion, especialidad: EspecialidadMedica` | `ResultadoValidacion` | Verifica que ubicación y especialidad estén completas y válidas; produce `ResultadoValidacion` con el mensaje específico si falta algún dato. |
| `Ubicacion` | `esValida` | Ninguno | `Boolean` | Comprueba si la ubicación ingresada cuenta con texto o coordenadas geográficas válidas para ejecutar la búsqueda. |
| `CentroSalud` | `obtenerSaturacion` | Ninguno | `NivelSaturacion` | Devuelve el nivel de saturación actual del centro (`BAJO`, `MEDIO` o `ALTO`) para mostrarlo en la lista. |
| `CentroSalud` | `hayDisponibilidad` | Ninguno | `Boolean` | Indica si el centro reporta cupo disponible en ese momento (`RG-02`). |
| `Busqueda` | `getResultados` | Ninguno | `List<CentroSaludDTO>` | Devuelve la colección de `CentroSaludDTO` generada para la búsqueda sin exponer datos de pacientes (`RNF-01`). |

### Diccionario de clases, entidades, enumeraciones y DTOs

| Clase / tipo | Responsabilidad en el escenario | Atributos y operaciones (`+` público / `-` privado) | Origen |
|---|---|---|---|
| **BuscadorCentros** (Control) | Valida los datos de entrada, coordina la consulta sobre `CentroSalud` y `Busqueda`, y devuelve `ResultadoValidacion` o `List<CentroSaludDTO>`. | `+ validarEntrada(Ubicacion ubicacion, EspecialidadMedica especialidad): ResultadoValidacion`<br>`+ buscar(Ubicacion ubicacion, EspecialidadMedica especialidad): List<CentroSaludDTO>` | `U4-E01` Clases / `RF-01`, `RF-02` |
| **Busqueda** (Entidad) | Registra el evento de búsqueda del paciente y agrupa los resultados públicos devueltos. | `- id: String`, `- fechaHora: DateTime`<br>`+ getResultados(): List<CentroSaludDTO>` | Dominio y Clases / `RF-01`, `RF-02` |
| **Ubicacion** (Entidad) | Modela la ubicación ingresada por el usuario o la del centro de salud y valida sus datos geográficos. | `- latitud: Double`, `- longitud: Double`, `- direccionTexto: String`<br>`+ esValida(): Boolean` | Dominio y Clases / `RF-01` |
| **EspecialidadMedica** (Entidad) | Representa la especialidad médica solicitada como criterio obligatorio y ofrecida por cada centro. | `- codigo: String`, `- nombre: String`, `- descripcion: String` | Dominio / `RF-01`, `RF-02` |
| **CentroSalud** (Entidad) | Modela cada hospital o clínica evaluada y expone su saturación, tiempo de espera y disponibilidad. | `- id: String`, `- nombre: String`, `- tieneDisponibilidad: Boolean`, `- tiempoEsperaEstimado: Integer`, `- tiempoTrasladoEstimado: Integer`, `- ultimaActualizacion: DateTime`<br>`+ hayDisponibilidad(): Boolean`, `+ obtenerSaturacion(): NivelSaturacion` | Dominio y Clases / `RF-02`–`RF-04`, `RG-02` |
| **NivelSaturacion** (Enum) | Clasifica de manera controlada el grado de ocupación del centro (`BAJO`, `MEDIO`, `ALTO`). | Valores: `BAJO`, `MEDIO`, `ALTO` | Dominio / `RF-03` |
| **CentroSaludDTO** (DTO) | Transporta únicamente datos públicos del centro para la lista de resultados (`RNF-01 / RG-03`). | `- id: String`, `- nombre: String`, `- direccion: String`, `- nivelSaturacion: NivelSaturacion`, `- tiempoEsperaEstimado: Integer`, `- tiempoTrasladoEstimado: Integer`, `- tieneDisponibilidad: Boolean` | Clases / `RNF-01`, `RG-03` |
| **ResultadoValidacion** (DTO) | Transporta el resultado booleano de la validación y el mensaje específico de qué dato falta. | `- valido: Boolean`, `- mensajeError: String` | Clases / `RF-01`, `CA-RF-01b` |

*Nota.* En `U4-E01_Clases.md` (`u4-integracion`), `CentroSalud` incluye además `+ actualizarOcupacion(NivelSaturacion nivel, Boolean disponible, Integer esperaEstimada): void`, correspondiente al proceso de actualización del personal (`RG-02`) y no invocada en este flujo de búsqueda del paciente.

---

## E. Decisión individual, correcciones y acreditación de revisión / PR

- **Decisiones individuales aplicadas:** (1) modelar `RF-02` como salida observable de `RF-01` según `CA-RF-01a`; (2) centralizar la validación de entrada en `BuscadorCentros.validarEntrada()` apoyado en `Ubicacion.esValida()`; (3) excluir `RF-05` (`CalculadorTraslado`, prioridad `P2`) por estar fuera del alcance individual; (4) explicitar las clases colaboradoras del diccionario (`BuscadorCentros`, `Ubicacion`, `CentroSalud`, `Busqueda`) en el diagrama de secuencia manteniendo estricta coincidencia con `U4-E01_Clases.md`; (5) emitir mensajes de error específicos mediante `ResultadoValidacion` (`CA-RF-01b`).
- **Correcciones realizadas y estado verificable de PRs:**
  - En [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7) (integrado en `main` el 01/12/2026 sin «Approve» formal), `@Emmanuel604` comentó el 01/12/2026 (`2026-12-02T00:02:47Z` y `04:13:07Z`): «Muy bien, acabo de aceptar el PR, sin embargo, hay que corregir los diagramas, que aun siguen sin mostrarlos en el repositorio.» En [PR #8](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8) (`149f52c`, `b59d91c`; integrado el 02/12/2026 sin «Approve» formal), `@Emmanuel604` registró el 02/12/2026 (`2026-12-02T14:08:26Z`): «Acabo de recibir tus actualizaciones».
  - La observación de visualización de diagramas de PR #7 fue atendida desde la cuenta `@rocketquee` (`jonnatanm20@gmail.com`) en [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9) (`9048559`, `7b25203`) y [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) (`ec408e1`, `56ab829`, `7acd5e0`), junto con [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6) — todos **integrados en `main` sin «Approve» formal mediante GitHub Reviews**.
  - En esta actualización sobre `u4-jonnatan-martinez` se incorporaron las clases del diccionario en el diagrama de secuencia, la explicación de colaboración entre clases, la tabla completa de operaciones, la portada institucional y el PDF en tamaño Carta, listo para abrir un nuevo Pull Request hacia `main` para su revisión.
- **Tablero Trello:** [Tablero de Trello del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil).
