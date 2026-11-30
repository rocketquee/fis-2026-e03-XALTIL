# U4-E01: Diagrama de Dominio (Modelo Conceptual) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rama:** `u4-jonnatan-martinez`

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07 | [PENDIENTE: completar con docs/U3] |
| **RNF (restricción)** | RNF-01: No exponer datos personales (RG-03) | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE (U2)** | Consultar disponibilidad y solicitar turno (3 carriles) | [PENDIENTE: completar con docs/U2] |
| **Reglas del dominio (U3 sección D)** | RG-01, RG-02, RG-03 | [CITADAS ABAJO] |
| **Necesidades (U3 sección B3)** | N-01 a N-07 | [PENDIENTE: completar con docs/U3] |

---

## 2. Citas textuales de U3 que respaldan las reglas RG-01, RG-02, RG-03

> **RG-01** (U3 sección D, tabla Reglas del dominio, fila 1):  
> *"Un paciente solo podrá solicitar turno en un centro cuando exista disponibilidad para atenderlo."*  
> **Quién la establece:** Cada centro de salud  
> **Origen en B2:** F-01  
> **Estado:** Por validar  
> **Relación:** Condiciona RF-06

> **RG-02** (U3 sección D, tabla Reglas del dominio, fila 2):  
> *"La información de ocupación y disponibilidad debe ser proporcionada o actualizada por los centros correspondientes."*  
> **Quién la establece:** Cada centro de salud  
> **Origen en B2:** F-01  
> **Estado:** Por validar  
> **Relación:** Condiciona RF-03 y RF-04 (de dónde viene el dato)

> **RG-03** (U3 sección D, tabla Reglas del dominio, fila 3):  
> *"Los datos que identifiquen a pacientes no deben exponerse públicamente."*  
> **Quién la establece:** Centro de salud y normativa de privacidad aplicable (por confirmar, ver P-04)  
> **Origen en B2:** F-01  
> **Estado:** Por validar  
> **Relación:** Condiciona RNF-01

> **Nota U3 sección D:** *"Las reglas **no** se cuentan como requisitos adicionales: RNF-01 expresa la condición verificable de RG-03, no un comportamiento repetido."*

---

## 3. Conceptos del dominio — Justificación con U2/U3 (8 conceptos)

**Criterio:** Un concepto va en el dominio si (a) tiene identidad propia, (b) participa en reglas/asociaciones con multiplicidad, (c) no es solo dato de otro concepto. Si es solo dato → atributo.

| # | Candidato | Decisión | Justificación (cita U2/U3) |
|---|---|---|---|
| 1 | **Paciente** | **Concepto** | U2: "Usuario directo: Pacientes y familiares que necesitan atención médica oportuna". U3 RF-06/RF-07: paciente solicita turno y recibe folio. RG-03: protege datos de paciente. Tiene identidad y reglas propias. |
| 2 | **CentroSalud** | **Concepto** | U2: "Área u organización: Centros de salud (hospitales y clínicas)". "Entrada: ...datos de ocupación y disponibilidad que comparten los centros". U3 RG-02: centros proveen datos. RF-02/03/04/05/06: centros son objeto de búsqueda y solicitud. |
| 3 | **Ubicación** | **Concepto** | U2: "Inicio: El usuario entra... y busca un centro de salud según su ubicación". "Entrada: Ubicación del usuario". U3 RF-01: "ingresar una ubicación". RF-05: "tiempo estimado de traslado desde la ubicación ingresada". Tiene identidad (coordenadas + texto) y se usa en 2 contextos (búsqueda y centro). |
| 4 | **EspecialidadMedica** | **Concepto** | U2: "Inicio: ...busca un centro de salud según su ubicación y la especialidad que necesita". "Entrada: ...especialidad requerida". U3 RF-01: "ingresar una... especialidad médica". RF-02: centros coinciden con búsqueda. Catálogo compartido por centros y búsquedas. |
| 5 | **NivelSaturacion** | **Enumeración** | U2: "Requisito: El sistema debe permitir visualizar el nivel de saturación...". Prueba: "nivel de saturación (Bajo, Medio, Alto)". U3 RF-03: "mostrar el nivel de saturación... con las categorías Bajo, Medio o Alto". CA-RF-03: "Cada centro muestra 'Bajo', 'Medio' o 'Alto'". Valor controlado, no entidad. |
| 6 | **Busqueda** | **Concepto (evento)** | U3 RF-01: "permitir al usuario ingresar una ubicación y una especialidad... para buscar centros". RF-02: "mostrar una lista de centros que coincidan con la búsqueda". CA-RF-01a/02a: "El usuario realiza la búsqueda → Se muestran...". Evento con identidad (id, fechaHora), entrada (ubicación, especialidad) y salida (resultados). No es dato de Paciente ni Centro. |
| 7 | **SolicitudTurno** | **Concepto** | U2: "Salida: ...un turno o cita confirmada". "Final: El usuario recibe la confirmación de su turno o cita". U3 RF-06: "permitir solicitar un turno". RF-07: "mostrar un mensaje de confirmación con un folio". RG-01 condiciona su creación. Tiene identidad (folio, fechaHora, estado) y reglas. |
| 8 | **EstadoSolicitud** | **Enumeración** | U3 RF-06 CA-RF-06a: "Se registra la solicitud y se pasa a la confirmación". CA-RF-06b: "No se registra la solicitud; aparece 'Este centro no tiene disponibilidad'". RF-07: confirmación tras registro. Valores: SOLICITADA, CONFIRMADA, RECHAZADA_SIN_DISPONIBILIDAD, CANCELADA. Valor controlado. |
| — | **Folio** | **Atributo de SolicitudTurno** | U3 RF-07: "mostrar un mensaje de confirmación con un folio". **No dice** que sea objeto persistente separado; puede ser atributo String de SolicitudTurno. No hay mención de "Folio" como entidad en U2/U3. **→ Quitado como concepto, queda como atributo `folio: String` en SolicitudTurno.** |
| — | **PersonalRecepcion** | **Fuera del dominio modelado** | U2: "Otros stakeholders: Personal administrativo y de recepción... Proporciona y actualiza los datos". U3 RG-02: "información... debe ser proporcionada o actualizada por los centros". En TO-BE (U2 Figura 2) está en **carril separado** como actor que actualiza datos. **Decisión de alcance:** El escenario modelado (búsqueda + solicitud turno por paciente) **no usa** a PersonalRecepcion como actor. Su rol (actualizar datos vía RG-02) es operación de mantenimiento, no parte del flujo paciente. **→ Quitado del diagrama de dominio.** |

> **Conceptos NO incluidos (y por qué):**
> - **TiempoEsperaEstimado** / **TiempoTrasladoEstimado**: Son **atributos** de CentroSalud (RF-04, RF-05), no conceptos independientes. U3 RF-04: "mostrar el tiempo estimado de espera de cada centro". RF-05: "mostrar el tiempo estimado de traslado... hasta cada centro".
> - **ResultadoValidacion**, **CentroSaludDTO**: Son artefactos de diseño (Clases), no conceptos del dominio.

**Total conceptos en dominio: 8** (6 entidades + 2 enumeraciones). Coincide en texto, tabla y diagrama.

---

## 4. Diagrama de Dominio (Mermaid) — 8 conceptos (6 entidades + 2 enumeraciones)

```mermaid
classDiagram
    %% CONCEPTOS PRINCIPALES DEL DOMINIO
    %% (Sin métodos, sin pantallas, sin símbolos +/-)

    class Paciente {
        <<concepto>>
        id : String
        nombre : String
        contacto : String
    }

    class CentroSalud {
        <<concepto>>
        id : String
        nombre : String
        ubicacion : Ubicacion
        especialidades : EspecialidadMedica[*]
        nivelSaturacion : NivelSaturacion
        tiempoEsperaEstimado : Integer
        tiempoTrasladoEstimado : Integer
        tieneDisponibilidad : Boolean
    }

    class Ubicacion {
        <<concepto>>
        latitud : Double
        longitud : Double
        direccionTexto : String
    }

    class EspecialidadMedica {
        <<concepto>>
        codigo : String
        nombre : String
        descripcion : String
    }

    class NivelSaturacion {
        <<enumeración>>
        BAJO
        MEDIO
        ALTO
    }

    class Busqueda {
        <<concepto>>
        id : String
        fechaHora : DateTime
        ubicacionIngresada : Ubicacion
        especialidadRequerida : EspecialidadMedica
        resultados : CentroSalud[*]
    }

    class SolicitudTurno {
        <<concepto>>
        folio : String
        fechaHoraSolicitud : DateTime
        estado : EstadoSolicitud
        paciente : Paciente [1]
        centroSalud : CentroSalud [1]
    }

    class EstadoSolicitud {
        <<enumeración>>
        SOLICITADA
        CONFIRMADA
        RECHAZADA_SIN_DISPONIBILIDAD
        CANCELADA
    }

    %% ASOCIACIONES CON MULTIPLICIDADES JUSTIFICADAS (pregunta en ambos sentidos + regla)
    
    %% Paciente -- Busqueda
    %% ¿Cuántas búsquedas puede hacer un paciente? 0..* (RF-01: puede buscar múltiples veces)
    %% ¿A qué paciente pertenece una búsqueda? 1 (cada búsqueda la hace un paciente)
    Paciente "1" -- "0..*" Busqueda : realiza >
    
    %% Busqueda -- Ubicacion (entrada)
    %% ¿Cuántas ubicaciones ingresa una búsqueda? 1 (RF-01: una ubicación obligatoria)
    %% ¿Cuántas búsquedas usan una ubicación? 0..* (una ubicación puede usarse en muchas búsquedas)
    Busqueda "1" -- "1" Ubicacion : usa ubicacionIngresada >
    
    %% Busqueda -- EspecialidadMedica (entrada)
    %% ¿Cuántas especialidades ingresa una búsqueda? 1 (RF-01: una especialidad obligatoria)
    %% ¿Cuántas búsquedas usan una especialidad? 0..* (una especialidad puede usarse en muchas búsquedas)
    Busqueda "1" -- "1" EspecialidadMedica : usa especialidadRequerida >
    
    %% Busqueda -- CentroSalud (resultados)
    %% ¿Cuántos centros devuelve una búsqueda? 0..* (RF-02: ≥3 cuando existan; CA-RF-02b permite <3, incluso 0)
    %% ¿En cuántas búsquedas aparece un centro? 0..* (un centro puede aparecer en muchas búsquedas)
    Busqueda "1" -- "0..*" CentroSalud : produce resultados >
    
    %% CentroSalud -- Ubicacion (propia)
    %% ¿Cuántas ubicaciones tiene un centro? 1 (U2: "centros de salud más cercanos a la ubicación" implica ubicación única)
    %% ¿Cuántos centros tiene una ubicación? 1 (en el modelo, una ubicación identifica un centro; si hay varios en misma dirección, son ubicaciones distintas)
    CentroSalud "1" -- "1" Ubicacion : tiene >
    
    %% CentroSalud -- EspecialidadMedica (oferta)
    %% ¿Cuántas especialidades ofrece un centro? 0..* (un centro puede ofrecer múltiples especialidades)
    %% ¿En cuántos centros se ofrece una especialidad? 0..* (una especialidad se ofrece en múltiples centros)
    CentroSalud "*" -- "*" EspecialidadMedica : ofrece >
    
    %% CentroSalud -- NivelSaturacion
    %% ¿Cuántos niveles de saturación tiene un centro? 1 (RF-03: obligatorio Bajo/Medio/Alto)
    %% ¿A cuántos centros aplica un nivel? 0..* (muchos centros pueden tener el mismo nivel)
    CentroSalud "1" -- "1" NivelSaturacion : tiene >
    
    %% CentroSalud -- (atributos: tiempoEsperaEstimado 0..1, tiempoTrasladoEstimado 0..1, tieneDisponibilidad)
    %% Modelados como atributos, no asociaciones separadas (ver justificación en tabla conceptos)
    
    %% Paciente -- SolicitudTurno
    %% ¿Cuántas solicitudes puede hacer un paciente? 0..* (puede solicitar turnos en diferentes momentos/centros)
    %% ¿A qué paciente pertenece una solicitud? 1 (cada solicitud es de un paciente)
    Paciente "1" -- "0..*" SolicitudTurno : solicita >
    
    %% SolicitudTurno -- CentroSalud
    %% ¿En cuántos centros se hace una solicitud? 1 (RG-01: solicitud es para un centro específico)
    %% ¿Cuántas solicitudes tiene un centro? 0..* (un centro puede recibir muchas solicitudes)
    %% RG-01 condiciona: solo si CentroSalud.tieneDisponibilidad = true
    SolicitudTurno "1" -- "1" CentroSalud : en >
    
    %% SolicitudTurno -- EstadoSolicitud
    %% ¿Cuántos estados tiene una solicitud? 1 (en un momento dado)
    %% ¿A cuántas solicitudes aplica un estado? 0..* (muchas solicitudes pueden estar en mismo estado)
    SolicitudTurno "1" -- "1" EstadoSolicitud : tiene >

    %% NOTAS
    note right of Busqueda : RF-01: ubicación + especialidad obligatorias (CA-RF-01b)\nRF-02: resultados 0..* (mín 3 si existen, CA-RF-02b aviso si <3)
    note right of CentroSalud : RF-03: nivelSaturacion ∈ {BAJO, MEDIO, ALTO} (obligatorio)\nRF-04: tiempoEsperaEstimado opcional ("No disponible")\nRF-05: tiempoTrasladoEstimado opcional (P2)\nRG-02: datos actualizados por actor externo (PersonalRecepcion)
    note right of SolicitudTurno : RF-06: solo si CentroSalud.tieneDisponibilidad=true (RG-01)\nRF-07: folio (atributo String) al confirmar\nEstado: SOLICITADA → CONFIRMADA | RECHAZADA_SIN_DISPONIBILIDAD
    note right of Paciente : RNF-01 / RG-03: datos personales no expuestos públicamente
    note right of Folio : <<DECISIÓN>> Folio es atributo String de SolicitudTurno (no concepto separado). U3 RF-07: "mostrar un mensaje... con un folio".
    note right of PersonalRecepcion : <<DECISIÓN DE ALCANCE>> Fuera del dominio. Actor externo (TO-BE carril separado) que actualiza datos vía RG-02. No participa en flujos modelados.
```

---

## 5. Glosario de conceptos y multiplicidades (con regla que respalda cada una)

| Concepto | Descripción | Multiplicidades clave (pregunta ambos sentidos + regla) | Reglas / RF | Respaldo U2/U3 |
|---|---|---|---|---|
| **Paciente** | Persona que busca atención | **1 Paciente → 0..* Búsqueda** (¿Cuántas búsquedas? 0..*. ¿De quién es la búsqueda? 1 Paciente). **1 Paciente → 0..* SolicitudTurno** (¿Cuántas solicitudes? 0..*. ¿De quién? 1 Paciente) | RNF-01/RG-03: datos no públicos | U2: "Usuario directo: Pacientes..."<br>U3: RF-06, RF-07, RG-03 |
| **CentroSalud** | Hospital o clínica | **1 Centro → 1 Ubicación** (¿Ubicaciones por centro? 1. ¿Centros por ubicación? 1). **1 Centro → * EspecialidadMedica** (¿Especialidades por centro? 0..*. ¿Centros por especialidad? 0..*). **1 Centro → 1 NivelSaturacion** (¿Nivel por centro? 1. ¿Centros por nivel? 0..*). | RF-02, RF-03, RF-04, RF-05, RF-06<br>RG-02: datos los provee el centro | U2: "Centros de salud... comparten datos"<br>U3: RF-02 a RF-06, RG-02 |
| **Ubicación** | Coordenadas + texto dirección | **1 Búsqueda → 1 Ubicación** (¿Ubicación por búsqueda? 1. ¿Búsquedas por ubicación? 0..*). **1 CentroSalud → 1 Ubicación** (¿Ubicación por centro? 1. ¿Centros por ubicación? 1). | RF-01 (entrada), RF-05 (cálculo traslado) | U2: "Ubicación del usuario", "centros más cercanos"<br>U3: RF-01, RF-05 |
| **EspecialidadMedica** | Especialidad médica (ej. Cardiología) | **1 Búsqueda → 1 EspecialidadMedica** (¿Especialidad por búsqueda? 1. ¿Búsquedas por especialidad? 0..*). **1 CentroSalud → * EspecialidadMedica** (¿Especialidades por centro? 0..*. ¿Centros por especialidad? 0..*). | RF-01 (entrada), RF-02 (filtro) | U2: "especialidad que necesita", "especialidad requerida"<br>U3: RF-01 |
| **NivelSaturacion** | Enumeración: BAJO, MEDIO, ALTO | **1 CentroSalud → 1 NivelSaturacion** (¿Nivel por centro? 1. ¿Centros por nivel? 0..*). | RF-03 (obligatorio) | U2 Prueba: "Bajo, Medio, Alto"<br>U3: RF-03, CA-RF-03 |
| **Busqueda** | Evento de búsqueda del paciente | **1 Busqueda → 1 Ubicacion + 1 EspecialidadMedica** (entradas obligatorias RF-01). **1 Busqueda → 0..* CentroSalud** (resultados RF-02: ≥3 o menos). | RF-01, RF-02 | U3: RF-01 "buscar centros", RF-02 "coincidan con la búsqueda", CA-RF-01a/02a |
| **SolicitudTurno** | Solicitud de turno registrada | **1 Paciente → 0..* SolicitudTurno** (¿Solicitudes por paciente? 0..*. ¿Paciente por solicitud? 1). **1 SolicitudTurno → 1 CentroSalud** (¿Centro por solicitud? 1 RG-01. ¿Solicitudes por centro? 0..*). **1 SolicitudTurno → 1 EstadoSolicitud** (¿Estado por solicitud? 1. ¿Solicitudes por estado? 0..*). | RF-06 (condición disponibilidad)<br>RF-07 (folio)<br>RG-01 | U2: "Salida: un turno o cita confirmada"<br>U3: RF-06, RF-07, RG-01 |
| **EstadoSolicitud** | Enumeración: SOLICITADA, CONFIRMADA, RECHAZADA_SIN_DISPONIBILIDAD, CANCELADA | **1 SolicitudTurno → 1 EstadoSolicitud** (¿Estado por solicitud? 1. ¿Solicitudes por estado? 0..*). | RF-06 (CA-RF-06a/b), RF-07 | U3: CA-RF-06a "se registra", CA-RF-06b "no se registra", RF-07 "confirmación" |

---

## 6. Pendientes de validar (quién decide cada uno, SIN decidirlos aquí)

| # | Pendiente | Quién decide |
|---|---|---|
| 1 | **Búsqueda → CentroSalud: ¿0..* o 1..*?** (RF-02 "al menos 3 cuando existan"; CA-RF-02b permite <3, ¿permite 0?) | Equipo (ver CA-RF-02b) |
| 2 | **RG-01: ¿invariante o precondición?** (¿`CentroSalud.tieneDisponibilidad` es invariante del dominio o precondición en `SolicitudTurno`?) | Análisis + Desarrollo |
| 3 | **EspecialidadMedica: ¿enum o clase?** (¿Catálogo fijo o extensible? U2/U3 no lo especifican) | Análisis + Desarrollo |
| 4 | **Ubicación del paciente: ¿en Búsqueda o en Paciente?** (RF-05 necesita ubicación paciente para traslado) | Análisis |
| 5 | **¿RF-05 y RF-07 (P2) entran al MVP?** (Son prioridad 2 en U3) | Coordinación |
| 6 | **Estado 04 del boceto sin RF** (consulta folio provisional, sin RF propio en U3) | Coordinación |

---

## 7. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]