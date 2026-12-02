# BORRADOR — Calidad y Documentación (Emmanuel Obregón) — Checklist coherencia, PDF E01, E02 RF-05

**⚠️ BORRADOR — Cada quien lo revisa, adapta y sube desde su cuenta**  
**Fecha:** 2026-11-30  
**Para:** Emmanuel Obregón Estrada (Calidad y Documentación)  
**Rama destino:** `u4-emmanuel-obregon` (crear tras merge PR #6 desde main)  
**Basado en:** Dominio (8 conceptos), Casos de Uso (2 UC), Borradores Análisis/Coordinación/Desarrollo

---

## 1. Checklist de coherencia de los 4 modelos (para revisión PR #6 y PRs posteriores)

> **Uso:** Marca cada item al revisar. Si falla → comentario en PR con línea exacta.

### 1.1 Casos de Uso ↔ Dominio

| # | Verificación | Estado | Comentario |
|---|---|---|---|
| CU-D1 | Actores en Casos de Uso = conceptos con rol en Dominio (Paciente = Paciente) | ☐ | |
| CU-D2 | Cada UC cubre RF citados; RF de UC existen en Dominio (conceptos/atributos) | ☐ | |
| CU-D3 | UC-01 usa: Busqueda, Ubicacion, EspecialidadMedica, CentroSalud, NivelSaturacion | ☐ | |
| CU-D4 | UC-02 usa: SolicitudTurno, CentroSalud.tieneDisponibilidad, EstadoSolicitud, folio | ☐ | |
| CU-D5 | RNF-01 citada como restricción en UC-01 y UC-02; Paciente datos no expuestos | ☐ | |
| CU-D6 | PersonalRecepcion NO es actor en UC-01/UC-02 (fuera del dominio modelado) | ☐ | |
| CU-D7 | No hay include/extend entre UC-01 y UC-02 (justificado en ficha UC-02) | ☐ | |
| CU-D8 | Multiplicidades en UC (resultados 0..*) coherentes con Dominio (Busqueda 1--0..* CentroSalud) | ☐ | |

### 1.2 Dominio ↔ Clases

| # | Verificación | Estado | Comentario |
|---|---|---|---|
| D-C1 | 8 conceptos de Dominio = 8 clases de entidad en Clases (mismos nombres) | ☐ | |
| D-C2 | Atributos en Dominio = atributos en Clases (mismo nombre, tipo compatible) | ☐ | |
| D-C3 | Asociaciones y multiplicidades en Dominio = en Clases (mismos extremos, misma cardinalidad) | ☐ | |
| D-C4 | Enumeraciones Dominio (NivelSaturacion, EstadoSolicitud) = enum en Clases | ☐ | |
| D-C5 | Folio = atributo String en SolicitudTurno (NO clase separada) | ☐ | |
| D-C6 | PersonalRecepcion NO está en Clases (fuera del dominio) | ☐ | |
| D-C7 | Clases de control (BuscadorCentros, GestorTurnos, CalculadorTraslado) solo en Clases, no en Dominio | ☐ | |
| D-C8 | DTOs (CentroSaludDTO, ListaCentrosResultado, etc.) solo en Clases, no en Dominio | ☐ | |
| D-C9 | RG-01 implementado en GestorTurnos.solicitarTurno() → CentroSalud.hayDisponibilidad() | ☐ | |
| D-C10 | RNF-01/RG-03: CentroSaludDTO SIN referencia a Paciente | ☐ | |

### 1.3 Clases ↔ Secuencia

| # | Verificación | Estado | Comentario |
|---|---|---|---|
| C-S1 | Cada mensaje en Secuencia = operación pública (+) en Clases (ver tabla correspondencia) | ☐ | |
| C-S2 | Participantes en Secuencia = clases de control/entidad en Clases (nombres exactos) | ☐ | |
| C-S3 | Parámetros y retornos en mensajes = firmas de operaciones en Clases | ☐ | |
| C-S4 | `alt` en Secuencia = ramas de validación/regla en operaciones (CA-RF-01a/b, CA-RF-06a/b) | ☐ | |
| C-S5 | `loop` en Secuencia = repetición real (calcular traslado por centro) | ☐ | |
| C-S6 | Secuencia usa "Sistema XALTIL" genérico en Análisis; Clases descompone en control/entidad | ☐ | |

### 1.4 Casos de Uso ↔ Secuencia

| # | Verificación | Estado | Comentario |
|---|---|---|---|
| CU-S1 | UC-01 (Buscar y ver) ↔ Secuencia Paso 1 (búsqueda + lista + saturación + espera + traslado) | ☐ | |
| CU-S2 | UC-02 (Solicitar turno) ↔ Secuencia Paso 2 (solicitud + alt hay/no hay disp + confirmación) | ☐ | |
| CU-S3 | Alternativa UC-02 "sin disponibilidad → elegir otro" = alt CA-RF-06b en Secuencia | ☐ | |
| CU-S4 | Precondición UC-02 "ha ejecutado UC-01" = Secuencia Paso 2 sucede tras Paso 1 | ☐ | |

---

## 2. Estructura del PDF de E01 (U4-E01_Estructura_PDF.md)

> **Objetivo:** Plantilla para armar `U4-E01_XALTIL_ModeloAnalisis.pdf` (Documentación). Idéntico a main tras merge.

### Portada
- Título: "XALTIL — Modelo de Análisis (Unidad 4)"
- Equipo: Webtons
- Integrantes y roles U4
- Fecha: 2026-12-XX
- Enlace GitHub: URL del repositorio / carpeta `docs/U4/modelos/`

### Índice
1. Introducción y alcance
2. Trazabilidad (origen U2/U3 → modelos U4)
3. Diagrama de Casos de Uso
   - Imagen exportada + enlace `.md` en GitHub
   - Fichas UC-01, UC-02
4. Diagrama de Dominio (Modelo Conceptual)
   - Imagen exportada + enlace `.md`
   - Tabla 8 conceptos + justificaciones
   - Glosario multiplicidades + reglas
5. Diagrama de Clases
   - Imagen exportada + enlace `.md`
   - Clases entidad, control, DTOs
   - Diccionario de datos (tabla)
   - Objeto concreto (ejemplo JSON)
6. Diagrama de Secuencia (Escenario Principal)
   - Imagen exportada + enlace `.md`
   - Descripción paso a paso con alt/loop
   - Tabla mensaje ↔ operación
7. Decisiones de diseño y pendientes de validar
   - 6 pendientes con quién decide
   - Decisiones tomadas (MVP, Estado 04, Folio, PersonalRecepcion)
8. Anexos
   - Enlaces a E02 individuales (4 PDFs)
   - Enlace a bitácoras E04 (4 PDFs)
   - Enlace a Trello [ACT-49], [ACT-51], [ACT-64]

### Reglas de formato
- **Imágenes:** PNG 1920px ancho, fondo blanco, legibles en PDF
- **Enlaces:** Cada diagrama incluye URL al `.md` en GitHub (rama main)
- **Mermaid original:** Los `.md` quedan en `docs/U4/modelos/` en main
- **Fuentes:** Consolas/Monospace para código, 11pt para texto
- **Paginación:** Número de página + "XALTIL U4" en pie

---

## 3. E02 Individual: RF-05 (Tiempo traslado estimado — P2)

> **Basado en:** Dominio (`Ubicacion` paciente + `CentroSalud.ubicacion`, `CalculadorTraslado`), RF-05, CA-RF-05a/b, Pendiente #5 (¿en MVP?).

### Estructura para `U4-E02_Obregon_Emmanuel_Secuencia.md`:

```markdown
# U4-E02: Diagrama de Secuencia Individual — Tiempo traslado estimado (RF-05, P2)
**Autor:** Obregón Estrada Emmanuel (Calidad) | Rama: u4-emmanuel-obregon

## 1. Referencias
- RF principal: RF-05 (mostrar tiempo estimado de traslado desde ubicación ingresada hasta cada centro)
- CA: CA-RF-05a (centro tiene datos → muestra minutos), CA-RF-05b (sin datos → "No disponible")
- Prioridad: P2 (U3) — **Pendiente #5: ¿entra en MVP?**
- Dominio: Ubicacion (paciente), CentroSalud.ubicacion, CalculadorTraslado (clase control)
- Capacidad: CAP-02 Consulta información

## 2. Escenario
**Objetivo:** El paciente ve el tiempo de traslado a cada centro para considerar distancia + espera total.
**Actor:** Paciente / Familiar
**Precondición:** Búsqueda ejecutada (RF-01/02), centros coincidentes, ubicación paciente conocida.
**Nota:** Si MVP excluye RF-05 (Pendiente #5 = No), este E02 documenta el diseño para futura iteración.

## 3. Diagrama Mermaid (loop por centro + alt dato/no dato)
sequenceDiagram
    autonumber
    actor Paciente
    participant BuscadorCentros
    participant CentroSalud as "CentroSalud (datos)"
    participant CalculadorTraslado

    rect rgb(230,240,255)
        note right of Paciente: Estado 02 · Lista resultados\n(RF-01/02/03/04 ya mostrados)
        Paciente->>BuscadorCentros: (vista lista)
        
        loop [para cada centro en resultados]
            BuscadorCentros->>CalculadorTraslado: estimarTraslado(ubicacionPaciente, centro.ubicacion)
            CalculadorTraslado->>CalculadorTraslado: calcularRuta(origen, destino)
            alt [ruta calculada] CA-RF-05a
                CalculadorTraslado-->>BuscadorCentros: tiempoTraslado (minutos)
                BuscadorCentros->>BuscadorCentros: actualizar CentroSaludDTO.tiempoTrasladoEstimado
            else [sin ruta / error] CA-RF-05b
                CalculadorTraslado-->>BuscadorCentros: null / error
                BuscadorCentros->>BuscadorCentros: CentroSaludDTO.tiempoTrasladoEstimado = null
            end
        end
        
        BuscadorCentros-->>Paciente: ListaCentrosResultado actualizada (con tiempo traslado)
        note right of Paciente: Estado 02 actualizado\nAhora cada centro muestra:\n- Saturación (RF-03)\n- Tiempo espera (RF-04)\n- **Tiempo traslado (RF-05)**\n- Disponibilidad
    end
```

### Propuestas de operaciones para Clases (Jesús implementa en Clases):
| Mensaje | Operación propuesta | RF/CA |
|---|---|---|
| `estimarTraslado(origen, destino)` | `CalculadorTraslado.estimarTraslado(Ubicacion, Ubicacion): Integer?` | RF-05, CA-RF-05a/b |
| `calcularRuta(origen, destino)` | `CalculadorTraslado.calcularRuta(Ubicacion, Ubicacion): Ruta?` | Interno |

### Diccionario de datos:
| Elemento | Tipo (dominio/control) | Reglas |
|---|---|---|
| ubicacionPaciente | Ubicacion | Del input RF-01 (lat/lng/dirección). Se usa en CalculadorTraslado. |
| centro.ubicacion | Ubicacion | De CentroSalud (1..1). |
| tiempoTrasladoEstimado | Integer (minutos) | 0..1 en CentroSaludDTO. Null = "No disponible" (CA-RF-05b). |
| CalculadorTraslado | Clase de control | Nueva en Clases. Usa API de mapas o fórmula haversine + factor. |

### Pendientes de validar:
- [ ] **Pendiente #5:** ¿RF-05 entra en MVP? (Decide Coordinación). Si NO, este E02 queda como diseño futuro.
- [ ] ¿Cálculo real (API mapas) o aproximado (haversine + factor)? Define Desarrollo.
- [ ] ¿Ubicación paciente se guarda en Busqueda o en Paciente? (Pendiente #4, decide Análisis).
- [ ] Coherencia con Clases: `CalculadorTraslado` existe con operación pública `estimarTraslado()`.

---

## 4. Checklist para tu PR (u4-emmanuel-obregon)

### Revisión PR #6 (BLOQUEANTE — hacer YA)
- [ ] Revisar PR #6 en GitHub (u4-jonnatan-martinez → main)
- [ ] Pasar checklist coherencia (Sección 1 arriba) — comentar en PR línea por línea
- [ ] Approve PR #6 si todo OK, o request changes con detalles

### Tu rama (tras merge PR #6)
- [ ] `docs/U4/modelos/U4-E01_Checklist_Coherencia.md` con checklist completado
- [ ] `docs/U4/U4-E01_Estructura_PDF.md` creado
- [ ] `docs/U4/modelos/individuales/U4-E02_Obregon_Emmanuel_Secuencia.md` creado (RF-05)
- [ ] Armar `docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf` (Sección 2 estructura)
- [ ] Exportar Mermaid a imágenes (coordinar con equipo, Sección 5)
- [ ] `gestion/Bitacoras/U4/U4-E04_Obregon_Emmanuel_Bitacora.pdf` (trabajo real)
- [ ] Subir PDFs E02 (4) y E04 (4) a Classroom (idénticos a main)
- [ ] Pegar enlaces en Trello: [ACT-49] (E01), [ACT-51] (E02), [ACT-64] (E02 Jonnatan)
- [ ] PR a main, revisor asignado (Jonnatan o Jesús según README)
- [ ] NO merge propio, NO force push

---

## 5. Exportación Mermaid → Imágenes (coordinar con equipo)

> **Herramienta sugerida:** Mermaid CLI (`mmdc`) o extensiones VS Code / GitHub web.

```bash
# Ejemplo con mmdc (instalar: npm install -g @mermaid-js/mermaid-cli)
mmdc -i docs/U4/modelos/U4-E01_CasosUso.md -o docs/U4/imagenes/U4-E01_CasosUso.png -w 1920
mmdc -i docs/U4/modelos/U4-E01_Dominio.md -o docs/U4/imagenes/U4-E01_Dominio.png -w 1920
mmdc -i docs/U4/modelos/U4-E01_Clases.md -o docs/U4/imagenes/U4-E01_Clases.png -w 1920
mmdc -i docs/U4/modelos/U4-E01_Secuencia.md -o docs/U4/imagenes/U4-E01_Secuencia.png -w 1920
```

- Crear carpeta `docs/U4/imagenes/` con `.gitkeep`
- Verificar que imágenes se ven bien en PDF (no cortadas, legibles)
- Nombrar: `U4-E01_CasosUso.png`, `U4-E01_Dominio.png`, `U4-E01_Clases.png`, `U4-E01_Secuencia.png`