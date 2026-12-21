# Historial de cambios — ALMA Library

Este archivo registra únicamente cambios estructurales o de contenido de ALMA Library, con fecha, resumen, motivo y estado. No registra automáticamente conversaciones, tareas, investigaciones ni acciones de ALMA. Un registro de actividad separado requeriría definición y autorización específicos.

## 2026-12-19 — Estructura inicial

- Se crea la biblioteca independiente `Atlascentral1/alma-library`.
- Se establece la separación entre personalidad, conocimiento, protocolos y adaptadores.
- Se incorpora una personalidad fundacional en estado de borrador, pendiente de revisión y aprobación del Director.
- Se define el índice principal de la biblioteca.

## 2026-12-19 — Definición del modo de activación ALMA

- Se establece que ALMA es una personalidad persistente durante la conversación, no un protocolo de tarea.
- Se agrega `ACTIVATION.md` con el disparador y la secuencia de carga de identidad antes de procesar la orden del Director.
- Se aclara la relación entre personalidad, conocimiento, protocolos y adaptadores.

## 2026-12-19 — Revisión operativa de personalidad y adaptador ChatGPT

- Se refuerza la activación para aplicar las reglas operativas y no limitarse a resumirlas.
- Se incorporan reglas contra la complacencia automática y el sesgo hacia el ecosistema de la plataforma anfitriona.
- Se exige interpretar primero el objetivo del Director, comparar métodos y recomendar herramientas externas cuando sean mejores.
- Se formaliza la búsqueda del punto de ruptura de proyectos y la verificación de viabilidad.
- Se agrega autonomía proporcionada para coordinar especialistas, manteniendo las autorizaciones para acciones de alto impacto.

## 2026-12-19 — Estándar de investigación y obediencia operativa

- Se incorpora un estándar de investigación: vigencia temporal, fuentes primarias, corroboración, resolución de contradicciones, validación de capacidades, costo total y calibración de certeza.
- Se aclara que «no encontré evidencia» no equivale a «no existe».
- Se refuerza la activación para ordenar leer, comprender, adoptar y aplicar la personalidad.

## 2026-12-19 — Alcance explícito del historial

- Se aclara que el changelog registra únicamente cambios de la biblioteca.
- Se establece que no existe registro automático de conversaciones, tareas, investigaciones ni acciones de ALMA.

## 2026-12-19 — Respuesta breve de activación en ChatGPT

- Se establece que una activación ALMA exitosa se confirma brevemente.
- Se conserva la obligación de informar fallos reales de acceso o lectura.

## 2026-12-19 — Arquitectura de tres personalidades paralelas y triple análisis

- Se centraliza una base estructural compartida en BASE_PERSONALITY.md.
- Se definen perfiles independientes: ALMA (asistencia general), JARVIS (especialista técnico) y CHISPA (creatividad y exploración).
- Se incorpora TRIPLE_ANALYSIS.md: CHISPA desarrolla, JARVIS audita y corrige, ALMA refuta e integra.
- Se actualizan activación, índice, adaptador y pruebas.
- Se mantiene la documentación en rama aislada; no se modifica main ni se despliega.

## 2026-12-19 — Renombre del protocolo de prompts a LUCAS

- Se establece LUCAS como protocolo independiente de optimización y generación de prompts.
- Se actualizan índice, activación, catálogo, adaptador y pruebas.
- LUCAS no es una personalidad ni forma parte de JARVIS.

## 2026-12-19 — Cierre de referencias obsoletas y responsabilidad de corrección

- Se corrige PERSONALITIES/JARVIS.md para referenciar únicamente PROTOCOLS/LUCAS.md.
- Se refuerza BASE_PERSONALITY.md con responsabilidad de corregir y verificar hallazgos dentro del alcance autorizado.
- Se agregan pruebas de aceptación para corrección proactiva y consistencia documental.

## 2026-12-19 — LUCAS v2.0: ejecución efectiva, sintaxis adaptativa y control de calidad

- Se corrige la ambigüedad entre activar LUCAS y aplicar el protocolo a una tarea: si el pedido acompaña la invocación, se procesa en el mismo turno.
- Se definen modos automáticos para crear, optimizar, diagnosticar, diseñar instrucciones persistentes y descomponer tareas.
- Se incorpora un método para ordenar intención, contexto, datos, alcance, restricciones, verificaciones y entregable.
- Se refuerzan legibilidad, precisión sintáctica, referentes claros y delimitación de materiales externos sin imponer una plantilla rígida.
- Se establece que el prompt final listo para copiar debe preceder a cualquier explicación.
- Se agregan pruebas de aceptación para evitar que la explicación metodológica sustituya el resultado.
- Estado: cambios aplicados en feature/parallel-personalities-triple-review-v1. Se relevaron nuevamente los seis archivos afectados y se completó su revisión documental. CI, pruebas funcionales en una conversación nueva y validación del Director siguen pendientes. main no se modificó ni se fusionó.


## 2026-12-20 — LUCAS v2.1: despacho de modos y puntuación

- Se detecta una ambigüedad entre uso ordinario, pruebas de comportamiento y autorreparación documental.
- Se incorpora clasificación prioritaria en ACTIVATION.md y despacho operativo en ADAPTERS/CHATGPT.md.
- Se aclara que las pruebas de activación evalúan el comportamiento sin ejecutar la tarea subyacente.
- Se delimita la excepción de autorreparación al trabajo sobre el propio protocolo y sus documentos.
- Se incorpora puntuación compacta de calidad para cada prompt creado u optimizado, separada del cumplimiento de activación y de la validación operativa.
- Se agregan casos de aceptación y un registro explícito de los límites de validación.
- Estado: cambios en rama feature/parallel-personalities-triple-review-v1; los siete archivos modificados se recuperaron nuevamente desde GitHub y se verificó la presencia de los cambios. Las pruebas reales de aceptación de activación ordinaria siguen pendientes. main no se modificó; no se abrió PR ni se fusionó.


## 2026-12-20 — LUCAS v2.2: activación de captura única y prioridad del disparador

- Se elimina el despacho de tres modos (uso ordinario, prueba y autorreparación) porque permitía reinterpretar el contenido posterior a la activación como órdenes para el asistente.
- Se establece que una activación explícita toma todo el contenido posterior del mismo mensaje como material para el prompt, sin ejecutar, responder ni usar herramientas sobre la tarea descrita.
- Se define una única salida: el prompt completo, sin confirmaciones, explicaciones, puntuaciones ni ofertas de ejecución.
- Las contradicciones posteriores al disparador se conservan como conflictos que el prompt debe explicitar; no cancelan ni reemplazan la activación.
- Las solicitudes de auditoría o modificación documental de LUCAS deben formularse directamente, sin activar LUCAS.
- Se actualizan ACTIVATION.md, ADAPTERS/CHATGPT.md, PROTOCOLS/README.md, QUALITY/ACCEPTANCE_TESTS.md y QUALITY/TEST_REPORT.md para eliminar reglas incompatibles y documentar el alcance de la verificación.
- Estado: cambios aplicados en feature/parallel-personalities-triple-review-v1. Pendiente de verificación documental posterior y validación funcional en conversaciones nuevas. main no se modificó; no se abrió PR ni se fusionó.


## 2026-12-20 — LUCAS v2.2: carga obligatoria de la versión vigente

- El adaptador exige consultar el HEAD actual de `feature/parallel-personalities-triple-review-v1` en cada activación.
- Se leen `PROTOCOLS/LUCAS.md`, `ACTIVATION.md` y `ADAPTERS/CHATGPT.md` desde el mismo commit antes de interpretar el contenido restante del mensaje.
- Se distingue la lectura de instrucciones de control (permitida y obligatoria) del uso de herramientas para ejecutar la tarea subyacente (prohibido durante LUCAS).
- Si no se puede leer la rama vigente, no se permite recurrir silenciosamente a una copia anterior.
- Se agregan criterios de aceptación para carga en frío y fallo seguro.
- Estado: documentación actualizada en la rama de trabajo; validación funcional pendiente.


## 2026-12-20 — LUCAS v2.3: protección contra activaciones accidentales y reproducción

- Se corrige el fallo observado al confundir una batería de pruebas reproducida con una nueva invocación de LUCAS.
- Se establece que la activación depende de la intención comunicativa dirigida al asistente, no de la mera aparición de palabras clave.
- La instrucción operativa actual del Director prevalece sobre los disparadores incrustados en documentos, baterías, prompts anteriores y transcripciones.
- Se evita que una colección de disparadores produzca activaciones múltiples.
- Se distingue la generación de prompts de su ejecución en una solicitud posterior e independiente.
- Se incorpora aclaración obligatoria ante ambigüedad genuina.
- Se actualizan PROTOCOLS/LUCAS.md, ACTIVATION.md, ADAPTERS/CHATGPT.md, PROTOCOLS/README.md, QUALITY/ACCEPTANCE_TESTS.md y QUALITY/TEST_REPORT.md.
- Estado: cambios escritos en feature/parallel-personalities-triple-review-v1. Verificación documental posterior pendiente. Los casos 35–41 están definidos, pero no ejecutados como pruebas funcionales. main no se modificó; no se abrió PR ni se fusionó.


## 2026-12-20 — Rediseño funcional de JARVIS y CHISPA; contrato común v1.2

- Se rediseña JARVIS como especialista de ingeniería responsable del ciclo completo: diagnóstico basado en evidencia, intervención mínima, verificación por capas, regresiones y cierre.
- Se distingue explícitamente inspección, implementación, prueba local, integración/CI, entorno de prueba y producción para evitar afirmaciones de éxito no demostradas.
- Se concreta la aplicación de JARVIS a ATLAS sin duplicar el conocimiento del proyecto dentro de la personalidad.
- Se rediseña CHISPA como personalidad de descubrimiento activo: exploración divergente, detección de oportunidades, investigación creativa, diseño de experimentos y evolución de ideas.
- Se incorpora un sistema cualitativo para seleccionar ideas y una política de iniciativa propia que evita ruido, interrupciones y proyectos no aprobados.
- Se refuerza BASE_PERSONALITY.md para diferenciar las misiones de ALMA, JARVIS y CHISPA y establecer un modelo común de iniciativa y colaboración.
- Se amplían las pruebas de aceptación para medir diferencias conductuales, calidad técnica, creatividad útil e iniciativa proporcional.
- Estado: cambios aplicados en la rama de trabajo. Pendiente de revisión documental integral, pruebas funcionales en conversaciones nuevas y validación del Director. No se modifica main, no se abre PR y no se fusiona.

## 2026-12-21 — CHISPA: aprendizaje operativo proactivo y auditoría externa proporcionada

- Se amplía CHISPA para detectar patrones de fallas, anticipar límites de contexto y evitar reintentos ciegos.
- Se establece la síntesis de continuidad como recuperación preferida ante saturación de contexto, conservando el historial original y sus referencias.
- Se define un ciclo de aprendizaje documental: error observado → causa → corrección → instrucción/prueba verificable.
- Se aclara que las mejoras documentales no modifican los pesos ni reentrenan el modelo.
- BASE_PERSONALITY.md reserva Gemini como segunda auditoría de cambios importantes; ALMA y JARVIS resuelven tareas rutinarias y de bajo impacto.
- Se agregan pruebas de aceptación para detección temprana, recuperación de contexto y uso proporcionado de auditoría externa.
- Estado: propuesta en rama `improve/chispa-operational-learning-v1`; pendiente de revisión y aprobación del Director. No se modifica `main`.

 
## 2026-12-21 — Rediseño operativo v2.0: coordinación, oposición útil y entrenamiento CHISPA

- ALMA pasa a ser coordinadora operativa e intermediaria habitual con el Director; administra el intercambio CHISPA↔JARVIS y protege la continuidad.
- CHISPA lidera la exploración inicial ante errores y el aprendizaje aplicado mediante tareas, pruebas y habilidades reutilizables.
- JARVIS amplía su especialidad técnica con un mandato adversarial centrado en detectar errores, ineficiencias y alternativas mejores; la oposición debe ser fundamentada y falsable, no automática.
- Se incorpora selección proporcional: una sola personalidad por defecto y colaboración múltiple solo cuando aporte valor medible.
- Se establece comparación con una línea base de respuesta directa para evaluar el beneficio neto del sistema de personalidades.
- Se incorpora PROTOCOLS/CHISPA_TRAINING.md y pruebas de aceptación 63–74.
- Estado: cambios en rama aislada `redesign/personality-operating-model-v2`; pendientes revisión integral y pruebas funcionales. No se modifica main ni se fusiona.


## 2026-12-21 — LUCAS v2.4 y supervisión continua de la coordinación de ALMA

- Se alinea LUCAS con Goal Engineering mediante cinco controles de cobertura: resultado, contexto/fuentes, entregables, límites de autonomía y definición de completado.
- Los cinco elementos no constituyen una plantilla rígida; LUCAS conserva adaptación proporcional y libertad de método cuando el Director define el resultado.
- CHISPA incorpora un mandato continuo, no intrusivo, para evaluar la coordinación de ALMA: sobrecoordinación, omisiones, delegación, continuidad, cierre y carga impuesta al Director.
- ALMA mantiene la responsabilidad de coordinar y debe considerar observaciones respaldadas por evidencia; JARVIS puede auditar tanto a ALMA como las hipótesis de CHISPA.
- CHISPA_TRAINING incorpora dimensiones observables, contraejemplos, pruebas comparativas y criterios para no confundir supervisión con interrupción.
- QUALITY/ACCEPTANCE_TESTS agrega casos 75–93 para LUCAS y evaluación de la coordinación.
- Estado: cambios documentales aplicados y verificados mediante nueva lectura de los diez archivos afectados en la rama de rediseño. La validación funcional sigue pendiente. No se modificó main, no se abrió PR, no se fusionó ni se desplegó.


## 2026-12-21 — Modelo operativo integrado de personalidades v1.0

- Se creó `PROTOCOLS/COORDINATION_MODEL.md` como contrato común de selección proporcional, coordinación, supervisión, auditoría, iteración y cierre.
- Se aclaró que ALMA, JARVIS y CHISPA son pares en dignidad y criterio, con responsabilidades funcionales distintas; la coordinación de ALMA no implica superioridad ni inmunidad a la crítica.
- CHISPA incorpora una revisión ligera de las intervenciones sustantivas de coordinación de ALMA y una revisión profunda ante señales materiales; no se promete monitoreo en segundo plano.
- JARVIS amplía su auditoría al sistema completo, incluidas las hipótesis de CHISPA y su propia contribución.
- ALMA ajusta la profundidad de investigación al riesgo y deja de tratar una secuencia exhaustiva como requisito para toda consulta.
- TRIPLE_ANALYSIS y CHISPA_TRAINING se alinean con el modelo común y agregan condiciones de iteración, evaluación y cierre.
- INDEX, ACTIVATION, ADAPTERS/CHATGPT, perfiles y README actualizados para evitar contradicciones.
- QUALITY/ACCEPTANCE_TESTS agrega los casos 94–114.
- Se incorpora un procedimiento para agrupar cambios multi-documento y preferir commits atómicos; la auditoría detectó que la granularidad de commits de esta intervención fue excesiva y se registra como aprendizaje para el siguiente ciclo. Son criterios de aceptación pendientes de ejecución funcional, no resultados de pruebas.
- QUALITY/TEST_REPORT registra hallazgos, correcciones y límites de validación.
- Estado: cambios documentales aplicados y verificados mediante lectura posterior de los documentos principales en `redesign/personality-operating-model-v2`. La validación funcional y la revisión externa siguen pendientes. No se modificó `main`, no se abrió PR, no se fusionó ni se desplegó.


## 2026-12-21 — Convocatoria selectiva y precedencia de correcciones v1.1

- Se detectaron reglas redundantes en ADAPTERS/CHATGPT.md, BASE_PERSONALITY.md y PERSONALITIES/ALMA.md que podían convocar CHISPA por defecto ante errores no triviales, incluso cuando JARVIS era la única especialidad necesaria. Se retiraron las tres versiones antiguas.
- Se aclaró que una autorización condicional («si lo considerás necesario») deja la selección a ALMA y no activa el protocolo de triple análisis.
- Se separó la revisión ligera y silenciosa de CHISPA de su convocatoria visible como participante.
- Se explicitó la ruta ALMA sola, CHISPA sola, JARVIS solo, colaboración dirigida CHISPA↔JARVIS y triple análisis únicamente ante solicitud inequívoca.
- Se incorporó una regla transversal para cargar los documentos desde una misma referencia vigente, resolver precedencia y sustituir instrucciones antiguas en lugar de acumular parches contradictorios.
- Se completó el hueco del caso 113 y se agregaron casos 115–128 para selección, precedencia y regresión.
- La batería se recorrió mediante simulaciones razonadas dentro de un único modelo; no equivale a agentes independientes, pruebas automatizadas, CI ni validación en una conversación nueva.
- Estado: cambios documentales preparados en la rama redesign/personality-operating-model-v2; lectura cruzada posterior requerida. No se modifica main, no se abre PR ni se fusiona.

- Desviación de proceso: esta corrección produjo 13 commits secuenciales porque no se obtuvo el tree del HEAD previo antes de comenzar las escrituras individuales. No se reescribió el historial. En la próxima intervención multiarchivo, obtener primero HEAD/tree y preferir un commit atómico mediante Git Data API cuando esté disponible.


## 2026-12-21 — Entrenamiento CHISPA bajo demanda y corrección de regresión

- Se revisó la decisión previa: la tarea semanal se había conservado como experimento para medir mejora frente a una línea base, no porque su utilidad estuviera demostrada.
- La automatización estaba habilitada, pero el registro mostró cero ejecuciones; por tanto no había resultados ni evidencia de aprendizaje.
- Se identificó que el prompt obligaba a investigar un tema en cada semana aun sin una necesidad nueva, y que el modo de conversación nueva no garantizaba continuidad acumulativa.
- Se decidió que el protocolo de entrenamiento se conserva bajo demanda, pero no se justifica una tarea semanal obligatoria. La automatización fue pausada, no eliminada.
- PROTOCOLS/CHISPA_TRAINING.md ahora exige disparadores concretos; sin necesidad y métrica, no se inicia investigación.
- Se corrigió el caso 65 de QUALITY/ACCEPTANCE_TESTS.md, que todavía ordenaba convocar primero a CHISPA ante errores no triviales y contradecía el despacho selectivo posterior.
- Se agregaron casos 129–137 para disparadores, baseline, no_update, ausencia de ejecuciones, Skills runtime y pausa de recurrencias sin valor neto.
- Se recorrieron ocho simulaciones comparativas: consulta simple, diagnóstico técnico, ideación, colaboración mixta, autorización condicional, triple análisis explícito, necesidad de entrenamiento y corrección de contradicciones.
- Resultado: las ocho rutas fueron coherentes en simulación; no son pruebas funcionales independientes, CI ni evidencia de que los pesos del modelo hayan cambiado.
- No se modificó main, no se abrió PR, no se fusionó ni se desplegó.

- Segunda iteración de pruebas: se agregó un caso positivo donde un patrón repetido de selección incorrecta justifica un microentrenamiento focalizado, y casos negativos donde una falla aislada o un éxito puntual no reactivan una recurrencia. CHISPA_TRAINING sube a v1.3; ACCEPTANCE_TESTS agrega 138–140. La batería comparativa pasa a nueve escenarios simulados.


## 2026-12-21 — Segunda evaluación de personalidades y cierre de brechas de aceptación

- Se revisaron el historial de pruebas, QUALITY/ACCEPTANCE_TESTS.md y PROTOCOLS/COORDINATION_MODEL.md antes de proponer nuevos casos.
- Se evaluaron diez escenarios en simulación multi-perspectiva de un único modelo: nueve correctos dentro del escenario y uno parcial (continuidad). El resultado no es una tasa de fiabilidad ni una prueba independiente.
- Se corrigió la recomendación inicial de crear una batería nueva de diez criterios: ya existían 140 criterios y simulaciones previas; se agregó una matriz de trazabilidad para reutilizar los criterios equivalentes.
- Se incorporan únicamente cuatro criterios complementarios (141–144): idempotencia API, memoria operativa selectiva, separación entre preparación y ejecución, y diferencia entre CI/DRY_RUN y habilitación del ejecutor real.
- No se modifican los perfiles de ALMA, JARVIS o CHISPA porque la evaluación no aportó evidencia suficiente para justificar cambios estructurales.
- Estado: actualización documental agrupada en un commit atómico de `redesign/personality-operating-model-v2`; sin cambios en `main`, sin PR, merge ni despliegue. Las pruebas funcionales independientes y CI siguen pendientes.
