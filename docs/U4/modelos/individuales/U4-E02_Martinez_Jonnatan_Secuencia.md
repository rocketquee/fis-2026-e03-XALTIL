# U4-E02: Diagrama de Secuencia Individual — Búsqueda y Validación (RF-01)

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rol U4:** Análisis  
**Rama:** `u4-jonnatan-martinez`  
**Tarjeta Trello:** `[ACT-64][U4-E02]` [PENDIENTE: completar]

---

## 1. Referencias de origen

| Elemento | Referencia |
|---|---|
| **RF principal (U3)** | **RF-01**: Buscar por ubicación y especialidad (validar entrada obligatoria) |
| **RF de salida (mismo flujo, U3)** | **RF-02**: Mostrar lista de centros (≥3 o aviso de pocos resultados) — *Salida de la misma operación de búsqueda. CA-RF-01a: "El sistema ejecuta la búsqueda y muestra la lista de resultados"* |
| **Capacidad** | CAP-01: Búsqueda de centros |
| **Proceso TO-BE (U2)** | Carriles: Paciente/familiar → Sistema XALTIL (búsqueda y lista) |
| **Boceto U3** | Estado 01 (Inicio) → Estado 02 (Acción: lista resultados) |
| **Criterios de aceptación** | CA-RF-01a (éxito), CA-RF-01b (validación fallida), CA-RF-02a (lista ≥3), CA-RF-02b (lista <3 con aviso) |
| **Necesidad** | N-02: Usuarios necesitan consultar centros distintos desde una misma plataforma (F-01) |

> **Justificación RF-02:** U3 CA-RF-01a establece explícitamente que la búsqueda exitosa **incluye** mostrar la lista ("ejecuta la búsqueda y muestra la lista de resultados"). RF-02 detalla el formato de esa lista (≥3 o aviso). Por tanto, RF-02 no es un flujo separado; es la **salida observable** del flujo principal de RF-01.

---

## 2. Descripción del escenario (estructura completa)

| Campo | Descripción |
|---|---|
| **Nombre** | Búsqueda de centros por ubicación y especialidad con validación de entrada y lista de resultados |
| **Objetivo** | El paciente obtiene una lista de centros cercanos con saturación, tiempos de espera y traslado para decidir a cuál ir |
| **Actor principal** | Paciente / Familiar |
| **Precondición** | Sistema tiene centros registrados (al menos 1) con datos de saturación/disponibilidad actualizados (RG-02) |
| **Disparador** | Usuario presiona "Buscar centros" tras ingresar ubicación y especialidad |

### Flujo principal (éxito — CA-RF-01a + CA-RF-02a)

| Paso | Actor/Sistema | Acción | Respuesta observable |
|---|---|---|---|
| 1 | Paciente | Ingresa ubicación y especialidad médica | Datos capturados en UI |
| 2 | Paciente | Presiona "Buscar centros" | — |
| 3 | Sistema | Valida que ambos datos estén presentes | — |
| 4 | Sistema | Consulta centros coincidentes por ubicación y especialidad | — |
| 5 | Sistema | Calcula tiempo de traslado por centro (RF-05, P2) | — |
| 6 | Sistema | Retorna **lista ≥3 centros** con: nombre, ubicación, saturación (Bajo/Medio/Alto), tiempo espera estimado (o "No disponible"), tiempo traslado estimado, disponibilidad | **Estado 02 del boceto U3**: Lista visible con datos para decisión + botón "Solicitar turno" por centro con disponibilidad |

### Alternativa 1 - Validación fallida (CA-RF-01b)

| Paso | Actor/Sistema | Acción | Respuesta observable |
|---|---|---|---|
| 1 | Paciente | Omite ubicación y/o especialidad | — |
| 2 | Paciente | Presiona "Buscar centros" | — |
| 3 | Sistema | Valida entrada → detecta dato(s) faltante(s) | — |
| 4 | Sistema | Retorna error con **mensaje específico** indicando qué falta | Texto: "Debe ingresar una ubicación" / "Debe seleccionar una especialidad" / "Debe ingresar ubicación y especialidad" |
| 5 | Paciente | Corrige dato(s) faltante(s) y reintenta (vuelve a paso 1) | — |

### Alternativa 2 - Pocos resultados (CA-RF-02b)

| Paso | Actor/Sistema | Acción | Respuesta observable |
|---|---|---|---|
| 1-5 | (Igual a flujo principal pasos 1-5) | Búsqueda válida, pero sistema encuentra 1-2 centros | — |
| 6 | Sistema | Retorna **lista <3 centros** + aviso | **Estado 02 del boceto U3**: Lista con 1-2 centros + texto "Solo se encontraron X centros para su búsqueda" |

---

## 3. Diagrama de Secuencia (Mermaid) — acotado con `alt` para error

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CentroSalud as "CentroSalud (repositorio)"
    participant CalculadorTraslado

    %% ==========================================
    %% FLUJO PRINCIPAL: BÚSQUEDA EXITOSA (CA-RF-01a + CA-RF-02a)
    %% ==========================================
    
    rect rgb(230, 245, 230)
        note right of Paciente: Estado 01 · Inicio\nIngresa ubicación + especialidad\nPresiona "Buscar centros"
        Paciente->>BuscadorCentros: buscarCentros(ubicacion, especialidad)
        
        BuscadorCentros->>BuscadorCentros: validarEntrada(ubicacion, especialidad)
        alt [entradas válidas] CA-RF-01a
            BuscadorCentros-->>Paciente: ResultadoValidacion {valido=true}
            
            BuscadorCentros->>CentroSalud: consultarPorUbicacionYEspecialidad(ubicacion, especialidad)
            CentroSalud-->>BuscadorCentros: List<CentroSalud> candidatos (size ≥ 3)
            
            %% RF-05: Tiempo de traslado (P2) - calcular por cada centro
            loop por cada centro en candidatos
                BuscadorCentros->>CalculadorTraslado: estimarTraslado(ubicacionPaciente, centro.ubicacion)
                alt servicio mapas disponible
                    CalculadorTraslado-->>BuscadorCentros: minutosTraslado
                else servicio no disponible
                    CalculadorTraslado-->>BuscadorCentros: null
                end
            end
            
            BuscadorCentros->>BuscadorCentros: construirDTOsConTiempos(candidatos, tiemposTraslado)
            BuscadorCentros-->>Paciente: List<CentroSaludDTO> (size ≥ 3)
            
            note right of Paciente: Estado 02 · Acción\nLista ≥3 centros con:\n- Nombre, ubicación\n- Saturación (Bajo/Medio/Alto) RF-03\n- Tiempo espera estimado RF-04\n- Tiempo traslado estimado RF-05 (P2)\n- Disponibilidad (botón "Solicitar turno" si true)
        end
    end

    %% ==========================================
    %% ALTERNATIVA 1: VALIDACIÓN FALLIDA (CA-RF-01b)
    %% ==========================================
    
    rect rgb(255, 235, 235)
        alt [falta ubicación o especialidad] CA-RF-01b
            BuscadorCentros->>BuscadorCentros: validarEntrada(ubicacion, especialidad)
            BuscadorCentros-->>Paciente: ResultadoValidacion {valido=false, mensajeError}
            
            note right of Paciente: Mensaje de error específico:\n- "Debe ingresar una ubicación"\n- "Debe seleccionar una especialidad"\n- "Debe ingresar ubicación y especialidad"
            Paciente->>Paciente: Corrige datos faltantes
            Paciente->>BuscadorCentros: buscarCentros(ubicacionCorregida, especialidadCorregida)
            %% Vuelve al flujo principal (validación exitosa)
        end
    end

    %% ==========================================
    %% ALTERNATIVA 2: POCO RESULTADOS (CA-RF-02b)
    %% ==========================================
    
    rect rgb(255, 248, 230)
        alt [centros encontrados < 3] CA-RF-02b
            BuscadorCentros->>CentroSalud: consultarPorUbicacionYEspecialidad(...)
            CentroSalud-->>BuscadorCentros: List<CentroSalud> candidatos (size = 1 o 2)
            
            loop por cada centro
                BuscadorCentros->>CalculadorTraslado: estimarTraslado(...)
                CalculadorTraslado-->>BuscadorCentros: minutosTraslado / null
            end
            
            BuscadorCentros->>BuscadorCentros: construirDTOsConTiempos(candidatos, tiempos)
            BuscadorCentros-->>Paciente: List<CentroSaludDTO> (size < 3) + aviso "Pocos resultados disponibles"
            
            note right of Paciente: Estado 02 · Lista con 1-2 centros\n+ Texto: "Solo se encontraron X centros para su búsqueda"
        end
    end
```

---

## 4. Tabla de mensajes ↔ Operaciones (Clases del dominio)

| # | Mensaje | De → A | Operación (esperada en Clases) | Concepto dominio | RF / CA |
|---|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Paciente → BuscadorCentros | `BuscadorCentros.buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | Busqueda | RF-01, RF-02 (salida) |
| 2 | `validarEntrada(ubicacion, especialidad)` | BuscadorCentros → BuscadorCentros | `BuscadorCentros.validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` | Busqueda | RF-01 (CA-RF-01a/b) |
| 3 | `consultarPorUbicacionYEspecialidad(...)` | BuscadorCentros → CentroSalud | `CentroSaludRepository.findByUbicacionAndEspecialidad(...)` | CentroSalud | RF-02 (búsqueda) |
| 4 | `estimarTraslado(origen, destino)` | BuscadorCentros → CalculadorTraslado | `CalculadorTraslado.estimarTraslado(Ubicacion, Ubicacion): Integer` | CentroSalud (usa Ubicacion) | RF-05 (P2) |
| 5 | `construirDTOsConTiempos(...)` | BuscadorCentros → BuscadorCentros | Interno: mapea `CentroSalud` → `CentroSaludDTO` con saturación, espera, traslado, disponibilidad | CentroSalud, Busqueda | RF-02, RF-03, RF-04, RF-05 |

> **Nota:** Las operaciones 1-5 deben existir como públicas (`+`) en el diagrama de Clases (rama `u4-jesus-ortiz`). El dominio define `Busqueda`, `CentroSalud`, `Ubicacion`, `EspecialidadMedica`, `NivelSaturacion` como conceptos; `CalculadorTraslado` es servicio de aplicación (P2).

---

## 5. Diccionario de datos del escenario

| Elemento | Tipo | Descripción | Reglas / Validaciones | Origen |
|---|---|---|---|---|
| **ubicacion** | Ubicacion | Coordenadas (lat, lng) + texto dirección | Obligatoria (RF-01). `Ubicacion.esValida()` = true | Dominio |
| **especialidad** | EspecialidadMedica | Código + nombre (ej. "MED-GEN", "Medicina General") | Obligatoria (RF-01). Debe existir en catálogo | Dominio |
| **ResultadoValidacion** | Objeto valor | `{valido: Boolean, mensajeError: String}` | Si `valido=false`, `mensajeError` especifica **qué dato falta** (CA-RF-01b) | RF-01 |
| **CentroSaludDTO** | DTO | `{id, nombre, ubicacion, nivelSaturacion, tiempoEsperaEstimado, tiempoTrasladoEstimado, tieneDisponibilidad}` | Solo lectura. Sin datos de paciente (RNF-01/RG-03). `nivelSaturacion ∈ {BAJO, MEDIO, ALTO}` | RF-02,03,04,05 |
| **aviso "Pocos resultados"** | String | Texto informativo cuando size < 3 | CA-RF-02b: "Solo se encontraron X centros para su búsqueda" | RF-02 |

---

## 6. Decisiones individuales (qué corregí/justifiqué)

| Decisión | Justificación | Estado |
|---|---|---|
| **RF-02 como salida de RF-01 (no flujo separado)** | CA-RF-01a dice explícitamente: "ejecuta la búsqueda y **muestra la lista de resultados**". RF-02 detalla el formato de esa lista. Modelar juntos evita duplicación y refleja el boceto U3 (Estado 01→02). | ✅ Aplicada |
| **Validación en `BuscadorCentros` (no en UI)** | Centraliza regla de negocio; reutilizable por API; RF-01 dice "sistema debe... avisar con texto cuando falte alguno de los dos datos". | ✅ Aplicada |
| **`CalculadorTraslado` como servicio separado (P2)** | RF-05 es P2; puede fallar o no estar disponible; desacopla de búsqueda principal. `alt` en secuencia maneja disponibilidad. | ✅ Aplicada |
| **Retornar `List<CentroSaludDTO>` (no entidades)** | RNF-01/RG-03: evita exponer datos internos; vista controlada para paciente. DTO no tiene referencia a `Paciente`. | ✅ Aplicada |
| **`loop` por centro para traslado** | RF-05 calcula por centro; si falla uno, los demás sí muestran datos. `alt` dentro del loop maneja servicio no disponible. | ✅ Aplicada |
| **Mensaje de error específico (qué falta)** | CA-RF-01b: "aparece un texto que indica qué dato falta". No genérico "datos incompletos". | ✅ Aplicada |

---

## 7. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 8. Pendientes de validar

- [ ] **Coherencia con Clases (E01):** Cada operación aquí debe existir en `U4-E01_Clases.md` (Desarrollo la completa en su rama).
- [ ] **RF-02 como salida de RF-01:** Confirmar que `buscar()` retorna directamente `List<CentroSaludDTO>` (no búsqueda + segunda llamada).
- [ ] **Multiplicidad resultados:** CA-RF-02a "≥3 cuando existan". ¿El sistema muestra TODOS los centros coincidentes o solo 3? Definir en Clases.
- [ ] **RF-05 (P2) opcional:** Si `CalculadorTraslado` falla, DTO muestra `tiempoTrasladoEstimado = null` y texto "No disponible". Confirmar CA-RF-05b.
- [ ] **Ubicación del paciente:** ¿Geolocalización navegador o ingreso manual? Afecta `Ubicacion.esValida()`.
- [ ] **Catálogo de especialidades:** ¿Fijo o configurable? ¿Validación contra catálogo en `validarEntrada`?
- [ ] **Orden de resultados:** ¿Por saturación (menor primero)? ¿Por distancia? ¿Por tiempo total (espera + traslado)? No especificado en RF.
- [ ] **Paginación:** Si hay muchos centros (ej. 20), ¿se pagina? RF-02 no lo menciona.
- [ ] **Actualización de datos (RG-02):** Qué tan frescos están los datos de saturación/disponibilidad al momento de la búsqueda. No modelado aquí.
- [ ] Consultar docs/U3 B4 (P-05: cuántos centros suelen coincidir) para validar suposiciones.