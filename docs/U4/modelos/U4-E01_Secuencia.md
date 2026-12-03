# U4-E01: Diagrama de Secuencia (Escenario Principal) — XALTIL

**Proyecto:** XALTIL (Equipo Webtons)  
**Unidad:** 4 — Modelo de análisis  
**Fecha:** 2026-11-29  
**Autor:** Martínez Aquino Jonnatan (Análisis) — *Plantilla mínima; completa Desarrollo (Jesús)*  
**Rama:** `u4-jonnatan-martinez`

> **NOTA:** Este archivo es una **plantilla mínima**. El contenido completo lo elaborará Desarrollo (Jesús) en su rama `u4-jesus-ortiz`. Ver borrador guardado en `~/borradores-u4/desarrollo/U4-E01_Secuencia.md`.

---

## 1. Referencias de origen

| Elemento | Referencia | Estado |
|---|---|---|
| **RF de origen** | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07 | [PENDIENTE: completar con docs/U3] |
| **Proceso TO-BE de origen** | Consultar disponibilidad y solicitar turno (3 carriles) | [PENDIENTE: completar con docs/U2] |
| **Boceto U3 (Prototipo)** | Estados 01 → 02 → 03A/03B → 04 | [PENDIENTE: completar con docs/U3/Prototipo] |
| **Clases (U4-E01_Clases.md)** | Operaciones que deben existir | [PENDIENTE: alinear con Clases] |

---

## 2. Diagrama de Secuencia (Mermaid) — PLANTILLA MÍNIMA

```mermaid
sequenceDiagram
    %% PLANTILLA MÍNIMA - Completar en rama u4-jesus-ortiz
    %% Escenario principal: Búsqueda → Lista → Solicitud → Confirmación
    %% 
    %% Actores: Paciente, Sistema (BuscadorCentros, GestorTurnos, CalculadorTraslado), CentroSalud
    %% 
    %% PASO 1: Búsqueda (RF-01, RF-02)
    %%   Paciente -> BuscadorCentros: buscarCentros(ubicacion, especialidad)
    %%   alt [validación exitosa] CA-RF-01a
    %%       BuscadorCentros -> BuscadorCentros: validarEntrada()
    %%       BuscadorCentros -> CentroSalud: consultarCentros()
    %%       loop por cada centro
    %%           BuscadorCentros -> CalculadorTraslado: estimarTraslado()
    %%       end
    %%       BuscadorCentros -> Paciente: List<CentroSaludDTO>
    %%   else [validación fallida] CA-RF-01b
    %%       BuscadorCentros -> Paciente: ResultadoValidacion {valido=false}
    %%   end
    %%
    %% PASO 2: Solicitud turno (RF-06, RF-07)
    %%   Paciente -> GestorTurnos: solicitarTurno(centroId)
    %%   alt [hay disponibilidad] CA-RF-06a (RG-01)
    %%       GestorTurnos -> CentroSalud: hayDisponibilidad()
    %%       GestorTurnos -> GestorTurnos: generarFolio()
    %%       GestorTurnos -> SolicitudTurno: new(...)
    %%       GestorTurnos -> Paciente: Confirmación {folio}
    %%   else [sin disponibilidad] CA-RF-06b (RG-01)
    %%       GestorTurnos -> CentroSalud: hayDisponibilidad() --> false
    %%       GestorTurnos -> Paciente: Error + "Elegir otro centro"
    %%   end
    %%
    %% Reglas:
    %% - Usar alt para éxito/error (ramas mutuamente excluyentes)
    %% - Usar loop SOLO si hay repetición real (ej. calcular traslado por centro)
    %% - Cada mensaje DEBE existir como operación pública (+) en Clases
```

---

## 3. Enlace al original

**Enlace al original:** [PENDIENTE: pegar URL de GitHub del archivo en rama u4-jesus-ortiz]

---

## 4. Pendientes de validar

- [ ] Completar escenario principal con todos los mensajes numerados
- [ ] Verificar coherencia con Clases (cada mensaje = operación existente)
- [ ] Validar alt/loop según reglas UML
- [ ] Confirmar si Estado 04 (consulta folio) se incluye (provisional en U3)
- [ ] Modelar actualización de datos por Personal Recepción (RG-02) si aplica