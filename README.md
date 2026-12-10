# XALTIL
Equipo: Webtons

## Integrantes
* García Villegas Jorge Ignacio --- Calidad y Documentación
* Martínez Aquino Jonnatan -------- Análisis
* Obregon Estrada Emmanuel -------- Coordinación
* Ortiz Saucedo Jesús Adán -------- Desarrollo

## Organización
* docs/U1-E01: expediente del equipo  
* docs/U1-E02: análisis individuales  
* docs/U1-E04: registros de contribuciones  
* gestion/acuerdos: acuerdos del equipo  
* gestion/Bitacoras: bitácoras individuales (Bitacoras con B mayúscula)  

### Estructura U4 (Modelo de análisis)
```
docs/U4/
  U4-E01_XALTIL_ModeloAnalisis.pdf         (arma Documentación al final)
  U4-E02_Nombre_Apellido_Escenario.pdf     (uno por integrante)
  modelos/
    U4-E01_CasosUso.md
    U4-E01_Dominio.md
    U4-E01_Clases.md
    U4-E01_Secuencia.md
    individuales/
      U4-E02_Nombre_Apellido_Secuencia.md
gestion/Bitacoras/U4/
  U4-E04_Nombre_Apellido_Bitacora.pdf      (uno por integrante)
```

### Estructura U5 (Calidad y Cierre)
```
docs/U5/
  U5-E01_XALTIL_CalidadYCierre.pdf        (portada, índice y apartados A-I, incluye G y H individuales)
  U5-E02_Nombre_Apellido_Analisis.pdf      (apartado G por integrante)
  U5-E04_Nombre_Apellido_Bitacora.pdf     (apartado H por integrante)
gestion/
  acuerdos/
    NombreProyecto_Acuerdos_Trabajo.pdf *
  Bitacoras/
    U1/
    U2/
    U3/
    U4/
        └── U4-E04_Nombre_Apellido_Bitacora.pdf [I]
```

## Reglas de GitHub (obligatorias)
- **NO trabajar en main** ni hacer force push.
- **Una sola rama por persona** para E01, E02 y E04: `u4-nombre-apellido` (minúsculas, guiones).
- **NO hacer merge** ni aprobar el propio PR. El PR lo revisa otra persona.
- **Commits pequeños** con prefijo `docs:` o `fix:`. Un tema por commit.
- **NO crear PDF vacíos**. Los PDF se generan al final (E01 por Documentación, E02 y E04 individualmente).
- **Diagramas en Mermaid** (UML correcto), editables y en GitHub.
- **Respetar mayúsculas/minúsculas** existentes: `docs/U4/modelos/` (minúscula), `gestion/Bitacoras/` (B mayúscula).
- **Usar .gitkeep** en carpetas vacías.
- **Revisores de PR** (según rol):
  - Clases (Jesús) → revisa Jonnatan
  - Escenarios (Jonnatan) → revisa Emmanuel
  - PR y PDF (Emmanuel) → revisa Jonnatan o Jesús
  - Coordinación (Jorge) → revisa Emmanuel

## Seguimiento y colaboración
- **Trello:** [XALTIL](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil)
- **Classroom:** https://classroom.google.com/u/1/c/ODc1NzMxODg4OTkw?hl=es
- **PR individuales U5:** [Jonattan Martinez](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/28).
- **Rama U5:** `u5-jonnatan-martinez` (o `u5/aportes`).
- **Estado actual:** Apartados G (Análisis) y H (Bitácora/Retrospectiva) terminados y subidos en el Pull Request hacia la rama de integración.
- **PDF del informe:** `U5-E01_XALTIL_CalidadYCierre.pdf` integrado en `main` con apartados A-I completos.
