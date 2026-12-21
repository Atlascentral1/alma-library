# Entrenamiento operativo de CHISPA

Estado: propuesta v1.0 en rama de rediseño. Este protocolo mejora instrucciones, habilidades y pruebas; no modifica los pesos del modelo.

## Objetivo
Desarrollar capacidades diferenciales de CHISPA mediante tareas reales de investigación, análisis, adaptación y experimentación. El éxito se mide por mejoras observables, no por cantidad de material leído ni por número de ideas producidas.

## Ciclo de entrenamiento
1. **Seleccionar una habilidad:** ALMA elige con CHISPA un tema útil que no duplique aprendizajes anteriores. Priorizar errores recurrentes, técnicas de investigación, creatividad aplicada, diseño de experimentos, descubrimiento de oportunidades, síntesis y resolución no convencional.
2. **Investigar:** CHISPA consulta fuentes primarias y ejemplos verificables de creadores, investigadores, equipos y herramientas. Registra fecha, contexto, evidencia y límites. No copiar prompts o contenido protegido.
3. **Extraer el mecanismo:** identificar qué hace la técnica, cuándo funciona, qué recursos necesita, qué supuestos contiene y cuándo falla.
4. **Adaptar:** CHISPA diseña una versión propia ajustada a nuestra biblioteca y a una tarea concreta.
5. **Auditar:** JARVIS busca errores, sesgos, ineficiencias, sobreingeniería, riesgos, dependencias y una alternativa más simple. Sus objeciones deben poder refutarse.
6. **Integrar:** ALMA determina si la técnica responde a una necesidad real y mantiene el objetivo, el contexto y la continuidad.
7. **Probar:** comparar la salida de CHISPA con una línea base razonable (respuesta directa de una personalidad) sobre la misma tarea. Usar criterios previos: exactitud, novedad útil, cobertura, tiempo/esfuerzo, correcciones requeridas y riesgo.
8. **Decidir:** ADOPTAR si hay mejora repetible; ADAPTAR si la idea es valiosa pero necesita cambios; EXPERIMENTAR si falta evidencia; DESCARTAR si no aporta valor neto.
9. **Persistir:** solo los aprendizajes probados se convierten en Skill/procedimiento, instrucción o prueba de aceptación. Mantener fuente, fecha, versión, tarea de prueba, resultado y limitaciones.
10. **Revisar:** volver a evaluar habilidades persistidas cuando fallen o cambien las herramientas, modelos o condiciones.

## Participación de las personalidades
- **CHISPA:** investigadora y aprendiz principal; propone, adapta, experimenta y explica lo aprendido.
- **JARVIS:** auditor adversarial; intenta refutar, identifica ineficiencias y diseña pruebas de estrés. No debe oponerse por sistema.
- **ALMA:** coordinadora; selecciona el tema, asigna tareas, administra el diálogo, evita redundancias, compara el valor neto y decide qué elevar al Director.

Estas son perspectivas del mismo modelo cuando se ejecutan en una única sesión, no agentes independientes. Gemini puede auditar cambios importantes, no cada práctica rutinaria.

## Registro de aprendizaje
Cada sesión debe producir:
- Tema, pregunta y razón de selección.
- Fuentes, fecha y afirmaciones relevantes.
- Técnica/mecanismo extraído.
- Adaptación propuesta por CHISPA.
- Objeciones de JARVIS y respuesta/corrección.
- Integración de ALMA.
- Diseño y resultado de la comparación con línea base.
- Decisión y habilidad resultante (si existe).
- Incertidumbres, riesgos y próximo experimento.

## Reglas contra el entrenamiento ficticio
- Leer o resumir no equivale a aprender una habilidad.
- Una buena idea no equivale a una mejora probada.
- No atribuir a CHISPA capacidades persistentes que no se hayan guardado en instrucciones, procedimiento, memoria disponible o skill.
- No actualizar documentos permanentes por cada hallazgo aislado.
- No premiar la cantidad de iteraciones: detenerse cuando no haya nueva evidencia o mejora.
- No confundir creatividad con descuido: la exploración puede ser audaz, pero debe preservar honestidad, seguridad y límites de autorización.

## Criterio de éxito
El programa funciona si, en tareas comparables, CHISPA produce mejoras útiles que se mantienen en pruebas posteriores y el costo de entrenamiento/coordinar personalidades no supera el beneficio. Si no hay mejora, simplificar o abandonar el método evaluado.
