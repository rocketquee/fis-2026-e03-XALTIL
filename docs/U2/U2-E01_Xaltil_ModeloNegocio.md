# U2-E01: Inicio del modelado del negocio - Proyecto XALTIL

## Identificación

**Equipo:** Webtons  
**Proyecto:** XALTIL  
**Fecha:** 07/10/2026  
**Fecha de revisión de calidad:** 05/11/2026  
**Fecha de actualización:** 12/12/2026  
**Responsable de Documentación (U2):** García Villegas Jorge Ignacio  
**Tarjeta de Trello:** `[ACT-12][U2-E01] Modelar el negocio del proyecto`

| Integrante | Rol en Unidad 2 |
| :--- | :--- |
| García Villegas Jorge Ignacio | Calidad y Documentación |
| Martínez Aquino Jonnatan | Análisis |
| Obregón Estrada Emmanuel | Coordinación |
| Ortiz Saucedo Jesús Adán | Desarrollo |

---

## Tabla de Contenido
1. [Identificación](#identificación)
2. [A. Acuerdo](#a-acuerdo)
   - [1. Delimitación del proceso](#1-delimitación-del-proceso)
   - [2. Stakeholders](#2-stakeholders)
3. [B. Propuesta de valor](#b-propuesta-de-valor)
   - [3. Propuesta de valor](#3-propuesta-de-valor)
   - [4. Fuentes consultadas y suposiciones por comprobar](#4-fuentes-consultadas-y-suposiciones-por-comprobar)
4. [C. Proceso actual y mejora](#c-proceso-actual-y-mejora)
   - [5. Proceso Actual (AS-IS)](#5-proceso-actual-as-is)
   - [6. Mejora Propuesta (TO-BE)](#6-mejora-propuesta-to-be)
   - [7. Preguntas para responder sin leer](#7-preguntas-para-responder-sin-leer)
5. [D. Verificación del avance (Parte D)](#d-verificación-del-avance-parte-d)
   - [8. Verificación del avance](#8-verificación-del-avance)

---

## A. Acuerdo

### 1. Delimitación del proceso

| Elemento | Respuesta del equipo |
| :--- | :--- |
| **Área u organización** | Centros de salud (hospitales y clínicas) y las personas que buscan atención médica. |
| **Proceso principal** | Consultar la saturación y disponibilidad de los centros de salud y asegurar un turno o agendar una cita. |
| **Inicio** | El paciente o familiar requiere atención médica y busca conocer la disponibilidad de un centro de salud (hoy por internet, conocidos, teléfono o traslado presencial; en la propuesta, ingresando ubicación y especialidad en XALTIL). |
| **Entrada** | Ubicación o zona del paciente, especialidad médica requerida, y registro o estimación actualizada de ocupación, cupos disponibles y tiempo estimado de espera reportado por cada centro de salud. |
| **Salida** | Lista comparativa con nivel de saturación estimado, tiempo estimado de espera y tiempo estimado de traslado; en caso de disponibilidad, confirmación del turno o cita, o selección de un centro alternativo. |
| **Final** | El usuario recibe la confirmación de su turno o cita (o la asignación en mostrador en el proceso actual), o decide acudir a otro centro porque no hay disponibilidad. |
| **Usuario directo** | Pacientes y familiares que necesitan atención médica oportuna. |
| **Otros stakeholders** | Personal administrativo y de recepción de los centros de salud, directivos y administradores de hospitales, equipo que mantiene la plataforma e instituciones y normas de protección de datos. |
| **Problema concreto** | El paciente no cuenta con información unificada y actualizada sobre ocupación, disponibilidad y tiempo de espera antes de desplazarse; por ello acude al centro de salud sin certeza de que lo atiendan y puede realizar desplazamientos innecesarios. La mejora busca reducir esa incertidumbre y los traslados a centros sin disponibilidad. |
| **Valor esperado** | Que el usuario decida a qué centro ir antes de salir, con menos desplazamientos innecesarios y menos tiempo perdido. |
| **Indicador** | **Indicador 1:** Diferencia entre el tiempo estimado de espera publicado en la plataforma y el tiempo de espera real registrado en el centro (**Unidad:** minutos; **Cómo se obtiene:** registro de hora de llegada frente a hora de atención en un piloto; **Situación actual y meta:** *Pendiente de medir*).<br>**Indicador 2:** Porcentaje de consultas que concluyen en un turno confirmado sin traslado previo a otro centro sin disponibilidad (**Unidad:** porcentaje `%`; **Cómo se obtiene:** conteo en bitácora del piloto sobre total de consultas; **Situación actual y meta:** *Pendiente de medir*). |

---

### 2. Stakeholders

| Stakeholder | Participación | Necesidad |
| :--- | :--- | :--- |
| **Paciente o familiar** | Consulta opciones y solicita turno o cita; en el proceso actual llama o acude al centro. | Saber si lo atenderán a tiempo antes de desplazarse. |
| **Personal administrativo y de recepción** | Verifica disponibilidad en mostrador (AS-IS) y actualiza ocupación estimada y valida cupos (TO-BE). | Que actualizar la información estimada y validar solicitudes no le represente una carga extra. |
| **Directivos y administradores de hospitales** | Autorizan compartir la información y toman decisiones sobre la demanda. | Distribuir mejor la demanda sin exponer información que no deba ser pública. |
| **Equipo que mantiene la plataforma** | Mantiene y corrige la solución XALTIL. | Detectar a tiempo datos desactualizados o fallas de integración. |
| **Instituciones y normas de protección de datos** | Establecen las reglas sobre qué información se puede manejar y publicar. | Que el sistema cumpla con la privacidad y la confidencialidad. |

---

## B. Propuesta de valor

### 3. Propuesta de valor

Para los pacientes y familiares que buscan atención médica, que actualmente enfrentan la falta de información centralizada y actualizada sobre la ocupación y los tiempos de espera de los centros de salud, nuestro sistema permitirá decidir a qué centro acudir antes de salir de casa mediante una plataforma web que muestra la saturación estimada, la disponibilidad, el tiempo estimado de espera y el tiempo estimado de traslado de cada centro.

La mejora se comprobará mediante la comparación entre el tiempo estimado de espera mostrado en la plataforma y el tiempo de espera real registrado en el centro de salud (en minutos), y mediante el porcentaje de consultas que concluyen en un turno confirmado sin necesidad de trasladarse a otro centro (situación actual y meta: *Pendiente de medir* en prueba piloto con un centro de salud).

**Lo que no prometemos:**
- Eliminar por completo las esperas en los centros de salud.
- Que la información sea exacta o en tiempo real en todo momento, porque se trata de estimaciones referenciales sujetas a que cada centro la comparta y la actualice.
- Reemplazar el registro o la atención médica que ya realiza cada institución.

---

### 4. Fuentes consultadas y suposiciones por comprobar

**Fuentes consultadas:**
- Documentación inicial del proyecto elaborada por el equipo Webtons en la Unidad 1 (`docs/U1/U1-E01_Xaltil_Propuesta.pdf`, `docs/U1/U1-E01_Xaltil_Acta.pdf` y `docs/U1/U1-E01_Xaltil_Metodología.pdf`).
- Revisión documental del proyecto en Unidades 2 y 3 (`U2-E01` y `U3-E01_XALTIL_Requisitos.md`).
- **Nota de transparencia:** A la fecha no se han realizado entrevistas formales con personal hospitalario ni mediciones de campo respaldadas en el repositorio; por ello, las consultas en campo, los supuestos operativos y las cifras de desempeño se registran como *Pendiente de comprobar* o *Pendiente de medir*.

**Suposiciones por comprobar e información pendiente:**

> **Nota:** Esto todavía no lo hemos comprobado ni respaldado en campo, por eso lo registramos explícitamente con la forma y el responsable de verificación.

| Suposición o información pendiente | Estado | Cómo se comprobará | Persona o fuente a consultar |
| :--- | :--- | :--- | :--- |
| Disposición de hospitales y clínicas para compartir sus datos de ocupación. | **Pendiente de comprobar** | Solicitud formal y entrevista breve estructurada sobre alcance del piloto y datos publicables. | Directivos o administradores de un centro de salud piloto. |
| Frecuencia real con la que el personal podrá actualizar estimaciones de ocupación y espera. | **Pendiente de comprobar** | Observación de flujo de mostrador y cuestionario breve sobre carga operativa por turno. | Personal de recepción y área administrativa del centro piloto. |
| Capacidad de integración con sistemas internos distintos (API, hoja de cálculo o carga manual). | **Pendiente de comprobar** | Relevamiento técnico de herramientas actuales usadas en recepción (registro en papel, hoja local o sistema interno). | Área de soporte o sistemas / administración del centro piloto. |
| Requisitos legales y de privacidad aplicables a los datos mostrados y de solicitud de turno. | **Pendiente de comprobar** | Revisión de aviso de privacidad y marco normativo aplicable a datos personales y de salud. | Área jurídica o administrativa del centro piloto y normativa vigente aplicable. |
| Porcentaje de centros de salud de la zona que registran ocupación en sistemas digitales actualmente. | **Pendiente de comprobar** | Encuesta corta o visita de diagnóstico a una muestra de centros de salud locales. | Encargados de recepción o administración de centros de salud de la zona. |

---

## C. Proceso actual y mejora

### 5. Proceso Actual (AS-IS)

En la situación actual no existe una herramienta unificada de consulta ni funciones de XALTIL; el paciente o familiar realiza la búsqueda de forma manual y la confirmación de disponibilidad ocurre hasta llegar al mostrador del centro de salud:

| Paso | Responsable en el proceso actual | Actividad y herramientas/datos que utiliza hoy |
| :---: | :--- | :--- |
| **1** | Paciente o familiar | Busca centros de salud en internet o pregunta a conocidos (búsqueda informal sin estado de saturación). |
| **2** | Paciente o familiar | Llama por teléfono al centro de salud para preguntar disponibilidad (dependiendo de si contestan la línea). |
| **3** | Paciente o familiar | Se traslada físicamente al centro de salud sin certeza de saturación ni tiempo de espera. |
| **4** | Personal de recepción | Recibe al paciente en mostrador y verifica el cupo en su registro local (libreta en papel, hoja de cálculo o sistema interno). |
| **5** | Personal de recepción | Si hay disponibilidad (`[Sí]`), informa al paciente y le asigna un turno en mostrador; si no hay cupo (`[No]`), informa la falta de espacio y el paciente busca otro centro reiniciando la consulta. |
| **6** | Paciente o familiar | Espera su turno en la sala de espera del centro de salud hasta ser atendido. |

![Diagrama AS-IS del proceso actual](img/U2-E01_AS-IS.png)

```mermaid
flowchart LR
    subgraph Paciente["Paciente o familiar"]
        INI((Inicio)) --> MERGE_P{ }
        MERGE_P --> P1["1. Busca centros de salud en internet o pregunta a conocidos"]
        P1 --> P2["2. Llama por teléfono al centro para preguntar disponibilidad"]
        P2 --> P3["3. Se traslada al centro sin certeza de saturación ni espera"]
        P6["6. Espera su turno en el centro de salud"] --> FIN(((Fin)))
        ALT_P["Busca otro centro de salud y reinicia consulta"] --> MERGE_P
    end

    subgraph Recepcion["Personal de recepción"]
        P4["4. Recibe al paciente en mostrador y verifica cupo en registro local (papel, hoja o sistema interno)"]
        P4 --> DEC{"¿Hay disponibilidad?"}
        DEC -->|"[Sí]"| P5["5. Informa disponibilidad y asigna turno en mostrador"]
        DEC -->|"[No]"| ALT_R["Informa falta de cupo en ese centro"]
    end

    P3 --> P4
    P5 --> P6
    ALT_R --> ALT_P
```

**Figura 1.** Diagrama de actividad AS-IS del proceso actual. Elaboración propia. Representa únicamente la situación vigente sin funciones de XALTIL y con carriles para los responsables reales (`Paciente o familiar` y `Personal de recepción`). Disponible en [DIAGRAMAS.pdf](DIAGRAMAS.pdf) (página 1) y en `img/U2-E01_AS-IS.png` (asegúrate de exportar la página 1 del PDF a `img/U2-E01_AS-IS.png` si deseas mostrar la imagen PNG).

**Decisión y regla del proceso actual (AS-IS):**
- **Condición que se comprueba:** `¿Hay disponibilidad?`
  - **Si se cumple (`[Sí]`):** El personal de recepción informa disponibilidad y asigna turno en mostrador (Paso 5), y el paciente espera su turno (Paso 6).
  - **Si no se cumple (`[No]`):** El personal informa falta de cupo y el paciente busca otro centro de salud para reiniciar la consulta desde el Paso 1.
- **Regla de negocio actual:** Solo se puede asignar turno y atender a un paciente en mostrador si el centro cuenta con cupo disponible registrado en ese momento.
- **Fuente de la regla:** *Pendiente de comprobar* mediante consulta breve con personal de recepción de un centro de salud piloto sobre sus criterios reales de asignación y rechazo de turnos en mostrador.

---

### 6. Mejora Propuesta (TO-BE)

**Descripción de la mejora:**  
El sistema XALTIL centraliza la información estimada de ocupación y tiempos de espera de los centros de salud. En lugar de que el paciente llame o se desplace sin certeza, consulta desde la plataforma web la saturación estimada, el tiempo estimado de espera y el tiempo estimado de traslado, compara opciones, selecciona un centro disponible y solicita su turno o cita en línea tras validación de cupo.

**Actividades que cambian (AS-IS → TO-BE):**

| Aspecto del proceso | Situación actual (AS-IS) | Situación propuesta (TO-BE) |
| :--- | :--- | :--- |
| **Búsqueda y comparación** | Búsqueda dispersa en internet, conocidos o llamadas telefónicas sin datos de saturación. | El paciente ingresa ubicación y especialidad; el Sistema XALTIL consolida datos estimados y muestra centros comparables. |
| **Publicación de ocupación** | El registro local permanece interno en mostrador sin consulta previa para el paciente. | El personal actualiza estimaciones de ocupación y disponibilidad en XALTIL para mantener la consulta actualizada. |
| **Verificación de disponibilidad** | Se descubre hasta llegar físicamente al mostrador del centro de salud. | Se consulta en línea antes de salir y se verifica nuevamente antes de confirmar el turno. |
| **Manejo de falta de cupo** | El paciente ya realizó el traslado y debe desplazarse a otro centro desde cero. | Si no hay centros o no se confirma el cupo, el paciente ajusta la búsqueda o elige otro centro en la misma plataforma antes de salir. |

![Diagrama TO-BE del proceso propuesto](img/U2-E01_TO-BE.png)

```mermaid
flowchart TB
    subgraph Paciente["Paciente o familiar"]
        INI((Inicio)) --> U1{ }
        U1 --> BUSCAR["Ingresa ubicación y especialidad"]
        U2{ } --> COMP["Compara centros, espera estimada y traslado"]
        COMP --> D1{"¿Hay centro disponible?"}
        D1 -->|"[No]"| AJUSTAR["Ajusta búsqueda (ubicación o especialidad)"]
        AJUSTAR --> U1
        D1 -->|"[Sí]"| SOL["Selecciona centro y solicita turno o cita"]
        OTRO["Elige otro centro disponible"] --> U2
        CONF_P["Recibe confirmación del turno o cita"] --> FIN(((Fin)))
    end

    subgraph Personal["Personal (recepción y administrativo)"]
        ACT["Actualiza ocupación estimada y disponibilidad del centro"]
        VAL["Valida la solicitud y confirma cupo"]
        VAL --> D2{"¿Cupo confirmado?"}
    end

    subgraph Sistema["Sistema XALTIL"]
        CONS["Consolida ocupación, calcula saturación, espera estimada y traslado; muestra centros"]
        VER["Verifica datos y disponibilidad vigente"]
        SIN["Notifica sin cupo y actualiza opciones"]
        REG["Registra turno/cita y envía confirmación"]
    end

    BUSCAR --> CONS
    CONS --> U2
    ACT -. "«datos estimados»" .-> CONS
    SOL --> VER
    VER --> VAL
    D2 -->|"[No]"| SIN
    SIN --> OTRO
    D2 -->|"[Sí]"| REG
    REG --> CONF_P
```

**Figura 2.** Diagrama de actividad TO-BE del proceso propuesto. Elaboración propia. Separa las responsabilidades en tres carriles UML (`Paciente o familiar`, `Personal (recepción y administrativo)` y `Sistema XALTIL`), con decisiones explícitas (`[Sí]` / `[No]`), nodos de unión y retornos tras ajuste o falta de cupo. Disponible en [DIAGRAMAS.pdf](DIAGRAMAS.pdf) (página 2) y en `img/U2-E01_TO-BE.png` (asegúrate de exportar la página 2 del PDF a `img/U2-E01_TO-BE.png` si deseas mostrar la imagen PNG).

**Decisiones y reglas del proceso propuesto (TO-BE):**
- **Decisión 1 (`¿Hay centro disponible?`):**
  - **`[Sí]`:** El paciente selecciona un centro y solicita el turno o cita.
  - **`[No]`:** El paciente ajusta la búsqueda (cambia ubicación o especialidad) y regresa al inicio de la consulta en XALTIL.
- **Decisión 2 (`¿Cupo confirmado?`):**
  - **`[Sí]`:** El Sistema XALTIL registra el turno/cita y envía confirmación al paciente.
  - **`[No]`:** El Sistema XALTIL notifica que ya no hay cupo, actualiza las opciones vigentes y el paciente regresa a elegir otro centro disponible.
- **Regla de negocio propuesta:** Solo se puede registrar y confirmar un turno o cita si el sistema verifica disponibilidad vigente y el personal del centro confirma el cupo correspondiente.
- **Fuente de la regla:** *Pendiente de comprobar* con personal de recepción y administración de un centro de salud piloto (para confirmar si la validación será automática por umbral o confirmada manualmente en cada solicitud).

**Recorrido normal (camino feliz en TO-BE):**
1. *(Personal)* Actualiza periódicamente los datos estimados de ocupación y disponibilidad de su centro en XALTIL.
2. *(Paciente)* Ingresa su ubicación y la especialidad médica requerida.
3. *(Sistema XALTIL)* Consolida los datos, calcula saturación estimada, espera estimada y traslado, y muestra los centros ordenados.
4. *(Paciente)* Compara opciones, verifica que hay centros disponibles (`[Sí]`), selecciona uno y solicita el turno o cita.
5. *(Sistema XALTIL)* Verifica los datos ingresados y la disponibilidad vigente, y turna la solicitud al centro.
6. *(Personal)* Valida la solicitud y confirma el cupo (`[Sí]`).
7. *(Sistema XALTIL)* Registra el turno o cita y envía la confirmación al paciente.
8. *(Paciente)* Recibe la confirmación antes de salir hacia el centro de salud.

**Recorrido con error / sin disponibilidad (y regreso tras corregir en TO-BE):**
- **Caso A — Sin centros disponibles en la búsqueda inicial:** El paciente compara los resultados (`¿Hay centro disponible?` → `[No]`), **ajusta su búsqueda** (amplía ubicación o cambia especialidad) y regresa al nodo de unión previo a ingresar los criterios para consultar nuevamente.
- **Caso B — Cupo agotado al momento de validar la solicitud:** El sistema verifica la disponibilidad y el personal evalúa el cupo (`¿Cupo confirmado?` → `[No]`); el **Sistema XALTIL** notifica la falta de cupo y actualiza la lista de opciones vigentes, y el paciente **elige otro centro disponible**, regresando al nodo de unión previo a comparar centros hasta obtener confirmación o concluir sin cita.

**Requisito del sistema:**  
El sistema debe permitir visualizar el nivel de saturación estimado, el tiempo estimado de espera y el tiempo estimado de traslado de los centros de salud cercanos a la ubicación y especialidad ingresadas por el paciente antes de solicitar un turno, aclarando su carácter estimativo y bloqueando la confirmación si no existe cupo vigente.

**Prueba propuesta:**  
- **Datos de entrada:** Ubicación `"Centro de la ciudad"` y especialidad `"Medicina General"`.
- **Acción:** Consultar disponibilidad, seleccionar un centro con cupo disponible y enviar la solicitud de turno; en un segundo intento de control, seleccionar un centro sin cupo disponible.
- **Resultado esperado:** En la consulta inicial el sistema muestra al menos 3 centros de salud con su nivel de saturación estimado (`Bajo`, `Medio`, `Alto`), tiempo estimado de espera y tiempo estimado de traslado; al solicitar en un centro con cupo confirmado registra el turno y muestra el mensaje de confirmación; en el centro sin cupo bloquea la confirmación, notifica la indisponibilidad y permite elegir otra opción.
- **Estado:** *Pendiente de ejecutar* (etapa de diseño y modelado de negocio; no implementado).

---

### 7. Preguntas para responder sin leer

1. **¿Qué proceso estudia?** La consulta de disponibilidad y la reserva de un turno en un centro de salud.
2. **¿Dónde comienza y termina?** Comienza cuando el paciente o familiar busca atención en un centro de salud y termina cuando recibe confirmación de su turno (o asignación en mostrador en el AS-IS) o decide acudir a otro centro.
3. **¿Quién lo utiliza?** Pacientes y familiares, junto con el personal administrativo y de recepción de los centros de salud.
4. **¿Quién más resulta interesado o afectado?** Los directivos y administradores de los centros de salud, el equipo que mantiene la plataforma y las autoridades/normativa de protección de datos.
5. **¿Qué problema existe?** El paciente no cuenta con información unificada y actualizada sobre ocupación, disponibilidad y tiempo de espera antes de desplazarse, por lo que acude sin certeza de que lo atiendan y puede realizar traslados innecesarios.
6. **¿Qué valor aportaría el software?** Permitir decidir a qué centro ir antes de salir, comparando saturación estimada, espera estimada y traslado para reducir desplazamientos innecesarios.
7. **¿Cómo se comprobaría la mejora?** Comparando la diferencia entre el tiempo estimado de espera publicado y el tiempo real en el centro (en minutos) y el porcentaje de consultas con turno confirmado sin traslado a otro centro (*Pendiente de medir* en prueba piloto).

---

## D. Verificación del avance (Parte D)

### 8. Verificación del avance

- **Coherencia interna:** El problema concreto, el alcance, los indicadores (*Pendiente de medir*), la propuesta de valor, los pasos AS-IS, la mejora TO-BE, los recorridos, el requisito y la prueba propuesta son coherentes entre sí y no contienen mediciones en tiempo real ni entrevistas de campo no respaldadas.
- **Diagramas UML:** El diagrama AS-IS (`img/U2-E01_AS-IS.png` y `DIAGRAMAS.pdf`, p. 1) muestra únicamente el proceso actual sin funciones futuras de XALTIL, en carriles para los responsables reales. El diagrama TO-BE (`img/U2-E01_TO-BE.png` y `DIAGRAMAS.pdf`, p. 2) separa explícitamente las acciones en tres carriles (`Paciente o familiar`, `Personal (recepción y administrativo)` y `Sistema XALTIL`), con guardas `[Sí]`/`[No]`, uniones y retornos.
- **Supuestos y fuentes:** Las fuentes de U1 quedaron documentadas y todas las validaciones pendientes con hospitales/personal permanecen explícitamente marcadas como *Pendiente de comprobar* o *Pendiente de medir*.
- **Publicación y revisión:** Conforme a los acuerdos del equipo (`gestion/acuerdos/Xaltil_Acuerdos_Trabajo.pdf`), los cambios se someten a revisión del equipo y del responsable de Calidad y Documentación (U2: García Villegas Jorge Ignacio) para su publicación en la rama `main`.

---
*Ingeniería de Software (SCC-1007) — Equipo Webtons.*
