# U4-E01: Diagrama de Secuencia (Escenario Principal) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis) — *Nota: Secuencia principal la elabora Desarrollo (Jesús), Análisis prepara plantilla base*  
**Rama:** `u4-martinez-jonnatan`

> **IMPORTANTE:** Este diagrama lo completará **Desarrollo (Jesús Adán Ortiz)**. Debe cubrir el **recorrido prioritario completo** (búsqueda → lista → solicitud → confirmación). Cada mensaje debe existir como operación en `U4-E01_Clases.md`. Usar `alt` para resultado/error, `loop` solo si hay repetición real.

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles: Paciente, Sistema XALTIL, Personal Recepción) | [PENDIENTE: completar con docs/U2] |
| **Boceto U3 (Prototipo)** | Estados 01 → 02 → 03A (éxito) / 03B (error) → 04 | [PENDIENTE: completar con docs/U3/Prototipo] |
| **Clases (U4-E01_Clases.md)** | Operaciones: BuscadorCentros.buscar(), validarEntrada(), GestorTurnos.solicitarTurno(), verificarDisponibilidad(), generarFolio(), CentroSalud.hayDisponibilidad(), getDTO() | [PENDIENTE: alinear con Clases] |

---

## 2. Escenario principal: "Búsqueda, selección y solicitud de turno con disponibilidad"

**Actores:** Paciente (inicia), Sistema XALTIL (BuscadorCentros, GestorTurnos, CalculadorTraslado), CentroSalud (datos)  
**Precondición:** Existen centros de salud registrados con datos de saturación actualizados (RG-02)  
**Postcondición:** SolicitudTurno CONFIRMADA con folio generado (RF-07)

---

## 3. Diagrama de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CalculadorTraslado
    participant CentroSalud as "CentroSalud (datos)"
    participant GestorTurnos
    participant SolicitudTurno

    %% ==========================================
    %% PASO 1: BÚSQUEDA (RF-01, RF-02)
    %% ==========================================
    
    rect rgb(240, 248, 255)
        note right of Paciente: Estado 01 · Inicio (Boceto U3)\nIngresa ubicación y especialidad
        Paciente->>BuscadorCentros: buscarCentros(ubicacion, especialidad)
        
        alt [validación exitosa] CA-RF-01a
            BuscadorCentros->>BuscadorCentros: validarEntrada(ubicacion, especialidad)
            BuscadorCentros-->>Paciente: ResultadoValidacion {valido=true}
            
            %% Consulta centros que coinciden
            BuscadorCentros->>CentroSalud: consultarCentros(ubicacion, especialidad)
            CentroSalud-->>BuscadorCentros: List<CentroSalud> candidatos
            
            %% Para cada centro: calcular traslado (RF-05, P2)
            loop por cada centro candidato
                BuscadorCentros->>CalculadorTraslado: estimarTraslado(ubicacionPaciente, centro.ubicacion)
                alt servicio disponible
                    CalculadorTraslado-->>BuscadorCentros: tiempoMinutos
                else servicio no disponible
                    CalculadorTraslado-->>BuscadorCentros: null / error
                end
            end
            
            %% Compone DTOs con saturación, espera, traslado, disponibilidad
            BuscadorCentros->>BuscadorCentros: construirDTOs(centros, tiemposTraslado)
            BuscadorCentros-->>Paciente: List<CentroSaludDTO> (RF-02, RF-03, RF-04, RF-05)
            
            note right of Paciente: Estado 02 · Acción (Boceto U3)\nLista centros con saturación, espera, traslado\nBotón "Solicitar turno" por centro
        else [validación fallida] CA-RF-01b
            BuscadorCentros->>BuscadorCentros: validarEntrada(ubicacion, especialidad)
            BuscadorCentros-->>Paciente: ResultadoValidacion {valido=false, mensajeError}
            note right of Paciente: Texto: "Falta ubicación" o "Falta especialidad"
        end
    end

    %% ==========================================
    %% PASO 2: SELECCIÓN Y SOLICITUD DE TURNO (RF-06, RF-07)
    %% ==========================================
    
    rect rgb(255, 248, 240)
        note right of Paciente: Usuario selecciona centro con disponibilidad\nPresiona "Solicitar turno"
        Paciente->>GestorTurnos: solicitarTurno(centroId)
        
        alt [centro tiene disponibilidad] CA-RF-06a (RG-01)
            GestorTurnos->>CentroSalud: hayDisponibilidad(centroId)
            CentroSalud-->>GestorTurnos: true
            
            GestorTurnos->>GestorTurnos: generarFolio()
            GestorTurnos->>SolicitudTurno: new SolicitudTurno(folio, paciente, centro, CONFIRMADA)
            SolicitudTurno-->>GestorTurnos: solicitudCreada
            
            GestorTurnos-->>Paciente: Confirmación {folio, estado=CONFIRMADA}
            
            note right of Paciente: Estado 03A · Éxito (Boceto U3)\nMensaje: "Turno confirmado"\nFolio: XLT-20261129-XXXX
            
        else [centro SIN disponibilidad] CA-RF-06b (RG-01)
            GestorTurnos->>CentroSalud: hayDisponibilidad(centroId)
            CentroSalud-->>GestorTurnos: false
            
            GestorTurnos-->>Paciente: Error {mensaje: "Este centro no tiene disponibilidad", accion: "Elegir otro centro"}
            
            note right of Paciente: Estado 03B · Error (Boceto U3)\nAviso en texto + botón "Elegir otro centro"\nRegresa a Estado 02
        end
    end

    %% ==========================================
    %% PASO 3: CONSULTA POSTERIOR CON FOLIO (Provisional, sin RF propio)
    %% ==========================================
    
    rect rgb(240, 255, 240)
        note right of Paciente: Estado 04 · Consulta (Boceto U3, provisional)\nUsuario ingresa folio para ver estado
        Paciente->>GestorTurnos: consultarSolicitud(folio)
        GestorTurnos->>SolicitudTurno: buscarPorFolio(folio)
        SolicitudTurno-->>GestorTurnos: solicitud
        GestorTurnos-->>Paciente: Estado de la solicitud (CONFIRMADA, etc.)
    end
```

---

## 4. Tabla de mensajes ↔ Operaciones en Clases

| # | Mensaje | De → A | Operación en Clases (U4-E01_Clases.md) | RF / CA |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Paciente → BuscadorCentros | `BuscadorCentros.buscar()` | RF-01, RF-02 |
| 2 | `validarEntrada(ubicacion, especialidad)` | BuscadorCentros → BuscadorCentros | `BuscadorCentros.validarEntrada()` | RF-01 (CA-RF-01a/b) |
| 3 | `consultarCentros(ubicacion, especialidad)` | BuscadorCentros → CentroSalud | `CentroSalud` (consulta repositorio) | RF-02 |
| 4 | `estimarTraslado(origen, destino)` | BuscadorCentros → CalculadorTraslado | `CalculadorTraslado.estimarTraslado()` | RF-05 (CA-RF-05a/b) |
| 5 | `construirDTOs()` | BuscadorCentros → BuscadorCentros | Interno (compone `CentroSaludDTO`) | RF-02,03,04,05 |
| 6 | `solicitarTurno(centroId)` | Paciente → GestorTurnos | `GestorTurnos.solicitarTurno()` | RF-06 |
| 7 | `hayDisponibilidad(centroId)` | GestorTurnos → CentroSalud | `CentroSalud.hayDisponibilidad()` | RF-06 (RG-01) |
| 8 | `generarFolio()` | GestorTurnos → GestorTurnos | `GestorTurnos.generarFolio()` | RF-07 |
| 9 | `new SolicitudTurno(...)` | GestorTurnos → SolicitudTurno | Constructor `SolicitudTurno` | RF-06, RF-07 |
| 10 | `consultarSolicitud(folio)` | Paciente → GestorTurnos | `GestorTurnos.consultarSolicitud()` | Provisional (sin RF) |
| 11 | `buscarPorFolio(folio)` | GestorTurnos → SolicitudTurno | Repositorio `SolicitudTurno` | Provisional |

---

## 5. Escenario alternativo: "Búsqueda con menos de 3 resultados" (CA-RF-02b)

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CentroSalud
    
    Paciente->>BuscadorCentros: buscarCentros(ubicacion, especialidad)
    BuscadorCentros->>BuscadorCentros: validarEntrada(...) --> valido=true
    BuscadorCentros->>CentroSalud: consultarCentros(...)
    CentroSalud-->>BuscadorCentros: List<CentroSalud> (size < 3, ej. 1)
    BuscadorCentros->>BuscadorCentros: construirDTOs(...)  %% incluye aviso "pocos resultados"
    BuscadorCentros-->>Paciente: List<CentroSaludDTO> + mensaje "Pocos resultados disponibles"
    note right of Paciente: Estado 02 · Lista con 1-2 centros + aviso texto
```

---

## 6. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-martinez-jonnatan]

---

## 7. Pendientes de validar

- [ ] **Coherencia con Clases:** Verificar que **cada mensaje** en este diagrama existe como operación pública (+) en la clase destino en `U4-E01_Clases.md`.
- [ ] **Loop en traslado:** El `loop por cada centro candidato` es correcto solo si RF-05 se calcula por centro. Confirmar si es batch o individual.
- [ ] **Alt vs Opt:** Usé `alt` para éxito/error (ramas mutuamente excluyentes). Correcto para CA-RF-01a/b, CA-RF-06a/b. No usar `opt` salvo que sea opcional simple.
- [ ] **Loop real:** Solo usar `loop` si hay repetición real (aquí: calcular traslado por cada centro). No usar `loop` para "reintentar".
- [ ] **Estado 04 (Consulta con folio):** Marca como "provisional, pendiente de validar" en boceto U3 (sin RF propio). Confirmar si se incluye en modelo final.
- [ ] **Personal Recepción:** En TO-BE hay carril "Personal recepción/admin" que actualiza datos (RG-02). ¿Se modela como actor en secuencia separada (actualización asíncrona)?
- [ ] **Datos de saturación/esperas:** ¿De dónde vienen en tiempo de ejecución? ¿CentroSalud los tiene como atributos actualizados por PersonalRecepcion? Ver RG-02.
- [ ] **RNF-01 en secuencia:** No se ve en mensajes, pero `CentroSaludDTO` no debe exponer datos de `Paciente`. Validar en Clases.
- [ ] **Folio:** Formato y generación (RF-07). `GestorTurnos.generarFolio()` debe ser único.
- [ ] Consultar docs/U3 sección G.2 (boceto) para confirmar estados 01-04 y flechas.