# Arquitectura de LifeOS

LifeOS es una app Android **local-first**: el planificador, los datos y las notificaciones viven en el teléfono. La red solo se usa en funciones opcionales y con consentimiento.

## Piezas principales

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Interfaz | React Native, Expo Router | Pantallas Hoy, Tareas, Calendario, Hábitos, Rutinas, Notas y Ajustes. |
| Estado | Zustand | Un store central para tareas, eventos, hábitos, rutinas y preferencias. |
| Planificador | TypeScript, en el dispositivo | Calcula la línea de tiempo diaria a partir de tareas, eventos, rutinas y sueño. |
| Notificaciones | expo-notifications | Recordatorios programados, con canal propio de alta importancia en Android. |
| Calendarios | Lectura de calendarios del teléfono e ICS | Importación de eventos. LifeOS solo lee; no modifica el calendario del teléfono. |
| Asistente (opcional) | API de Gemini | Conversación con propuestas que el usuario confirma antes de aplicarlas. |
| Copias de seguridad | Exportación desde Ajustes | Copia restaurable de los datos locales. |

## Flujo principal

1. El usuario crea o modifica tareas, eventos, hábitos o rutinas.
2. El store guarda el cambio localmente.
3. El planificador recalcula la línea de tiempo de Hoy sin conexión.
4. Las notificaciones se resincronizan con los recordatorios vigentes.

## Principios de diseño

- **Sin red obligatoria.** El planificador habitual funciona sin conexión.
- **Propuestas, no cambios silenciosos.** Cualquier acción sugerida por el asistente se muestra antes de aplicarse.
- **Acciones idempotentes.** Responder a un recordatorio desde la notificación no duplica registros.
- **Sin alarmas huérfanas.** Al resincronizar, se cancelan los avisos que ya no corresponden.
- **Privacidad por defecto.** La clave de Gemini es propia del usuario y se guarda en el almacenamiento seguro del teléfono. No se incluye en el código, en la APK ni en las exportaciones.

## Límites conocidos

- Las notificaciones y las acciones en segundo plano dependen del sistema operativo y del fabricante del teléfono. No hay garantía de procesamiento tras cierre forzado.
- Las pruebas en teléfono físico (arranque, notificaciones, restauración de copias y zonas horarias) están en curso.
- Hay advertencias de dependencias transitivas en el árbol de npm, sin correcciones aplicadas aún.
