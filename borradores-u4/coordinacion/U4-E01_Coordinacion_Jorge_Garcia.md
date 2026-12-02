# BORRADOR — Coordinación (Jorge García) — U4-E01 y E02 RF-04

**⚠️ BORRADOR — Cada quien lo revisa, adapta y sube desde su cuenta**  
**Fecha:** 2026-11-30  
**Para:** Jorge García Villegas (Coordinación)  
**Rama destino:** `u4-jorge-garcia` (crear tras merge PR #6 desde main)  
**Basado en:** Dominio actual (8 conceptos), Casos de Uso (2 UC), Secuencia individual Jonnatan (RF-01)

---

## 1. Antecedentes y alcance (para E01)

> **Qué escribir:** Contexto del proyecto XALTIL, problema que resuelve, alcance del modelo de análisis (qué está dentro/afuera), stakeholders, restricciones conocidas.

**Puntos sugeridos (adapta con tus palabras):**
- XALTIL: plataforma para consultar centros de salud y solicitar turnos
- Problema: Pacientes no saben qué centros tienen disponibilidad, saturación, tiempo de espera
- Alcance U4: Modelo de análisis (Casos de Uso, Dominio, Clases, Secuencia) para **MVP**
- **Dentro del MVP:** RF-01 a RF-04, RF-06, RF-07, RNF-01, RG-01 a RG-03
- **Fuera del MVP (P2):** RF-05 (traslado), RF-07 confirmación avanzada (ver Pendiente #5)
- Stakeholders: Paciente/Familiar (actor principal), Personal Recepción (actor externo, actualiza datos vía RG-02), Centros de salud (fuente de datos)

---

## 2. Revisión del boceto U3 (Estados 01–04 ↔ RF/UC)

> **Qué hacer:** Mapear cada estado del prototipo (U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf) a RF y UC del modelo.

| Estado boceto | Qué muestra | RF cubiertos | UC | Notas |
|---|---|---|---|---|
| **Estado 01** | Inicio: campos ubicación + especialidad, botón "Buscar centros" | RF-01 (entrada) | UC-01 | Validación CA-RF-01b si falta dato |
| **Estado 02** | Lista resultados: nombre, ubicación, saturación (B/M/A), tiempo espera, disponibilidad, botón "Solicitar turno" | RF-02 (lista ≥3 o aviso), RF-03 (saturación), RF-04 (tiempo espera), RF-05 (traslado P2) | UC-01 | CA-RF-02b: aviso si <3 |
| **Estado 03A** | Confirmación turno: folio, datos centro | RF-06 (éxito), RF-07 (folio) | UC-02 | Camino principal CA-RF-06a |
| **Estado 03B** | Error "Este centro no tiene disponibilidad" + botón "Elegir otro centro" | RF-06 (fallo RG-01) | UC-02 | Alternativa CA-RF-06b → vuelve a Estado 02 |
| **Estado 04** | Consulta folio provisional (sin RF propio en U3) | — | — | **Pendiente #6**: ¿incluir en MVP? Decide Coordinación |

> **Entregable:** Tabla en E01 (sección "Trazabilidad boceto → Modelo").

---

## 3. Trazabilidad completa (RF → UC → Dominio → Clases → Secuencia)

> **Qué hacer:** Matriz que une todo. Usa los conceptos del Dominio actual (8 conceptos).

| RF | UC | Conceptos Dominio involucrados | Clases (propuestas) | Secuencia (mensajes clave) |
|---|---|---|---|---|
| RF-01 | UC-01 | Busqueda, Ubicacion, EspecialidadMedica | BuscadorCentros.buscar(), validarEntrada() | buscarCentros(), validarEntrada() |
| RF-02 | UC-01 | Busqueda → CentroSalud[*], CentroSalud (nivelSaturacion, tiempoEsperaEstimado, tieneDisponibilidad) | CentroSaludDTO, BuscadorCentros.consultarCentros() | consultarCentros(), retorno lista |
| RF-03 | UC-01 | CentroSalud.nivelSaturacion : NivelSaturacion | CentroSalud.getNivelSaturacion() | (incluido en datos de CentroSaludDTO) |
| RF-04 | UC-01 | CentroSalud.tiempoEsperaEstimado | CentroSalud.getTiempoEsperaEstimado() | (incluido en datos de CentroSaludDTO) |
| RF-05 (P2) | UC-01 | Ubicacion (paciente), CentroSalud.ubicacion, CalculadorTraslado | CalculadorTraslado.estimarTraslado() | loop por centro: estimarTraslado() |
| RF-06 | UC-02 | SolicitudTurno, CentroSalud.tieneDisponibilidad (RG-01), EstadoSolicitud | GestorTurnos.solicitarTurno(), CentroSalud.hayDisponibilidad() | solicitarTurno(), hayDisponibilidad(), generarFolio() |
| RF-07 | UC-02 | SolicitudTurno.folio : String, EstadoSolicitud.CONFIRMADA | GestorTurnos.generarFolio(), SolicitudTurno constructor | generarFolio(), retorno confirmación |
| RNF-01 | UC-01, UC-02 | Paciente (datos protegidos por RG-03) | CentroSaludDTO (SIN datos Paciente) | (transversal, no mensaje específico) |

> **Entregable:** Esta matriz en E01 (sección "Trazabilidad completa").

---

## 4. Decisiones de MVP y Estado 04 (Pendientes #5 y #6 — TÚ DECIDES)

| Pendiente | Opciones | Recomendación | Tu decisión |
|---|---|---|---|
| **#5: ¿RF-05 y RF-07 (P2) en MVP?** | A) Sí, todo en MVP / B) No, solo RF-01 a RF-04, RF-06, RF-07 básico / C) RF-05 sí, RF-07 avanzado no | **B** (MVP mínimo viable: búsqueda + solicitud + confirmación simple). RF-05 añade CalculadorTraslado y Ubicación paciente. RF-07 "avanzado" (QR, notificaciones) fuera. | [ ] A / [ ] B / [ ] C |
| **#6: Estado 04 (consulta folio) ¿en MVP?** | A) Sí, como UC-03 "Consultar turno por folio" / B) No, fuera de MVP (provisional en U3 sin RF) / C) Solo si hay tiempo | **B** (U3 dice "provisional", sin RF propio. No añadir UC sin requisito). Si se incluye, necesitaría RF nuevo y UC-03. | [ ] A / [ ] B / [ ] C |

> **Acción:** Marca tu decisión, documenta en acta/comentario PR, y actualiza modelos si cambia alcance.

---

## 5. E02 Individual: RF-04 (Tiempo espera estimado)

> **Basado en:** Dominio actual (`CentroSalud.tiempoEsperaEstimado : Integer`, puede ser "No disponible" = null/0), Caso de Uso UC-01.

### Estructura sugerida para `U4-E02_Garcia_Jorge_Secuencia.md`:

```markdown
# U4-E02: Diagrama de Secuencia Individual — Tiempo espera estimado (RF-04)
**Autor:** García Villegas Jorge (Coordinación) | Rama: u4-jorge-garcia

## 1. Referencias
- RF principal: RF-04 (mostrar tiempo espera estimado por centro)
- CA: CA-RF-04a (centro tiene dato → muestra minutos), CA-RF-04b (centro sin dato → muestra "No disponible")
- Dominio: CentroSalud.tiempoEsperaEstimado : Integer (0..1), NivelSaturacion

## 2. Escenario
**Objetivo:** El paciente ve el tiempo de espera estimado de cada centro en la lista de resultados para decidir.
**Actor:** Paciente / Familiar
**Precondición:** Búsqueda ejecutada (RF-01/02), centros coincidentes obtenidos.

## 3. Diagrama Mermaid (con alt para dato/no dato)
sequenceDiagram
    autonumber
    actor Paciente
    participant Sistema as "Sistema XALTIL"
    participant CentroSalud as "CentroSalud (datos)"

    rect rgb(230,245,230)
        note right of Paciente: Estado 02 · Lista resultados\n(RF-01/02 ya ejecutados)
        Paciente->>Sistema: (vista lista centros)
        Sistema->>CentroSalud: obtenerTiempoEspera(centroId)
        alt [centro tiene dato] CA-RF-04a
            CentroSalud-->>Sistema: tiempoEsperaEstimado (minutos)
            Sistema-->>Paciente: muestra "X min" en fila del centro
        else [centro sin dato] CA-RF-04b
            CentroSalud-->>Sistema: null / sin dato
            Sistema-->>Paciente: muestra "No disponible" en fila del centro
        end
    end
```

### Propuestas de operaciones para Clases (Jesús decide):
| Mensaje | Operación propuesta | RF/CA |
|---|---|---|
| `obtenerTiempoEspera(centroId)` | `CentroSalud.getTiempoEsperaEstimado(): Integer?` | RF-04, CA-RF-04a/b |

### Diccionario de datos (solo dominio):
| Elemento | Tipo (dominio) | Reglas |
|---|---|---|
| tiempoEsperaEstimado | Integer (minutos) | Nullable. Si null → "No disponible" (CA-RF-04b). Viene de RG-02 (centro actualiza). |

### Pendientes de validar:
- [ ] ¿El tiempo espera se calcula en tiempo real o es dato almacenado? (RG-02: centro actualiza)
- [ ] ¿Unidad siempre minutos? ¿Rango válido?
- [ ] Coherencia con Clases: `CentroSalud.getTiempoEsperaEstimado()` debe existir.

---

## 6. Checklist para tu PR (u4-jorge-garcia)

- [ ] Archivo `docs/U4/modelos/U4-E01_CasosUso.md` actualizado con antecedentes, revisión boceto, trazabilidad
- [ ] Archivo `docs/U4/modelos/individuales/U4-E02_Garcia_Jorge_Secuencia.md` creado
- [ ] Diagramas Mermaid renderizan en GitHub (verificar)
- [ ] Enlace al original en cada archivo (URL GitHub de tu rama)
- [ ] E04 bitácora en `gestion/Bitacoras/U4/U4-E04_Garcia_Jorge_Bitacora.pdf` (trabajo real)
- [ ] PR a main, revisor asignado (Emmanuel según README)
- [ ] NO merge propio, NO force push