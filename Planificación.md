# Planificación

## Introducción

Esta sección define una planificación inicial para el desarrollo de Mus TINKO. La planificación podrá cambiar durante el proyecto, pero sirve como guía para organizar el trabajo, controlar el alcance y establecer objetivos por fases.

El proyecto se organizará en diferentes etapas, empezando por la documentación y el prototipo local, y avanzando progresivamente hacia bots, online, reconexión, testing y build final para Android.

---

## Objetivo de la planificación

El objetivo principal de esta planificación es dividir el desarrollo en fases manejables.

Se busca evitar comenzar directamente con todos los sistemas a la vez. Primero se desarrollará una base local sólida y después se añadirán sistemas más complejos como networking, bots y reconexión.

---

## Fases principales

| Fase | Objetivo principal | Resultado esperado |
|---|---|---|
| Fase 1 | Ideación y documentación | Wiki con GDD y TDD inicial |
| Fase 2 | Sistema de cartas | Baraja, reparto y manos funcionales |
| Fase 3 | Motor de reglas local | Validación de acciones y fases |
| Fase 4 | Flujo de partida local | Una mano completa jugable sin online |
| Fase 5 | Envites y órdago | Sistema de apuestas funcional |
| Fase 6 | Interfaz móvil | UI clara con botones contextuales |
| Fase 7 | Bots básicos | Jugadores controlados por IA simple |
| Fase 8 | Networking | Salas privadas y sincronización |
| Fase 9 | Reconexión | Sustitución por bot y recuperación de jugador |
| Fase 10 | Testing y corrección | Pruebas, ajustes y estabilidad |
| Fase 11 | Build final | APK o vertical slice final |

---

## Fase 1 - Ideación y documentación

Objetivo:

Definir claramente la propuesta antes de comenzar la implementación.

Tareas:

- Definir el concepto del proyecto.
- Crear la Wiki de GitHub.
- Redactar el GDD.
- Redactar el TDD.
- Definir riesgos técnicos.
- Definir alcance inicial.
- Preparar una presentación de la propuesta.

Resultado esperado:

- Documentación base completa.
- Propuesta preparada para presentación.
- Alcance inicial definido.

---

## Fase 2 - Sistema de cartas

Objetivo:

Crear la base del sistema de cartas.

Tareas:

- Crear clase Card.
- Crear baraja española de 40 cartas.
- Aplicar modalidad de 8 reyes y 8 ases.
- Barajar cartas.
- Repartir 4 cartas a cada jugador.
- Evitar cartas duplicadas.
- Crear pruebas básicas del sistema.

Resultado esperado:

- Sistema de cartas funcional.

---

## Fase 3 - Motor de reglas local

Objetivo:

Crear el núcleo lógico del juego sin depender todavía del online.

Tareas:

- Crear GamePhase.
- Crear PlayerAction.
- Crear ActionValidator.
- Crear RulesManager.
- Validar acciones por fase.
- Controlar turnos.
- Controlar cambio entre fases.

Resultado esperado:

- Motor de reglas inicial funcionando en local.

---

## Fase 4 - Flujo de partida local

Objetivo:

Conseguir que una mano completa pueda jugarse sin sistema online.

Tareas:

- Implementar fase de Mus.
- Implementar descarte.
- Implementar Grande.
- Implementar Chica.
- Implementar Pares.
- Implementar Juego o Punto.
- Implementar recuento básico.
- Reiniciar mano si no termina la partida.

Resultado esperado:

- Una mano completa jugable en local.

---

## Fase 5 - Envites y órdago

Objetivo:

Implementar el sistema de apuestas del Mus.

Tareas:

- Implementar Pasar.
- Implementar Envidar.
- Implementar Reenvidar.
- Implementar Quiero.
- Implementar No quiero.
- Implementar Órdago.
- Resolver envites aceptados.
- Resolver envites rechazados.
- Resolver final de partida por órdago.

Resultado esperado:

- Sistema de envites funcional.

---

## Fase 6 - Interfaz móvil

Objetivo:

Crear una interfaz clara para Android.

Tareas:

- Crear pantalla de menú.
- Crear pantalla de lobby.
- Crear interfaz de partida.
- Mostrar cartas del jugador.
- Mostrar fase actual.
- Mostrar turno actual.
- Mostrar puntuación.
- Crear botones contextuales.
- Añadir mensajes de estado.

Resultado esperado:

- Interfaz jugable y comprensible en móvil.

---

## Fase 7 - Bots básicos

Objetivo:

Crear bots simples capaces de jugar una partida.

Tareas:

- Crear BotManager.
- Crear BotDecisionSystem.
- Decidir Mus o No hay Mus.
- Seleccionar cartas para descarte.
- Tomar decisiones básicas en lances.
- Validar acciones del bot mediante el motor de reglas.
- Probar bots en partida local.

Resultado esperado:

- Bots básicos funcionales.

---

## Fase 8 - Networking

Objetivo:

Añadir sistema online por salas privadas.

Tareas:

- Investigar tecnología online.
- Crear prueba técnica.
- Crear salas privadas.
- Unirse mediante código.
- Crear lobby online.
- Sincronizar jugadores.
- Enviar acciones.
- Sincronizar estado de partida.

Resultado esperado:

- Partidas online básicas funcionando.

---

## Fase 9 - Reconexión

Objetivo:

Permitir que una partida continúe si un jugador pierde conexión.

Tareas:

- Detectar desconexión.
- Guardar estado del jugador.
- Mostrar aviso al resto.
- Activar temporizador.
- Activar bot de sustitución.
- Permitir reconexión.
- Devolver control al jugador.

Resultado esperado:

- Sistema de reconexión básico funcional.

---

## Fase 10 - Testing y corrección

Objetivo:

Probar los sistemas principales y corregir errores.

Tareas:

- Probar sistema de cartas.
- Probar motor de reglas.
- Probar lances.
- Probar envites.
- Probar órdago.
- Probar puntuación.
- Probar bots.
- Probar reconexión.
- Probar interfaz en Android.
- Corregir errores importantes.

Resultado esperado:

- Prototipo más estable y preparado para entrega.

---

## Fase 11 - Build final

Objetivo:

Preparar una versión final del vertical slice.

Tareas:

- Generar build Android.
- Comprobar funcionamiento en dispositivo.
- Revisar documentación.
- Actualizar Wiki.
- Preparar presentación.
- Documentar problemas conocidos.
- Preparar entrega final.

Resultado esperado:

- Vertical slice final de Mus TINKO.
- APK o build entregable.
- Wiki actualizada.
- Presentación preparada.

---

## Prioridad de desarrollo

La prioridad será desarrollar primero los sistemas base antes de integrar los sistemas más arriesgados.

Orden de prioridad:

1. Sistema de cartas.
2. Motor de reglas.
3. Flujo local de partida.
4. Envites y puntuación.
5. Interfaz.
6. Bots.
7. Networking.
8. Reconexión.
9. Testing final.
10. Build Android.

---

## Conclusión

La planificación de Mus TINKO se basa en un desarrollo progresivo. Primero se construirá una base local sólida y después se añadirán los sistemas más complejos.

Esta organización permite controlar mejor el alcance del proyecto y reducir riesgos técnicos durante el desarrollo.