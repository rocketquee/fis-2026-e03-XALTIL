# XALTIL

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 10 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** Pacientes y familiares no cuentan con información unificada y confiable para comparar centros de salud por disponibilidad, saturación y tiempos de espera.
- **Objetivo:** Documentar una propuesta web que permita consultar y comparar centros y, si existe disponibilidad, solicitar un turno.
- **Alcance:** Se documentaron el negocio, requisitos, criterios de aceptación, prototipo y modelos de análisis. No se implementó la aplicación ni se validaron los supuestos con pacientes o centros de salud.
- **Logros del proyecto (puntos fuertes):** U3 consolidó los requisitos funcionales y no funcionales con reglas y criterios de aceptación en [U3-E01](docs/U3/U3-E01_XALTIL_Requisitos.md). U4 integró casos de uso, dominio, clases y secuencia en un informe de equipo; sus modelos fuente están en [docs/U4/modelos](docs/U4/modelos/).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Obregón Estrada Emmanuel | Análisis | Desarrollo | Coordinación | Documentación y Calidad| Documentación y Calidad | 
| Martínez Aquino Jonnatan | Coordinación | Calidad | Desarrollo | Análisis | Análisis |
| Ortiz Saucedo Jesús Adán | Calidad | Coordinación | Análisis | Desarrollo | Desarrollo |
| García Villegas Jorge Ignacio | Desarrollo | Análisis | Documentación | Coordinación | Coordinación |

**Cambios de integrantes o proyecto:** Se mantienen XALTIL y los cuatro integrantes. Los roles se redistribuyeron entre unidades: U3 y U4 documentan asignaciones distintas y U5 usa los roles indicados en esta tabla. U1–U2 reflejan la asignación del README anterior; no se encontró una tabla histórica separada por unidad.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema, propuesta y organización del equipo; se generaron acta, metodología, propuesta y análisis individuales. | [Evidencias U1](docs/U1/) |
| U2 | Se describieron los procesos AS-IS y TO-BE y la propuesta de valor del negocio. | [Modelo editable](docs/U2/U2-E01_Xaltil_ModeloNegocio.md) · [Diagramas](docs/U2/DIAGRAMAS.pdf) |
| U3 | Se especificaron requisitos, reglas y criterios de aceptación y se documentó el recorrido del prototipo. | [Requisitos](docs/U3/U3-E01_XALTIL_Requisitos.md) · [Recorrido del prototipo](docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf) |
| U4 | Se integraron los modelos de casos de uso, dominio, clases y secuencia; la comparación con fuentes editables queda como continuidad en U5-F. | [Informe U4](docs/U4/U4-E01_Xaltil_ModeloAnalisis.pdf) |
| U5 | Se documentaron el plan de calidad, revisión cruzada, continuidad, aportaciones individuales y referencias. | [U5-E01_XALTIL_CalidadYCierre.pdf](docs/U5/U5-E01_Xaltil_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | [Modelo editable U2-E01](docs/U2/U2-E01_Xaltil_ModeloNegocio.md) · [Diagramas en PDF](docs/U2/DIAGRAMAS.pdf) |
| U3: prototipo o wireframes | [Recorrido del prototipo en PDF](docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf). No se encontró el archivo fuente editable en las copias revisadas. |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Carpeta de modelos editables](docs/U4/modelos/) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil).
- **Actividad principal de U5:** Cierre documental del informe U5-E01. [Consultar tablero](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil); la tarjeta específica y su URL no se pudieron identificar en las copias recibidas. Resultado: informe E01 con apartados A–I y pendientes de continuidad documentados.
- **PR individuales U5:** [Jonnatan Martínez Aquino — PR #28](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/28); [Jorge Ignacio García Villegas — PR #27](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/27); [Jesús Adán Ortiz Saucedo — PR #25](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/25); [Emmanuel Obregón Estrada — PR #26](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/26).
- **Rama de integración U5:** [u5-integracion](https://github.com/rocketquee/fis-2026-e03-XALTIL/tree/u5-integracion).
- **PR general hacia main:** [PR hacia main](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/31).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** InscribeTEC.
- **Proyecto que nos revisó:** TeConnect Wievs.
- **Observaciones y decisiones:** Ahí calificamos al equipo InscribeTEC y tomamos la decisión de darle observaciones sobre lo que le falta. Consultar también el apartado E del [informe U5](docs/U5/U5-E01_Xaltil_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo [informe U5](docs/U5/U5-E01_Xaltil_CalidadYCierre.pdf).
- **Siguiente paso prioritario:** reconciliar los modelos editables de U4 con el PDF integrado antes de publicarlos como versión vigente. El pendiente está primero en F y su cierre exige que las fuentes y el PDF coincidan y que los mensajes de secuencia correspondan a operaciones de clases; resolverlo mejora la trazabilidad de los requisitos para el trabajo posterior.

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 10 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** Pacientes y familiares no cuentan con información unificada y confiable para comparar centros de salud por disponibilidad, saturación y tiempos de espera.
- **Objetivo:** Documentar una propuesta web que permita consultar y comparar centros y, si existe disponibilidad, solicitar un turno.
- **Alcance:** Se documentaron el negocio, requisitos, criterios de aceptación, prototipo y modelos de análisis. No se implementó la aplicación ni se validaron los supuestos con pacientes o centros de salud.
- **Logros del proyecto (puntos fuertes):** U3 consolidó los requisitos funcionales y no funcionales con reglas y criterios de aceptación en [U3-E01](docs/U3/U3-E01_XALTIL_Requisitos.md). U4 integró casos de uso, dominio, clases y secuencia en un informe de equipo; sus modelos fuente están en [docs/U4/modelos](docs/U4/modelos/).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Obregón Estrada Emmanuel | Coordinación | Coordinación | Coordinación | Calidad y Documentación | Documentación |
| Martínez Aquino Jonnatan | Análisis | Análisis | Desarrollo / prototipo | Análisis | Análisis |
| Ortiz Saucedo Jesús Adán | Desarrollo | Desarrollo | Análisis y QA / revisión | Desarrollo | Desarrollo |
| García Villegas Jorge Ignacio | Calidad y Documentación | Calidad y Documentación | Documentación | Coordinación | Coordinación |

**Cambios de integrantes o proyecto:** Se mantienen XALTIL y los cuatro integrantes. Los roles se redistribuyeron entre unidades: U3 y U4 documentan asignaciones distintas y U5 usa los roles indicados en esta tabla. U1–U2 reflejan la asignación del README anterior; no se encontró una tabla histórica separada por unidad.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Problema, propuesta y organización del equipo; se generaron acta, metodología, propuesta y análisis individuales. | [Evidencias U1](docs/U1/) |
| U2 | Se describieron los procesos AS-IS y TO-BE y la propuesta de valor del negocio. | [Modelo editable](docs/U2/U2-E01_Webtons_ModeloNegocio.md) · [Diagramas](docs/U2/DIAGRAMAS.pdf) |
| U3 | Se especificaron requisitos, reglas y criterios de aceptación y se documentó el recorrido del prototipo. | [Requisitos](docs/U3/U3-E01_XALTIL_Requisitos.md) · [Recorrido del prototipo](docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf) |
| U4 | Se integraron los modelos de casos de uso, dominio, clases y secuencia; la comparación con fuentes editables queda como continuidad en U5-F. | [Informe U4](docs/U4/U4-E01_XALTIL_ModeloAnalisis.pdf) |
| U5 | Se documentaron el plan de calidad, revisión cruzada, continuidad, aportaciones individuales y referencias. | [U5-E01_XALTIL_CalidadYCierre.pdf](docs/U5-E01_XALTIL_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | [Modelo editable U2-E01](docs/U2/U2-E01_Webtons_ModeloNegocio.md) · [Diagramas en PDF](docs/U2/DIAGRAMAS.pdf) |
| U3: prototipo o wireframes | [Recorrido del prototipo en PDF](docs/U3/Prototipo/U3_Prototipo_Xaltil_Recorrido.pdf). No se encontró el archivo fuente editable en las copias revisadas. |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Carpeta de modelos editables](docs/U4/modelos/) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil).
- **Actividad principal de U5:** Cierre documental del informe U5-E01. [Consultar tablero](https://trello.com/invite/b/6ab3e1e69ddbfdfb65d743b3/ATTI15901626cd3b02df1fcdb142d9ead4393461F259/xaltil); la tarjeta específica y su URL no se pudieron identificar en las copias recibidas. Resultado: informe E01 con apartados A–I y pendientes de continuidad documentados.
- **PR individuales U5:** [Jonnatan Martínez Aquino — PR #28](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/28); [Jorge Ignacio García Villegas — PR #27](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/27); [Jesús Adán Ortiz Saucedo — PR #25](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/25); [Emmanuel Obregón Estrada — PR #26](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/26).
- **Rama de integración U5:** [u5-integracion](https://github.com/rocketquee/fis-2026-e03-XALTIL/tree/u5-integracion) (nombre inferido de la carpeta recibida; no fue posible verificar la rama remota).
- **PR general hacia main:** [Consultar Pull Requests del repositorio](https://github.com/rocketquee/fis-2026-e03-XALTIL/pulls). No se confirmó un PR general definitivo en los archivos locales.

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** InscribeTEC.
- **Proyecto que nos revisó:** TeConnect Wievs.
- **Observaciones y decisiones:** Ahí calificamos al equipo InscribeTEC y tomamos la decisión de darle observaciones sobre lo que le falta. Consultar también el apartado E del [informe U5](docs/U5-E01_XALTIL_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo [informe U5](docs/U5-E01_XALTIL_CalidadYCierre.pdf).
- **Siguiente paso prioritario:** reconciliar los modelos editables de U4 con el PDF integrado antes de publicarlos como versión vigente. El pendiente está primero en F y su cierre exige que las fuentes y el PDF coincidan y que los mensajes de secuencia correspondan a operaciones de clases; resolverlo mejora la trazabilidad de los requisitos para el trabajo posterior.
