# Aporte Individual Unidad 5 - Jorge Ignacio Garcia Villegas

- **Proyecto:** XALTIL  **Equipo:** Webtons
- **Rol en Unidad 5:** Coordinación
- **Rama de trabajo:** `u4-Jorge-Garcia` / `main` (Unidad 5)
- **PR previos integrados:** [https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/24]

- ## G. Análisis individual U5-E02 — Jorge Ignacio García Villegas

En el proyecto **XALTIL** (Equipo Webtons), el requisito **RF-04** (documentado en `U4-E02_Garcia_Jorge_Secuencia.md`, enlace: [PR #24 - fis-2026-e03-XALTIL](https://github.com/rocketquee/fis-2026-e03-XALTIL/pull/24)) define mostrar el tiempo estimado de espera de cada centro de salud cuando exista información para calcularlo, e indicar «No disponible» cuando no exista, complementando la saturación de **RF-03**.
* **Problema o riesgo identificado:** El origen de los datos de espera, el método de estimación, la unidad de tiempo y la frecuencia de actualización siguen pendientes de validar. Como consecuencia, podrían mostrarse tiempos desactualizados, imprecisos o inconsistentes entre centros, generando traslados innecesarios y desconfianza en el paciente al comparar opciones.
* **Mejora propuesta:** Definir reglas explícitas y verificables para el cálculo del tiempo de espera, su unidad de medida y el umbral mínimo de vigencia de los datos. Se comprobaría mediante casos de prueba documentados que verifiquen tanto estimaciones válidas (**CA-RF-04a**) como la visualización exacta de «No disponible» (**CA-RF-04b**).

### G.2 Comparación de Enfoques

Para el proyecto **XALTIL** (Equipo Webtons), se comparan **PSP** (*Personal Software Process*) y **TSP** (*Team Software Process*) respecto a si conviene reforzar la revisión individual o la coordinación de revisiones del equipo:

* **PSP:** Aporta disciplina personal mediante listas de verificación (*checklists*) y registro individual de defectos antes de integrar entregables, asegurando que cada requisito o modelo cumpla con sus criterios de aceptación.
* **TSP:** Aporta mecanismos de coordinación, roles definidos (como el rol de Coordinación en U4) e inspecciones conjuntas para garantizar la coherencia entre el trabajo de distintos integrantes.

Ambos enfoques se complementan, pero resulta prioritario reforzar la **coordinación de revisiones del equipo (TSP)** sobre una base de revisión personal (PSP). Como práctica verificable, se establece realizar inspecciones cruzadas obligatorias mediante *Pull Requests* en GitHub con una *checklist* de trazabilidad antes de aprobar cualquier cambio en el repositorio.

---

## H — Bitácora, retrospectiva y transferencia (U5-E04)

* **Aportación real en U5:** Revisé el proyecto cruzado de **InscribeTEC**, donde detecté como incidente que el diagrama de clases no se visualiza en el repositorio, lo cual impide verificar sus responsabilidades, atributos y operaciones coherentes.
* **Aprendizaje y transferencia:** Comprendí la importancia de mostrar requisitos previos y coherencia de diagramas antes de integrarlos. Realizaría revisiones con criterios definidos antes de integrar, dando seguimiento a la corrección de los formatos para asegurar su correcta trazabilidad.

---
## I - Declaración de uso de IA

** Se utilizo ChatGPT para apoyo al estructurar el contenido y darle formato al archivo en Markdown.
