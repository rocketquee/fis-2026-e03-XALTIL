# BORRADOR — Desarrollo (Jesús Ortiz) — U4-E01 Clases, Secuencia equipo, E02 RF-03

**⚠️ BORRADOR — Cada quien lo revisa, adapta y sube desde su cuenta**  
**Fecha:** 2026-11-30  
**Para:** Jesús Adán Ortiz Saucedo (Desarrollo)  
**Rama destino:** `u4-jesus-ortiz` (crear tras merge PR #6 desde main)  
**Basado en:** Dominio actual (8 conceptos), Casos de Uso (2 UC), Secuencia individual Jonnatan (RF-01), Borrador Coordinación (trazabilidad)

---

## 1. Diagrama de Clases completo (U4-E01_Clases.md)

> **Regla:** Dominio → Clases → Secuencia coherentes. Mismos conceptos, multiplicidades, cada mensaje = operación pública (+).

### Clases de ENTIDAD (desde Dominio — 8 conceptos)

```mermaid
classDiagram
    class Paciente {
        -id : String
        -nombre : String
        -contacto : String
        +getId() String
        +getNombre() String
        +getContacto() String
    }

    class CentroSalud {
        -id : String
        -nombre : String
        -ubicacion : Ubicacion
        -especialidades : List<EspecialidadMedica>
        -nivelSaturacion : NivelSaturacion
        -tiempoEsperaEstimado : Integer
        -tiempoTrasladoEstimado : Integer
        -tieneDisponibilidad : Boolean
        +getId() String
        +getNombre() String
        +getUbicacion() Ubicacion
        +getEspecialidades() List<EspecialidadMedica>
        +getNivelSaturacion() NivelSaturacion
        +getTiempoEsperaEstimado() Integer?
        +getTiempoTrasladoEstimado() Integer?
        +hayDisponibilidad() Boolean
    }

    class Ubicacion {
        -latitud : Double
        -longitud : Double
        -direccionTexto : String
        +getLatitud() Double
        +getLongitud() Double
        +getDireccionTexto() String
        +distanciaA(Ubicacion) Double
    }

    class EspecialidadMedica {
        -codigo : String
        -nombre : String
        -descripcion : String
        +getCodigo() String
        +getNombre() String
        +getDescripcion() String
    }

    class NivelSaturacion {
        <<enumeration>>
        BAJO
        MEDIO
        ALTO
    }

    class Busqueda {
        -id : String
        -fechaHora : DateTime
        -ubicacionIngresada : Ubicacion
        -especialidadRequerida : EspecialidadMedica
        -resultados : List<CentroSalud>
        +getId() String
        +getFechaHora() DateTime
        +getUbicacionIngresada() Ubicacion
        +getEspecialidadRequerida() EspecialidadMedica
        +getResultados() List<CentroSalud>
    }

    class SolicitudTurno {
        -folio : String
        -fechaHoraSolicitud : DateTime
        -estado : EstadoSolicitud
        -paciente : Paciente
        -centroSalud : CentroSalud
        +getFolio() String
        +getFechaHoraSolicitud() DateTime
        +getEstado() EstadoSolicitud
        +getPaciente() Paciente
        +getCentroSalud() CentroSalud
    }

    class EstadoSolicitud {
        <<enumeration>>
        SOLICITADA
        CONFIRMADA
        RECHAZADA_SIN_DISPONIBILIDAD
        CANCELADA
    }

    %% Asociaciones (multiplicidades desde Dominio)
    Paciente "1" -- "0..*" Busqueda : realiza
    Busqueda "1" -- "1" Ubicacion : usa
    Busqueda "1" -- "1" EspecialidadMedica : usa
    Busqueda "1" -- "0..*" CentroSalud : produce
    CentroSalud "1" -- "1" Ubicacion : tiene
    CentroSalud "*" -- "*" EspecialidadMedica : ofrece
    CentroSalud "1" -- "1" NivelSaturacion : tiene
    Paciente "1" -- "0..*" SolicitudTurno : solicita
    SolicitudTurno "1" -- "1" CentroSalud : en
    SolicitudTurno "1" -- "1" EstadoSolicitud : tiene
```

### Clases de CONTROL / SERVICIO (nuevas — decisión de Desarrollo)

```mermaid
classDiagram
    class BuscadorCentros {
        +buscar(Ubicacion, EspecialidadMedica) ListaCentrosResultado
        +validarEntrada(Ubicacion, EspecialidadMedica) ResultadoValidacion
        -consultarCentros(Ubicacion, EspecialidadMedica) List<CentroSalud>
    }

    class GestorTurnos {
        +solicitarTurno(String centroId, Paciente) ConfirmacionTurno
        -generarFolio() String
        -verificarDisponibilidad(CentroSalud) Boolean
    }

    class CalculadorTraslado {
        +estimarTraslado(Ubicacion origen, Ubicacion destino) Integer
    }
```

### DTOs (para cruzar frontera sistema-actor)

```mermaid
classDiagram
    class CentroSaludDTO {
        -id : String
        -nombre : String
        -ubicacion : Ubicacion
        -nivelSaturacion : NivelSaturacion
        -tiempoEsperaEstimado : Integer?
        -tiempoTrasladoEstimado : Integer?
        -tieneDisponibilidad : Boolean
        +getId() String
        +getNombre() String
        +getUbicacion() Ubicacion
        +getNivelSaturacion() NivelSaturacion
        +getTiempoEsperaEstimado() Integer?
        +getTiempoTrasladoEstimado() Integer?
        +getTieneDisponibilidad() Boolean
    }

    class ListaCentrosResultado {
        -centros : List<CentroSaludDTO>
        -avisoPocosResultados : String?
        +getCentros() List<CentroSaludDTO>
        +getAvisoPocosResultados() String?
    }

    class ResultadoValidacion {
        -valido : Boolean
        -mensajeError : String?
        +isValido() Boolean
        +getMensajeError() String?
    }

    class ConfirmacionTurno {
        -folio : String
        -fechaHora : DateTime
        -centroSalud : CentroSaludDTO
        -estado : EstadoSolicitud
        +getFolio() String
        +getFechaHora() DateTime
        +getCentroSalud() CentroSaludDTO
        +getEstado() EstadoSolicitud
    }
```

### Reglas de implementación (RG en código)

| Regla | Dónde se implementa |
|---|---|
| **RG-01** (solicitud solo si disponibilidad) | `GestorTurnos.solicitarTurno()` → llama `CentroSalud.hayDisponibilidad()`; si false → lanza excepción / retorna error |
| **RG-02** (datos actualizados por centros) | `CentroSalud` atributos actualizados por proceso externo (no modelado aquí). `tieneDisponibilidad`, `nivelSaturacion`, `tiempoEsperaEstimado` son setter públicos o vía servicio de sincronización |
| **RG-03 / RNF-01** (no exponer datos paciente) | `CentroSaludDTO` **NO tiene** referencia a `Paciente`. `ConfirmacionTurno` solo expone `folio`, `fechaHora`, `centroSalud` (DTO), `estado` |

---

## 2. Objeto concreto (instancia ejemplo para validar)

> **Propósito:** Verificar que las clases, atributos y multiplicidades funcionan con datos reales.

```json
{
  "paciente": {
    "id": "PAC-001",
    "nombre": "María González López",
    "contacto": "5512345678"
  },
  "ubicacionPaciente": {
    "latitud": 19.4326,
    "longitud": -99.1332,
    "direccionTexto": "Av. Insurgentes Sur 123, CDMX"
  },
  "especialidad": {
    "codigo": "MED-GEN",
    "nombre": "Medicina General",
    "descripcion": "Atención médica primaria"
  },
  "centroSalud": {
    "id": "CS-045",
    "nombre": "Centro de Salud Tlalpan",
    "ubicacion": {
      "latitud": 19.2924,
      "longitud": -99.1442,
      "direccionTexto": "Calz. del Hueso 456, Tlalpan, CDMX"
    },
    "especialidades": [
      {"codigo": "MED-GEN", "nombre": "Medicina General"},
      {"codigo": "PED", "nombre": "Pediatría"}
    ],
    "nivelSaturacion": "MEDIO",
    "tiempoEsperaEstimado": 25,
    "tiempoTrasladoEstimado": 18,
    "tieneDisponibilidad": true
  },
  "busqueda": {
    "id": "BUS-20261129-001",
    "fechaHora": "2026-11-29T10:15:00",
    "ubicacionIngresada": { "latitud": 19.4326, "longitud": -99.1332, "direccionTexto": "Av. Insurgentes Sur 123, CDMX" },
    "especialidadRequerida": { "codigo": "MED-GEN", "nombre": "Medicina General" },
    "resultados": [ "CS-045", "CS-067", "CS-089" ]
  },
  "solicitudTurno": {
    "folio": "XLT-20261129-0042",
    "fechaHoraSolicitud": "2026-11-29T10:20:00",
    "estado": "CONFIRMADA",
    "paciente": "PAC-001",
    "centroSalud": "CS-045"
  }
}
```

---

## 3. Diccionario de datos (U4-E01_Diccionario.md)

> **Formato sugerido:** Una tabla por clase (entidad, control, DTO) con atributo, tipo, visibilidad, reglas, origen (Dominio/RF/RG).

| Clase | Atributo | Tipo | Vis | Reglas / Restricciones | Origen |
|---|---|---|---|---|---|
| Paciente | id | String | - | Único, no nulo | Dominio |
| Paciente | nombre | String | - | No nulo, 1..100 chars | Dominio |
| Paciente | contacto | String | - | Tel/email, validar formato | Dominio |
| CentroSalud | id | String | - | Único, no nulo | Dominio |
| CentroSalud | nombre | String | - | No nulo | Dominio |
| CentroSalud | ubicacion | Ubicacion | - | 1..1 (composición) | Dominio |
| CentroSalud | especialidades | List<EspecialidadMedica> | - | 0..* (asociación) | Dominio |
| CentroSalud | nivelSaturacion | NivelSaturacion | - | 1..1, enum {BAJO,MEDIO,ALTO} | Dominio, RF-03 |
| CentroSalud | tiempoEsperaEstimado | Integer | - | 0..1, null = "No disponible" | Dominio, RF-04 |
| CentroSalud | tiempoTrasladoEstimado | Integer | - | 0..1, null = no calculado (P2) | Dominio, RF-05 |
| CentroSalud | tieneDisponibilidad | Boolean | - | 1..1, RG-01 condiciona SolicitudTurno | Dominio, RG-01 |
| Ubicacion | latitud | Double | - | -90..90 | Dominio |
| Ubicacion | longitud | Double | - | -180..180 | Dominio |
| Ubicacion | direccionTexto | String | - | No nulo | Dominio |
| EspecialidadMedica | codigo | String | - | Único, catálogo (ver Pendiente #3) | Dominio |
| EspecialidadMedica | nombre | String | - | No nulo | Dominio |
| EspecialidadMedica | descripcion | String | - | Opcional | Dominio |
| Busqueda | id | String | - | Único, timestamp | Dominio |
| Busqueda | fechaHora | DateTime | - | Auto al crear | Dominio |
| Busqueda | ubicacionIngresada | Ubicacion | - | 1..1 (RF-01 obligatorio) | Dominio, RF-01 |
| Busqueda | especialidadRequerida | EspecialidadMedica | - | 1..1 (RF-01 obligatorio) | Dominio, RF-01 |
| Busqueda | resultados | List<CentroSalud> | - | 0..* (RF-02: ≥3 si existen) | Dominio, RF-02 |
| SolicitudTurno | folio | String | - | Único, generado por GestorTurnos | Dominio, RF-07 |
| SolicitudTurno | fechaHoraSolicitud | DateTime | - | Auto al crear | Dominio |
| SolicitudTurno | estado | EstadoSolicitud | - | 1..1, enum | Dominio |
| SolicitudTurno | paciente | Paciente | - | 1..1 | Dominio |
| SolicitudTurno | centroSalud | CentroSalud | - | 1..1 (RG-01) | Dominio, RG-01 |
| BuscadorCentros | buscar() | ListaCentrosResultado | + | Valida → consulta → arma DTOs | RF-01, RF-02 |
| BuscadorCentros | validarEntrada() | ResultadoValidacion | + | CA-RF-01a/b | RF-01 |
| GestorTurnos | solicitarTurno() | ConfirmacionTurno | + | Verifica RG-01, genera folio, crea SolicitudTurno | RF-06, RF-07 |
| GestorTurnos | generarFolio() | String | - | Formato "XLT-YYYYMMDD-NNNN" | RF-07 |
| CalculadorTraslado | estimarTraslado() | Integer | + | Minutos, usa Ubicacion.distanciaA() | RF-05 (P2) |
| CentroSaludDTO | (todos) | Ver arriba | + | **SIN** referencia a Paciente | RNF-01/RG-03 |

---

## 4. Diagrama de Secuencia de equipo completo (U4-E01_Secuencia.md)

> **Escenario principal:** Búsqueda → Lista → Solicitud → Confirmación (con alt en ambos pasos).

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CentroSalud as "CentroSalud (datos)"
    participant CalculadorTraslado
    participant GestorTurnos
    participant SolicitudTurno

    %% ==========================================
    %% PASO 1: BÚSQUEDA (RF-01, RF-02, RF-03, RF-04, RF-05)
    %% ==========================================
    rect rgb(230, 245, 230)
        note right of Paciente: Estado 01 · Inicio\nIngresa ubicación + especialidad\nPresiona "Buscar centros"
        Paciente->>BuscadorCentros: buscarCentros(ubicacion, especialidad)
        
        BuscadorCentros->>BuscadorCentros: validarEntrada(ubicacion, especialidad)
        alt [entradas válidas] CA-RF-01a
            BuscadorCentros-->>Paciente: validación exitosa
            
            BuscadorCentros->>CentroSalud: consultarCentros(ubicacion, especialidad)
            CentroSalud-->>BuscadorCentros: List<CentroSalud> (coincidentes)
            
            loop [para cada centro en resultados]
                BuscadorCentros->>CalculadorTraslado: estimarTraslado(ubicacionPaciente, centro.ubicacion)
                CalculadorTraslado-->>BuscadorCentros: tiempoTraslado (minutos)
            end
            
            BuscadorCentros->>BuscadorCentros: armar CentroSaludDTO[cada centro]
            BuscadorCentros-->>Paciente: ListaCentrosResultado {centros[], aviso?}
            
            note right of Paciente: Estado 02 · Acción\nLista ≥3 centros con:\n- Nombre, ubicación\n- Saturación (B/M/A) RF-03\n- Tiempo espera (o "No disp.") RF-04\n- Tiempo traslado (P2) RF-05\n- Disponibilidad + botón "Solicitar turno"
        else [validación fallida] CA-RF-01b
            BuscadorCentros-->>Paciente: ResultadoValidacion {valido=false, mensajeError}
            note right of Paciente: Mensaje específico:\n"Debe ingresar ubicación"\n"Debe seleccionar especialidad"
        end
    end

    %% ==========================================
    %% PASO 2: SOLICITUD TURNO (RF-06, RF-07)
    %% ==========================================
    rect rgb(230, 240, 255)
        note right of Paciente: Estado 02 → 03A/03B\nSelecciona centro con disp.\nPresiona "Solicitar turno"
        Paciente->>GestorTurnos: solicitarTurno(centroId)
        
        GestorTurnos->>CentroSalud: hayDisponibilidad(centroId)
        alt [hay disponibilidad] CA-RF-06a (RG-01)
            CentroSalud-->>GestorTurnos: true
            
            GestorTurnos->>GestorTurnos: generarFolio()
            GestorTurnos->>SolicitudTurno: new(folio, fechaHora, paciente, centro, CONFIRMADA)
            
            GestorTurnos-->>Paciente: ConfirmacionTurno {folio, fechaHora, centroDTO, CONFIRMADA}
            
            note right of Paciente: Estado 03A · Confirmación\nFolio: XLT-20261129-0042\nCentro: Centro Salud Tlalpan\nEstado: CONFIRMADA
        else [sin disponibilidad] CA-RF-06b (RG-01)
            CentroSalud-->>GestorTurnos: false
            GestorTurnos-->>Paciente: Error {mensaje: "Este centro no tiene disponibilidad", accion: "ELEGIR_OTRO"}
            
            note right of Paciente: Estado 03B · Error\n"Este centro no tiene disponibilidad"\nBotón: "Elegir otro centro" → vuelve a Estado 02
        end
    end
```

### Reglas de secuencia aplicadas:
- `alt` para ramas mutuamente excluyentes (éxito/error, hay/no hay disponibilidad)
- `loop` SOLO para repetición real (calcular traslado por cada centro)
- Cada mensaje = operación pública (+) en Clases (ver tabla abajo)

### Correspondencia Mensaje ↔ Operación en Clases

| # | Mensaje en secuencia | Clase receptora | Operación pública (+) | RF/CA |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | BuscadorCentros | `buscar(Ubicacion, EspecialidadMedica): ListaCentrosResultado` | RF-01, RF-02 |
| 2 | `validarEntrada(ubicacion, especialidad)` | BuscadorCentros | `validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` | RF-01 (CA-RF-01a/b) |
| 3 | `consultarCentros(ubicacion, especialidad)` | CentroSalud (datos) | `consultarPorUbicacionYEspecialidad(Ubicacion, EspecialidadMedica): List<CentroSalud>` | RF-02 |
| 4 | `estimarTraslado(origen, destino)` | CalculadorTraslado | `estimarTraslado(Ubicacion, Ubicacion): Integer` | RF-05 (P2) |
| 5 | `armar CentroSaludDTO` | BuscadorCentros | (interno, usa constructores DTO) | RF-02, RF-03, RF-04, RF-05 |
| 6 | `solicitarTurno(centroId)` | GestorTurnos | `solicitarTurno(String, Paciente): ConfirmacionTurno` | RF-06, RF-07 |
| 7 | `hayDisponibilidad(centroId)` | CentroSalud | `hayDisponibilidad(): Boolean` | RG-01, RF-06 |
| 8 | `generarFolio()` | GestorTurnos | `generarFolio(): String` | RF-07 |
| 9 | `new SolicitudTurno(...)` | SolicitudTurno | Constructor | RF-06, RF-07 |
| 10 | `ConfirmacionTurno {folio, ...}` | GestorTurnos | (retorno implícito en solicitarTurno) | RF-07 |

---

## 5. E02 Individual: RF-03 (Saturación Bajo/Medio/Alto)

> **Basado en:** Dominio (`CentroSalud.nivelSaturacion : NivelSaturacion`), UC-01, RF-03, CA-RF-03.

### Estructura para `U4-E02_Ortiz_Jesus_Secuencia.md`:

```markdown
# U4-E02: Diagrama de Secuencia Individual — Saturación de centros (RF-03)
**Autor:** Ortiz Saucedo Jesús Adán (Desarrollo) | Rama: u4-jesus-ortiz

## 1. Referencias
- RF principal: RF-03 (mostrar nivel saturación: Bajo, Medio, Alto)
- CA: CA-RF-03 (cada centro muestra "Bajo", "Medio" o "Alto")
- Dominio: CentroSalud.nivelSaturacion : NivelSaturacion (enum)
- Capacidad: CAP-02 Consulta información

## 2. Escenario
**Objetivo:** El paciente ve el nivel de saturación de cada centro en la lista para priorizar los menos saturados.
**Actor:** Paciente / Familiar
**Precondición:** Búsqueda ejecutada, centros coincidentes obtenidos.

## 3. Diagrama Mermaid (alt para cada centro: tiene nivel / no tiene — aunque RF-03 dice obligatorio)
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CentroSalud as "CentroSalud (datos)"

    rect rgb(230,245,230)
        note right of Paciente: Estado 02 · Lista resultados\n(ya tiene centros de RF-01/02)
        Paciente->>BuscadorCentros: (vista lista)
        BuscadorCentros->>CentroSalud: obtenerNivelSaturacion(centroId)
        alt [centro tiene nivel] CA-RF-03
            CentroSalud-->>BuscadorCentros: NivelSaturacion (BAJO/MEDIO/ALTO)
            BuscadorCentros-->>Paciente: muestra badge "Bajo" / "Medio" / "Alto" en fila
        else [centro sin nivel — caso borde]
            CentroSalud-->>BuscadorCentros: null
            BuscadorCentros-->>Paciente: muestra "Sin dato" (no debería pasar, RF-03 obligatorio)
        end
    end
```

### Propuestas de operaciones para Clases:
| Mensaje | Operación | RF/CA |
|---|---|---|
| `obtenerNivelSaturacion(centroId)` | `CentroSalud.getNivelSaturacion(): NivelSaturacion` | RF-03, CA-RF-03 |

### Diccionario de datos:
| Elemento | Tipo (dominio) | Reglas |
|---|---|---|
| nivelSaturacion | NivelSaturacion (enum) | Obligatorio 1..1. Valores: BAJO, MEDIO, ALTO. Viene de RG-02 (centro actualiza). |

### Pendientes de validar:
- [ ] ¿El nivel se calcula automáticamente (ocupación/capacidad) o lo ingresa el centro manual? (RG-02)
- [ ] Coherencia con Clases: `CentroSalud.getNivelSaturacion()` existe y retorna enum.

---

## 6. Checklist para tu PR (u4-jesus-ortiz)

- [ ] `docs/U4/modelos/U4-E01_Clases.md` completo (entidades, control, DTOs, asociaciones, multiplicidades)
- [ ] `docs/U4/modelos/U4-E01_Diccionario.md` creado
- [ ] `docs/U4/modelos/U4-E01_Secuencia.md` completo (escenario principal con alt/loop, tabla mensaje↔operación)
- [ ] `docs/U4/modelos/individuales/U4-E02_Ortiz_Jesus_Secuencia.md` creado (RF-03)
- [ ] Objeto concreto (instancia ejemplo) incluido en Clases o archivo aparte
- [ ] Verificar: cada mensaje en Secuencia = operación pública en Clases
- [ ] Verificar: multiplicidades en Clases = Dominio
- [ ] Verificar: RG-01 implementado en `GestorTurnos.solicitarTurno()`
- [ ] Verificar: RNF-01 respetado (DTOs sin datos Paciente)
- [ ] Diagramas Mermaid renderizan en GitHub
- [ ] Enlace al original en cada archivo
- [ ] E04 bitácora en `gestion/Bitacoras/U4/U4-E04_Ortiz_Jesus_Bitacora.pdf`
- [ ] PR a main, revisor asignado (Jonnatan según README)
- [ ] NO merge propio, NO force push