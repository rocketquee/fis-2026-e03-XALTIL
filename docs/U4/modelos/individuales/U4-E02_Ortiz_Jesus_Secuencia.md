# U4-E02: Modelo Individual — Nivel de Saturación (RF-03) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-12-01  
**Autor:** Ortiz Saucedo Jesús Adán (Desarrollo)  
**Rama:** `u4-Jesus-Ortiz`

## 1. Alcance y Trazabilidad

| Elemento | Referencia | Detalle en XALTIL |
| :--- | :--- | :--- |
| Requisito funcional | `RF-03`, `CA-RF-03` | Mostrar el nivel de saturación (`BAJO`, `MEDIO`, `ALTO`) de cada centro de salud en los resultados de búsqueda. |
| Reglas y privacidad | `RG-02`, `RNF-01`, `RG-03` | Reflejar la ocupación actualizada por centro sin exponer datos personales ni sensibles de pacientes. |
| Clases relacionadas | `BuscadorCentros`, `CentroSalud`, `NivelSaturacion`, `CentroSaludDTO` | Alineado con `docs/U4/modelos/U4-E01_Clases.md`. |

## 2. Diagrama de Clases Enfocado (RF-03)

```mermaid
classDiagram
    class NivelSaturacion {
        <<enumeration>>
        BAJO
        MEDIO
        ALTO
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

    class CentroSaludDTO {
        -String id
        -String nombre
        -String direccion
        -NivelSaturacion nivelSaturacion
        -Integer tiempoEsperaEstimado
        -Integer tiempoTrasladoEstimado
        -Boolean tieneDisponibilidad
    }

    class BuscadorCentros {
        +buscar(Ubicacion ubicacion, EspecialidadMedica especialidad) List~CentroSaludDTO~
    }

    BuscadorCentros --> CentroSalud : consulta
    BuscadorCentros --> CentroSaludDTO : construye
    CentroSalud "1" --> "1" NivelSaturacion : tieneSaturacion
    CentroSaludDTO "1" --> "1" NivelSaturacion : exponeNivel
```

## 3. Diagrama de Secuencia — Consulta de Nivel de Saturación (RF-03)

```mermaid
sequenceDiagram
    autonumber
    actor Paciente as Paciente / Familiar
    participant UI as Interfaz XALTIL
    participant BC as BuscadorCentros
    participant CS as CentroSalud
    participant DTO as CentroSaludDTO

    Paciente->>UI: Visualiza resultados de búsqueda
    UI->>BC: buscar(ubicacion, especialidad)
    loop Por cada centro de salud coincidente
        BC->>CS: obtenerSaturacion()
        CS-->>BC: nivel (BAJO | MEDIO | ALTO)
    end
    BC->>DTO: construirDTOsConSaturacion()
    DTO-->>BC: listaCentrosDTO
    BC-->>UI: List~CentroSaludDTO~
    UI-->>Paciente: Muestra nivel de saturación (Bajo / Medio / Alto) por centro
```

## 4. Ejemplo Concreto de Salida (RF-03 / CA-RF-03)

- **Centro con saturación `BAJO`:** `"CS-02"` — `"Centro de Salud Oriente"` -> `nivelSaturacion: BAJO`, `tiempoEsperaEstimado: 15` min.
- **Centro con saturación `MEDIO`:** `"CS-01"` — `"Clínica San Pedro Centro"` -> `nivelSaturacion: MEDIO`, `tiempoEsperaEstimado: 35` min.
- **Centro con saturación `ALTO`:** `"CS-03"` — `"Hospital General Norte"` -> `nivelSaturacion: ALTO`, `tiempoEsperaEstimado: 75` min.

## 5. Enlace al archivo
Enlace al archivo: [https://github.com/rocketquee/fis-2026-e03-XALTIL/blob/u4-Jesus-Ortiz/docs/U4/modelos/individuales/U4-E02_Ortiz_Jesus_RF03.md]

## 6. Pendientes de validar

- [x] **Coherencia con `U4-E01_Clases.md`:** Verificar que `BuscadorCentros`, `CentroSalud`, `NivelSaturacion` y `CentroSaludDTO` mantengan los mismos atributos, tipos y operaciones (`buscar`, `obtenerSaturacion`, `actualizarOcupacion`) que en el diagrama general.
- [x] **Privacidad en consulta (`RNF-01` / `RG-03`):** Confirmar que `CentroSaludDTO` exponga `nivelSaturacion` y `tiempoEsperaEstimado` sin incluir datos personales ni sensibles de pacientes.
- [ ] **Umbrales de saturación (`CA-RF-03`):** Validar con el equipo si los criterios que determinan `BAJO`, `MEDIO` y `ALTO` (y los tiempos de espera asociados del ejemplo) son fijos o configurables por clínica/hospital.
- [ ] **Frescura de datos (`RG-02`):** Revisar si `BuscadorCentros` debe comprobar la antigüedad de `ultimaActualizacion` antes de invocar `obtenerSaturacion()` en el `loop`.
- [ ] **Orden de resultados en `RF-03`:** Confirmar si los centros coincidentes se presentan en el orden devuelto por la búsqueda o si se priorizan por menor saturación (`BAJO` primero).

## 7. Uso de IA

Se utilizó solo para estructurar el documento y redactar la sintaxis de los diagramas Mermaid, revisando y ajustando cada clase, mensaje y regla (`RF-03`, `CA-RF-03`, `RG-02`, `RNF-01`, `RG-03`) según lo definido en el proyecto XALTIL y el trabajo del equipo Webtons.
