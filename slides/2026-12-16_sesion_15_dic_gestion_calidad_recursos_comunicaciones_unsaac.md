**Gestión de la calidad, recursos y comunicaciones** Planificar, verificar y aceptar entregables en proyectos de TI

**120 minutos · Teoría + caso + taller**

Continuidad: alcance → EDT → cronograma y costos → calidad y recursos

# ¿Basta cumplir el plazo y el presupuesto?

### ¿Otorgarías la conformidad? ¿Qué evidencia falta?

# Resultados de aprendizaje

Definir criterios de calidad verificables y distinguir los tres procesos de calidad. Dimensionar recursos según esfuerzo, disponibilidad y actividades.

Asignar responsabilidades y aplicar liderazgo según la situación.

Planificar reportes, incidencias, escalamiento y evidencias.

Integrar calidad, recursos y comunicaciones al proyecto semestral.

# Ruta de clase · 120 minutos

|**Minutos**|**Actividad**|**Producto o evidencia**|
|---|---|---|
|**0–10**|Conexión con sesiones anteriores|Problema de conformidad|
|**10–40**|Gestión de la calidad|Criterios y pruebas|
|**40–60**|Recursos, equipo y liderazgo|Dimensionamiento y RACI|
|**60–75**|Comunicaciones|Reporte y escalamiento|
|**75–90**|Ejemplo integral resuelto|Decisión sustentada|
|**90–115**|Lectura y práctica guiada|Matrices del caso|
|**115–120**|Cierre y tarea|Avance del proyecto|

## 01 · Gestión de la calidad

No basta entregar una solución: debemos demostrar que cumple los requisitos.

# Calidad y grado no son lo mismo

## GRADO

## CALIDAD

Categoría de características. Un equipo de 32 GB puede ser de grado superior y tener fallas.

Grado de cumplimiento de los requisitos. Un equipo de 16 GB que funciona según lo previsto es conforme.

**Más tecnología no significa automáticamente mayor calidad.**

# Calidad del proyecto vs. calidad del producto

## PROYECTO

## PRODUCTO

Cómo se realiza el trabajo: revisión de diseños, procedimientos de instalación y control de versiones.

Qué resultado se obtiene: rendimiento, seguridad, confiabilidad y funciones requeridas.

**Ejemplo: instalar según planos y verificar la conectividad de la red.**

# Características de calidad · ejemplos TI

|**Característica**|**Qué evalúa**|**Ejemplo**|
|---|---|---|
|**Adecuación funcional**|Funciones requeridas|Registrar una reserva|
|**Rendimiento**|Tiempo y recursos|Respuesta en 2 s ≤|
|**Confiabilidad**|Continuidad del servicio|Operación estable|
|**Seguridad**|Protección y acceso|Bloqueo de permisos indebidos|

# Características de calidad · otros ejemplos

|**Característica**|**Qué evalúa**|**Ejemplo**|
|---|---|---|
|**Usabilidad / interacción**|Facilidad de uso|Reservar sin asistencia|
|**Compatibilidad**|Interoperación|Integración con sistema académico|
|**Mantenibilidad**|Facilidad de corrección|Código y configuración documentados|
|**Adaptación / flexibilidad**|Adecuación a otros entornos|Despliegue compatible|
|**Selección didácti**|**ca inspirada en ISO/IEC 25010:2023;**|**no es una lista normativa exhaustiva.**|

# Tres procesos de gestión de calidad

**PLANIFICAR GESTIONAR CONTROLAR** Definir requisitos, métricas, Prevenir defectos y mejorar Inspeccionar y probar resultados. pruebas y responsables. procesos. Ej.: medir capacidad real. Ej.: capacidad de 200 usuarios. Ej.: revisar arquitectura y código.

**Se aplican durante todo el proyecto, no solo al final.**

# Planificar la calidad: entradas y salidas

Alcance y EDT: entregables que se deben verificar.

Requisitos y TDR: condiciones técnicas aplicables.

Cronograma y presupuesto: tiempo y costo de revisiones y pruebas.

Interesados y roles: quién verifica y quién acepta.

Salida: plan de calidad, métricas, criterios, procedimientos y evidencias.

# De un requisito a una evidencia

|**Concepto**|**Ejemplo: sistema de reservas**|
|---|---|
|**Requisito**|Respuesta oportuna bajo la carga requerida|
|**Indicador**|Tiempo de respuesta|
|**Métrica**|Percentil 95 (p95), en segundos|
|**Criterio de aceptación**|p95 2 s con 200 usuarios concurrentes ≤|
|**Método**|Prueba de carga en entorno acordado|
|**Evidencia**|Reporte de ejecución con condiciones y resultados|

# Transformar expresiones vagas

**Expresión inicial Criterio verificable ilustrativo Rápido** p95 ≤ 2 s con 200 usuarios concurrentes **Seguro** Bloqueo del 100 % de accesos indebidos evaluados **Fácil de usar** Al menos 90 % del piloto completa la tarea sin ayuda

**Los umbrales se sustentan antes de ejecutar; no se inventan al recibir el producto.**

# Gestionar la calidad: prevenir defectos

**REVISAR ESTANDARIZAR MEJORAR** Revisión de arquitectura, código, Listas de comprobación, Analizar causas de errores planos y procedimientos. formatos y control de versiones. repetidos y cambiar el proceso.

### Ejemplo: estandarizar formatos de fecha para evitar errores recurrentes.

# Controlar la calidad: verificar resultados

|**Tipo de prueba**|**Ejemplo**|
|---|---|
|**Inspección física**|Cantidad y especificaciones de equipos|
|**Funcional e integración**|Registrar usuarios y comunicar módulos|
|**Rendimiento**|Medir respuesta y capacidad bajo carga|
|**Seguridad**|Comprobar permisos por rol|
|**Recuperación**|Restaurar una copia de seguridad|
|**Aceptación / documentación**|Piloto de usuario; revisar manuales|

# QA y QC: dos enfoques complementarios

## GESTIONAR / QA

## CONTROLAR / QC

Principalmente procesos: prevenir defectos. Ejemplo: procedimiento de revisión de código.

Principalmente resultados: detectar defectos. Ejemplo: ejecutar pruebas de software.

**Prevenir no elimina la necesidad de verificar.**

# Protocolo de pruebas · PR-001

|**Campo**|**Ejemplo: control de accesos**|
|---|---|
|**Requisito**|Acceso restringido según rol|
|**Condición inicial**|Usuario de prueba con rol estudiante|
|**Procedimiento**|Intentar ingresar a una función administrativa|
|**Resultado esperado / obtenido**|Acceso denegado / acceso denegado|
|**Estado / responsable**|Conforme / analista de pruebas|
|**Evidencia**|Registro del sistema y captura de pantalla|

# No conformidad: ¿qué hacemos?

**ANALIZAR Y CORREGIR** Identificar consulta lenta; optimizarla. Acción correctiva: incorporar revisión de rendimiento.

## DETECTAR Y REGISTRAR

**REVERIFICAR Y CERRAR** Repetir la prueba bajo las mismas condiciones; registrar el cumplimiento.

Se midieron 7 s cuando el criterio era ≤ 2 s.

### No cambiar el criterio para hacer que el resultado parezca conforme.

# Control de calidad vs. validación del alcance

## VERIFICACIÓN TÉCNICA

## ACEPTACIÓN FORMAL

Especialista comprueba que la red cumple los requisitos y registra las pruebas.

Usuario o autoridad competente revisa evidencias y formaliza la aceptación.

### Entregable instalado ≠O entregable verificado ≠O entregable aceptado.

# Costo de la calidad

**Tipo de costo Ejemplo Prevención** Capacitación y revisión del diseño: S/ 800 **Evaluación** Integración: S/ 1 200; rendimiento: S/ 1 000 **Fallas internas** Retrabajo antes de la entrega **Fallas externas** Recuperación del servicio: S/ 15 000 (supuesto) **S/ 3 000 de prevención y evaluación en el ejemplo; no confundir ahorro con omisión de controles.**

## 02 · Recursos, equipos y liderazgo

El cronograma es viable solo si los recursos están disponibles cuando se necesitan.

# ¿Qué recursos necesita un proyecto de TI?

**FÍSICOS**

## HUMANOS

Analistas, desarrolladores, instaladores, especialistas QA.

Servidores, switches, herramientas e infraestructura.

## TECNOLÓGICOS

**INFORMACIÓN**

Planos, manuales, datos y configuraciones.

Licencias, nube y ambientes de prueba.

**Los fondos se articulan con costos; no sustituyen la disponibilidad de los recursos.**

# Procesos de gestión de recursos

|**Proceso**|**Ejemplo**|
|---|---|
|**Planificar**|Definir perfiles y reglas de asignación|
|**Estimar**|Calcular cantidad y dedicación de técnicos|
|**Adquirir**|Contratar un especialista o alquilar equipo|
|**Desarrollar el equipo**|Capacitar en plataforma tecnológica|
|**Dirigir al equipo**|Coordinar, resolver bloqueos y conflictos|
|**Controlar recursos**|Verificar disponibilidad y uso de equipos|

# Dimensionar recursos: 40 computadoras

# Esfuerzo ≠O duración

**Disponibilidad Esfuerzo Duración teórica 1 especialista × 8 h/día** 80 h-persona 10 días **2 especialistas × 8 h/día** 80 h-persona 5 días **1 especialista × 4 h/día** 80 h-persona 20 días

**Ajustar por dependencias, calendarios y posibilidad real de paralelizar.**

# Matriz de recursos · ejemplo de red

|**EDT**|**Actividad**|**Recurso**|**Cantidad / dedicación**|
|---|---|---|---|
|**1.1**|Diseño|Ingeniero de redes|1 × 24 h|
|**1.2**|Cableado|Técnico instalador|2 × 40 h|
|**1.3**|Configuración|Especialista redes|1 × 16 h|
|**1.4**|Certificación|Certificador|1 × 2 días|
|**1.5**|Capacitación|Instructor|1 × 8 h|
||**Vincular con**|**el cronograma, presupuesto y dispo**|**nibilidad efectiva.**|

# De grupo a equipo de proyecto

**GRUPO**

**EQUIPO**

Personas con tareas individuales y resultados que pueden quedar aislados.

Competencias complementarias, dependencias coordinadas y responsabilidad por el resultado común.

**Una persona puede asumir varios roles si tiene capacidad, tiempo y controles adecuados.**

# Liderazgo según la situación

## DIRECTIVO

## PARTICIPATIVO

Incidencia crítica: instrucciones y prioridades claras.

Elegir arquitectura con el aporte de especialistas.

## DELEGATIVO

## FACILITADOR

Dar autonomía para configurar servidores.

Eliminar impedimentos entre desarrollo e infraestructura.

**Liderar es orientar, coordinar y facilitar el logro de objetivos.**

# RACI: asignar responsabilidades

**R · RESPONSIBLE**

**A · ACCOUNTABLE**

Responde por el resultado o decisión.

Ejecuta el trabajo.

## C · CONSULTED

## I · INFORMED

Recibe información sobre el avance o resultado.

Se consulta antes de actuar o decidir.

**Una sola A por actividad; la matriz no crea autoridad formal.**

# RACI · ejemplo de un sistema de información

|**Actividad**|**Director**|**Analista**|**Dev**|**QA**|**Usuario**|
|---|---|---|---|---|---|
|**Definir requisitos**|A|R|C|C|C|
|**Desarrollar módulo**|A|C|R|C|I|
|**Ejecutar pruebas**|A|C|C|R|I|
|**Validar funcionalidad**|C|R|I|C|A|
|**Autorizar entrega**|R|C|I|C|A|

# Recursos, cronograma, costos y calidad

**DECISIÓN**

## PLAN INVIABLE

Pruebas: 40 horas de esfuerzo. Especialista: 2 h/día. Cronograma: 5 días. Duración real teórica: 20 días.

Aumentar disponibilidad, incorporar apoyo, reorganizar o ajustar plazo y costo. No eliminar pruebas indispensables.

**Brecha: 15 días de trabajo respecto del cronograma inicial.**

## 03 · Gestión de comunicaciones

Del involucramiento de interesados a la información operativa, decisiones y evidencias.

# Tres procesos de comunicación

**PLANIFICAR GESTIONAR MONITOREAR** Definir qué información, Generar, distribuir y conservar la Verificar recepción, comprensión destinatario, momento, medio y información. Ej.: informe y atención de compromisos. responsable. semanal.

### Complementa el plan de interesados del 12 de noviembre.

# Métodos de comunicación

**PUSH · ENVÍO**

**PULL · CONSULTA** Información disponible. Ej.: repositorio de versiones o tablero.

**INTERACTIVA**

Intercambio directo. Ej.: reunión Remisión a destinatarios. Ej.: para resolver una incidencia. correo con acta.

### Elegir según urgencia, complejidad, confidencialidad y trazabilidad.

# Informe operativo: datos para decidir

# Incidencia, riesgo y escalamiento

|**Situación**|**Clasificación / respuesta**|
|---|---|
|**Puede llegar tarde el servidor**|Riesgo: incertidumbre (próxima sesión)|
|**El servidor no llegó**|Incidencia: registrar y atender|
|**Prueba fuera del umbral**|No conformidad: corregir y verificar|
|**Nueva funcionalidad solicitada**|Solicitud de cambio: evaluar y decidir|
|**Bloqueo con impacto en hitos**|Escalar al director; autoridad si corresponde|

# Matriz de comunicaciones · complemento

|**Información**|**Emisordestinatario→**|**Momento / evidencia**|
|---|---|---|
|**Avance**|Líder técnico director →|Semanal / informe|
|**Pruebas**|QA supervisor →|Por entregable / protocolo|
|**Incidencia crítica**|Responsable director →|Inmediato / registro|
|**Cambio aprobado**|Director equipo →|Al aprobar / registro|
|**Conformidad**|Autoridad partes →|Por entrega / acta|

## 04 · Ejemplo integral resuelto

Sistema web de reservas de laboratorios: cómo se conectan calidad, recursos y comunicaciones.

# Caso conductor · reservas de laboratorios

## PROYECTO

## ENTREGABLES

Sistema de reservas, documentación, capacitación y puesta en funcionamiento.

Sistema web institucional. Usuarios: docentes y responsables de laboratorios. 60 días · S/ 30 000.

### Datos y criterios ilustrativos; continuación del caso del 12 de noviembre.

# Paso 1 · criterios de aceptación

|**Entregable**|**Criterio ilustrativo**|**Método / evidencia**|
|---|---|---|
|**Reservas**|0 duplicadas en 30 pruebas|Prueba funcional / informe|
|**Usuarios**|100 % de accesos indebidos bloqueados|Prueba de roles / registro|
|**Sistema integrado**|p95 2 s con 100 usuarios concurrentes ≤|Prueba de carga / reporte|
|**Capacitación**|9 de 10 completan reserva sin ayuda|Piloto / ficha|
|**Documentación**|Completa según lista acordada|Revisión / lista|

# Paso 2 · recursos y responsabilidades

|**Actividad**|**Recurso**|**R / A**|
|---|---|---|
|**Criterios**|Analista + QA|Analista / director|
|**Desarrollo**|2 desarrolladores|Dev / director|
|**Pruebas**|QA + servidor y herramienta de carga|QA / director|
|**Piloto**|Analista + 10 usuarios|Analista / usuario autorizado|
|**Entrega**|Director + documentación|Director / usuario autorizado|

# Paso 3 · evaluar resultados

|**Prueba**|**Esperado**|**Obtenido**|**Estado**|
|---|---|---|---|
|**Duplicidad**|0 de 30|2 de 30|No conforme|
|**Roles**|100 %|100 %|Conforme|
|**Rendimiento**|p95 2 s ≤|p95 = 3,5 s|No conforme|
|**Capacitación**|9 de 10|10 de 10|Conforme|
|**Documentación**|Completa|Completa|Conforme|
||**3 de 5 criterios cumplidos (**|**60 %): no basta si todos son o**|**bligatorios.**|

# Paso 4 · corregir, comunicar y decidir

|**Observación**|**Acción / responsable**|**Evidencia de cierre**|
|---|---|---|
|**Reservas duplicadas**|Revisar validación y concurrencia / Dev|Nueva prueba funcional|
|**Respuesta lenta**|Analizar cuellos de botella / líder técnico|Nuevo reporte de carga|
|**Entrega pendiente**|QA comunica al director; actualizar plan de correcciones|Registro de incidencias|
|**Aceptación**|Autoridad revisa verificaciones conformes|Acta de aceptación|

## 05 · Lectura y práctica guiada

Sistema de videoconferencia de la UNSAAC: de equipos instalados a solución verificada.

# Caso de lectura · videoconferencia UNSAAC

**DOCUMENTO HISTÓRICO · 2021**

## ESCENARIO SIMULADO

Equipos instalados, pero audio deficiente en algunos asientos, integración intermitente, dos cortes en 30 min y capacitación sin verificar.

Pantalla interactiva 75” 4K; video 1080p; audio y dispositivo táctil. Supervisión de la Escuela. Valor histórico: S/ 45 281,56.

**Usar el TDR como caso técnico, no como referencia de normativa vigente.**

# Taller de aplicación · 25 minutos

|**Tiempo**|**Actividad**|**Producto**|
|---|---|---|
|**5 min**|Leer y distinguir requisitos de resultados|Comprensión del caso|
|**7 min**|Definir 4 criterios y pruebas|Matriz de calidad|
|**5 min**|Recursos y responsabilidades|Recursos + RACI|
|**4 min**|Comunicar observaciones|Matriz de comunicaciones|
|**4 min**|Decidir sobre conformidad|Justificación técnica|

# Tarea · avance de su proyecto

**RECURSOS** Matriz de recursos y RACI. Validar disponibilidad y costo.

**COMUNICACIONES** Complementar el plan de interesados y ajustar el TDR.

Matriz por EDT y al menos 3 protocolos de pruebas planificados.

### Entrega: antes de la sesión del jueves 17 de diciembre. Rúbrica en ficha de tarea.

# Cierre: integrar, no duplicar

Calidad: comprobar requisitos con criterios y evidencias.

Recursos: identificar capacidad, disponibilidad y responsables.

Comunicaciones: reportar, escalar y documentar decisiones.

TDR: vincular requisitos, pruebas, supervisión y aceptación.

Próxima sesión: gestión de riesgos e integración final.

# Referencias y continuidad

PMI. PMBOK® Guide, 6.ª ed. (2017): procesos de calidad, recursos y comunicaciones; 7.ª ed. (2021): desempeño.

ISO 9000:2015 e ISO 9001:2015: fundamentos y gestión de calidad. ISO/IEC 25010:2023: calidad de producto.

UNSAAC. Sílabo, unidad II, numerales 2.4 y 2.5.

Sesión del 12 de noviembre de 2026: gestión de interesados.

TDR Sistema de Videoconferencia (2021), §§ 1, 3, 7.2, 10–12; planos anexos.
