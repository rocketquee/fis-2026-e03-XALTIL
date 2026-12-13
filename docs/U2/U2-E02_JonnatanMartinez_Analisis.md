# CONSULTA DE DISPONIBILIDAD Y RESERVA DE TURNOS EN CENTROS DE SALUD

Jonnatan Martínez Aquino · Ingeniería en Sistemas Computacionales  
Equipo: Webtons · Proyecto: XALTIL · Docente: Ruth Aivi Chávez Rodríguez  
Materia: Fundamentos de Ingeniería de Software (SCC-1007)  
Evidencia: U2-E02 · Fecha de actualización: 12/12/2026

---

## 1. Identificación del proceso y mejora

Este documento analiza la factibilidad, una regla de negocio y los riesgos del proyecto XALTIL, enfocado en el proceso de consulta de disponibilidad y reserva de turnos en centros de salud. La mejora propuesta consiste en centralizar la ocupación y los tiempos de espera en una plataforma web para que el paciente decida a qué centro acudir y solicite su turno antes de salir de casa.

**Alcance del análisis:** evaluar la viabilidad técnica, operativa, económica y legal de la primera versión de XALTIL (prototipo web funcional de consulta y reserva); no abarca una aplicación móvil ni la integración total con todos los sistemas hospitalarios.

## 2. Análisis de una regla de negocio

La regla analizada es: «Solo se puede confirmar un turno o cita si el centro de salud reporta disponibilidad en el sistema».

- **Origen (fuente):** suposición por comprobar. No se realizó entrevista con personal administrativo ni existe registro de campo; la regla se deriva del proceso modelado en `U2-E01`. Se comprobará mediante una entrevista breve estructurada o cuestionario escrito (con minuta firmada o correo institucional) dirigido al encargado de recepción y al área administrativa de un centro piloto, registrando fecha, persona consultada y evidencia.
- **Paso donde se aplica:** en el proceso propuesto (`TO-BE` de `U2-E01`), después de consultar centros disponibles y seleccionar una opción, antes de registrar y confirmar el turno.
- **Quién la verifica:** el Sistema XALTIL (verificación automatizada de disponibilidad vigente) y el personal de recepción del centro de salud (validación del cupo real).
- **Información que necesita:** identificador del centro, especialidad y horario solicitados, estado de ocupación/cupos disponibles vigentes y hora de última actualización.
- **Ejemplo que cumple:** el paciente ingresa su ubicación y especialidad; el Centro A muestra cupo vigente, selecciona un horario, el sistema y recepción validan el cupo, se registra la cita y el usuario recibe confirmación.
- **Ejemplo que no cumple:** el paciente intenta agendar en el Centro B con saturación del 100 % (sin cupo); el sistema bloquea la confirmación, muestra «No hay disponibilidad en este centro, por favor elige otra opción» y regresa a la lista de centros alternativos.

**Importancia en el proceso:** esta regla evita la sobreventa de citas y los desplazamientos innecesarios a centros saturados, protegiendo la confianza en la plataforma.

## 3. Dos riesgos identificados

La Tabla 1 resume los dos riesgos principales detectados en el proceso propuesto y sus acciones preventivas.

**Tabla 1.** *Riesgos identificados en el proceso de consulta y reserva de turnos*

<!-- cols: 1.45, 3.25, 2.8 -->
| Pregunta | 1. Datos desactualizados | 2. Caída del servidor |
|---|---|---|
| **¿Qué podría ocurrir?** | Que XALTIL muestre niveles de saturación o tiempos de espera que ya no correspondan al estado real del centro. | Que el servidor de XALTIL se caiga o responda con lentitud ante alta demanda de usuarios. |
| **¿Cuál sería su causa?** | Falta de actualización oportuna por el personal, ausencia de responsable definido o falla en la integración interna. | Infraestructura insuficiente para soportar picos de tráfico, por ejemplo en temporada de influenza. |
| **¿A quién o qué actividad afectaría?** | Al paciente (traslado sin atención), al personal de recepción (sobrecarga en mostrador) y a la credibilidad de XALTIL. | A los pacientes en consulta/reserva, al personal que actualiza cupos y a la continuidad del servicio. |
| **¿Qué acción permitiría prevenirlo o atenderlo?** | Acordar frecuencia de actualización, mostrar hora del último registro, alertar al responsable por umbral vencido y suspender datos caducados ofreciendo centros alternativos. | Alojar en nube escalable (AWS o Azure), ejecutar pruebas de carga previas, monitorear disponibilidad y definir plan de contingencia. |

*Nota.* Elaboración propia a partir del proceso modelado en `U2-E01`. Las acciones son propuestas de mitigación, no resultados implementados.

## 4. Análisis de factibilidad

La Tabla 2 evalúa las condiciones necesarias para implementar la mejora, distinguiendo lo conocido de lo que falta comprobar.

**Tabla 2.** *Análisis de factibilidad del proyecto XALTIL: lo conocido y lo pendiente por comprobar*

<!-- cols: 1.5, 2.9, 3.1 -->
| Dimensión | Lo que conozco | Lo que falta comprobar |
|---|---|---|
| **Herramientas y datos** | Se cuenta con conocimientos y tecnologías web abiertas (React, Node.js y SQL) para construir el prototipo de consulta y reserva. | Acceso real a datos de ocupación hospitalaria, acuerdos institucionales y existencia de API o necesidad de carga manual. |
| **Personas involucradas y capacitación** | El equipo Webtons cubre las bases técnicas; el personal de recepción deberá actualizar la ocupación y validar cupos. | Disposición del personal del centro piloto, carga operativa real por turno y tiempo requerido de capacitación en mostrador. |
| **Tiempo y recursos** | Se estima un plazo de 4 a 6 semanas para un prototipo funcional web y se requiere dominio web y alojamiento en la nube. | Cotización exacta de dominio y servidor, financiamiento disponible y resultados de un piloto en un centro de salud. |
| **Condiciones legales** | El manejo de datos personales de salud en México está sujeto a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares. | Criterios jurídicos y aviso de privacidad exigidos por un centro de salud piloto para publicar ocupación y recibir turnos. |

*Nota.* Elaboración propia. Los plazos y costos son estimaciones por confirmar; no constituyen datos medidos.

## 5. Conclusión

El proyecto es viable técnicamente para un prototipo web inicial, siempre que se formalice un acuerdo piloto con al menos un centro de salud que pruebe la actualización y validación de cupos. Operativa, económica y legalmente aún faltan por verificar la disposición del personal, los costos reales de alojamiento y los requisitos de protección de datos personales. Además, debido a que no se realizó una entrevista con personal administrativo, la regla de negocio analizada queda registrada como suposición por comprobar hasta contar con evidencia documental de campo.

## 6. Fuentes y declaración de autoría e IA

### Referencias

Amazon Web Services. (s. f.). *Load test your workload*. AWS Well-Architected Framework. <https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/perf_process_culture_load_test.html>

Cámara de Diputados del H. Congreso de la Unión. (2025). *Ley Federal de Protección de Datos Personales en Posesión de los Particulares*. Diario Oficial de la Federación. <https://www.diputados.gob.mx/LeyesBiblio/pdf_mov/Ley_Federal_de_Proteccion_de_Datos_Personales-Posesion-Particulares.pdf>

Murray, M., Davies, M., & Boushon, B. (2011). Advanced access scheduling outcomes: A systematic review. *Annals of Family Medicine, 9*(Suppl. 1), S6–S11. <https://doi.org/10.1370/afm.1245>

Zhao, P., Yoo, I., Lavoie, J., Lavoie, B. J., & Simoes, E. (2017). Web-based medical appointment systems: A systematic review. *Journal of Medical Internet Research, 19*(4), e134. <https://doi.org/10.2196/jmir.6747>

<!-- /refs -->

**Declaración de autoría (individual vs. equipo):** Jonnatan Martínez Aquino realizó de forma individual la redacción íntegra de este documento, el análisis de la regla de negocio (incluidos origen, paso, verificación, información requerida y ejemplos), la elaboración detallada de los riesgos y medidas de mitigación, la evaluación de factibilidad separando lo conocido de lo pendiente, la conclusión y la selección de referencias APA 7. Del trabajo en equipo con Webtons (`U2-E01`) se tomó únicamente la delimitación base del problema, los stakeholders, los procesos AS-IS/TO-BE y la discusión grupal previa sobre riesgos.

**Declaración de uso de IA:** se empleó Perplexity como apoyo para la búsqueda y organización inicial de fuentes bibliográficas, así como apoyo automatizado para la estructuración en Markdown, revisión de redacción y maquetación del PDF conforme a la rúbrica, manteniendo el análisis, la verificación de veracidad y la validación final bajo responsabilidad exclusiva del estudiante.
