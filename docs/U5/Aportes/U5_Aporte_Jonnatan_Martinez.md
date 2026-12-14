# Aporte Unidad 5 — Martínez Aquino Jonnatan

- **Proyecto:** XALTIL (**Equipo:** Webtons)
- **Rol en Unidad 5:** Análisis
- **Rama de trabajo:** `u5-JonnatanMartinez`

# G. Análisis individual · U5-E02

## G.1 Análisis del proyecto propio  
Identifiqué una discrepancia de versiones entre el diagrama de secuencia del equipo (`U4-E01_Secuencia.md`, líneas 24–62) y mi secuencia individual (`U4-E02_Jonnatan_Martinez_Secuencia.md`, líneas 72–90): el equipo modela BuscadorCentros, GestorTurnos, CalculadorTraslado como participantes técnicos, mientras que mi análisis usa un solo participante «Sistema XALTIL» y delega la estructura interna a Desarrollo (Decisión 130, §6). Consecuencia: al integrar, los mensajes de la secuencia de equipo no coincidirán con las operaciones que yo propuse para Clases (buscar(), validarEntrada(), consultarCentros()). Mejora: en el PR de integración de U4-E01, acordar que la secuencia de equipo use participantes genéricos en análisis (como mi E02) y que Desarrollo refine a clases técnicas en su rama u4-jesus-ortiz. Comprobación: cotejar que cada mensaje de U4-E01_Secuencia.md exista como operación + en U4-E01_Clases.md (regla §4 pendientes U4-E01_Clases.md).

## G.2 Comparación de enfoques de proceso  
Comparo PSP (Personal Software Process) y TSP (Team Software Process) (fuentes: CMU SEI, diapositiva 12). PSP aporta disciplina individual: planificación con PROBE, registro de tiempo/defectos, revisiones personales antes de integrar — útil para que cada integrante (Análisis, Desarrollo, QA) entregue artefactos coherentes (ej. mi secuencia con operaciones trazables a Clases). TSP extiende eso al equipo: roles definidos (Planificador, Calidad, Soporte), reuniones semanales, métricas de proceso compartidas y compromiso de calidad colectivo — aborda directamente nuestra regla «nadie revisa su propio PR» y el flujo Rama → PR → Revisión → Integración (Figura 1, informe D). Práctica verificable que adoptaríamos: reunión semanal TSP (Launch/Weekly) de 15 min donde cada rol reporte: «¿qué completé?, ¿qué defectos encontré en revisión?, ¿qué bloquea al siguiente?»; se registra en acta (Trello/GitHub) y sirve de evidencia de aseguramiento (D). PSP sola no garantiza coordinación; TSP sin base individual falla. Juntos cubren ambos niveles.

# H. Bitácora, retrospectiva y transferencia · U5-E04

## H. Aportación real en U5  
Redacté las dos cadenas completas del Plan de calidad (B) con requisitos reales RF-01 y RF-06, factores ISO 25010, riesgos, pruebas diseñadas y métricas con fórmula+meta (informe B, Tablas 1–2). Comprobé trazabilidad U3→U4 en autocomprobación E (Tabla 4): RF-01/RF-02 <-> UC-01 y criterios CA-RF-01a/b/CA-RF-02a/b sin discrepancias. Revisé y corregí el flujo de aseguramiento (D) y la Figura 1 (Rama → PR → Revisión → Integración → Verificación). Evidencias: `docs/U5/U5-E01_XALTIL_CalidadYCierre.pdf` (secciones B, D, E), PR de integración U5, tarjeta Trello [ACT-71][U5-E01-Análisis].

## Aprendizaje y transferencia  
Entendí que diseñar pruebas y métricas sin software ejecutable exige separar «prueba diseñada» (situación/acción/resultado) de «ejecución» (evidencia real) — error frecuente en U3. Haría distinto: validar criterios U3 contra modelos U4 antes de escribir B, no en paralelo. Quien continúe debe: (1) cerrar la discrepancia secuencia-equipo vs secuencia-individual (pendiente F, fila 1) alineando participantes y operaciones en PR de U4-E01; (2) confirmar P-04 (autorización/privacidad) para completar RNF-01 y CA-RNF-01; (3) usar `U4-E02_Jonnatan_Martinez_Secuencia.md` (§4, Tabla operaciones) como base para `U4-E01_Clases.md`.
