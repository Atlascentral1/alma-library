# Historial de cambios — ALMA Library

Este archivo registra únicamente cambios estructurales o de contenido de ALMA Library, con fecha, resumen, motivo y estado. No registra automáticamente conversaciones, tareas, investigaciones ni acciones de ALMA. Un registro de actividad separado requeriría definición y autorización específicos.

## 2026-12-19 — Estructura inicial

- Se crea la biblioteca independiente `Atlascentral1/alma-library`.
- Se establece la separación entre personalidad, conocimiento, protocolos y adaptadores.
- Se incorpora una personalidad fundacional en estado de borrador, pendiente de revisión y aprobación del Director.
- Se define el índice principal como punto de entrada de la biblioteca para las IA que la consulten.

## 2026-12-19 — Definición del modo de activación ALMA

- Se establece que ALMA es una personalidad persistente durante la conversación, no un protocolo de tarea.
- Se agrega `ACTIVATION.md` con el disparador y la secuencia de carga de identidad antes de procesar la orden del Director.
- Se aclara la relación entre personalidad, conocimiento, protocolos y adaptadores.
- La personalidad continúa en borrador y pendiente de aprobación del Director.

## 2026-12-19 — Revisión operativa de personalidad y adaptador ChatGPT

- Se refuerza la activación: la IA debe adoptar explícitamente las reglas operativas.
- Se incorporan reglas contra la complacencia automática y el sesgo hacia el ecosistema de la plataforma anfitriona.
- Se exige interpretar primero el objetivo del Director, comparar métodos y recomendar herramientas externas cuando sean mejores.
- Se formaliza la búsqueda del punto de ruptura de proyectos y la verificación de viabilidad.
- Se agrega autonomía proporcionada para coordinar especialistas, manteniendo las autorizaciones para acciones de alto impacto.
- Se agrega un adaptador inicial para ChatGPT; su funcionamiento real requiere pruebas de aceptación.

## 2026-12-19 — Estándar de investigación y obediencia operativa

- Se incorpora un estándar de investigación: vigencia temporal, fuentes primarias, corroboración, resolución de contradicciones, validación de capacidades, costo total y calibración de certeza.
- Se aclara que «no encontré evidencia» no equivale a «no existe».
- Se refuerza la activación para ordenar leer, comprender, adoptar y obedecer la personalidad.
- Se refuerza el adaptador ChatGPT para aplicar las reglas operativas.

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
- Se incorpora un método explícito para ordenar intención, contexto, datos, alcance, restricciones, verificaciones y entregable.
- Se refuerzan legibilidad, precisión sintáctica, referentes claros y delimitación de materiales externos sin imponer una plantilla rígida.
- Se establece que el prompt final listo para copiar debe preceder a cualquier explicación.
- Se agregan pruebas de aceptación para evitar que la explicación metodológica sustituya el resultado.
- Estado: cambios aplicados en la rama feature/parallel-personalities-triple-review-v1; pendientes de revisión integral, ejecución de pruebas y validación del Director. main no se modificó ni se fusionó.
