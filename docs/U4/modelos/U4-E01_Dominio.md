# U4-E01: Diagrama de Dominio (Modelo Conceptual) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rama:** `u4-martinez-jonnatan`

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RNF-01 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno en centros de salud (3 carriles) | [PENDIENTE: completar con docs/U2] |
| **Reglas del dominio (U3)** | RG-01: Turno solo con disponibilidad<br>RG-02: Datos de ocupación los provee el centro<br>RG-03: No exponer datos personales de pacientes | [PENDIENTE: completar con docs/U3] |
| **Necesidades (U3)** | N-01 a N-07 | [PENDIENTE: completar con docs/U3] |

---

## 2. Diagrama de Dominio (Mermaid)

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
        + tieneDisponibilidad : Boolean
    }

    class Ubicacion {
        <<concepto>>
        + latitud : Double
        + longitud : Double
        + direccionTexto : String
        + calcularDistancia(otra: Ubicacion) : Double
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

    class PersonalRecepcion {
        <<concepto>>
        + id : String
        + nombre : String
        + centroSalud : CentroSalud [1]
        + rol : String
    }

    %% ASOCIACIONES CON MULTIPLICIDADES JUSTIFICADAS
    
    %% Paciente realiza Búsqueda (1..* búsquedas por paciente)
    Paciente "1" -- "0..*" Busqueda : realiza >
    
    %% Búsqueda tiene una ubicación ingresada y una especialidad (1 cada una)
    Busqueda "1" -- "1" Ubicacion : usa ubicacionIngresada >
    Busqueda "1" -- "1" EspecialidadMedica : usa especialidadRequerida >
    
    %% Búsqueda produce resultados: 0..* centros (RF-02: al menos 3 cuando existan)
    Busqueda "1" -- "0..*" CentroSalud : produce resultados >
    
    %% CentroSalud tiene una ubicación (1)
    CentroSalud "1" -- "1" Ubicacion : tiene >
    
    %% CentroSalud ofrece 0..* especialidades
    CentroSalud "*" -- "*" EspecialidadMedica : ofrece >
    
    %% CentroSalud tiene un nivel de saturación (1) - RF-03
    CentroSalud "1" -- "1" NivelSaturacion : tiene >
    
    %% CentroSalud tiene tiempo de espera estimado (0..1) - RF-04: puede ser "No disponible"
    CentroSalud "1" -- "0..1" TiempoEsperaEstimado : tiene >
    
    %% CentroSalud tiene tiempo de traslado estimado desde una ubicación (0..1) - RF-05: P2, puede no calcularse
    CentroSalud "1" -- "0..1" TiempoTrasladoEstimado : calcula desde ubicacion >
    
    %% PersonalRecepcion pertenece a 1 CentroSalud
    PersonalRecepcion "1" -- "1" CentroSalud : trabaja en >
    
    %% PersonalRecepcion actualiza información del CentroSalud (RG-02)
    PersonalRecepcion "1" -- "*" CentroSalud : actualiza datos ocupación >
    
    %% Paciente solicita Turno (0..* solicitudes por paciente)
    Paciente "1" -- "0..*" SolicitudTurno : solicita >
    
    %% SolicitudTurno es para 1 CentroSalud (RG-01: solo si hay disponibilidad)
    SolicitudTurno "1" -- "1" CentroSalud : en >
    
    %% SolicitudTurno tiene 1 estado
    SolicitudTurno "1" -- "1" EstadoSolicitud : tiene >
    
    %% SolicitudTurno genera 1 folio (RF-07)
    SolicitudTurno "1" -- "1" Folio : genera >
    
    class Folio {
        <<concepto>>
        + valor : String
        + fechaGeneracion : DateTime
    }

    %% NOTAS DE MULTIPLICIDADES Y REGLAS
    note right of Busqueda : RF-01: ubicación + especialidad obligatorias\nRF-02: resultados 0..* (mín 3 si existen)\nCA-RF-02b: aviso si < 3
    note right of CentroSalud : RF-03: nivelSaturacion ∈ {BAJO, MEDIO, ALTO}\nRF-04: tiempoEsperaEstimado opcional\nRF-05: tiempoTrasladoEstimado opcional (P2)\nRG-02: datos los actualiza PersonalRecepcion
    note right of SolicitudTurno : RF-06: solo si CentroSalud.tieneDisponibilidad=true (RG-01)\nRF-07: genera folio al confirmar\nEstado: SOLICITADA → CONFIRMADA | RECHAZADA_SIN_DISPONIBILIDAD
    note right of Paciente : RNF-01 / RG-03: datos personales no expuestos públicamente\nSolo folio y datos de centro visibles para no autorizados
```

---

## 3. Glosario de conceptos y multiplicidades

| Concepto | Descripción | Multiplicidades clave | Reglas / RF asociados |
|---|---|---|---|
| **Paciente** | Persona que busca atención | 1 Paciente → 0..* Búsqueda<br>1 Paciente → 0..* SolicitudTurno | RNF-01: datos no públicos |
| **CentroSalud** | Hospital o clínica | 1 Centro → 1 Ubicación<br>1 Centro → * Especialidad<br>1 Centro → 1 NivelSaturación<br>1 Centro → 0..1 TiempoEspera<br>1 Centro → 0..1 TiempoTraslado | RF-02, RF-03, RF-04, RF-05<br>RG-02: datos los provee el centro |
| **Ubicación** | Coordenadas + texto | 1 Búsqueda → 1 Ubicación ingresada<br>1 Centro → 1 Ubicación | RF-01 (entrada), RF-05 (cálculo traslado) |
| **EspecialidadMedica** | Especialidad médica (ej. Cardiología) | 1 Búsqueda → 1 Especialidad<br>* Centro ↔ * Especialidad | RF-01 (entrada), RF-02 (filtro) |
| **NivelSaturacion** | Enumeración: BAJO, MEDIO, ALTO | 1 Centro → 1 NivelSaturacion | RF-03 (obligatorio) |
| **Busqueda** | Evento de búsqueda del paciente | 1 Búsqueda → 1 Ubicación + 1 Especialidad<br>1 Búsqueda → 0..* Centro (resultados) | RF-01, RF-02 |
| **SolicitudTurno** | Solicitud de turno registrada | 1 Paciente → 0..* Solicitud<br>1 Solicitud → 1 Centro<br>1 Solicitud → 1 Estado<br>1 Solicitud → 1 Folio | RF-06 (condición disponibilidad)<br>RF-07 (folio)<br>RG-01 |
| **PersonalRecepcion** | Personal que actualiza datos del centro | 1 Personal → 1 Centro<br>1 Personal → * Centro (actualiza) | RG-02 |

---

## 4. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-martinez-jonnatan]

---

## 5. Pendientes de validar

- [ ] **Multiplicidad Búsqueda → CentroSalud (resultados):** RF-02 dice "al menos 3 cuando existan". ¿El dominio permite 0 resultados? CA-RF-02b sugiere que sí (menos de 3). Confirmar 0..* vs 1..*.
- [ ] **TiempoEsperaEstimado y TiempoTrasladoEstimado:** ¿Son atributos de CentroSalud o objetos de valor separados? En Mermaid los puse como asociaciones 0..1. Validar con Clases.
- [ ] **RG-01 (turno solo con disponibilidad):** ¿Se modela como precondición en SolicitudTurno o como invariante en CentroSalud? Afecta multiplicidad SolicitudTurno → CentroSalud.
- [ ] **PersonalRecepcion:** ¿Es actor del sistema o parte del dominio? En TO-BE está en carril separado. Si es actor externo que alimenta datos, quizás no va en el diagrama de dominio.
- [ ] **Folio:** ¿Es un objeto separado o solo un atributo String de SolicitudTurno? RF-07 dice "mostrar folio", no necesariamente persistir objeto Folio.
- [ ] **EspecialidadMedica:** ¿Catálogo fijo o extensible? Afecta si es enumeración o clase.
- [ ] **Ubicación del paciente vs Centro:** Para cálculo de traslado (RF-05) se necesita ambas. ¿Guardar ubicación del paciente en Busqueda o en Paciente?
- [ ] **Datos personales (RNF-01/RG-03):** El dominio muestra Paciente con nombre/contacto. ¿Qué campos exactamente son "personales" y cuáles pueden mostrarse? Pendiente P-04 en U3.
- [ ] Consultar docs/U3 sección B4 (P-01 a P-06) y reglas RG-01 a RG-03 para confirmar supuestos.