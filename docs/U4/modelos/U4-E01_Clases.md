# U4-E01: Diagrama de Clases — XALTIL.

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-12-01  
**Autor:** Ortiz Saucedo Jesús Adan (Desarrollo)
**Rama:** `u4-Jesus-Ortiz`

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01 a RF-07, RNF-01 | Documentado en `docs/U3` |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles: Paciente/familiar, Personal recepción/admin, Sistema XALTIL) | Documentado en `docs/U2` |
| **Dominio (U4-E01_Dominio.md)** | Conceptos, asociaciones, multiplicidades y reglas RG-01, RG-02, RG-03 | Alineado |
| **Secuencia (U4-E01_Secuencia.md)** | Mensajes y operaciones de búsqueda y solicitud de turno | Alineado |

---

## 2. Diagrama de Clases (Mermaid) 

```mermaid
classDiagram
    class NivelSaturacion {
        <<enumeration>>
        BAJO
        MEDIO
        ALTO
    }

    class EstadoSolicitud {
        <<enumeration>>
        SOLICITADA
        CONFIRMADA
        RECHAZADA_SIN_DISPONIBILIDAD
        CANCELADA
    }

    class Paciente {
        -String id
        -String nombre
        -String contacto
        +getId() String
        +getNombre() String
    }

    class Ubicacion {
        -Double latitud
        -Double longitud
        -String direccionTexto
        +esValida() Boolean
    }

    class EspecialidadMedica {
        -String codigo
        -String nombre
        -String descripcion
    }

    class CentroSalud {
        -String id
        -String nombre
        -Boolean tieneDisponibilidad
        -Integer tiempoEsperaEstimado
        -Integer tiempoTrasladoEstimado
        -DateTime ultimaActualizacion
        +hayDisponibilidad() Boolean
        +obtenerSaturacion() NivelSaturacion
        +actualizarOcupacion(NivelSaturacion nivel, Boolean disponible, Integer esperaEstimada) void
    }

    class Busqueda {
        -String id
        -DateTime fechaHora
        +getResultados() List~CentroSaludDTO~
    }

    class SolicitudTurno {
        -String folio
        -DateTime fechaHoraSolicitud
        -EstadoSolicitud estado
        +confirmar(String folioGenerado) void
        +rechazarSinDisponibilidad() void
    }

    class ResultadoValidacion {
        -Boolean valido
        -String mensajeError
    }

    class CentroSaludDTO {
        -String id
        -String nombre
        -String direccion
        -NivelSaturacion nivelSaturacion
        -Integer tiempoEsperaEstimado
        -Integer tiempoTrasladoEstimado
        -Boolean tieneDisponibilidad
    }

    class CalculadorTraslado {
        +estimarTraslado(Ubicacion origen, Ubicacion destino) Integer
    }

    class BuscadorCentros {
        +validarEntrada(Ubicacion ubicacion, EspecialidadMedica especialidad) ResultadoValidacion
        +buscar(Ubicacion ubicacion, EspecialidadMedica especialidad) List~CentroSaludDTO~
    }

    class GestorTurnos {
        +solicitarTurno(String pacienteId, String centroSaludId) SolicitudTurno
        -generarFolio() String
    }

    Paciente "1" --> "0..*" Busqueda : realiza
    Busqueda "1" --> "1" Ubicacion : usaUbicacionIngresada
    Busqueda "1" --> "1" EspecialidadMedica : usaEspecialidadRequerida
    Busqueda "1" --> "0..*" CentroSaludDTO : produce
    CentroSalud "1" --> "1" Ubicacion : ubicadaEn
    CentroSalud "1" --> "0..*" EspecialidadMedica : ofrece
    CentroSalud "1" --> "1" NivelSaturacion : tieneSaturacion
    Paciente "1" --> "0..*" SolicitudTurno : solicita
    CentroSalud "1" --> "0..*" SolicitudTurno : recibeSolicitudes
    SolicitudTurno "1" --> "1" EstadoSolicitud : tieneEstado
    BuscadorCentros --> ResultadoValidacion : retorna
    BuscadorCentros --> CentroSalud : consulta
    BuscadorCentros --> CalculadorTraslado : calculaTraslado
    BuscadorCentros --> CentroSaludDTO : construye
    GestorTurnos --> CentroSalud : verificaDisponibilidad
    GestorTurnos --> SolicitudTurno : creaYRegistra

```

## 3. Objeto concreto 

- **Instancia de `CentroSalud`:**
  - `id`: `"CS-01"`
  - `nombre`: `"Clínica San Pedro Centro"`
  - `ubicacion`: `Ubicacion(latitud = 25.7581, longitud = -102.9842, direccionTexto = "Zona Centro, San Pedro, Coahuila")`
  - `especialidades`: `["MED-GEN - Medicina General", "PED - Pediatría"]`
  - `nivelSaturacion`: `MEDIO`
  - `tiempoEsperaEstimado`: `35`
  - `tiempoTrasladoEstimado`: `12`
  - `tieneDisponibilidad`: `true`
  - `ultimaActualizacion`: `"2026-12-01T01:45:00"`

- **Instancia de `SolicitudTurno` confirmada:**
  - `folio`: `"XLT-20261201-0001"`
  - `fechaHoraSolicitud`: `"2026-12-01T01:46:00"`
  - `estado`: `CONFIRMADA`
  - `paciente`: `Paciente(id = "PAC-109", nombre = "Jesús Adán Ortiz Saucedo", contacto = "872-000-0000")` *(interno; no expuesto públicamente por RNF-01 / RG-03)*
  - `centroSalud`: `"CS-01"`

---

## 4. Diccionario Breve

| Elemento | Tipo | Descripción | Regla / RF |
| :--- | :--- | :--- | :--- |
| `Paciente` | Entidad | Persona que consulta centros o solicita turno; sus datos personales no se exponen públicamente. | RNF-01, RG-03 |
| `CentroSalud` | Entidad | Hospital o clínica con ubicación, especialidades, saturación, tiempos estimados y disponibilidad. | RG-02, RF-02 a RF-06 |
| `Ubicacion` | Entidad | Coordenadas (`latitud`, `longitud`) y dirección (`direccionTexto`) de usuario o centro. | RF-01, RF-05 |
| `EspecialidadMedica` | Entidad | Especialidad médica consultada y ofrecida por los centros. | RF-01, RF-02 |
| `NivelSaturacion` | Enumeración | Nivel visual de ocupación: `BAJO`, `MEDIO`, `ALTO`. | RF-03, CA-RF-03 |
| `Busqueda` | Entidad | Consulta con ubicación y especialidad para obtener centros. | RF-01, RF-02 |
| `SolicitudTurno` | Entidad | Registro de turno solicitado con folio, fecha/hora y estado. | RF-06, RF-07, RG-01 |
| `EstadoSolicitud` | Enumeración | Estados del turno: `SOLICITADA`, `CONFIRMADA`, `RECHAZADA_SIN_DISPONIBILIDAD`, `CANCELADA`. | RF-06, RF-07 |
| `CentroSaludDTO` | DTO | Datos públicos del centro sin información personal del paciente. | RF-02 a RF-05, RNF-01 |
| `BuscadorCentros` | Control | Valida la entrada y arma los resultados de búsqueda. | RF-01 a RF-05 |
| `GestorTurnos` | Control | Verifica disponibilidad, genera folio y registra o rechaza la solicitud. | RF-06, RF-07, RG-01 |
| `CalculadorTraslado` | Servicio | Calcula el tiempo estimado de traslado hacia el centro. | RF-05 |

---

## 5. Enlace al original

**Enlace al original:** [https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/u4-Jesus-Ortiz/docs/U4/modelos/U4-E01_Clases.md]

---

## 6. Pendientes de validar

- [x] Completar todas las clases con atributos tipados y operaciones con visibilidad
- [x] Alinear con Dominio (multiplicidades, asociaciones)
- [x] Alinear con Secuencia (cada mensaje = operación existente)
- [x] RG-01 implementado en GestorTurnos.solicitarTurno()
- [x] RNF-01 respetado en CentroSaludDTO (sin datos de Paciente)
- [ ] RF-05 (P2) opcional en CalculadorTraslado
