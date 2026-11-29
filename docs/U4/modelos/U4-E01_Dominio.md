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

## 3. Conceptos del dominio (10 conceptos) — Justificación con U2/U3

| # | Concepto | ¿Es concepto del dominio? | Justificación (cita U2/U3) | Estado |
|---|---|---|---|---|
| 1 | **Paciente** | **SÍ** | U2: "Usuario directo: Pacientes y familiares que necesitan atención médica oportuna" (Tabla Delimitación). U3 RF-06/RF-07: paciente solicita turno y recibe folio. RG-03: protege datos de paciente. | Respaldo directo |
| 2 | **CentroSalud** | **SÍ** | U2: "Área u organización: Centros de salud (hospitales y clínicas)". U2: "Entrada: ...datos de ocupación y disponibilidad que comparten los centros de salud". U3 RG-02: centros proveen datos. RF-02/03/04/05/06: centros son el objeto de búsqueda y solicitud. | Respaldo directo |
| 3 | **Ubicación** | **SÍ** | U2: "Inicio: El usuario entra... y busca un centro de salud según su ubicación". U2: "Entrada: Ubicación del usuario". U3 RF-01: "ingresar una ubicación". RF-05: "tiempo estimado de traslado desde la ubicación ingresada". | Respaldo directo |
| 4 | **EspecialidadMedica** | **SÍ** | U2: "Inicio: ...busca un centro de salud según su ubicación y la especialidad que necesita". U2: "Entrada: ...especialidad requerida". U3 RF-01: "ingresar una... especialidad médica". RF-02: centros coinciden con búsqueda (implícita especialidad). | Respaldo directo |
| 5 | **NivelSaturacion** | **SÍ** (enumeración) | U2: "Requisito: El sistema debe permitir visualizar el nivel de saturación...". U2 Prueba: "nivel de saturación (Bajo, Medio, Alto)". U3 RF-03: "mostrar el nivel de saturación... con las categorías Bajo, Medio o Alto". CA-RF-03: "Cada centro muestra 'Bajo', 'Medio' o 'Alto'". | Respaldo directo |
| 6 | **Busqueda** | **SÍ** (evento) | U3 RF-01: "permitir al usuario ingresar una ubicación y una especialidad... para buscar centros". RF-02: "mostrar una lista de centros que coincidan con la búsqueda". CA-RF-01a/02a: "El usuario realiza la búsqueda → Se muestran...". Derivado de RF-01/02 como evento que los dispara. | Derivado de RF |
| 7 | **SolicitudTurno** | **SÍ** | U2: "Salida: ...un turno o cita confirmada". U2: "Final: El usuario recibe la confirmación de su turno o cita". U3 RF-06: "permitir solicitar un turno". RF-07: "mostrar un mensaje de confirmación con un folio". RG-01: condiciona la solicitud. | Respaldo directo |
| 8 | **EstadoSolicitud** | **SÍ** (enumeración) | U3 RF-06 CA-RF-06a: "Se registra la solicitud y se pasa a la confirmación". CA-RF-06b: "No se registra la solicitud; aparece 'Este centro no tiene disponibilidad'". RF-07: confirmación tras registro. Implícito: SOLICITADA, CONFIRMADA, RECHAZADA_SIN_DISPONIBILIDAD. | Derivado de RF |
| 9 | **Folio** | **PENDIENTE** | U3 RF-07: "mostrar un mensaje de confirmación con un folio". **No dice** que sea objeto persistente separado; puede ser atributo String de SolicitudTurno. No hay mención de "Folio" como entidad en U2/U3. | **Marcar pendiente** |
| 10 | **PersonalRecepcion** | **PENDIENTE** | U2: "Otros stakeholders: Personal administrativo y de recepción... Proporciona y actualiza los datos de ocupación y disponibilidad". U3 RG-02: "información... debe ser proporcionada o actualizada por los centros". En TO-BE (U2 Figura 2) está en **carril separado** como actor que actualiza datos. **¿Es concepto del dominio o actor externo?** En modelo de dominio suele ir si el sistema gestiona sus credenciales/acciones; aquí parece actor externo que alimenta datos vía API/evento. | **Marcar pendiente** |

> **Conceptos NO incluidos (y por qué):**
> - **TiempoEsperaEstimado** / **TiempoTrasladoEstimado**: Son **atributos** de CentroSalud (RF-04, RF-05), no conceptos independientes. U3 RF-04: "mostrar el tiempo estimado de espera de cada centro". RF-05: "mostrar el tiempo estimado de traslado... hasta cada centro".
> - **EstadoSolicitud** ya está como enumeración (concepto 8).

---

## 4. Diagrama de Dominio (Mermaid) — 10 conceptos

```mermaid
classDiagram
    %% CONCEPTOS PRINCIPALES DEL DOMINIO
    %% (Sin métodos, sin pantallas, sin símbolos +/-)

    class Paciente {
        <<concepto>>
        + id : String
        + nombre : String
        + contacto : String
    }

    class CentroSalud {
        <<concepto>>
        + id : String
        + nombre : String
        + ubicacion : Ubicacion
        + especialidades : EspecialidadMedica[*]
        + nivelSaturacion : NivelSaturacion
        + tiempoEsperaEstimado : Integer [minutos]
        + tiempoTrasladoEstimado : Integer [minutos]
        + tieneDisponibilidad : Boolean
    }

    class Ubicacion {
        <<concepto>>
        + latitud : Double
        + longitud : Double
        + direccionTexto : String
    }

    class EspecialidadMedica {
        <<concepto>>
        + codigo : String
        + nombre : String
        + descripcion : String
    }

    class NivelSaturacion {
        <<enumeración>>
        BAJO
        MEDIO
        ALTO
    }

    class Busqueda {
        <<concepto>>
        + id : String
        + fechaHora : DateTime
        + ubicacionIngresada : Ubicacion
        + especialidadRequerida : EspecialidadMedica
        + resultados : CentroSalud[*]
    }

    class SolicitudTurno {
        <<concepto>>
        + folio : String
        + fechaHoraSolicitud : DateTime
        + estado : EstadoSolicitud
        + paciente : Paciente [1]
        + centroSalud : CentroSalud [1]
    }

    class EstadoSolicitud {
        <<enumeración>>
        SOLICITADA
        CONFIRMADA
        RECHAZADA_SIN_DISPONIBILIDAD
        CANCELADA
    }

    class Folio {
        <<concepto>>
        <<PENDIENTE: ¿objeto separado o atributo de SolicitudTurno?>>
        + valor : String
        + fechaGeneracion : DateTime
    }

    class PersonalRecepcion {
        <<concepto>>
        <<PENDIENTE: ¿actor externo o concepto del dominio?>>
        + id : String
        + nombre : String
        + centroSalud : CentroSalud [1]
        + rol : String
    }

    %% ASOCIACIONES CON MULTIPLICIDADES JUSTIFICADAS
    
    %% Paciente realiza Búsqueda (0..* búsquedas por paciente)
    Paciente "1" -- "0..*" Busqueda : realiza >
    
    %% Búsqueda usa 1 ubicación ingresada y 1 especialidad (RF-01: ambos obligatorios)
    Busqueda "1" -- "1" Ubicacion : usa ubicacionIngresada >
    Busqueda "1" -- "1" EspecialidadMedica : usa especialidadRequerida >
    
    %% Búsqueda produce 0..* resultados (RF-02: ≥3 cuando existan; CA-RF-02b permite <3, incluso 0)
    Busqueda "1" -- "0..*" CentroSalud : produce resultados >
    
    %% CentroSalud tiene 1 ubicación (U2: "centros de salud más cercanos a la ubicación")
    CentroSalud "1" -- "1" Ubicacion : tiene >
    
    %% CentroSalud ofrece 0..* especialidades (U2: "especialidad que necesita")
    CentroSalud "*" -- "*" EspecialidadMedica : ofrece >
    
    %% CentroSalud tiene 1 nivel de saturación (RF-03: obligatorio Bajo/Medio/Alto)
    CentroSalud "1" -- "1" NivelSaturacion : tiene >
    
    %% CentroSalud tiene tiempoEsperaEstimado (0..1: RF-04 "indicar 'No disponible' cuando no exista")
    %% CentroSalud tiene tiempoTrasladoEstimado (0..1: RF-05 P2, puede no calcularse)
    %% Modelados como atributos en CentroSalud, no asociaciones separadas
    
    %% PersonalRecepcion trabaja en 1 CentroSalud (U2: carril "Personal recepción/admin")
    PersonalRecepcion "1" -- "1" CentroSalud : trabaja en >
    
    %% PersonalRecepcion actualiza datos de ocupación de centros (RG-02)
    PersonalRecepcion "1" -- "*" CentroSalud : actualiza datos ocupación >
    
    %% Paciente solicita 0..* SolicitudTurno
    Paciente "1" -- "0..*" SolicitudTurno : solicita >
    
    %% SolicitudTurno es para 1 CentroSalud (RG-01: solo si hay disponibilidad)
    SolicitudTurno "1" -- "1" CentroSalud : en >
    
    %% SolicitudTurno tiene 1 estado
    SolicitudTurno "1" -- "1" EstadoSolicitud : tiene >
    
    %% SolicitudTurno genera 1 Folio (RF-07) — PENDIENTE: ¿objeto o atributo?
    SolicitudTurno "1" -- "1" Folio : genera >

    %% NOTAS
    note right of Busqueda : RF-01: ubicación + especialidad obligatorias (CA-RF-01b)\nRF-02: resultados 0..* (mín 3 si existen, CA-RF-02b aviso si <3)
    note right of CentroSalud : RF-03: nivelSaturacion ∈ {BAJO, MEDIO, ALTO} (obligatorio)\nRF-04: tiempoEsperaEstimado opcional ("No disponible")\nRF-05: tiempoTrasladoEstimado opcional (P2)\nRG-02: datos actualizados por PersonalRecepcion
    note right of SolicitudTurno : RF-06: solo si CentroSalud.tieneDisponibilidad=true (RG-01)\nRF-07: folio al confirmar\nEstado: SOLICITADA → CONFIRMADA | RECHAZADA_SIN_DISPONIBILIDAD
    note right of Paciente : RNF-01 / RG-03: datos personales no expuestos públicamente
    note right of Folio : <<PENDIENTE>> RF-07 dice "mostrar folio", no "persistir objeto Folio". ¿Atributo String de SolicitudTurno?
    note right of PersonalRecepcion : <<PENDIENTE>> U2 carril separado + RG-02. ¿Actor externo que alimenta datos (no concepto del dominio)?
```

---

## 5. Glosario de conceptos y multiplicidades

| Concepto | Descripción | Multiplicidades clave | Reglas / RF asociados | Respaldo U2/U3 |
|---|---|---|---|---|
| **Paciente** | Persona que busca atención | 1 Paciente → 0..* Búsqueda<br>1 Paciente → 0..* SolicitudTurno | RNF-01/RG-03: datos no públicos | U2: "Usuario directo: Pacientes..."<br>U3: RF-06, RF-07, RG-03 |
| **CentroSalud** | Hospital o clínica | 1 Centro → 1 Ubicación<br>1 Centro → * Especialidad<br>1 Centro → 1 NivelSaturación<br>Atributos: tiempoEspera, tiempoTraslado, tieneDisponibilidad | RF-02, RF-03, RF-04, RF-05, RF-06<br>RG-02: datos los provee el centro | U2: "Centros de salud... comparten datos"<br>U3: RF-02 a RF-06, RG-02 |
| **Ubicación** | Coordenadas + texto dirección | 1 Búsqueda → 1 Ubicación ingresada<br>1 Centro → 1 Ubicación | RF-01 (entrada), RF-05 (cálculo traslado) | U2: "Ubicación del usuario", "centros más cercanos"<br>U3: RF-01, RF-05 |
| **EspecialidadMedica** | Especialidad médica (ej. Cardiología) | 1 Búsqueda → 1 Especialidad<br>* Centro ↔ * Especialidad | RF-01 (entrada), RF-02 (filtro) | U2: "especialidad que necesita", "especialidad requerida"<br>U3: RF-01 |
| **NivelSaturacion** | Enumeración: BAJO, MEDIO, ALTO | 1 Centro → 1 NivelSaturacion | RF-03 (obligatorio) | U2 Prueba: "Bajo, Medio, Alto"<br>U3: RF-03, CA-RF-03 |
| **Busqueda** | Evento de búsqueda del paciente | 1 Búsqueda → 1 Ubicación + 1 Especialidad<br>1 Búsqueda → 0..* Centro (resultados) | RF-01, RF-02 | U3: RF-01 "buscar centros", RF-02 "coincidan con la búsqueda", CA-RF-01a/02a |
| **SolicitudTurno** | Solicitud de turno registrada | 1 Paciente → 0..* Solicitud<br>1 Solicitud → 1 Centro<br>1 Solicitud → 1 Estado<br>1 Solicitud → 1 Folio | RF-06 (condición disponibilidad)<br>RF-07 (folio)<br>RG-01 | U2: "Salida: un turno o cita confirmada"<br>U3: RF-06, RF-07, RG-01 |
| **EstadoSolicitud** | Enumeración: SOLICITADA, CONFIRMADA, RECHAZADA_SIN_DISPONIBILIDAD, CANCELADA | 1 Solicitud → 1 Estado | RF-06 (CA-RF-06a/b), RF-07 | U3: CA-RF-06a "se registra", CA-RF-06b "no se registra", RF-07 "confirmación" |
| **Folio** | Identificador único de confirmación | 1 Solicitud → 1 Folio | RF-07 | U3: RF-07 "mensaje... con un folio" **<<PENDIENTE: objeto o atributo?>>** |
| **PersonalRecepcion** | Personal que actualiza datos del centro | 1 Personal → 1 Centro (trabaja en)<br>1 Personal → * Centro (actualiza) | RG-02 | U2: "Personal administrativo... Proporciona y actualiza datos"<br>U3: RG-02 **<<PENDIENTE: actor externo?>>** |

---

## 6. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 7. Pendientes de validar

- [ ] **Folio (concepto 9):** ¿Objeto separado o atributo `String` de `SolicitudTurno`? U3 RF-07 solo dice "mostrar folio". **Marcado PENDIENTE en diagrama.**
- [ ] **PersonalRecepcion (concepto 10):** En TO-BE (U2) está en carril separado. RG-02 dice centros actualizan datos. ¿Es actor externo (no concepto del dominio) que llama API/evento? **Marcado PENDIENTE en diagrama.**
- [ ] **Multiplicidad Búsqueda → CentroSalud (resultados):** RF-02 "al menos 3 cuando existan". CA-RF-02b permite <3. ¿Permite 0? **Confirmar 0..* vs 1..*.**
- [ ] **RG-01 en modelo:** ¿Invariante en CentroSalud (`tieneDisponibilidad`) o precondición en SolicitudTurno? Afecta multiplicidad.
- [ ] **TiempoEsperaEstimado / TiempoTrasladoEstimado:** Confirmar que son atributos de CentroSalud (no objetos separados). RF-04/RF-05 dicen "mostrar... de cada centro".
- [ ] **EspecialidadMedica:** ¿Catálogo fijo (enumeración) o extensible (clase)? U2/U3 no lo especifican.
- [ ] **Ubicación del paciente:** ¿Guardar en Busqueda (por búsqueda) o en Paciente (perfil)? RF-05 necesita ubicación paciente para calcular traslado.
- [ ] **Datos personales (RNF-01/RG-03):** Qué campos exactamente son "personales" (nombre, contacto, ¿ubicación?). Pendiente P-04 en U3.
- [ ] Consultar docs/U3 sección B4 (P-01 a P-06) para resolver supuestos.