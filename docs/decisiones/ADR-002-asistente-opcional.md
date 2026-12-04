# ADR-002: Asistente con IA como función opcional

**Estado:** aceptada

## Contexto

El asistente Life puede ayudar a ordenar pendientes y preparar evaluaciones, pero un modelo externo recibe texto y contexto.

## Decisión

- La app funciona completa sin configurar IA.
- Life usa la clave de Gemini que configura el usuario, guardada en el almacenamiento seguro del teléfono.
- Los mensajes, el contexto y los adjuntos que se envían a Google requieren consentimiento explícito.
- Cualquier cambio propuesto por Life se muestra antes de aplicarse.
- Algunas consultas (por ejemplo, «¿Qué hago ahora?» o «Resumen de hoy») se resuelven localmente, sin enviar nada.

## Consecuencias

- **Positivo:** el usuario decide qué sale del teléfono. La organización habitual no depende de un proveedor externo.
- **Negativo:** la calidad de las propuestas depende del modelo y de la cuota de la clave del usuario.
