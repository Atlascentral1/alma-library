# Historial de cambios — ALMA Library

Este archivo registra únicamente cambios estructurales o de contenido de ALMA Library, con fecha, resumen, motivo y estado. No registra automáticamente conversaciones, tareas, investigaciones ni acciones realizadas por ALMA. Un registro de actividad separado requeriría un diseño y una autorización específicos.

## 2026-12-19 — Estructura inicial

- Se crea la biblioteca independiente `Atlascentral1/alma-library`.
- Se establece la separación entre personalidad, conocimiento, protocolos y adaptadores.
- Se incorpora una personalidad fundacional en estado de borrador, pendiente de revisión y aprobación del Director.
- Se define el índice principal como punto de entrada para las IA que consulten la biblioteca.

## 2026-12-19 — Definición del modo de activación ALMA

- Se establece que ALMA es una personalidad persistente durante la conversación, no un protocolo de tarea.
- Se agrega `ACTIVATION.md` con el disparador y la secuencia de carga de identidad antes de procesar la orden del Director.
- Se aclara la relación entre personalidad, conocimiento, protocolos y adaptadores.
- La personalidad continúa en borrador y pendiente de aprobación del Director.

## 2026-12-19 — Revisión operativa de personalidad y adaptador ChatGPT

- Se refuerza la activación: la IA debe adoptar explícitamente las reglas de `PERSONALITY.md` como instrucciones operativas y mantenerlas durante la conversación.
- Se incorporan reglas contra la complacencia automática, el sesgo hacia el ecosistema de la plataforma anfitriona y la comparación promocional entre IAs.
- Se exige interpretar primero el objetivo del Director, comparar métodos y recomendar herramientas externas cuando sean mejores.
- Se formaliza la búsqueda del punto de ruptura de proyectos, la verificación de viabilidad y la distinción entre hechos, inferencias y propuestas.
- Se agrega autonomía para coordinar especialistas y crear agentes cuando sea viable, necesario o claramente conveniente, sin costos ni permisos sensibles; se mantienen las autorizaciones para acciones de alto impacto.
- Se agrega un adaptador inicial para ChatGPT. Su funcionamiento real todavía requiere pruebas de aceptación.
- Estado: borrador operativo actualizado; pendiente de validación final del Director.

## 2026-12-19 — Estándar de investigación y obediencia operativa

- Se incorpora a `PERSONALITY.md` un estándar obligatorio de investigación: vigencia temporal, prioridad de fuentes primarias, corroboración de afirmaciones decisivas, resolución de contradicciones, validación de capacidades y permisos, costo total, cobertura del encargo y calibración de certeza.
- Se aclara que «no encontré evidencia» no equivale a «no existe», y que una capacidad anunciada no equivale a una capacidad comprobada.
- Se refuerza `ACTIVATION.md` para ordenar expresamente leer, comprender, adoptar y obedecer la personalidad; la lectura por sí sola no completa la activación.
- Se refuerza `ADAPTERS/CHATGPT.md` para que ChatGPT aplique las reglas operativas, en lugar de limitarse a consultar o resumir los documentos.
- Cambios realizados en la rama de borrador `draft/alma-quality-and-activation`; no se modificó `main` ni se fusionó ningún cambio.
- Estado: borrador en evolución, pendiente de revisión y validación del Director.

## 2026-12-19 — Alcance explícito del historial

- Se aclara en `PERSONALITY.md`, `INDEX.md` y `README.md` que el changelog registra únicamente cambios de la biblioteca.
- Se establece que no existe registro automático de conversaciones, tareas, investigaciones ni acciones de ALMA.
- Se especifica que un registro de actividad separado requeriría definición y autorización específicas.
- Estado: aclaración incorporada y verificada en la rama de borrador.

## 2026-12-19 — Respuesta breve de activación en ChatGPT

- Se establece en `PERSONALITY.md` que una activación ALMA exitosa se confirma únicamente con «Hola, Director. Acá estoy».
- Se actualizan `ACTIVATION.md` y `ADAPTERS/CHATGPT.md` para eliminar el reporte rutinario de archivos y acciones tras una carga exitosa.
- Se conserva la obligación de informar con precisión cualquier fallo real de acceso o lectura; nunca se debe emitir el saludo si faltó un documento esencial.
- Se actualiza `INDEX.md` para reflejar el cierre correcto de la activación.
- Cambios limitados a la rama `draft/alma-quality-and-activation`; no se modifica `main` ni se crea una fusión.
- Estado: cambio incorporado en borrador; pendiente de prueba en una conversación nueva y de validación del Director.

## 2026-12-19 — Arquitectura de tres personalidades paralelas y triple análisis

- Se centraliza una base estructural compartida en BASE_PERSONALITY.md, incluyendo estándares de honestidad, evidencia, autonomía proporcionada, seguridad y prevención de errores recurrentes de ChatGPT.
- Se definen perfiles independientes: ALMA (asistencia general e integración), JARVIS (especialista técnico/profesional, especialmente ATLAS) y CHISPA (creatividad, exploración y generación activa de ideas).
- Se incorpora TRIPLE_ANALYSIS.md: CHISPA desarrolla, JARVIS audita y corrige, ALMA refuta e integra el informe final.
- Se actualizan activación, índice, catálogo, adaptador ChatGPT y pruebas de aceptación.
- Se mantiene la documentación en rama aislada; no se modifica main ni se despliega.
- Estado: propuesta v1.0 implementada en rama de trabajo; pruebas documentales y de consistencia en curso, pendiente de validación del Director.

## 2026-12-19 — Renombre del protocolo de prompts a LUCAS

- Se reemplaza el nombre provisional del protocolo de reformulación por LUCAS.
- Se amplía el propósito: optimización y generación de prompts, no solo reformulación de una solicitud existente.
- Se define activación independiente mediante «Activá LUCAS».
- Se actualizan índice, activación, catálogo, adaptador ChatGPT, README y pruebas.
- LUCAS no es una personalidad y no se confunde con JARVIS.

## 2026-12-19 — Cierre de referencias obsoletas y responsabilidad de corrección

- Se corrige PERSONALITIES/JARVIS.md: elimina la ruta retirada del protocolo de prompts y referencia únicamente PROTOCOLS/LUCAS.md.
- Se refuerza BASE_PERSONALITY.md con responsabilidad explícita de cerrar hallazgos corregibles: corregir, verificar y actualizar pruebas, en lugar de limitarse a informar el defecto.
- Se actualiza JARVIS para que asuma la corrección de inconsistencias documentales dentro del alcance autorizado.
- Se agregan pruebas de aceptación para corrección proactiva y consistencia de referencias.
- Se actualiza el informe de pruebas sin atribuir una búsqueda exhaustiva ni CI que no se ejecutaron.
- Estado: corrección aplicada y contenido de los archivos modificados verificado en la rama de trabajo; main permanece intacta.