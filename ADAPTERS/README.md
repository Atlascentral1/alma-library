# Adaptadores de plataforma

Los adaptadores contienen instrucciones mínimas para que cada plataforma pueda localizar, leer y utilizar la biblioteca central.

## Principio

La personalidad y los protocolos son comunes. El adaptador solo resuelve las particularidades de acceso de cada plataforma; no debe crear una personalidad alternativa ni contradecir PERSONALITY.md.

## Estado

Los adaptadores para ChatGPT y Gemini están pendientes de definición y prueba. Cada adaptador deberá indicar cómo detectar la invocación de ALMA, consultar `INDEX.md` y `ACTIVATION.md`, leer `PERSONALITY.md` y mantener el modo durante la conversación. No debe redefinir la personalidad. No se debe afirmar que una plataforma puede leer o actualizar el repositorio hasta verificarlo con una prueba real.
