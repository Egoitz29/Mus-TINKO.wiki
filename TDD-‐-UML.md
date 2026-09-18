# TDD - UML

## Introducción

Esta sección define una primera aproximación a la estructura UML de Mus TINKO. El objetivo es representar las clases principales del proyecto, sus responsabilidades y la relación entre los sistemas más importantes.

El UML podrá cambiar durante el desarrollo, ya que la documentación se actualizará a medida que el proyecto avance.

---

## Objetivo del UML

El objetivo principal del UML es tener una visión general de la arquitectura del proyecto antes de comenzar la implementación completa.

Esta sección ayudará a visualizar:

- Qué clases principales existirán.
- Qué responsabilidad tendrá cada clase.
- Qué sistemas se comunican entre sí.
- Cómo se separan datos, lógica, interfaz y networking.
- Cómo se organiza el motor de reglas.

---

## Clases principales del sistema

Las clases principales previstas son:

| Clase | Responsabilidad |
|---|---|
| GameFlowController | Controla el flujo general de la partida |
| GameState | Guarda el estado actual del juego |
| Deck | Crea, baraja y reparte cartas |
| Card | Representa una carta individual |
| Hand | Guarda las cartas de un jugador |
| PlayerData | Guarda información de un jugador |
| TeamData | Guarda información de una pareja |
| RulesManager | Coordina la lógica de reglas |
| ActionValidator | Valida si una acción es legal |
| LanceEvaluator | Evalúa los lances principales |
| TurnManager | Controla los turnos |
| BetManager | Gestiona envites y órdagos |
| ScoreManager | Gestiona la puntuación |
| BotManager | Controla los bots |
| BotDecisionSystem | Decide acciones de bots |
| NetworkGameManager | Gestiona la partida online |
| RoomManager | Gestiona salas privadas |
| ReconnectManager | Gestiona desconexión y reconexión |
| UIManager | Coordina la interfaz de usuario |

---

## Relación general entre sistemas

La relación general entre sistemas será la siguiente:

GameFlowController  
- Usa GameState  
- Coordina TurnManager  
- Coordina RulesManager  
- Coordina ScoreManager  
- Comunica cambios a UIManager  
- Comunica cambios a NetworkGameManager  

RulesManager  
- Usa ActionValidator  
- Usa LanceEvaluator  
- Usa BetManager  
- Envía resultados a ScoreManager  

NetworkGameManager  
- Usa RoomManager  
- Usa ReconnectManager  
- Envía acciones al RulesManager  
- Sincroniza cambios con UIManager  

BotManager  
- Usa BotDecisionSystem  
- Lee GameState  
- Envía acciones al RulesManager  

UIManager  
- Muestra GameState  
- Recoge acciones del jugador  
- Envía acciones a GameFlowController o NetworkGameManager  

---

## Diagrama textual simplificado

Estructura simplificada:

Mus TINKO  
- GameFlowController  
  - GameState  
  - TurnManager  
  - RulesManager  
    - ActionValidator  
    - LanceEvaluator  
    - BetManager  
  - ScoreManager  
  - BotManager  
    - BotDecisionSystem  
  - NetworkGameManager  
    - RoomManager  
    - ReconnectManager  
  - UIManager  

---

## Módulo Core

El módulo Core será el centro de coordinación del proyecto.

Clases:

- GameFlowController
- GameState
- MatchState
- RoundState

Responsabilidad:

- Controlar la fase actual.
- Coordinar cambios de estado.
- Iniciar y cerrar manos.
- Detectar el final de partida.
- Comunicar los sistemas principales.

---

## Módulo Cards

El módulo Cards gestionará la baraja y las manos.

Clases:

- Card
- Deck
- Hand
- CardSuit
- CardValue

Relaciones:

- Deck contiene varias Card.
- Hand contiene varias Card.
- GameFlowController usa Deck para repartir.
- LanceEvaluator lee Hand para resolver jugadas.

---

## Módulo Players

El módulo Players gestionará jugadores y parejas.

Clases:

- PlayerData
- TeamData
- PlayerSeat
- PlayerConnectionData

Relaciones:

- TeamData contiene dos PlayerData.
- PlayerData tiene una Hand.
- PlayerConnectionData indica si el jugador está conectado.
- BotManager puede asociarse a un PlayerData desconectado.

---

## Módulo Rules

El módulo Rules será el núcleo lógico del proyecto.

Clases:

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

Relaciones:

- RulesManager coordina ActionValidator y LanceEvaluator.
- ActionValidator comprueba si PlayerAction es válida.
- LanceEvaluator usa las manos de los jugadores.
- RulesManager envía resultados a ScoreManager.

---

## Módulo Bets

El módulo Bets gestionará envites, reenvidos y órdagos.

Clases:

- BetManager
- BetState
- BetAction
- OrdagoState

Relaciones:

- RulesManager consulta BetManager.
- BetManager guarda BetState.
- ScoreManager usa el resultado del envite para sumar puntos.
- UIManager muestra el estado del envite al jugador.

---

## Módulo Score

El módulo Score gestionará la puntuación.

Clases:

- ScoreManager
- TeamScore
- ScoreResult

Relaciones:

- ScoreManager recibe resultados desde RulesManager.
- ScoreManager actualiza TeamScore.
- GameFlowController comprueba si una pareja ha ganado.
- UIManager muestra la puntuación actual.

---

## Módulo Bots

El módulo Bots gestionará los jugadores controlados por IA.

Clases:

- BotManager
- BotPlayer
- BotDecisionSystem
- BotAction
- BotDifficulty
- BotSubstitutionController

Relaciones:

- BotManager lee GameState.
- BotDecisionSystem decide una acción.
- BotAction se transforma en PlayerAction.
- RulesManager valida la acción del bot.
- ReconnectManager puede activar o desactivar un bot de sustitución.

---

## Módulo Network

El módulo Network gestionará la parte online.

Clases:

- NetworkGameManager
- RoomManager
- PlayerNetworkHandler
- ReconnectManager
- NetworkActionData

Relaciones:

- RoomManager crea y gestiona salas.
- NetworkGameManager recibe acciones online.
- NetworkGameManager envía acciones al RulesManager.
- ReconnectManager gestiona desconexiones.
- UIManager muestra cambios de conexión.

---

## Módulo UI

El módulo UI gestionará la interfaz del jugador.

Clases:

- UIManager
- CardUI
- ActionPanelUI
- ScoreUI
- PhaseIndicatorUI
- MessagePanelUI
- HelpPanelUI

Relaciones:

- UIManager lee GameState.
- CardUI representa cartas visualmente.
- ActionPanelUI muestra botones contextuales.
- ScoreUI muestra la puntuación.
- UIManager envía acciones del jugador al sistema correspondiente.

---

## Conclusión

El UML inicial de Mus TINKO plantea una arquitectura modular y separada por responsabilidades.

La estructura permitirá desarrollar el proyecto de forma ordenada, separando cartas, reglas, turnos, envites, puntuación, bots, networking e interfaz. Esta organización facilitará el mantenimiento, el testing y la ampliación del prototipo durante el desarrollo.