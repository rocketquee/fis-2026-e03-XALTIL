# U4-E01: Diagrama de Clases — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis) — *Nota: Clases le corresponde a Desarrollo (Jesús), pero Análisis prepara la plantilla base*  
**Rama:** `u4-martinez-jonnatan`

> **IMPORTANTE:** Este diagrama lo completará **Desarrollo (Jesús Adán Ortiz)**. Análisis entrega la estructura base alineada con el Dominio. Cada mensaje de la Secuencia debe existir como operación en Clases.

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01 a RF-07, RNF-01 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles) | [PENDIENTE: completar con docs/U2] |
| **Dominio (U4-E01_Dominio.md)** | Conceptos, asociaciones, multiplicidades | [PENDIENTE: alinear con Dominio] |
| **Secuencia (U4-E01_Secuencia.md)** | Mensajes ↔ Operaciones | [PENDIENTE: alinear con Secuencia] |

---

## 2. Diagrama de Clases (Mermaid)

```mermaid
classDiagram
    %% ==========================================
    %% CLASES DE ENTIDAD / DOMINIO
    %% ==========================================
    
    class Paciente {
        - id: String
        - nombre: String
        - contacto: String
        - ubicacionActual: Ubicacion
        + buscarCentros(ubicacion: Ubicacion, especialidad: EspecialidadMedica): List~CentroSaludDTO~
        + solicitarTurno(centroId: String): SolicitudTurno
        + consultarSolicitud(folio: String): SolicitudTurno
    }

    class CentroSalud {
        - id: String
        - nombre: String
        - ubicacion: Ubicacion
        - especialidades: List~EspecialidadMedica~
        - nivelSaturacion: NivelSaturacion
        - tiempoEsperaEstimado: Integer
        - tieneDisponibilidad: Boolean
        + actualizarDisponibilidad(disponible: Boolean): void
        + actualizarSaturacion(nivel: NivelSaturacion): void
        + actualizarTiempoEspera(minutos: Integer): void
        + getDTO(): CentroSaludDTO
        + hayDisponibilidad(): Boolean
    }

    class Ubicacion {
        - latitud: Double
        - longitud: Double
        - direccionTexto: String
        + calcularDistancia(otra: Ubicacion): Double
        + esValida(): Boolean
    }

    class EspecialidadMedica {
        - codigo: String
        - nombre: String
        - descripcion: String
    }

    class NivelSaturacion {
        <<enumeration>>
        BAJO
        MEDIO
        ALTO
    }

    class SolicitudTurno {
        - folio: String
        - fechaHoraSolicitud: DateTime
        - estado: EstadoSolicitud
        - paciente: Paciente
        - centroSalud: CentroSalud
        + confirmar(): void
        + rechazarSinDisponibilidad(): void
        + getFolio(): String
        + getEstado(): EstadoSolicitud
    }

    class EstadoSolicitud {
        <<enumeration>>
        SOLICITADA
        CONFIRMADA
        RECHAZADA_SIN_DISPONIBILIDAD
        CANCELADA
    }

    %% ==========================================
    %% CLASES DE CONTROL / SERVICIO
    %% ==========================================
    
    class BuscadorCentros {
        + buscar(ubicacion: Ubicacion, especialidad: EspecialidadMedica): List~CentroSaludDTO~
        + validarEntrada(ubicacion: Ubicacion, especialidad: EspecialidadMedica): ResultadoValidacion
    }

    class GestorTurnos {
        + solicitarTurno(paciente: Paciente, centroId: String): SolicitudTurno
        + verificarDisponibilidad(centroId: String): Boolean
        + generarFolio(): String
    }

    class CalculadorTraslado {
        + estimarTraslado(origen: Ubicacion, destino: Ubicacion): Integer
        + disponible(): Boolean
    }

    %% ==========================================
    %% DTOs / VISTAS (para RF-02, RF-03, RF-04, RF-05)
    %% ==========================================
    
    class CentroSaludDTO {
        - id: String
        - nombre: String
        - ubicacion: Ubicacion
        - nivelSaturacion: NivelSaturacion
        - tiempoEsperaEstimado: Integer
        - tiempoTrasladoEstimado: Integer
        - tieneDisponibilidad: Boolean
        + getNivelSaturacionTexto(): String
        + getTiempoEsperaTexto(): String
        + getTiempoTrasladoTexto(): String
    }

    class ResultadoValidacion {
        - valido: Boolean
        - mensajeError: String
        + esValido(): Boolean
        + getMensaje(): String
    }

    %% ==========================================
    %% RELACIONES CON VISIBILIDAD Y MULTIPLICIDADES
    %% ==========================================
    
    %% Paciente usa BuscadorCentros y GestorTurnos
    Paciente --> BuscadorCentros : usa
    Paciente --> GestorTurnos : usa
    
    %% BuscadorCentros conoce CentroSalud (lee datos)
    BuscadorCentros --> CentroSalud : consulta >
    
    %% BuscadorCentros usa CalculadorTraslado (RF-05)
    BuscadorCentros --> CalculadorTraslado : usa
    
    %% GestorTurnos conoce CentroSalud (verifica disponibilidad RG-01)
    GestorTurnos --> CentroSalud : verifica >
    
    %% GestorTurnos crea SolicitudTurno
    GestorTurnos --> SolicitudTurno : crea >
    
    %% SolicitudTurno pertenece a Paciente y CentroSalud
    SolicitudTurno --> Paciente : pertenece a [1]
    SolicitudTurno --> CentroSalud : en [1]
    
    %% CentroSalud tiene Ubicacion, Especialidades, NivelSaturacion
    CentroSalud --> Ubicacion : tiene [1]
    CentroSalud --> EspecialidadMedica : ofrece [*]
    CentroSalud --> NivelSaturacion : tiene [1]
    
    %% CentroSaludDTO compila datos de CentroSalud + CalculadorTraslado
    CentroSaludDTO <-- CentroSalud : compila datos de
    CentroSaludDTO <-- CalculadorTraslado : incluye traslado de
    
    %% BuscadorCentros retorna List<CentroSaludDTO>
    BuscadorCentros ..> CentroSaludDTO : retorna
    
    %% NOTAS DE REGLAS Y RF
    note right of BuscadorCentros : RF-01: validarEntrada() → CA-RF-01a/b\nRF-02: buscar() retorna ≥3 o aviso\nRF-03: DTO incluye nivelSaturacion\nRF-04: DTO incluye tiempoEspera o \"No disponible\"\nRF-05: DTO incluye tiempoTraslado (P2)
    note right of GestorTurnos : RF-06: solicitarTurno() verifica hayDisponibilidad() (RG-01)\nCA-RF-06a: éxito → CONFIRMADA\nCA-RF-06b: sin disp. → RECHAZADA_SIN_DISPONIBILIDAD\nRF-07: generarFolio() en confirmar()
    note right of CentroSalud : RG-02: actualizar*() los llama PersonalRecepcion (actor externo)\nRF-03/04/05: getDTO() expone solo datos permitidos (RNF-01)
    note right of CalculadorTraslado : RF-05 (P2): estimarTraslado() puede no estar disponible\nCA-RF-05b: ubicación inválida → error
    note right of CentroSaludDTO : RNF-01: NO incluye datos de Paciente\nSolo datos de centro + saturación + tiempos
```

---

## 3. Objeto concreto (ejemplo)

```mermaid
objectDiagram
    object "paciente1 : Paciente" {
        id = "PAC-2026-001"
        nombre = "María González"
        contacto = "maria@email.com"
    }
    
    object "busqueda1 : BuscadorCentros" {}
    
    object "centro1 : CentroSalud" {
        id = "CS-001"
        nombre = "Hospital Central"
        nivelSaturacion = MEDIO
        tiempoEsperaEstimado = 45
        tieneDisponibilidad = true
    }
    
    object "centro2 : CentroSalud" {
        id = "CS-002"
        nombre = "Clínica Norte"
        nivelSaturacion = BAJO
        tiempoEsperaEstimado = 15
        tieneDisponibilidad = true
    }
    
    object "centro3 : CentroSalud" {
        id = "CS-003"
        nombre = "Hospital Sur"
        nivelSaturacion = ALTO
        tiempoEsperaEstimado = 120
        tieneDisponibilidad = false
    }
    
    object "dto1 : CentroSaludDTO" {
        id = "CS-001"
        nombre = "Hospital Central"
        nivelSaturacion = MEDIO
        tiempoEsperaEstimado = 45
        tiempoTrasladoEstimado = 12
        tieneDisponibilidad = true
    }
    
    object "dto2 : CentroSaludDTO" {
        id = "CS-002"
        nombre = "Clínica Norte"
        nivelSaturacion = BAJO
        tiempoEsperaEstimado = 15
        tiempoTrasladoEstimado = 8
        tieneDisponibilidad = true
    }
    
    object "dto3 : CentroSaludDTO" {
        id = "CS-003"
        nombre = "Hospital Sur"
        nivelSaturacion = ALTO
        tiempoEsperaEstimado = 120
        tiempoTrasladoEstimado = 20
        tieneDisponibilidad = false
    }
    
    object "solicitud1 : SolicitudTurno" {
        folio = "XLT-20261129-0042"
        estado = CONFIRMADA
    }
    
    paciente1 --> busqueda1 : busca
    busqueda1 --> dto1 : retorna
    busqueda1 --> dto2 : retorna
    busqueda1 --> dto3 : retorna
    paciente1 --> solicitud1 : solicita turno en CS-002
    solicitud1 --> centro2 : en
```

---

## 4. Diccionario breve de clases

| Clase | Responsabilidad | RF cubiertos | Visibilidad clave |
|---|---|---|---|
| **Paciente** | Actor principal; inicia búsqueda y solicita turno | RF-01, RF-02, RF-06, RF-07 | +buscarCentros(), +solicitarTurno() |
| **CentroSalud** | Entidad central; expone datos de saturación, espera, disponibilidad | RF-02, RF-03, RF-04, RF-05, RF-06 | +getDTO(), +hayDisponibilidad(), +actualizar*() |
| **BuscadorCentros** | Controlador de búsqueda; valida entrada, compone DTOs | RF-01, RF-02, RF-03, RF-04, RF-05 | +buscar(), +validarEntrada() |
| **GestorTurnos** | Controlador de turnos; verifica disponibilidad, genera folio | RF-06, RF-07 | +solicitarTurno(), +verificarDisponibilidad(), +generarFolio() |
| **CalculadorTraslado** | Servicio de cálculo de tiempo de traslado (P2) | RF-05 | +estimarTraslado(), +disponible() |
| **CentroSaludDTO** | Vista de solo lectura para el paciente (RNF-01) | RF-02, RF-03, RF-04, RF-05 | Solo getters, sin datos de paciente |
| **SolicitudTurno** | Registro de la solicitud con folio y estado | RF-06, RF-07 | +confirmar(), +rechazarSinDisponibilidad(), +getFolio() |

---

## 5. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-martinez-jonnatan]

---

## 6. Pendientes de validar (para Desarrollo que complete este diagrama)

- [ ] **Alineación con Dominio:** Cada asociación y multiplicidad del Dominio debe reflejarse aquí (atributos de navegación, tipos de colección).
- [ ] **Operaciones para Secuencia:** Cada mensaje en `U4-E01_Secuencia.md` debe existir como operación pública (+) en la clase correspondiente.
- [ ] **Atributos con tipo:** Confirmar todos los tipos (String, Integer, Double, DateTime, Boolean, List~T~, enumeraciones).
- [ ] **Visibilidad:** Atributos `-` (private), operaciones `+` (public). ¿Hay `#` (protected)?
- [ ] **RG-01 en código:** `GestorTurnos.solicitarTurno()` debe llamar `CentroSalud.hayDisponibilidad()` antes de crear `SolicitudTurno`.
- [ ] **RNF-01 en DTO:** `CentroSaludDTO` no debe tener referencia a `Paciente` ni datos personales.
- [ ] **RF-05 (P2) opcional:** `CalculadorTraslado.disponible()` retorna false si servicio de mapas no responde; DTO muestra "No disponible".
- [ ] **PersonalRecepcion:** ¿Es clase en el sistema o actor externo? Si externo, las operaciones `actualizar*()` en CentroSalud son llamadas desde fuera (API/evento).
- [ ] **Validación RF-01:** `BuscadorCentros.validarEntrada()` retorna `ResultadoValidacion` con mensaje específico (qué falta: ubicación o especialidad).
- [ ] **Manejo de errores:** ¿Excepciones o objetos resultado? Definir convención.
- [ ] Consultar docs/U3 criterios de aceptación (sección F) para cada operación.