# Aporte individual — Jesús Adán Ortiz Saucedo

* **Proyecto:** XALTIL
* **Equipo:** Webtons
* **Sección del proceso asignada:** Visualización de nivel de saturación estimado y tiempo estimado de espera (RF-03 y RF-04)
* **Rol principal de la U3:** Análisis
* **Fecha:** 2026-11-17

## 1. Información que necesito obtener

* **Pregunta 1:** ¿Cómo se registra o calcula de forma estimada la ocupación y el tiempo de espera en los centros de salud (por ejemplo, según fichas/turnos entregados, médicos en turno o parámetros operativos definidos) y qué frecuencia de actualización estimada sería viable en la plataforma sin depender de sistemas en tiempo real?
* **Pregunta 2:** ¿Qué formato resulta más claro y útil para los pacientes antes de desplazarse: categorías visuales de saturación estimada (Bajo, Medio, Alto), un rango aproximado de espera o una referencia estimada en minutos/horas?
* **Técnica elegida y motivo:** Revisión documental complementada con entrevista semiestructurada y observación directa en sala de espera/recepción. La observación permite apreciar el flujo de atención y acumulación de turnos sin interferir con la operación, mientras que la entrevista breve ayuda a contrastar qué información estimada es comprensible para los pacientes y viable de registrar.
* **Fuente a consultar:** Personal administrativo o de recepción (Fuente F-03) y pacientes o familiares en sala de espera (Fuente F-02), sujeto a validación de permisos/alcance.
* **Fecha prevista o estado:** Fecha de referencia 17/11/2026; **pendiente** de ejecución formal y de adjuntar notas/bitácoras de campo verificables, así como de validar la frecuencia de actualización con directivos o responsables operativos.

## 2. Información que ya tengo

* **Fuente real:** Documento `U2-E01` (*Inicio del modelado del negocio*, Equipo Webtons, 07/10/2026, respaldado en `docs/U2/`) y especificación `U3-E01` (`docs/U3/U3-E01_XALTIL_Requisitos.md`, 03/11/2026).
* **Respaldo de campo:** Las consultas a pacientes y personal de recepción no cuentan con notas de campo adjuntas en este paquete y figuran como pendientes de respaldo formal.
* **Hallazgo / hipótesis de trabajo:** A partir del contexto del dominio y la revisión documental (`U2-E01` y `U3-E01`), se asume que no todos los centros cuentan con datos automatizados en tiempo real y que mostrar un minuto exacto puede inducir a error si cambia la carga operativa; por ello, las categorías (`Bajo`, `Medio`, `Alto`) y los tiempos de espera deben tratarse como **estimaciones referenciales** y no como datos en tiempo real.
* **Dudas:** Confirmar si existirá autorización y disponibilidad operativa para registrar o actualizar estimaciones periódicas (por ejemplo, cada 30 o 60 minutos) y definir cómo se mostrarán los datos cuando no haya registros vigentes.

## 3. Necesidades identificadas

* **N-01:** Los usuarios necesitan conocer una estimación clara del nivel de saturación (`Bajo`, `Medio` o `Alto`) de los centros de salud antes de desplazarse, aclarando que es un dato estimado/referencial y su vigencia.
* **N-03:** Los usuarios necesitan conocer un tiempo estimado de espera aproximado para valorar la conveniencia de acudir a un centro, entendiendo que es una estimación referencial sujeta a variaciones operativas y no a mediciones en tiempo real.
