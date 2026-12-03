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
| **RF principal (U3)** | **RF-01**: "El sistema debe permitir al usuario ingresar una ubicación y una especialidad médica para buscar centros de salud, y avisar con texto cuando falte alguno de los dos datos." (U3-E01 §E, tabla Requisitos) |
| **RF de salida (mismo flujo, U3)** | **RF-02**: "El sistema debe mostrar una lista de centros de salud que coincidan con la búsqueda (al menos tres cuando existan) e informar si hay menos resultados." (U3-E01 §E, tabla Requisitos) — *Salida de la misma operación de búsqueda. CA-RF-01a: "El sistema ejecuta la búsqueda y muestra la lista de resultados"; CA-RF-02a/b: lista ≥3 o aviso <3* |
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

| Paso | Actor/Sistema | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1 | Paciente | Ingresa ubicación y especialidad médica | Datos capturados en UI | `P->>S: Ingresar ubicación y especialidad` |
| 2 | Sistema | Valida que ambos datos estén presentes | — | `S->>S: Validar datos de entrada` |
| 3 | Sistema | Busca centros coincidentes por ubicación y especialidad | — | `S->>S: Buscar centros que coinciden` |
| 4 | Sistema | Retorna **lista ≥3 centros** con: nombre, ubicación, saturación (Bajo/Medio/Alto), tiempo espera estimado (o "No disponible"), disponibilidad | **Estado 02 del boceto U3**: Lista visible con datos para decisión + botón "Solicitar turno" por centro con disponibilidad | `S-->>P: Mostrar lista de centros` |

### Alternativa 1 - Validación fallida (CA-RF-01b)

| Paso | Actor/Sistema | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1 | Paciente | Omite ubicación y/o especialidad | — | `P->>S: Ingresar ubicación y especialidad` |
| 2 | Sistema | Valida entrada → detecta dato(s) faltante(s) | — | `S->>S: Validar datos de entrada` |
| 3 | Sistema | Retorna error con **mensaje específico** indicando qué falta | Texto: "Debe ingresar una ubicación" / "Debe seleccionar una especialidad" / "Debe ingresar ubicación y especialidad" | `S-->>P: Mostrar aviso: qué dato falta` |
| 4 | Paciente | Corrige dato(s) faltante(s) y reintenta (vuelve a paso 1) | — | (bucle implícito) |

### Alternativa 2 - Pocos resultados (CA-RF-02b)

| Paso | Actor/Sistema | Acción | Respuesta observable | Mensaje en diagrama |
|---|---|---|---|---|
| 1-3 | (Igual a flujo principal pasos 1-3) | Búsqueda válida, pero sistema encuentra 1-2 centros | — | `P->>S: Ingresar...` → `S->>S: Validar...` → `S->>S: Buscar...` |
| 4 | Sistema | Retorna **lista <3 centros** + aviso | **Estado 02 del boceto U3**: Lista con 1-2 centros + texto "Solo se encontraron X centros para su búsqueda" | `S-->>P: Mostrar lista y aviso de pocos resultados` |

---

## 3. Diagrama de Secuencia (Mermaid) — RF-01 y RF-02 (salida del mismo flujo)

### Diagrama: Secuencia — Búsqueda y validación (RF-01 / RF-02)

Enlace al original: https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Martinez_Jonnatan_Secuencia.md

```mermaid
sequenceDiagram
    autonumber
    actor P as "Paciente / Familiar"
    participant S as "Sistema XALTIL"

    P->>S: Ingresar ubicacion y especialidad
    S->>S: Validar datos de entrada
    alt Datos incompletos o invalidos (CA-RF-01b)
        S-->>P: Mostrar aviso: que dato falta
    else Datos validos (CA-RF-01a)
        S->>S: Buscar centros que coinciden
        alt Hay 3 o mas centros (CA-RF-02a)
            S-->>P: Mostrar lista de centros
        else Hay menos de 3 centros (CA-RF-02b)
            S-->>P: Mostrar lista y aviso de pocos resultados
        end
    end
```

![Secuencia E02](../../img/U4-E02_Martinez_Jonnatan_Secuencia.png)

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

## 5. Diccionario de datos del escenario (conceptos del dominio usados)

| Concepto dominio | Responsabilidad en este escenario | Atributo / Operación propuesta (para Clases — decide Desarrollo) | Origen |
|---|---|---|---|
| **Busqueda** | Evento que captura la entrada (ubicación + especialidad) y produce la lista de resultados | `buscar(Ubicacion, EspecialidadMedica): ListaCentrosResultado` — *propuesta para Clases* | RF-01, RF-02 |
| **Ubicacion** | Entrada obligatoria de la búsqueda (coordenadas + texto); también atributo de CentroSalud para su ubicación física | `latitud: Double`, `longitud: Double`, `direccionTexto: String` — *atributos de dominio* | RF-01, RF-05 |
| **EspecialidadMedica** | Entrada obligatoria de la búsqueda (código + nombre); catálogo compartido con CentroSalud | `codigo: String`, `nombre: String` — *atributos de dominio* | RF-01, RF-02 |
| **CentroSalud** | Entidad resultado: cada centro devuelto lleva su saturación, tiempo de espera y disponibilidad | `nivelSaturacion: NivelSaturacion`, `tiempoEsperaEstimado: Integer?`, `tieneDisponibilidad: Boolean` — *atributos de dominio* | RF-02, RF-03, RF-04 |
| **NivelSaturacion** | Enumeración controlada (BAJO, MEDIO, ALTO) que clasifica cada CentroSalud en la lista | `enum {BAJO, MEDIO, ALTO}` — *dominio* | RF-03, CA-RF-03 |

> **Nota:** `ResultadoValidacion`, `ListaCentrosResultado`, `CentroSaludDTO` son **artefactos de diseño (Clases)**, no conceptos del dominio. Quedan a criterio de Desarrollo en su diagrama de Clases.

---

## 6. Decisiones individuales (qué corregí/justifiqué)

| Decisión | Justificación | Estado |
|---|---|---|
| **RF-02 como salida de RF-01 (no flujo separado)** | CA-RF-01a dice explícitamente: "ejecuta la búsqueda y **muestra la lista de resultados**". RF-02 detalla el formato de esa lista. Modelar juntos evita duplicación y refleja el boceto U3 (Estado 01→02). | ✅ Aplicada |
| **Validación como operación del sistema (no en UI)** | Centraliza regla de negocio; RF-01 dice "sistema debe... avisar con texto cuando falte alguno de los dos datos". | ✅ Aplicada |
| **Sin RF-05 / CalculadorTraslado en E02** | Mi E02 es solo RF-01. RF-05 es P2 y no está en mi alcance individual. Si MVP lo incluye, Desarrollo lo modela en secuencia de equipo. | ✅ Aplicada |
| **Participante "Sistema XALTIL" (no clases técnicas)** | En análisis no se definen clases técnicas (BuscadorCentros, etc.). El secuencia usa "Sistema XALTIL" como participante genérico; Desarrollo decide la estructura interna. | ✅ Aplicada |
| **Mensaje de error específico (qué falta)** | CA-RF-01b: "aparece un texto que indica qué dato falta". No genérico "datos incompletos". | ✅ Aplicada |

**Alcance de la revisión preliminar:** Este E02 cubre exclusivamente RF-01 (búsqueda + validación) y RF-02 como salida observable del mismo flujo, según CA-RF-01a. Quedan fuera: RF-03/04 (saturación/espera — las modela Desarrollo en secuencia de equipo y E02 de Jesús/Jorge), RF-05 (traslado, P2 — E02 de Emmanuel), RF-06/07 (solicitud/folio — secuencia de equipo). No hay autoevaluación "PASS"; la validación corresponde al revisor del PR.

---

## 7. Enlace al original

**Enlace al original:** https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/main/docs/U4/modelos/individuales/U4-E02_Martinez_Jonnatan_Secuencia.md

---

## 8. Pendientes de validar

- [ ] **Coherencia con Clases (E01):** Cada operación propuesta debe existir en `U4-E01_Clases.md` (Desarrollo la completa en su rama).
- [ ] **RF-02 como salida de RF-01:** Confirmar que la operación `buscar()` retorna directamente la lista (no búsqueda + segunda llamada).
- [ ] **Multiplicidad resultados:** CA-RF-02a "≥3 cuando existan". ¿El sistema muestra TODOS los centros coincidentes o solo 3? Definir en Clases.
- [ ] **Caso de cero centros:** CA-RF-02b dice "coinciden menos de tres centros" y "se muestran los centros existentes". ¿Permite 0 centros? No especificado en U3.
- [ ] **Catálogo de especialidades:** ¿Fijo o configurable? ¿Validación contra catálogo en `validarEntrada`?
- [ ] **Orden de resultados:** ¿Por saturación (menor primero)? ¿Por distancia? ¿Por tiempo total? No especificado en RF.
- [ ] **Paginación:** Si hay muchos centros (ej. 20), ¿se pagina? RF-02 no lo menciona.
- [ ] **Actualización de datos (RG-02):** Qué tan frescos están los datos de saturación/disponibilidad al momento de la búsqueda. No modelado aquí.
- [ ] Consultar docs/U3 B4 (P-05: cuántos centros suelen coincidir) para validar suposiciones.