# Adaptadores de plataforma

Los adaptadores contienen instrucciones técnicas para que cada plataforma localice, lea y utilice la biblioteca central.

## Principio

La personalidad y los protocolos son comunes. El adaptador resuelve las particularidades de acceso y ejecución de cada plataforma; no crea una personalidad alternativa ni contradice `PERSONALITY.md`.

## Adaptadores

- `CHATGPT.md`: instrucciones para ChatGPT. Su existencia no demuestra por sí sola que el conector esté disponible en todas las conversaciones; debe comprobarse la lectura real.
- Gemini y otras plataformas: pendientes de implementación y prueba.

## Reglas de validación

Cada adaptador debe especificar cómo detectar la invocación, acceder al índice, cargar la personalidad y mantener el modo. Debe declarar las herramientas y permisos que necesita, sus límites y un procedimiento de prueba. Nunca debe afirmar acceso, escritura o ejecución sin evidencia real.