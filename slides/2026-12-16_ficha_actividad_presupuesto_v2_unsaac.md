### FICHA DE ACTIVIDAD GRUPAL / SEGUNDA UNIDAD

# Presupuesto del proyecto – V2

|**Modalidad**|**Fecha límite**|**Calificación**|
|---|---|---|
|**Grupal**|Jueves 10/12/2026 · 8:00 p. m.|20 puntos|

## 1. Objetivo

Elaborar y sustentar el presupuesto detallado de ejecución del proyecto semestral, integrando el alcance, la EDT, el cronograma, los recursos, las fuentes de costos y las reservas de contingencia. La V2 debe mejorar el presupuesto preliminar y no limitarse a actualizar precios.

## 2. Contenido obligatorio

**2.1 Base de estimación.** Indicar métodos, fuentes, fecha de referencia, moneda, supuestos, restricciones, rendimientos y tratamiento de impuestos. Explicar cómo se determinaron las cantidades, horas-persona y tarifas.

**2.2 Presupuesto desagregado.** Vincular las partidas con la EDT y las actividades del cronograma. Considerar, según corresponda, personal, equipos, licencias, nube, materiales, infraestructura, transporte, instalación, pruebas, capacitación, documentación, gestión y costos indirectos. Evitar duplicaciones y explicar exclusiones relevantes.

**2.3 Sustento verificable.** Incluir cotizaciones, catálogos, tarifas, registros comparables o estimaciones técnicas justificadas. Identificar la fuente, fecha y condiciones de cada precio; señalar expresamente los supuestos cuando no exista cotización. No basta indicar el nombre de una tienda o proveedor.

**2.4 Reservas de tiempo y costo.** Revisar las reservas del cronograma y presupuesto. Vincular cada riesgo o incertidumbre a la actividad afectada, su evidencia, probabilidad e impacto sustentados, método de cálculo, respuesta prevista y reserva seleccionada. Distinguir retraso de actividad de impacto en el plazo final; revisar holguras y dependencias.

Los plazos previsibles de fabricación, transporte, trámites e instalación son parte de la planificación, no reservas automáticas. No duplicar riesgos ya contemplados en la estimación. Una reserva de cero es admisible si el análisis la justifica. No se exige Monte Carlo ni un nivel de confianza fijo.

### INSTRUCCIONES / CONTINUACIÓN

# Contenido y entrega

**2.5 Consolidación.** Presentar costos directos e indirectos, estimación antes de reservas, contingencia, línea base de costos propuesta, reserva de gestión (si corresponde y está justificada) y presupuesto total. La reserva de gestión queda fuera de la línea base.

**2.6 Distribución temporal.** Distribuir los costos por periodos coherentes con el cronograma, presentar acumulados y curva S cuando corresponda; explicar el tratamiento temporal de las contingencias. Diferenciar costos de ejecución de los costos posteriores de operación y mantenimiento.

**2.7 Comparación V1–V2.** Identificar partidas nuevas, eliminadas o modificadas; variaciones en cantidades, precios y montos, y sus razones. Adjuntar el cronograma corregido si cambian actividades, dependencias, duraciones o reservas.

## 3. Archivos que se deberán presentar

|**Archivo**|**Contenido**|
|---|---|
|**01 · Excel editable (.xlsx)**|Presupuesto detallado con fórmulas, bases de estimación, reservas, consolidado, distribución temporal y comparación de versiones.|
|**02 · Informe PDF**|Sustento técnico, supuestos, fuentes, análisis de reservas, cambios y conclusiones. Incorporar evidencias o anexos identificables.|
|**03 · Cronograma corregido**|Obligatorio únicamente si se modificó el cronograma presentado. Adjuntar el archivo actualizado en su formato de trabajo o exportación legible y explicar los cambios.|

## 4. Estructura sugerida del Excel

Se permite organizar las hojas de otro modo si se conserva toda la información exigida y puede verificarse la trazabilidad.

|**Hoja sugerida**|**Información mínima**|
|---|---|
|**01 Datos generals**|Proyecto, grupo, versión, fecha, moneda.|
|**02 Presupuesto detallado**|Código EDT, actividad o paquete, recurso, unidad, cantidad, costo unitario, parcial y fuente.|
|**03 Bases de estimación**|Métodos, cantidades, rendimientos, tarifas, impuestos, supuestos y restricciones.|
|**04 Reservas**|Riesgos, impactos, método, respuestas y reserva seleccionada.|
|**05 Consolidado**|Costos directos e indirectos, contingencia, línea base, reserva de gestión si aplica y total.|
|**06 Distribución temporal**|Costos por periodo, acumulados y curva S cuando corresponda.|
|**07 Comparación V1–V2**|Variaciones y justificación.|
|**08 Evidencias**|Referencias y enlaces o anexos de sustento.|

Todos los integrantes deben poder explicar las decisiones y cálculos. La evaluación se centra en el sustento técnico y la coherencia, no solo en la presentación del archivo.

### ORIENTACIONES / DATOS SIMULADOS

# Ejemplos de aplicación

## 5. Ejemplo de partida sustentada

Proyecto de software: desarrollo de un módulo de autenticación. Los valores siguientes son ficticios y muestran cómo documentar el cálculo; no constituyen una tarifa de mercado ni evidencia real.

|**Campo**|**Ejemplo**|
|---|---|
|**Código EDT / actividad**|1.3.2 · Desarrollar módulo de autenticación|
|**Recurso y unidad**|Desarrollador backend · hora-persona|
|**Cantidad y tarifa**|32 horas-persona × S/ 50 por hora|
|**Costo parcial**|S/ 1 600|
|**Base de cantidad**|16 h programación + 8 h integración + 8 h pruebas técnicas.|
|**Base de tarifa**|Supuesto académico; en la entrega real, adjuntar tarifa o referencia comparable, fecha y condiciones.|
|**Condiciones**|API disponible; un desarrollador, 4 h/día; duración estimada: 8 días hábiles.|
|**Impuestos**|Monto final simulado. En la entrega real, declarar si la tarifa incluye impuestos y evitar duplicarlos.|

## 6. Ejemplo de reserva justificada

Proyecto de implementación de equipos: riesgo de retraso adicional de un proveedor. Supongamos que el plazo normal ya incluye fabricación y traslado, y que la actividad afectada tiene dos días de holgura total en el modelo base. No se consideran otros cambios simultáneos.

|**Escenario**|**Probabilidad***|**Retraso actividad**|**Retraso proyecto**|**Sobrecosto**|
|---|---|---|---|---|
|**Sin riesgo**|80 %|0 días|0 días|S/ 0|
|**Con riesgo**|20 %|5 días|3 días|S/ 600|

Impacto esperado en el plazo final: 0,20 × 3 = 0,6 días. Valor monetario esperado: 0,20 × S/ 600 = S/ 120. Estos valores esperados no cubren necesariamente el impacto si ocurre el riesgo.

Si el equipo adopta un nivel de confianza de al menos 90 % para este modelo simplificado, seleccionaría 3 días de contingencia y S/ 600. Con cero reserva se alcanza una probabilidad de cumplimiento del 80 %; con estos márgenes, se cubren ambos escenarios. La selección debe ser coherente con los riesgos y las reglas de aprobación del proyecto.

Respuesta preventiva: confirmar stock y fecha de despacho. Respuesta de contingencia: activar transporte alternativo o reprogramar actividades; revisar el efecto en la ruta crítica y el costo. El sobrecosto supuesto debe incluir solo recursos adicionales no contabilizados previamente.

* Probabilidades, impactos, tarifas y nivel de confianza son supuestos didácticos. En el trabajo real deben sustentarse con evidencias o juicio experto documentado. No es obligatorio usar este método ni el 90 %.
