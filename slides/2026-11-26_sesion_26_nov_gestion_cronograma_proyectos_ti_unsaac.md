###### SESIÓN · 26 NOV 2026

# Gestión del cronograma de proyectos de TI

De la EDT al cronograma del proyecto

_26 de noviembre de 2026 • Sesión teórico-práctica_

UNSAAC / EPIIS / SEGUNDA UNIDAD

## De la formulación a la gestión

La segunda unidad profundiza lo aprendido, no lo repite.

|**Formulación**|**Gestión del alcance**|**Gestión del cronograma**|
|---|---|---|
|¿Conviene implementar la solución?|¿Qué trabajo debemos realizar?|¿Cuándo, en qué orden y con qué recursos?|
|Estimación preliminar de plazos.|Entregables, límites y EDT.|Modelo temporal controlable.|

## Resultado de aprendizaje

Al final, cada equipo podrá estructurar el cronograma de su proyecto TI.

|**Identificar**|**Modelar**|**Interpretar**|
|---|---|---|
|Actividades a partir de paquetes de trabajo.|Dependencias, duraciones, recursos e hitos.|Ruta crítica, holguras y Gantt para tomar decisiones.|

## Los seis procesos del cronograma

|**01 Planificar**|**02 Definir**|**03 Secuenciar**|
|---|---|---|
|Definir criterios, herramientas y seguimiento.|Convertir paquetes de trabajo en actividades.|Identificar relaciones lógicas.|
|**04 Estimar**|**05 Desarrollar**|**06 Controlar**|
|Determinar duraciones con recursos disponibles.|Integrar la red y construir el cronograma.|Medir avance y gestionar cambios.|

## Plan de gestión del cronograma

Define las reglas antes de construir el cronograma.

|**Elemento**|**Decisión de ejemplo**|
|---|---|
|Unidad de medida|Días hábiles y horas-persona|
|Herramienta|ProjectLibre, MS Project o Excel|
|Calendario|Lunes a viernes|
|Seguimiento|Semanal; responsable: director del proyecto|
|Control de cambios|Evaluar, autorizar y registrar|
|Medición de avance|Actividades y entregables completados|

## EDT, actividades e hitos

La EDT organiza el trabajo; el cronograma lo sitúa en el tiempo.

|**Entregable**|**Paquete de trabajo**|
|---|---|
|Resultado verificable: sistema instalado.|Unidad inferior de la EDT: instalación de equipos.|
|**Actividad**|**Hito**|
|Acción: montar la pantalla.|Evento significativo sin duración: instalación aprobada.|

## Del paquete de trabajo a las actividades

Una actividad se redacta como acción; un entregable como resultado.

|**Paquete EDT 1.5**|**Actividades**|**Resultado verificable**|
|---|---|---|
|Sistema instalado y configurado.|Montar pantalla. Instalar cámara. Conectar audio y equipos.|Sistema integrado, listo para configurar y probar.|

## Relaciones de precedencia

En el caso práctico se emplearán relaciones FS sin desfases.

|**Relación**|**Significado**|**Ejemplo TI**|
|---|---|---|
|FS: fin–inicio|B inicia después de A|Instalación → pruebas|
|SS: inicio–inicio|El inicio de B depende del inicio de A|Programación y documentación|
|FF: fin–fin|El fin de B depende del fin de A|Desarrollo y documentación final|
|SF: inicio–fin|B no termina hasta que A inicia|Nuevo servicio / retiro del anterior|

## Estimar duración no es estimar esfuerzo

La disponibilidad y las restricciones condicionan la duración.

|**Esfuerzo**|**Capacidad diaria**|**Duración**|
|---|---|---|
|40 horas-persona de trabajo requerido.|2 personas × 4 horas/día = 8 horas-persona/día.|40 ÷ 8 = 5 días hábiles, si el trabajo es divisible y no hay interferencias.|

## Técnicas de estimación

|**Técnica**|**Qué aporta**|
|---|---|
|Juicio experto|Experiencia de especialistas.|
|Análoga|Proyectos similares ajustados.|
|Paramétrica|Cantidad × tasa de productividad.|
|Ascendente|Estimar componentes y consolidar.|
|Tres valores|Escenarios optimista, probable y pesimista.|

## PERT: incorporar incertidumbre

Es una herramienta de planificación que permite estimar la duración de una actividad cuando existe incertidumbre sobre cuánto tiempo tomará realizarla. Tres escenarios para una misma actividad.

**TE = (O + 4M + P) / 6**

|**Optimista**|**Más probable**|**Pesimista**|
|---|---|---|
|2 días|4 días|9 días|

**(2 + 4 × 4 + 9) / 6 = 4,5 días**

## Ruta crítica y holgura total

CPM: secuencia de mayor duración que determina el plazo mínimo bajo el modelo.

|**Recorrido hacia adelante**|**Recorrido hacia atrás**|**Holgura total**|
|---|---|---|
|Nos dice qué tan pronto podemos realizar las actividades.|Nos dice hasta cuándo podemos postergarlas.|Nos indica cuánto margen de retraso tenemos.|
|ES = máximo EF de predecesoras.<br>EF = ES + duración.|LF = mínimo LS de sucesoras.<br>LS = LF − duración.|HT = LS − ES = LF − EF.<br>En el CPM básico, HT = 0 identifica actividades críticas.|

## Ruta crítica y holgura total

CPM: secuencia de mayor duración que determina el plazo mínimo bajo el modelo.

|**Sigla**|**Significado**|**Pregunta que responde**|
|---|---|---|
|ES|Inicio temprano|¿Cuándo puedo empezar como mínimo?|
|EF|Fin temprano|¿Cuándo puedo terminar como mínimo?|
|LS|Inicio tardío|¿Hasta cuándo puedo postergar el inicio?|
|LF|Fin tardío|¿Hasta cuándo puedo postergar la finalización?|
|HT|Holgura total|¿Cuánto puedo retrasarme sin afectar la fecha final del proyecto?|

### Responde a tres preguntas

1. ¿Cuándo podemos empezar y terminar una actividad lo más pronto posible?
2. ¿Hasta cuándo podemos retrasar una actividad sin afectar la fecha final del proyecto?
3. ¿Qué actividades no pueden retrasarse?

## Caso: sistema de videoconferencia UNSAAC

Documento académico de 2021: adquisición e implementación de un sistema integral.

El TDR plantea:

- Equipos compatibles para imagen, voz y datos.
- Implementación de la sala.
- Pantalla táctil de 75 pulgadas en el plano.

Fuente: TDR, pp. 2–3; plano Sección X-X. Duraciones siguientes: supuestos didácticos.

## Paso 1 · Recuperar la EDT

EDT simplificada. La gestión transversal se incorpora en el cronograma completo.

|**Código**|**Entregable**|**Contenido**|
|---|---|---|
|1.1|Gestión del proyecto|Planificación, coordinación, seguimiento y control.|
|1.2|Diseño y validación técnica|Inspección del ambiente y validación del diseño de la solución.|
|1.3|Equipamiento adquirido|Adquisición y recepción de los equipos necesarios.|
|1.4|Ambiente acondicionado|Preparación de las instalaciones eléctricas, físicas y de conectividad.|
|1.5|Sistema instalado y configurado|Instalación, conexión y configuración de los equipos.|
|1.6|Sistema validado y entregado|Pruebas, capacitación, documentación y conformidad final.|

## A tomar en cuenta

- La EDT responde a **¿qué trabajo debemos realizar?**
- La lista de actividades responde a **¿qué acciones debemos ejecutar para completar ese trabajo?**
- El cronograma responde a **¿en qué orden, cuándo y en cuánto tiempo debemos ejecutarlas?**

## Paso 2 · Actividades y dependencias

Modelo técnico simplificado. Todas las dependencias son FS.

|**ID**|**Actividad**|**Predecesora**|**Días**|
|---|---|---|---|
|A|Inspeccionar ambiente|—|2|
|B|Validar diseño técnico|A|3|
|C|Adquirir equipos|B|8|
|D|Acondicionar ambiente|B|5|
|E|Instalar equipos|C, D|3|
|F|Configurar sistema|E|2|
|G|Realizar pruebas|F|2|
|H|Capacitar usuarios|G|1|
|I|Entregar documentación|G|2|
|J|Obtener conformidad|H, I|0|

## Paso 3 · Construir la red

¿Qué actividades pueden ejecutarse en paralelo?

```text
A (2 d) → B (3 d) → C (8 d) ┐
                    D (5 d) ┴→ E (3 d) → F (2 d) → G (2 d) → H (1 d) ┐
                                                           I (2 d) ┴→ J (0 d)
```

Rojo: ruta crítica • Azul: actividades con holgura

## Paso 4 · Calcular tiempos y holguras

En la convergencia E: ES = máx(13,10) = 13. En J: ES = máx(21,22) = 22.

|**ID**|**Dur.**|**ES**|**EF**|**LS**|**LF**|**HT**|
|---|---|---|---|---|---|---|
|A|2|0|2|0|2|0|
|B|3|2|5|2|5|0|
|C|8|5|13|5|13|0|
|D|5|5|10|8|13|3|
|E|3|13|16|13|16|0|
|F|2|16|18|16|18|0|
|G|2|18|20|18|20|0|
|H|1|20|21|21|22|1|
|I|2|20|22|20|22|0|
|J|0|22|22|22|22|0|

## Resultado · 22 días hábiles

Ruta crítica: A – B – C – E – F – G – I – J

**22 días hábiles**

Actividades no críticas:

- D · Acondicionamiento: 3 días de holgura.
- H · Capacitación: 1 día de holgura.

## Paso 5 · Diagrama de Gantt

Programación temprana; día 0 = inicio del proyecto.

Diagrama de Gantt (gráfico): barras por actividad. Rojo: crítica • Verde: no crítica • Rombo: hito de conformidad.

## Paso 6 · Asignar recursos

Comprobar que las actividades paralelas no compitan por el mismo recurso.

|**Actividad**|**Responsable propuesto**|**Recurso clave**|
|---|---|---|
|A · Inspeccionar ambiente|Especialista TI|Instrumentos de medición|
|B · Validar diseño técnico|Ingeniero TI|Planos y especificaciones|
|C · Adquirir equipos|Logística|Proveedores y presupuesto|
|D · Acondicionar ambiente|Técnico infraestructura|Materiales y herramientas|
|E · Instalar equipos|Técnico audiovisual|Equipos y herramientas|
|F · Configurar sistema|Especialista TI|Software y red|
|G · Realizar pruebas|Responsable de calidad|Protocolos de prueba|
|H · Capacitar usuarios|Especialista funcional|Manuales y sala|
|I · Entregar documentación|Equipo técnico|Documentos y evidencias|
|J · Obtener conformidad|Área usuaria|Acta de conformidad|

## Paso 7 · Analizar desviaciones

¿Todo retraso de una actividad retrasa el proyecto?

|**Escenario**|**Nuevo plazo**|**Interpretación**|
|---|---|---|
|C se retrasa 4 días|26 días|Ruta crítica se mantiene|
|D se retrasa 2 días|22 días|Usa parte de su holgura|
|D se retrasa 4 días|23 días|Cambia la ruta crítica|
|H se retrasa 1 día|22 días|Consume su holgura|

## Controlar el cronograma

Actualizar avance no equivale a cambiar la línea base.

|**Planificado**|**Línea base**|**Actualizado**|**Decisión**|
|---|---|---|---|
|Propuesta de programación.|Versión aprobada para comparar.|Avance real y fechas previstas.|Analizar desviaciones; gestionar cambios autorizados.|

## Taller · Su proyecto semestral

Iniciar en clase; completar y validar con el equipo.

|**Entradas**|**Construcción**|**Salida**|
|---|---|---|
|EDT y diccionario. Restricciones y requisitos.|Actividades, dependencias, duración y recursos. Red, CPM y Gantt.|Cronograma V1 con hitos, supuestos y coherencia con el TDR.|

## Formato de trabajo y evaluación

Formato: código EDT | ID | actividad | predecesora | duración | recurso | responsable.

|**Criterio**|**Puntos**|
|---|---|
|Correspondencia EDT–actividades|4|
|Coherencia de dependencias|4|
|Sustento de duraciones|4|
|Recursos y responsables|2|
|Ruta crítica y holguras|3|
|Gantt e hitos|3|

## Cierre · El cronograma alimenta los costos

Pregunta de salida: ¿qué información de hoy permite estimar los costos?

|**Alcance**|**Cronograma**|**Costos**|
|---|---|---|
|¿Qué trabajo? EDT y entregables.|¿Cuándo y con qué recursos? Actividades y duración.|¿Cuánto costará? Esfuerzo, equipos y servicios.|
