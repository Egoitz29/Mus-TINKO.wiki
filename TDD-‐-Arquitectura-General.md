# TDD - Arquitectura General

## Introducción

La arquitectura general de Mus TINKO se plantea de forma modular. El objetivo es separar la lógica del juego, la interfaz, el sistema online, los bots y las pruebas automatizadas.

Esta separación permite que cada sistema tenga una responsabilidad clara y que el proyecto sea más fácil de mantener, ampliar y testear.

---

## Objetivo de la arquitectura

El objetivo principal es evitar que toda la lógica del juego dependa de una única clase central o directamente de la interfaz.

Para ello, el proyecto se organizará en módulos independientes:

- Core
- Cards
- Players
- Rules
- Turns
- Bets
- Score
- Bots
- Network
- UI
- Tests

Cada módulo tendrá una función concreta dentro del proyecto.

---

## Core

El módulo Core controlará el flujo general de la partida.

Responsabilidades:

- Controlar el estado actual del juego.
- Cambiar entre fases.
- Coordinar el inicio y final de mano.
- Coordinar el inicio y final de partida.
- Comunicar los sistemas principales.

Clases previstas:

- GameFlowController
- GameState
- MatchState
- RoundState

---

## Cards

El módulo Cards gestionará la baraja y las cartas.

Responsabilidades:

- Crear la baraja española.
- Aplicar la modalidad de 8 reyes y 8 ases.
- Barajar cartas.
- Repartir cartas.
- Gestionar la mano de cada jugador.
- Evitar cartas duplicadas.

Clases previstas:

- Card
- Deck
- Hand
- CardSuit
- CardValue

---

## Players

El módulo Players almacenará la información de jugadores y parejas.

Responsabilidades:

- Guardar datos de cada jugador.
- Asignar jugadores a equipos.
- Controlar qué jugador está conectado.
- Asociar un jugador con un bot si es necesario.
- Mantener la relación entre jugador y pareja.

Clases previstas:

- PlayerData
- TeamData
- PlayerConnectionData
- PlayerSeat

---

## Rules

El módulo Rules contendrá la lógica que valida acciones y resuelve jugadas.

Responsabilidades:

- Validar si una acción es legal.
- Evaluar Grande.
- Evaluar Chica.
- Evaluar Pares.
- Evaluar Juego.
- Evaluar Punto.
- Resolver desempates.
- Determinar ganadores de lances.
- Enviar resultados al sistema de puntuación.

Clases previstas:

- RulesManager
- ActionValidator
- LanceEvaluator
- GrandeEvaluator
- ChicaEvaluator
- ParesEvaluator
- JuegoEvaluator
- PuntoEvaluator

---

## Turns

El módulo Turns controlará el orden de actuación de los jugadores.

Responsabilidades:

- Determinar qué jugador tiene el turno.
- Avanzar al siguiente jugador.
- Reiniciar turnos al cambiar de fase.
- Controlar el orden de mano.
- Evitar acciones fuera de turno.

Clases previstas:

- TurnManager
- TurnOrder
- PlayerTurnData

---

## Bets

El módulo Bets gestionará los envites, reenvidos y órdagos.

Responsabilidades:

- Registrar envites.
- Controlar respuestas.
- Gestionar reenvidos.
- Resolver envites aceptados.
- Resolver envites rechazados.
- Gestionar órdagos.
- Comunicar el resultado al sistema de puntuación.

Clases previstas:

- BetManager
- BetState
- BetAction
- OrdagoState

---

## Score

El módulo Score controlará la puntuación de cada pareja.

Responsabilidades:

- Guardar puntuación de los equipos.
- Sumar tantos.
- Comprobar si una pareja llega a la puntuación objetivo.
- Determinar el final de partida.
- Mostrar resultados parciales y finales.

Clases previstas:

- ScoreManager
- TeamScore
- ScoreResult

---

## Bots

El módulo Bots gestionará jugadores controlados por IA básica.

Responsabilidades:

- Decidir acciones de bot.
- Analizar cartas propias.
- Leer el estado de partida.
- Actuar según la fase actual.
- Sustituir temporalmente a jugadores desconectados.
- Devolver el control al jugador si se reconecta.

Clases previstas:

- BotManager
- BotDecisionSystem
- BotPlayer
- BotAction

---

## Network

El módulo Network gestionará la parte online del proyecto.

Responsabilidades:

- Crear salas privadas.
- Unirse a salas mediante código.
- Sincronizar jugadores.
- Enviar acciones.
- Recibir actualizaciones.
- Mantener el estado de partida sincronizado.
- Gestionar desconexiones.
- Gestionar reconexiones.

Clases previstas:

- NetworkGameManager
- RoomManager
- PlayerNetworkHandler
- ReconnectManager
- NetworkActionData

---

## UI

El módulo UI será responsable de mostrar información al jugador y recoger sus acciones.

Responsabilidades:

- Mostrar cartas.
- Mostrar botones contextuales.
- Mostrar fase actual.
- Mostrar turno actual.
- Mostrar puntuación.
- Mostrar mensajes de estado.
- Mostrar ayudas básicas.
- Enviar acciones del jugador al sistema correspondiente.

Clases previstas:

- UIManager
- CardUI
- ActionPanelUI
- ScoreUI
- PhaseIndicatorUI
- MessagePanelUI
- HelpPanelUI

---

## Tests

El módulo Tests contendrá pruebas automatizadas para comprobar el funcionamiento de los sistemas principales.

Responsabilidades:

- Probar creación de baraja.
- Probar reparto.
- Probar evaluación de lances.
- Probar envites.
- Probar órdagos.
- Probar puntuación.
- Probar acciones inválidas.
- Probar flujo de partida.
- Probar bots.
- Probar reconexión.

Clases previstas:

- CardTests
- RulesTests
- BetTests
- ScoreTests
- BotTests
- MatchFlowTests

---

## Comunicación entre sistemas

La comunicación entre sistemas seguirá un flujo controlado.

Ejemplo de acción de jugador:

1. El jugador pulsa un botón.
2. La UI envía la acción.
3. El sistema online envía la acción si la partida es online.
4. ActionValidator comprueba si la acción es válida.
5. RulesManager aplica la acción.
6. GameFlowController actualiza el estado de partida.
7. ScoreManager actualiza la puntuación si corresponde.
8. UIManager actualiza la pantalla.

---

## Separación entre lógica e interfaz

La lógica del juego no dependerá directamente de la interfaz.

Por ejemplo, el motor de reglas no comprobará si un botón está pulsado. Recibirá una acción y validará si esa acción es correcta según el estado actual de la partida.

Esto permitirá:

- Probar reglas sin interfaz.
- Cambiar la UI sin romper la lógica.
- Usar bots con el mismo sistema de acciones.
- Reutilizar lógica en modo local u online.
- Facilitar el mantenimiento del código.

---

## Separación entre lógica y networking

El sistema online no contendrá directamente todas las reglas del Mus.

El sistema de red enviará y recibirá acciones, pero la validación final dependerá del motor de reglas y de la autoridad lógica de partida.

Esto permitirá:

- Evitar acciones ilegales.
- Reducir desincronizaciones.
- Mantener un único estado válido.
- Facilitar pruebas offline antes de integrar online.

---

## Conclusión

La arquitectura general de Mus TINKO se basa en una separación clara de responsabilidades. Cada sistema tendrá una función concreta y se comunicará con el resto mediante datos y acciones controladas.

Esta estructura permitirá desarrollar el proyecto de forma más ordenada, facilitará el testing y ayudará a justificar la complejidad técnica del prototipo.