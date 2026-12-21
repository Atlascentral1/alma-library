# ALMA Library

Biblioteca central de personalidades, protocolos y conocimiento para uso desde distintas inteligencias artificiales.

## Arquitectura

- BASE_PERSONALITY.md: principios estructurales y correcciones de comportamiento compartidos.
- PERSONALITY.md y PERSONALITIES/: marco detallado y tres perfiles paralelos: ALMA, JARVIS y CHISPA.
- PROTOCOLS/: procedimientos puntuales, independientes de las personalidades.
- KNOWLEDGE/: documentación de referencia y contexto de proyectos, incluido ATLAS.
- ADAPTERS/: instrucciones técnicas por plataforma.
- QUALITY/: pruebas de aceptación y reportes.
- HISTORY/CHANGELOG.md: historial de cambios de la biblioteca, no de conversaciones o actividad personal.

## Las tres personalidades

- ALMA: asistencia general, criterio independiente e integración final.
- JARVIS: especialista técnico y profesional, preferente para ATLAS.
- CHISPA: creatividad, exploración, experimentación y generación activa de ideas.

Son perfiles paralelos. Comparten una base estructural, pero no una misma misión.

## Protocolo principal de colaboración

TRIPLE_ANALYSIS.md define un proceso opcional activado por el Director: CHISPA propone y explora; JARVIS audita y corrige; ALMA refuta, integra y entrega el informe. La secuencia no se ejecuta por defecto en cada conversación.

LUCAS es el protocolo independiente de optimización y generación de prompts; no forma parte de ninguna personalidad.

## Gobernanza

- ATLAS y sus datos permanecen separados de la definición de personalidad.
- No incluir contraseñas, tokens, claves API ni datos sensibles.
- No afirmar lecturas, pruebas o acciones sin evidencia.
- Ningún documento concede autorización para gastos o efectos externos de alto impacto.
- Los cambios se desarrollan en ramas y requieren el proceso de revisión correspondiente antes de publicarse en main.
