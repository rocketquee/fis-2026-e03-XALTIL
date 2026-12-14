# U4-E02: Diagrama de Secuencia Individual — Consulta de Tiempo de Espera Estimado (RF-04)

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-12-02  
**Alumno:** García Villegas Jorge Ignacio (Coordinación)  
**Rol U4:** Coordinación  
**Rama:** `u4-jorge-garcia`  

---

## 1. Referencias de origen

| Elemento | Referencia |
|---|---|
| **RF principal (U3)** | **RF-04:** Mostrar el tiempo estimado de espera de cada centro cuando exista información para calcularlo, e indicar «No disponible» cuando no exista. |
| **Capacidad** | CAP-02: Consulta de información. |
| **Proceso TO-BE (U2)** | Paciente/familiar → Sistema XALTIL (consulta de información de centros). |
| **Boceto U3** | Estado 02 (Acción: lista de centros con información). |
| **Criterios de aceptación** | CA-RF-04a (éxito), CA-RF-04b (información no disponible). |
| **Necesidad** | N-03: Los pacientes necesitan conocer el tiempo estimado de espera (F-01). |

> **Justificación:** RF-04 permite que los pacientes conozcan cuánto tiempo podrían esperar antes de recibir atención médica. Este requisito complementa la información de saturación de RF-03 y ayuda al usuario a comparar los centros de salud disponibles.

---

## 2. Descripción del escenario (estructura completa)

| Campo | Descripción |
|---|---|
| **Nombre** | Consulta del tiempo estimado de espera de los centros de salud. |
| **Objetivo** | Permitir que el paciente consulte el tiempo aproximado que deberá esperar para recibir atención en cada centro de salud. |
| **Actor principal** | Paciente / Familiar. |
| **Precondición** | El usuario realizó una búsqueda de centros de salud y el sistema cuenta con información de los centros encontrados. |
| **Disparador** | El usuario consulta la lista de centros de salud y el sistema muestra la información disponible de cada uno. |

### Flujo principal (éxito — CA-RF-04a)

| Paso | Actor/Sistema | Acción | Respuesta observable |
|---|---|---|---|
| 1 | Paciente | Realiza una búsqueda de centros de salud. | Se muestran los centros encontrados. |
| 2 | Sistema | Consulta la información de espera de cada centro. | Recupera los datos disponibles. |
| 3 | Sistema | Verifica si existe información suficiente para estimar el tiempo de espera. | Identifica los centros con información disponible. |
| 4 | Sistema | Obtiene el tiempo estimado de espera de cada centro. | Se obtiene un tiempo aproximado en minutos u horas. |
| 5 | Sistema | Muestra el tiempo estimado junto con la información del centro. | El paciente visualiza el tiempo de espera estimado. |

### Alternativa 1 — Información no disponible (CA-RF-04b)

| Paso | Actor/Sistema | Acción | Respuesta observable |
|---|---|---|---|
| 1 | Sistema | Consulta la información de espera de un centro. | No encuentra información suficiente para realizar la estimación. |
| 2 | Sistema | Identifica que el tiempo de espera no puede calcularse. | El dato se establece como no disponible. |
| 3 | Sistema | Muestra la información del centro sin un tiempo estimado. | Aparece el texto «No disponible». |
| 4 | Paciente | Consulta los resultados de los centros. | Puede comparar los demás datos disponibles del centro. |

---

## 3. Diagrama de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant Sistema as Sistema XALTIL
    participant CentroSalud as CentroSaludRepository
    participant CalculadorEspera as CalculadorEspera

    Paciente->>Sistema: consultarCentros()
    Sistema->>CentroSalud: obtenerCentros()
    CentroSalud-->>Sistema: List<CentroSalud>

    loop cada centro encontrado
        Sistema->>CentroSalud: consultarDatosEspera(centro.id)
        CentroSalud-->>Sistema: datosEspera

        alt CA-RF-04a informacion suficiente disponible
            Sistema->>CalculadorEspera: estimarTiempo(datosEspera)
            CalculadorEspera-->>Sistema: tiempoEstimado
            Sistema->>Sistema: asignarTiempoEstimado(tiempoEstimado)
        else CA-RF-04b informacion insuficiente
            Sistema->>Sistema: asignarTiempoEstimado("No disponible")
        end
    end

    Sistema-->>Paciente: mostrarCentrosConTiempoDeEspera()
```

---

## 4. Tabla de mensajes ↔ Operaciones (Clases del dominio)

| # | Mensaje | De → A | Operación esperada en Clases | Concepto de dominio | RF / CA |
|---|---|---|---|---|---|
| 1 | `consultarCentros()` | Paciente → Sistema XALTIL | `Sistema.consultarCentros(): List<CentroSaludDTO>` | CentroSalud | RF-02 |
| 2 | `obtenerCentros()` | Sistema → CentroSalud | `CentroSaludRepository.obtenerCentros()` | CentroSalud | RF-02 |
| 3 | `consultarDatosEspera(id)` | Sistema → CentroSalud | `CentroSaludRepository.consultarDatosEspera(id)` | TiempoEspera | RF-04 |
| 4 | `estimarTiempoEspera(datos)` | Sistema → Calculador de Espera | `CalculadorEspera.estimarTiempo(datos): Tiempo` | TiempoEspera | RF-04, CA-RF-04a |
| 5 | `asignarTiempoEstimado(tiempo)` | Sistema → Sistema | `CentroSaludDTO.setTiempoEsperaEstimado(tiempo)` | TiempoEspera | RF-04 |
| 6 | `mostrarCentrosConTiempoDeEspera()` | Sistema → Paciente | `Sistema.mostrarResultados()` | CentroSalud | RF-04 |
| 7 | `mostrarMensaje("No disponible")` | Sistema → Paciente | `Sistema.mostrarTiempoNoDisponible()` | TiempoEspera | RF-04, CA-RF-04b |

> **Nota:** Los nombres de clases y operaciones son una propuesta para el modelo de análisis. Deben verificarse con el diagrama de clases del equipo para mantener la coherencia entre los modelos.

---

## 5. Diccionario de datos del escenario

| Elemento | Tipo | Descripción | Reglas / Validaciones | Origen |
|---|---|---|---|---|
| **idCentro** | Identificador | Identificador único del centro de salud. | Debe corresponder a un centro registrado. | Dominio |
| **datosEspera** | Datos de entrada | Información disponible para estimar el tiempo de espera. | Debe existir información suficiente para realizar el cálculo. | RF-04 |
| **tiempoEsperaEstimado** | Tiempo | Tiempo aproximado que deberá esperar el paciente para recibir atención. | Se muestra cuando existe información suficiente. | RF-04 |
| **estadoInformacion** | Boolean | Indica si existen datos suficientes para calcular la espera. | Verdadero: información disponible. Falso: información insuficiente. | RF-04 |
| **mensajeNoDisponible** | String | Mensaje que informa que no existe una estimación disponible. | Debe mostrar exactamente «No disponible». | CA-RF-04b |
| **CentroSaludDTO** | DTO | Objeto que contiene la información del centro y su tiempo estimado de espera. | No debe incluir datos personales de pacientes (RNF-01). | RF-02, RF-04 |

---

## 6. Decisiones individuales

| Decisión | Justificación | Estado |
|---|---|---|
| **RF-04 como requisito principal** | El tiempo de espera es una información necesaria para que los pacientes puedan comparar centros antes de desplazarse. | Aplicada |
| **Separar la consulta de datos de la estimación** | Permite identificar si existe información suficiente antes de mostrar un tiempo estimado. | Aplicada |
| **Incluir una alternativa para datos no disponibles** | CA-RF-04b establece que el sistema debe mostrar «No disponible» cuando no exista información para calcular la espera. | Aplicada |
| **Mostrar el tiempo junto con cada centro** | Facilita la comparación entre diferentes centros de salud desde una misma pantalla. | Aplicada |
| **Evitar mostrar información personal** | Se mantiene la condición de privacidad establecida por RNF-01 y RG-03. | Aplicada |

---

## 7. Enlace al original

**Enlace al original:** (https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/u4-Jorge-Garcia/docs/U4/modelos/individuales/U4-E02_Garcia_Jorge_Secuencia.md)

---

## 8. Pendientes de validar

- [ ] **Coherencia con Clases (U4-E01):** Verificar que las operaciones propuestas existan en el diagrama de clases.
- [ ] **Origen de los datos:** Definir quién proporciona la información necesaria para estimar los tiempos de espera.
- [ ] **Método de estimación:** Determinar cómo se calculará el tiempo de espera de cada centro.
- [ ] **Unidad de tiempo:** Definir si los tiempos se mostrarán en minutos u horas.
- [ ] **Actualización de información:** Determinar cada cuánto tiempo se actualizarán los datos de espera.
- [ ] **Datos insuficientes:** Confirmar que el sistema muestre «No disponible» cuando no sea posible realizar una estimación.
- [ ] **Privacidad:** Comprobar que la información utilizada no exponga datos personales de los pacientes.
- [ ] **Validación con el boceto:** Confirmar que el Estado 02 muestre correctamente el tiempo estimado de espera de cada centro.

## 9. Uso de IA
Utilice herramienta de inteligencia artificial Gemini como apoyo para la organizacion y redaccion del documento. ajusté las sugerencias conforme a los requisitos y criterios del proyecto XALTIL antes de incorporarlas al archivo final.                                                                                                                           
