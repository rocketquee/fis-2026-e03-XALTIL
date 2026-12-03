# U4-E02. Escenario individual de secuencia: tiempo estimado de traslado

## 1. Identificación

**Nombre:** Emmanuel Obregón Estrada.  
**Equipo:** Webtons.  
**Proyecto:** XALTIL, plataforma web de consulta de disponibilidad hospitalaria.  
**Rol en U4:** Calidad y Documentación.  
**Evidencia:** U4-E02, individual.  
**Requisito analizado:** RF-05, prioridad P2, estado por validar.  
**Fecha:** 1 de diciembre de 2026.

## 2. Referencias y alcance

RF-05 establece: «El sistema debe mostrar el tiempo estimado de traslado desde la ubicación ingresada hasta cada centro de los resultados». Se relaciona con N-04 y la capacidad CAP-02, consulta de información.

El criterio CA-RF-05a indica que, si la ubicación es válida y existen resultados, cada centro muestra su tiempo estimado de traslado. El criterio CA-RF-05b indica que, si la ubicación no es reconocida, no se muestran traslados y aparece un texto que pide corregirla.

El escenario parte de una búsqueda por ubicación y especialidad. La búsqueda y la lista general pertenecen a RF-01/RF-02; aquí se analizan la estimación de traslado para cada centro y la alternativa de ubicación no reconocida. La decisión de incluir RF-05 en el MVP sigue pendiente porque el requisito tiene prioridad P2.

**Vínculo con el proceso TO-BE del equipo:** este escenario se acota al tramo en que el sistema consulta opciones de centros y calcula/muestra los tiempos de traslado dentro del proceso «Consultar disponibilidad y solicitar turno». En el diagrama TO-BE compartido, el auxiliar administrativo ingresa la ubicación y la especialidad y el sistema calcula y muestra saturación, espera y traslado. RF-05 precisa que el tiempo debe mostrarse para cada centro. La condición de éxito y la alternativa se toman de CA-RF-05a y CA-RF-05b. Queda por confirmar si el actor del diagrama TO-BE (auxiliar administrativo) representa al mismo usuario del RF o si el flujo de cara al paciente debe tener otro actor.

## 3. Escenario

**Nombre:** Mostrar tiempo estimado de traslado para los centros encontrados.  
**Objetivo:** El paciente o familiar consulta el tiempo estimado de traslado desde la ubicación ingresada hasta cada centro para comparar las opciones.  
**Actor principal:** Paciente o familiar.  
**Precondición:** El paciente ingresó ubicación y especialidad; el sistema recibió resultados de centros para esa búsqueda.  
**Disparador:** El paciente realiza la búsqueda y consulta la lista de centros.  
**Resultado esperado:** Cada centro de la lista muestra un tiempo estimado de traslado. La unidad y el medio de transporte deben definirse por el equipo.

## 4. Flujo principal y alternativa

### Flujo principal: ubicación reconocida y resultados disponibles

1. El paciente ingresa una ubicación y una especialidad y solicita la búsqueda. La búsqueda es contexto de RF-01/RF-02.
2. El sistema valida la entrada y reconoce la ubicación.
3. El sistema obtiene los centros que corresponden a la búsqueda.
4. Para cada centro, el sistema obtiene su ubicación y estima el traslado desde la ubicación ingresada.
5. El sistema presenta la lista y muestra el tiempo estimado de traslado en cada centro.

**Respuesta observable:** cada centro mostrado incluye su tiempo estimado de traslado, conforme a CA-RF-05a.

### Alternativa: ubicación no reconocida

1. El paciente realiza la búsqueda con una ubicación que el sistema no reconoce.
2. El sistema no muestra tiempos de traslado.
3. El sistema muestra un texto que pide corregir la ubicación, conforme a CA-RF-05b.

**Respuesta observable:** aviso para corregir la ubicación y ausencia de tiempos de traslado.

## 5. Diagrama de secuencia

La búsqueda de centros se incluye solo como contexto. El `loop` representa el cálculo para cada centro devuelto; el `alt` muestra los dos resultados definidos en CA-RF-05a y CA-RF-05b.

```mermaid
sequenceDiagram
    actor Paciente
    participant Buscador as BuscadorCentros
    participant Centro as CentroSalud
    participant Calculador as CalculadorTraslado

    Paciente->>Buscador: buscar(ubicacion, especialidad)
    Buscador->>Buscador: validarEntrada(ubicacion, especialidad)
    alt CA-RF-05a ubicacion reconocida
        loop cada centro del resultado
            Buscador->>Centro: getUbicacion()
            Centro-->>Buscador: ubicacionDestino
            Buscador->>Calculador: estimarTraslado(origen, destino)
            Calculador-->>Buscador: tiempoEstimado
        end
        Buscador-->>Paciente: lista con tiempo de traslado por centro
    else CA-RF-05b ubicacion no reconocida
        Buscador-->>Paciente: pedir correccion y no mostrar traslados
    end
```

## 6. Diccionario del escenario

| Elemento | Tipo o clase | Uso en este escenario | Regla o pendiente |
|---|---|---|---|
| `ubicacionIngresada` | `Ubicacion` | Origen de la estimación; pertenece a la búsqueda. | La ubicación debe ser reconocida para mostrar traslados (CA-RF-05a/b). Confirmar si se conserva en `Busqueda`. |
| `CentroSalud.ubicacion` | `Ubicacion` | Destino de la estimación para cada centro. | El modelo de dominio la asocia al centro. |
| `estimarTraslado(origen, destino)` | Operación propuesta de `CalculadorTraslado` | Calcula el tiempo estimado entre las dos ubicaciones. | La propuesta de Desarrollo retorna `Integer`; confirmar unidad y qué hacer si no se puede calcular. |
| `tiempoTrasladoEstimado` | Atributo propuesto de `CentroSaludDTO` | Valor mostrado junto a cada centro. | La propuesta de clases lo define como `Integer?`; el uso de valor nulo y el texto «No disponible» no están establecidos para RF-05. |
| `ListaCentrosResultado.centros` | `List<CentroSaludDTO>` | Contiene los centros que se muestran y sus datos. | El borrador de clases contempla la lista de resultados. |
| `validarEntrada(ubicacion, especialidad)` | Operación de `BuscadorCentros` | Revisa la entrada de búsqueda antes de preparar los resultados. | La propuesta de clases la relaciona con CA-RF-01; falta precisar si también verifica que la ubicación sea reconocida para CA-RF-05b. |

## 7. Decisiones y revisión preliminar

**RF-05 como alcance individual:** lo seleccioné porque está asignado a mi evidencia y autoría en U3. RF-01/RF-02 se mantienen como contexto para no duplicar el escenario individual de búsqueda.

**Cálculo repetido por centro:** representé la estimación dentro de un `loop`, ya que RF-05 pide mostrar el dato para cada centro de los resultados.

**Alternativa basada en el criterio escrito:** CA-RF-05b se refiere a una ubicación que no es reconocida. No la cambié por un error de ruta o de servicio de mapas; esos casos no están definidos en el criterio y quedan por validar.

**Revisión preliminar realizada:** comparé RF-05 y CA-RF-05a/b con el dominio del equipo (`Busqueda`, `Ubicacion`, `CentroSalud`) y con la propuesta de Desarrollo (`BuscadorCentros`, `CalculadorTraslado`, `CentroSaludDTO`). El diagrama de clases completo aún no está integrado; las operaciones se presentan como propuestas, no como decisiones aprobadas.

**Pendientes:** decidir si RF-05 entra en el MVP (Coordinación); confirmar unidad del tiempo y medio de transporte; acordar qué mostrar si la ubicación es reconocida pero no puede calcularse una ruta; precisar la validación de ubicación en clases; y confirmar la diferencia de actor entre el RF (usuario/paciente) y el TO-BE compartido (auxiliar administrativo).

**Enlace al aporte o PR de GitHub:** https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/11

## Fuentes

- U3-E02 de Emmanuel Obregón Estrada, “Obtención y redacción de requisites”, RF-05 y aceptación. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/docs/u3-emmanuel-obregon/docs/U3/U3_E02_EmmanuelObregon_Obtenci%C3%B3nyRedacci%C3%B3n.pdf 
- U3-E01, “Especificación de requisitos — XALTIL”, RF-05, CA-RF-05a/b, N-04 y CAP-02. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U3/U3-E01_XALTIL_Requisitos.md 
- U4-E01, modelo de dominio de XALTIL, conceptos Busqueda, Ubicacion y CentroSalud. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/u4-emmanuel-obregon/docs/U4/modelos/U4-E01_Dominio.md
- Borrador de Desarrollo de U4-E01, operaciones propuestas para BuscadorCentros, CalculadorTraslado y CentroSaludDTO. https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf 
- Instrucciones de U4-E02, escenario individual, secuencia, diccionario y decisión/revisión.

## Uso de IA 

Utilicé ChatGPT como apoyo para investigar el tema, organizar mis ideas y mejorar la redacción del trabajo. También me ayudó a detectar errores de ortografía y claridad. Revisé y adapté las sugerencias antes de incorporarlas al documento.
