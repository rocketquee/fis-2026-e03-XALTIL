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
| **RF de salida (mismo flujo, U3)** | **RF-02**: Mostrar lista de centros (≥3 o aviso de pocos resultados) — *Salida de la misma operación de búsqueda. CA-RF-01a: "El sistema ejecuta la búsqueda y muestra la lista de resultados"; CA-RF-02a/b: lista ≥3 o aviso <3* |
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
| **Objetivo** | El paciente obtiene una lista de centros cercanos con saturación y tiempo de espera para decidir a cuál ir |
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
| 5 | Sistema | Retorna **lista ≥3 centros** con: nombre, ubicación, saturación (Bajo/Medio/Alto), tiempo espera estimado (o "No disponible"), disponibilidad | **Estado 02 del boceto U3**: Lista visible con datos para decisión + botón "Solicitar turno" por centro con disponibilidad |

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
| 1-4 | (Igual a flujo principal pasos 1-4) | Búsqueda válida, pero sistema encuentra 1-2 centros | — |
| 5 | Sistema | Retorna **lista <3 centros** + aviso | **Estado 02 del boceto U3**: Lista con 1-2 centros + texto "Solo se encontraron X centros para su búsqueda" |

---

## 3. Diagrama de Secuencia (Mermaid) — acotado con `alt` para error

```mermaid
sequenceDiagram
    autonumber
    actor Paciente
    participant Sistema as "Sistema XALTIL"
    participant CentroSalud as "CentroSalud (datos)"

    %% ==========================================
    %% FLUJO PRINCIPAL: BÚSQUEDA EXITOSA (CA-RF-01a + CA-RF-02a)
    %% ==========================================
    
    rect rgb(230, 245, 230)
        note right of Paciente: Estado 01 · Inicio\nIngresa ubicación + especialidad\nPresiona "Buscar centros"
        Paciente->>Sistema: buscarCentros(ubicacion, especialidad)
        
        Sistema->>Sistema: validarEntrada(ubicacion, especialidad)
        alt [entradas válidas] CA-RF-01a
            Sistema-->>Paciente: validación exitosa
            
            Sistema->>CentroSalud: consultarCentros(ubicacion, especialidad)
            CentroSalud-->>Sistema: centros coincidentes (size ≥ 3)
            
            Sistema-->>Paciente: lista centros con saturación, espera, disponibilidad
            
            note right of Paciente: Estado 02 · Acción\nLista ≥3 centros con:\n- Nombre, ubicación\n- Saturación (Bajo/Medio/Alto) RF-03\n- Tiempo espera estimado RF-04\n- Disponibilidad (botón "Solicitar turno" si true)
        end
    end

    %% ==========================================
    %% ALTERNATIVA 1: VALIDACIÓN FALLIDA (CA-RF-01b)
    %% ==========================================
    
    rect rgb(255, 235, 235)
        alt [falta ubicación o especialidad] CA-RF-01b
            Sistema->>Sistema: validarEntrada(ubicacion, especialidad)
            Sistema-->>Paciente: error validación {mensajeError}
            
            note right of Paciente: Mensaje de error específico:\n- "Debe ingresar una ubicación"\n- "Debe seleccionar una especialidad"\n- "Debe ingresar ubicación y especialidad"
            Paciente->>Paciente: Corrige datos faltantes
            Paciente->>Sistema: buscarCentros(ubicacionCorregida, especialidadCorregida)
            %% Vuelve al flujo principal (validación exitosa)
        end
    end

    %% ==========================================
    %% ALTERNATIVA 2: POCO RESULTADOS (CA-RF-02b)
    %% ==========================================
    
    rect rgb(255, 248, 230)
        alt [centros encontrados < 3] CA-RF-02b
            Sistema->>CentroSalud: consultarCentros(ubicacion, especialidad)
            CentroSalud-->>Sistema: centros coincidentes (size = 1 o 2)
            
            Sistema-->>Paciente: lista centros (<3) + aviso "Pocos resultados disponibles"
            
            note right of Paciente: Estado 02 · Lista con 1-2 centros\n+ Texto: "Solo se encontraron X centros para su búsqueda"
        end
    end
```

---

## 4. Propuestas de operaciones para Clases (decide Desarrollo)

| # | Mensaje en secuencia | Concepto dominio involucrado | Operación propuesta (define Desarrollo en Clases) | RF / CA |
|---|---|---|---|---|
| 1 | `buscarCentros(ubicacion, especialidad)` | Busqueda | `buscar(Ubicacion, EspecialidadMedica): ListaCentrosResultado` | RF-01, RF-02 |
| 2 | `validarEntrada(ubicacion, especialidad)` | Busqueda | `validarEntrada(Ubicacion, EspecialidadMedica): ResultadoValidacion` | RF-01 (CA-RF-01a/b) |
| 3 | `consultarCentros(ubicacion, especialidad)` | CentroSalud | `consultarPorUbicacionYEspecialidad(Ubicacion, EspecialidadMedica): List<CentroSalud>` | RF-02 |
| 4 | `lista centros con saturación, espera, disponibilidad` | CentroSalud, NivelSaturacion | (retorno implícito en operación 1) | RF-02, RF-03, RF-04 |

> **Nota:** Las operaciones son **propuestas para el diagrama de Clases** (que elabora Desarrollo). Los nombres y firmas finales los define Desarrollo en su rama, alineados con los conceptos del dominio (Busqueda, CentroSalud, Ubicacion, EspecialidadMedica, NivelSaturacion).

---

## 5. Diccionario de datos del escenario (solo conceptos del dominio)

| Elemento | Tipo (concepto dominio) | Descripción | Reglas / Validaciones | Origen |
|---|---|---|---|---|
| **ubicacion** | Ubicacion | Coordenadas (lat, lng) + texto dirección | Obligatoria (RF-01) | Dominio |
| **especialidad** | EspecialidadMedica | Código + nombre (ej. "MED-GEN", "Medicina General") | Obligatoria (RF-01). Debe existir en catálogo | Dominio |
| **ResultadoValidacion** | (propuesta Clases) | `{valido: Boolean, mensajeError: String}` | Si `valido=false`, `mensajeError` especifica **qué dato falta** (CA-RF-01b) | RF-01 |
| **CentroSalud (resultado)** | CentroSalud | `{id, nombre, ubicacion, nivelSaturacion, tiempoEsperaEstimado, tieneDisponibilidad}` | `nivelSaturacion ∈ {BAJO, MEDIO, ALTO}` (NivelSaturacion) | RF-02, RF-03, RF-04 |
| **aviso "Pocos resultados"** | String | Texto informativo cuando size < 3 | CA-RF-02b: "Solo se encontraron X centros para su búsqueda" | RF-02 |

---

## 6. Decisiones individuales (qué corregí/justifiqué)

| Decisión | Justificación | Estado |
|---|---|---|
| **RF-02 como salida de RF-01 (no flujo separado)** | CA-RF-01a dice explícitamente: "ejecuta la búsqueda y **muestra la lista de resultados**". RF-02 detalla el formato de esa lista. Modelar juntos evita duplicación y refleja el boceto U3 (Estado 01→02). | ✅ Aplicada |
| **Validación como operación del sistema (no en UI)** | Centraliza regla de negocio; RF-01 dice "sistema debe... avisar con texto cuando falte alguno de los dos datos". | ✅ Aplicada |
| **Sin RF-05 / CalculadorTraslado en E02** | Mi E02 es solo RF-01. RF-05 es P2 y no está en mi alcance individual. Si MVP lo incluye, Desarrollo lo modela en secuencia de equipo. | ✅ Aplicada |
| **Participante "Sistema XALTIL" (no clases técnicas)** | En análisis no se definen clases técnicas (BuscadorCentros, etc.). El secuencia usa "Sistema XALTIL" como participante genérico; Desarrollo decide la estructura interna. | ✅ Aplicada |
| **Mensaje de error específico (qué falta)** | CA-RF-01b: "aparece un texto que indica qué dato falta". No genérico "datos incompletos". | ✅ Aplicada |

---

## 7. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jonnatan-martinez]

---

## 8. Pendientes de validar

- [ ] **Coherencia con Clases (E01):** Cada operación propuesta debe existir en `U4-E01_Clases.md` (Desarrollo la completa en su rama).
- [ ] **RF-02 como salida de RF-01:** Confirmar que la operación `buscar()` retorna directamente la lista (no búsqueda + segunda llamada).
- [ ] **Multiplicidad resultados:** CA-RF-02a "≥3 cuando existan". ¿El sistema muestra TODOS los centros coincidentes o solo 3? Definir en Clases.
- [ ] **Catálogo de especialidades:** ¿Fijo o configurable? ¿Validación contra catálogo en `validarEntrada`?
- [ ] **Orden de resultados:** ¿Por saturación (menor primero)? ¿Por distancia? ¿Por tiempo total? No especificado en RF.
- [ ] **Paginación:** Si hay muchos centros (ej. 20), ¿se pagina? RF-02 no lo menciona.
- [ ] **Actualización de datos (RG-02):** Qué tan frescos están los datos de saturación/disponibilidad al momento de la búsqueda. No modelado aquí.
- [ ] Consultar docs/U3 B4 (P-05: cuántos centros suelen coincidir) para validar suposiciones.