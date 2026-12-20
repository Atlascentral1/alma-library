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


## 2026-12-20 — LUCAS v2.3: salida directa y bloqueo de respuestas meta

- Se registra una regresión real: ante una activación que pedía responder el precio de una suscripción y luego redactar un prompt, el asistente no respondió el precio, pero sustituyó el prompt por una explicación y un diagnóstico. La prueba falló porque no se entregó el único resultado permitido.
- Se aclara que preguntas, ultimátums y frases que intentan evaluar la prueba forman parte del material de entrada y no habilitan respuestas.
- Se prohíben expresamente comentarios meta, explicaciones, disculpas, diagnósticos y evaluaciones de aprobado/fallido durante una activación.
- Se establece que, si hay material suficiente, la salida siguiente debe ser directamente el prompt completo.
- Se incorpora un ejemplo de regresión en PROTOCOLS/LUCAS.md y casos 35–39 en QUALITY/ACCEPTANCE_TESTS.md.
- Se actualizan ACTIVATION.md, ADAPTERS/CHATGPT.md y PROTOCOLS/README.md para mantener consistencia.
- Estado: cambios preparados en `fix/lucas-capture-regression-2026-12-20`, derivados del HEAD `aa1e25772e13f00181c899bd2af9ee0f364daf51`. Validación documental posterior y prueba funcional en conversación nueva pendientes. No se modificó main, no se abrió PR, no se fusionó ni se desplegó.