# U4-E02: Diagrama de Secuencia Individual — Búsqueda y Validación (RF-01)

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis)  
**Rol U4:** Análisis  
**Rama:** `u4-jonnatan-martinez`  
**Tarjeta Trello:** `[ACT-XX][U4-E02]` [PENDIENTE: completar]

---

## 1. Referencias de origen

| Elemento | Referencia |
|---|---|
| **RF principal (U3)** | **RF-01**: Buscar por ubicación y especialidad (validar entrada obligatoria) |
| **RF de salida (mismo flujo)** | **RF-02**: Mostrar lista de centros (≥3 o aviso de pocos resultados) — *Salida de la misma operación de búsqueda (CA-RF-01a: "ejecuta la búsqueda y muestra la lista de resultados")* |
| **Capacidad** | CAP-01: Búsqueda de centros |
| **Proceso TO-BE (U2)** | Carriles: Paciente/familiar → Sistema XALTIL (búsqueda y lista) |
| **Boceto U3** | Estado 01 (Inicio) → Estado 02 (Acción: lista resultados) |
| **Criterios de aceptación** | CA-RF-01a (éxito), CA-RF-01b (validación fallida), CA-RF-02a (lista ≥3), CA-RF-02b (lista <3 con aviso) |
| **Necesidad** | N-02: Usuarios necesitan consultar centros distintos desde una misma plataforma (F-01) |

> **Nota:** RF-01 y RF-02 pertenecen al mismo flujo de usuario (CAP-01). CA-RF-01a establece que la búsqueda exitosa **incluye** mostrar la lista. RF-02 detalla el formato de esa lista. Se modelan juntos en este escenario individual.

---

## 2. Descripción del escenario

**Nombre:** Búsqueda de centros por ubicación y especialidad con validación de entrada y lista de resultados  
**Actor principal:** Paciente / Familiar  
**Precondición:** Sistema tiene centros registrados (al menos 1)  
**Disparador:** Usuario presiona "Buscar centros" tras ingresar datos  

**Flujos:**
- **Principal (éxito - CA-RF-01a + CA-RF-02a):** Usuario ingresa ubicación y especialidad válidas → Sistema valida → Busca centros coincidentes → Retorna lista (≥3 centros) con datos para decisión (saturación, espera, traslado, disponibilidad)
- **Alternativa 1 - Validación fallida (CA-RF-01b):** Usuario omite ubicación y/o especialidad → Sistema valida → Retorna error indicando **qué dato específico falta** → Usuario corrige y reintenta
- **Alternativa 2 - Pocos resultados (CA-RF-02b):** Búsqueda válida → Sistema encuentra 1-2 centros → Retorna lista + aviso "Pocos resultados disponibles"

---

## 3. Diagrama de Secuencia (Mermaid)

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

## 4. Tabla de mensajes ↔ Operaciones (Clases)

| # | Mensaje | De → A | Operación en Clases (U4-E01_Clases.md) | RF / CA |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Paciente → BuscadorCentros | `BuscadorCentros.buscar(Ubicacion, EspecialidadMedica): List<CentroSaludDTO>` | RF-01, RF-02 (salida) |
| 2 | `validarEntrada(ubicacion, especialidad)` | BuscadorCentros → BuscadorCentros | `BuscadorCentros.validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` | RF-01 (CA-RF-01a/b) |
| 3 | `consultarPorUbicacionYEspecialidad(...)` | BuscadorCentros → CentroSalud | Repositorio: `CentroSalud.findByUbicacionAndEspecialidad(...)` | RF-02 (búsqueda) |
| 4 | `estimarTraslado(origen, destino)` | BuscadorCentros → CalculadorTraslado | `CalculadorTraslado.estimarTraslado(Ubicacion, Ubicacion): Integer` | RF-05 (P2) |
| 5 | `construirDTOsConTiempos(...)` | BuscadorCentros → BuscadorCentros | Interno: mapea `CentroSalud` → `CentroSaludDTO` con saturación, espera, traslado, disponibilidad | RF-02, RF-03, RF-04, RF-05 |

---

## 5. Diccionario de datos del escenario

| Elemento | Tipo | Descripción | Reglas / Validaciones |
|---|---|---|---|
| **ubicacion** | Ubicacion | Coordenadas (lat, lng) + texto dirección | Obligatoria (RF-01). `Ubicacion.esValida()` = true |
| **especialidad** | EspecialidadMedica | Código + nombre (ej. "MED-GEN", "Medicina General") | Obligatoria (RF-01). Debe existir en catálogo |
| **ResultadoValidacion** | Objeto valor | `{valido: Boolean, mensajeError: String}` | Si `valido=false`, `mensajeError` especifica **qué dato falta** (CA-RF-01b) |
| **CentroSaludDTO** | DTO | `{id, nombre, ubicacion, nivelSaturacion, tiempoEsperaEstimado, tiempoTrasladoEstimado, tieneDisponibilidad}` | Solo lectura. Sin datos de paciente (RNF-01/RG-03). `nivelSaturacion ∈ {BAJO, MEDIO, ALTO}` |
| **aviso "Pocos resultados"** | String | Texto informativo cuando size < 3 | CA-RF-02b: "Solo se encontraron X centros para su búsqueda" |

---

## 6. Decisiones individuales

| Decisión | Justificación | Estado |
|---|---|---|
| Validación en `BuscadorCentros` (no en UI) | Centraliza regla de negocio; reutilizable por API; RF-01 dice "sistema debe... avisar" | [PENDIENTE: confirmar con equipo] |
| `CalculadorTraslado` como servicio separado | RF-05 es P2; puede fallar o no estar disponible; desacopla de búsqueda principal | [PENDIENTE: confirmar con Desarrollo] |
| Retornar `List<CentroSaludDTO>` (no entidades) | RNF-01/RG-03: evita exponer datos internos; vista controlada para paciente | [PENDIENTE: validar con Calidad] |
| Aviso "pocos resultados" como parte de respuesta | CA-RF-02b requiere mostrar texto; puede ser campo `aviso` en DTO o wrapper de respuesta | [PENDIENTE: decidir con equipo] |
| `loop` por centro para traslado | RF-05 calcula por centro; si falla uno, los demás sí muestran datos | [PENDIENTE: validar rendimiento] |

---

## 7. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 8. Pendientes de validar

- [ ] **Coherencia con Clases (E01):** Cada operación aquí debe existir en `U4-E01_Clases.md` (Desarrollo la completa en su rama).
- [ ] **RF-02 como salida de RF-01:** CA-RF-01a dice "ejecuta la búsqueda y muestra la lista". Confirmar que `buscar()` retorna directamente `List<CentroSaludDTO>` (no búsqueda + segunda llamada).
- [ ] **Multiplicidad resultados:** CA-RF-02a "≥3 cuando existan". ¿El sistema muestra TODOS los centros coincidentes o solo 3? Definir en Clases.
- [ ] **RF-05 (P2) opcional:** Si `CalculadorTraslado` falla, DTO muestra `tiempoTrasladoEstimado = null` y texto "No disponible". Confirmar CA-RF-05b.
- [ ] **Ubicación del paciente:** ¿Geolocalización navegador o ingreso manual? Afecta `Ubicacion.esValida()`.
- [ ] **Catálogo de especialidades:** ¿Fijo o configurable? ¿Validación contra catálogo en `validarEntrada`?
- [ ] **Orden de resultados:** ¿Por saturación (menor primero)? ¿Por distancia? ¿Por tiempo total (espera + traslado)? No especificado en RF.
- [ ] **Paginación:** Si hay muchos centros (ej. 20), ¿se pagina? RF-02 no lo menciona.
- [ ] **Actualización de datos (RG-02):** Qué tan frescos están los datos de saturación/disponibilidad al momento de la búsqueda. No modelado aquí.
- [ ] Consultar docs/U3 B4 (P-05: cuántos centros suelen coincidir) para validar suposiciones.