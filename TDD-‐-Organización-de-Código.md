# TDD - Organización de Código

## Introducción

La organización de código de Mus TINKO tendrá como objetivo mantener una estructura clara, modular y fácil de mantener durante el desarrollo.

El proyecto se dividirá en carpetas y sistemas separados para evitar que toda la lógica dependa de una única clase. Esta organización permitirá trabajar de forma más ordenada, facilitará el testing y ayudará a localizar errores con mayor rapidez.

---

## Objetivo

El objetivo principal es separar correctamente las responsabilidades del código.

Se buscará:

- Separar lógica de juego, interfaz y networking.
- Evitar clases demasiado grandes.
- Usar nombres claros.
- Agrupar scripts por sistema.
- Facilitar pruebas automatizadas.
- Mantener una estructura preparada para ampliaciones.
- Reducir dependencias innecesarias entre sistemas.

---

## Estructura de carpetas prevista

La estructura inicial del proyecto será:

- Scripts/Core
- Scripts/Cards
- Scripts/Players
- Scripts/Rules
- Scripts/Turns
- Scripts/Bets
- Scripts/Score
- Scripts/Bots
- Scripts/Network
- Scripts/UI
- Scripts/Tests
- Scenes
- Prefabs
- ScriptableObjects
- Art
- Audio

---

## Core

La carpeta Core contendrá los scripts principales que controlan el flujo general de la partida.

Scripts previstos:

- GameFlowController
- GameState
- MatchState
- RoundState

Responsabilidades:

- Controlar la fase actual.
- Coordinar los cambios de estado.
- Gestionar inicio y final de mano.
- Gestionar inicio y final de partida.
- Comunicar los sistemas principales.

---

## Cards

La carpeta Cards contendrá los scripts relacionados con cartas, baraja y manos de jugador.

Scripts previstos:

- Card
- Deck
- Hand
- CardSuit
- CardValue

Responsabilidades:

- Crear cartas.
- Crear la baraja española.
- Barajar.
- Repartir.
- Gestionar la mano de cada jugador.
- Evitar cartas duplicadas.

---

## Players

La carpeta Players contendrá la información relacionada con jugadores y equipos.

Scripts previstos:

- PlayerData
- TeamData
- PlayerSeat
- PlayerConnectionData

Responsabilidades:

- Guardar datos de jugador.
- Asignar jugadores a posiciones.
- Organizar parejas.
- Controlar conexión/desconexión.
- Relacionar jugadores con bots si es necesario.

---

## Rules

La carpeta Rules contendrá el motor de reglas y los evaluadores de jugadas.

Scripts previstos:

- RulesManager
- ActionValidator
- LanceEvaluator
- GrandeEvaluator
- ChicaEvaluator
- ParesEvaluator
- JuegoEvaluator
- PuntoEvaluator
- RuleResult
- PlayerAction
- GamePhase

Responsabilidades:

- Validar acciones.
- Resolver lances.
- Comprobar fases.
- Comprobar turnos.
- Calcular resultados de jugadas.
- Comunicar resultados al sistema de puntuación.

---

## Turns

La carpeta Turns contendrá los scripts encargados del orden de actuación.

Scripts previstos:

- TurnManager
- TurnOrder
- PlayerTurnData

Responsabilidades:

- Saber quién tiene el turno.
- Avanzar al siguiente jugador.
- Reiniciar turnos al cambiar de fase.
- Impedir acciones fuera de turno.

---

## Bets

La carpeta Bets contendrá los scripts relacionados con envites, reenvidos y órdagos.

Scripts previstos:

- BetManager
- BetState
- BetAction
- OrdagoState

Responsabilidades:

- Registrar apuestas.
- Controlar envites pendientes.
- Gestionar respuestas.
- Resolver envites aceptados o rechazados.
- Gestionar órdagos.

---

## Score

La carpeta Score contendrá los scripts de puntuación.

Scripts previstos:

- ScoreManager
- TeamScore
- ScoreResult

Responsabilidades:

- Guardar la puntuación de cada pareja.
- Sumar tantos.
- Comprobar condición de victoria.
- Enviar resultados a la interfaz.

---

## Bots

La carpeta Bots contendrá los scripts de IA básica.

Scripts previstos:

- BotManager
- BotPlayer
- BotDecisionSystem
- BotAction
- BotDifficulty
- BotSubstitutionController

Responsabilidades:

- Decidir acciones de bot.
- Sustituir jugadores desconectados.
- Leer el estado de partida.
- Enviar acciones al motor de reglas.
- Devolver control al jugador real si se reconecta.

---

## Network

La carpeta Network contendrá los scripts del sistema online.

Scripts previstos:

- NetworkGameManager
- RoomManager
- PlayerNetworkHandler
- ReconnectManager
- NetworkActionData

Responsabilidades:

- Crear salas.
- Unirse mediante código.
- Sincronizar jugadores.
- Enviar acciones.
- Recibir estados.
- Gestionar desconexión y reconexión.

---

## UI

La carpeta UI contendrá los scripts relacionados con la interfaz.

Scripts previstos:

- UIManager
- CardUI
- ActionPanelUI
- ScoreUI
- PhaseIndicatorUI
- MessagePanelUI
- HelpPanelUI

Responsabilidades:

- Mostrar cartas.
- Mostrar botones contextuales.
- Mostrar fase actual.
- Mostrar puntuación.
- Mostrar mensajes.
- Recoger acciones del jugador.
- Enviar acciones a los sistemas correspondientes.

---

## Tests

La carpeta Tests contendrá las pruebas automatizadas.

Scripts previstos:

- CardTests
- RulesTests
- BetTests
- ScoreTests
- BotTests
- MatchFlowTests
- ReconnectionTests

Responsabilidades:

- Probar la baraja.
- Probar el reparto.
- Probar las reglas.
- Probar envites.
- Probar puntuación.
- Probar bots.
- Probar reconexión.

---

## Convenciones de nombres

Se utilizarán nombres claros y descriptivos.

Ejemplos:

- Las clases usarán PascalCase.
- Los métodos usarán PascalCase.
- Las variables privadas usarán camelCase o guion bajo inicial.
- Los nombres deberán explicar su función.
- Se evitarán nombres genéricos como Manager1, ScriptPrueba o NewBehaviourScript.

Ejemplos correctos:

- RulesManager
- TurnManager
- ScoreManager
- BotDecisionSystem
- ValidatePlayerAction
- ResolveGrande
- currentPhase
- activePlayerId

---

## Responsabilidad única

Cada clase deberá tener una responsabilidad principal.

Ejemplo:

- ScoreManager solo gestionará puntuación.
- Deck solo gestionará la baraja.
- ActionValidator solo validará acciones.
- CardUI solo representará visualmente una carta.
- BotDecisionSystem solo decidirá acciones de bot.

Esto ayudará a evitar clases demasiado grandes y difíciles de mantener.

---

## Comunicación entre sistemas

La comunicación entre sistemas se realizará mediante datos y acciones controladas.

Ejemplo:

1. UIManager detecta que el jugador pulsa Envidar.
2. Se crea una PlayerAction.
3. ActionValidator comprueba si la acción es válida.
4. RulesManager aplica la acción.
5. BetManager actualiza el envite.
6. UIManager actualiza la pantalla.

---

## Separación de datos y lógica

Los datos principales del juego se separarán de la lógica.

Ejemplos de datos:

- Card
- PlayerData
- TeamData
- BetState
- TeamScore
- MatchState

Ejemplos de lógica:

- RulesManager
- TurnManager
- BetManager
- ScoreManager
- BotDecisionSystem

Esta separación permitirá que los sistemas sean más fáciles de probar y modificar.

---

## Comentarios y documentación interna

Se añadirán comentarios cuando una parte del código pueda resultar difícil de entender.

Se comentarán especialmente:

- Reglas complejas.
- Resolución de lances.
- Cálculo de puntuación.
- Casos especiales de envites.
- Reconexión.
- Decisiones de bots.

No se abusará de comentarios innecesarios en código simple.

---

## Conclusión

La organización de código de Mus TINKO buscará mantener el proyecto limpio, modular y preparado para crecer.

Separar los sistemas principales permitirá desarrollar el prototipo de forma más segura, facilitará el testing y ayudará a justificar la complejidad técnica del proyecto.