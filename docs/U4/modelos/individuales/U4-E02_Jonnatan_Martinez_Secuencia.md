# U4-E02 · Diagrama de Secuencia Individual — Búsqueda y Validación de Centros (`RF-01` / `RF-02`)

- **Proyecto:** XALTIL (Equipo Webtons)
- **Institución:** Instituto Tecnológico de San Pedro Coahuila · Ingeniería en Sistemas Computacionales
- **Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007) · Unidad 4: Modelo de análisis
- **Estudiante:** Jonnatan Martínez Aquino · **Rol U4:** Análisis
- **Docente:** Ruth Aivi Chávez Rodríguez
- **Fecha original:** 29/11/2026 · **Actualización de cierre:** 12/12/2026
- **Tarjeta Trello:** `[ACT-64][U4-E02]` — [Tablero de Trello del proyecto](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)
- **Documento PDF asociado:** [U4-E02_Jonnatan_Martinez_Escenario.pdf](../../U4-E02_Jonnatan_Martinez_Escenario.pdf)

---

## A. Requisito de U3, actor y objetivo

| Elemento | Especificación trazable |
|---|---|
| **Requisito principal (U3-E02 / U3-E01)** | **RF-01** (`P1`, fuente `F-01 / N-02`): «El sistema debe permitir al usuario ingresar una ubicación y una especialidad médica para buscar centros de salud, y avisar con texto cuando falte alguno de los dos datos.» |
| **Requisito de salida del flujo (U3-E02 / U3-E01)** | **RF-02** (`P1`, fuente `F-01 / N-02`): «El sistema debe mostrar una lista de centros de salud que coincidan con la búsqueda (al menos tres cuando existan) e informar si hay menos resultados.» |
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
| 1 | `Paciente / Familiar` | Ingresa ubicación y especialidad médica y presiona «Buscar centros». | Datos capturados en interfaz. | `buscarCentros(ubicacion, especialidad)` |
| 2 | `Sistema XALTIL` | Valida que ubicación y especialidad estén completas y sean válidas. | Validación exitosa (`CA-RF-01a`). | `validarEntrada(ubicacion, especialidad)` |
| 3 | `Sistema XALTIL` | Consulta los centros coincidentes con ubicación y especialidad. | Lista con 3 o más centros (`CA-RF-02a`). | `consultarCentros(ubicacion, especialidad)` |
| 4 | `Sistema XALTIL` | Presenta lista con nombre, ubicación, saturación, espera estimada y disponibilidad (sin datos personales, `RNF-01`). | Estado 02 del boceto U3 visible para elegir centro. | `mostrarListaCentros(resultados)` |

### Alternativa 1 (error) — Validación fallida por dato faltante o inválido (`CA-RF-01b`)

| Paso | Participante | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1 | `Paciente / Familiar` | Omite ubicación, especialidad o ambos datos y presiona «Buscar centros». | Solicitud recibida con datos incompletos. | `buscarCentros(ubicacion, especialidad)` |
| 2 | `Sistema XALTIL` | Ejecuta validación y detecta qué dato falta o es inválido. | Validación fallida (`CA-RF-01b`). | `validarEntrada(ubicacion, especialidad)` |
| 3 | `Sistema XALTIL` | Cancela la búsqueda y muestra un texto específico indicando qué dato falta. | Aviso en pantalla («Debe ingresar una ubicación» / «Debe seleccionar una especialidad» / ambos). | `mostrarAvisoDatoFaltante(mensajeError)` |
| 4 | `Paciente / Familiar` | Corrige el dato faltante y puede reiniciar desde el paso 1. | Permanece en el Estado 01 (Inicio). | Reintento del actor |

### Alternativa 2 — Coincidencia de menos de tres centros (`CA-RF-02b`)

| Paso | Participante | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1–3 | `Paciente / Familiar` / `Sistema XALTIL` | Ejecuta ingreso, validación exitosa y consulta coincidente (pasos 1 a 3 del flujo principal). | Coinciden menos de 3 centros. | Mensajes 1, 2 y 4 |
| 4 | `Sistema XALTIL` | Muestra los centros existentes junto con un texto informativo de pocos resultados (`CA-RF-02b`). | Lista visible con los centros encontrados y aviso informativo en Estado 02. | `mostrarListaConAvisoPocosResultados(resultados, aviso)` |

---

## C. Diagrama de secuencia (UML)

Se emplea `autonumber` y dos bloques `alt` / `else` anidados para ramas mutuamente excluyentes (`CA-RF-01b` frente a `CA-RF-01a`, y `CA-RF-02a` frente a `CA-RF-02b`). No se incluyen `loop` ni `opt` porque en este escenario individual no existe iteración de cálculo de traslado (`RF-05`, prioridad `P2`, fuera de alcance).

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

![Diagrama de secuencia U4-E02](../img/U4-E02_Jonnatan_Martinez_Secuencia.png)

- **Enlace al archivo fuente editable (GitHub):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Jonnatan_Martinez_Secuencia.md>
- **Enlace a la imagen exportada (GitHub):** <https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/img/U4-E02_Jonnatan_Martinez_Secuencia.png>

---

## D. Diccionario de clases y responsabilidades

### Correspondencia mensaje–operación

| # | Mensaje en el diagrama | Tipo de mensaje | Clase / operación en el diccionario | Trazabilidad |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Llamada del actor al sistema | `BuscadorCentros.buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | `RF-01`, `RF-02` |
| 2 | `validarEntrada(ubicacion, especialidad)` | Auto-llamada de validación | `BuscadorCentros.validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` (apoyada en `Ubicacion.esValida()`) | `RF-01`, `CA-RF-01a/b` |
| 3 | `mostrarAvisoDatoFaltante(mensajeError)` | Respuesta de error al actor | Retorno de `ResultadoValidacion` (`valido = false`, `mensajeError`) hacia interfaz | `CA-RF-01b` |
| 4 | `consultarCentros(ubicacion, especialidad)` | Auto-llamada de consulta | Consulta sobre `CentroSalud` (`obtenerSaturacion()`, `hayDisponibilidad()`) registrada en `Busqueda.getResultados(): List<CentroSaludDTO>` | `RF-02`, `RF-03`, `RF-04`, `RNF-01` |
| 5 | `mostrarListaCentros(resultados)` | Respuesta principal al actor | Retorno de `List<CentroSaludDTO>` (3 o más centros, sin datos personales) | `CA-RF-02a`, `RNF-01` |
| 6 | `mostrarListaConAvisoPocosResultados(resultados, aviso)` | Respuesta alternativa al actor | Retorno de `List<CentroSaludDTO>` (menos de 3 centros) más aviso textual | `CA-RF-02b`, `RNF-01` |

### Diccionario de clases y conceptos del escenario

| Clase / tipo | Responsabilidad en el escenario | Atributos y operaciones (`+` público / `-` privado) | Origen |
|---|---|---|---|
| **BuscadorCentros** (Control) | Valida los datos de entrada, coordina la consulta de centros por ubicación y especialidad y devuelve `ResultadoValidacion` o `List<CentroSaludDTO>`. | `+ validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion`<br>`+ buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | `U4-E01` Clases / `RF-01`, `RF-02` |
| **Busqueda** (Entidad) | Registra el evento de búsqueda del paciente y conserva los centros resultantes. | `- id: String`, `- fechaHora: DateTime`<br>`+ getResultados(): List<CentroSaludDTO>` | Dominio y Clases / `RF-01`, `RF-02` |
| **Ubicacion** (Entidad) | Representa la ubicación ingresada por el usuario o la del centro de salud y verifica su validez geográfica. | `- latitud: Double`, `- longitud: Double`, `- direccionTexto: String`<br>`+ esValida(): Boolean` | Dominio y Clases / `RF-01` |
| **EspecialidadMedica** (Entidad) | Representa la especialidad médica solicitada en el filtro y ofrecida por cada centro. | `- codigo: String`, `- nombre: String`, `- descripcion: String` | Dominio / `RF-01`, `RF-02` |
| **CentroSalud** (Entidad) | Modela cada centro evaluado y expone su saturación, tiempo de espera estimado y disponibilidad (actualizados según `RG-02`). | `- id: String`, `- nombre: String`, `- tieneDisponibilidad: Boolean`, `- tiempoEsperaEstimado: Integer`, `- ultimaActualizacion: DateTime`<br>`+ hayDisponibilidad(): Boolean`, `+ obtenerSaturacion(): NivelSaturacion` | Dominio y Clases / `RF-02`–`RF-04`, `RG-02` |
| **NivelSaturacion** (Enum) | Clasifica de manera controlada la saturación del centro (`BAJO`, `MEDIO`, `ALTO`). | Valores: `BAJO`, `MEDIO`, `ALTO` | Dominio / `RF-03` |
| **CentroSaludDTO** (DTO) | Transporta únicamente los datos públicos del centro para la lista de resultados, sin datos personales de pacientes (`RNF-01 / RG-03`). | `- id: String`, `- nombre: String`, `- direccion: String`, `- nivelSaturacion: NivelSaturacion`, `- tiempoEsperaEstimado: Integer?`, `- tieneDisponibilidad: Boolean` | Clases / `RNF-01`, `RG-03` |
| **ResultadoValidacion** (DTO) | Transporta el resultado booleano de la validación y el mensaje específico que indica qué dato falta. | `- valido: Boolean`, `- mensajeError: String?` | Clases / `RF-01`, `CA-RF-01b` |

---

## E. Decisión individual, correcciones y enlace al PR

- **Decisiones individuales aplicadas:** (1) modelar `RF-02` como salida observable de `RF-01` según `CA-RF-01a`; (2) centralizar la validación de entrada en el sistema y no solo en la interfaz; (3) excluir `RF-05` (`CalculadorTraslado`, prioridad `P2`) por estar fuera del alcance individual; (4) conservar el participante genérico `Sistema XALTIL` en el diagrama de secuencia de análisis trazando sus mensajes hacia `BuscadorCentros` y `Busqueda` en el diccionario de clases; (5) exigir mensajes de error específicos que indiquen qué dato falta (`CA-RF-01b`).
- **Correcciones realizadas:** retiro de `RF-05` y participantes técnicos prematuros respecto a la primera versión; reescritura del diagrama UML con bloques `alt`/`else` limpios sin `rect rgb` (atendiendo la revisión de `@Emmanuel604` en PR #7); exportación de imagen PNG con enlace relativo corregido (`../img/...`); alineación 1 a 1 entre los 6 mensajes del diagrama y las operaciones del diccionario de clases (`BuscadorCentros`, `Busqueda`, `CentroSalud`, `Ubicacion`, DTOs); corrección del texto «menos de 3» en lugar del símbolo «menor que 3» para evitar conversión a emoji; y adición de portada y enlaces verificables.
- **Enlaces verificables en GitHub:**
  - Pull Request principal del escenario `U4-E02` (con revisión de `@Emmanuel604`): <https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/8>
  - Pull Requests relacionados de la Unidad 4: [PR #6](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/6), [PR #7](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/7), [PR #9](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/9), [PR #10](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/10) y [PR #15](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/15).
  - Tarjeta en Trello (`[ACT-64][U4-E02]`): [Tablero del proyecto XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil).
