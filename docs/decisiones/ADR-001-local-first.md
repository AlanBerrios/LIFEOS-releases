# ADR-001: Datos y planificador en el dispositivo

**Estado:** aceptada

## Contexto

LifeOS organiza el día de una persona: tareas, rutinas, sueño, eventos. Son datos personales y sensibles, y la app debe seguir siendo útil sin conexión.

## Decisión

El planificador, el almacenamiento y las notificaciones funcionan en el teléfono. No hay backend obligatorio.

## Consecuencias

- **Positivo:** privacidad clara, funciona sin red, menor costo operativo, la app no depende de un servidor para funcionar.
- **Negativo:** no hay sincronización entre dispositivos. La copia de seguridad es manual, desde Ajustes.
- **Negativo:** la lógica de notificaciones debe probarse en dispositivos reales, porque el comportamiento varía entre fabricantes.

## Alternativas descartadas

- **Backend como fuente principal:** obliga a una cuenta y a conexión, y expone datos personales en un servicio externo.
