# TDD - Guías de Estilo

## Introducción

Esta sección define las guías de estilo que se seguirán durante el desarrollo de Mus TINKO.

El objetivo es mantener un código claro, ordenado y coherente durante todo el proyecto. Estas normas ayudarán a que los sistemas sean más fáciles de leer, modificar, probar y mantener.

---

## Lenguaje de programación

El proyecto se desarrollará principalmente en C# dentro de Unity.

C# se utilizará para implementar:

- Lógica de juego.
- Motor de reglas.
- Sistema de cartas.
- Turnos.
- Envites.
- Puntuación.
- Bots.
- Networking.
- Interfaz.
- Testing.

---

## Nomenclatura general

Se utilizarán nombres claros, descriptivos y relacionados con la función de cada elemento.

Se evitarán nombres genéricos como:

- Script1
- Manager2
- NewBehaviourScript
- prueba
- cosa
- temp

Los nombres deberán indicar claramente qué representa cada clase, método o variable.

---

## Nombres de clases

Las clases usarán PascalCase.

Ejemplos:

- GameFlowController
- RulesManager
- ActionValidator
- DeckManager
- TurnManager
- BetManager
- ScoreManager
- BotDecisionSystem
- NetworkGameManager
- ReconnectManager

Las clases deberán tener una responsabilidad clara.

---

## Nombres de métodos

Los métodos usarán PascalCase y deberán describir una acción.

Ejemplos:

- CreateDeck
- ShuffleDeck
- DealCards
- ValidateAction
- ResolveGrande
- ResolveChica
- ResolvePares
- ResolveJuego
- ApplyScore
- StartReconnectionTimer

Los métodos deberán ser lo más concretos posible. Se evitarán métodos demasiado largos o con demasiadas responsabilidades.

---

## Nombres de variables

Las variables deberán tener nombres descriptivos.

Ejemplos:

- currentPhase
- activePlayerId
- currentTurn
- teamScore
- selectedCards
- pendingBet
- roomCode
- isPlayerConnected
- reconnectTimer

Las variables privadas podrán usar camelCase o guion bajo inicial, manteniendo el mismo criterio durante todo el proyecto.

Ejemplos:

- currentPhase
- activePlayerId
- _currentPhase
- _activePlayerId

Se escogerá un estilo y se mantendrá de forma consistente.

---

## Variables públicas y privadas

Se priorizará el uso de variables privadas siempre que sea posible.

Las variables públicas solo se usarán cuando sea necesario acceder a ellas desde otros sistemas o desde el Inspector de Unity.

Criterio general:

- private para datos internos.
- public solo cuando sea necesario.
- SerializeField para editar desde el Inspector sin hacer la variable pública.

Ejemplo:

    [SerializeField] private int maxScore = 40;

---

## Organización de clases

Cada clase deberá tener una responsabilidad principal.

Ejemplos:

- Deck gestiona la baraja.
- Hand gestiona las cartas de un jugador.
- ScoreManager gestiona la puntuación.
- ActionValidator valida acciones.
- BotDecisionSystem decide acciones de bots.
- UIManager coordina la interfaz.

Se evitará crear clases demasiado grandes que mezclen reglas, interfaz, networking y puntuación.

---

## Comentarios

Se utilizarán comentarios cuando ayuden a entender una parte compleja del código.

Se comentarán especialmente:

- Resolución de lances.
- Cálculo de puntuación.
- Envites.
- Órdagos.
- Reglas especiales.
- Reconexión.
- Decisiones de bots.
- Validaciones importantes.

No se añadirán comentarios innecesarios en código simple o evidente.

---

## Condiciones

Las condiciones deberán escribirse de forma clara y fácil de leer.

Se evitarán condiciones demasiado largas en una sola línea.

Si una condición es compleja, se dividirá en variables auxiliares.

Ejemplo:

    bool isPlayerTurn = activePlayerId == playerId;
    bool isValidPhase = currentPhase == GamePhase.Grande;

    if (isPlayerTurn && isValidPhase)
    {
        // Acción válida
    }

---

## Bucles

Los bucles se utilizarán de forma sencilla y legible.

Se usarán principalmente para:

- Recorrer cartas.
- Recorrer jugadores.
- Recorrer equipos.
- Comprobar acciones.
- Evaluar manos.

Se evitarán bucles innecesariamente complejos.

---

## Separación de sistemas

La lógica del juego deberá estar separada de la interfaz.

Ejemplo:

- La UI no decidirá quién gana Grande.
- La UI no calculará puntuación.
- La UI solo mostrará información y enviará acciones.
- El motor de reglas decidirá si una acción es válida.
- El sistema de puntuación sumará los tantos.

Esta separación permitirá probar la lógica sin depender de la interfaz.

---

## Uso de enums

Se utilizarán enums para representar estados y tipos cerrados.

Enums previstos:

- GamePhase
- PlayerActionType
- CardSuit
- CardValue
- BetActionType
- BotDifficulty
- ConnectionState

Esto ayudará a evitar errores por usar textos sueltos o valores poco claros.

---

## Ejemplo de GamePhase

Ejemplo:

    public enum GamePhase
    {
        Lobby,
        DealCards,
        MusDecision,
        Discard,
        Grande,
        Chica,
        Pares,
        Juego,
        Punto,
        Scoring,
        MatchEnd
    }

---

## Prefabs y escenas

Los nombres de prefabs y escenas deberán ser claros.

Ejemplos de escenas:

- MainMenu
- Lobby
- GameScene
- Test_Cards
- Test_Rules
- Test_Bots
- Test_Network

Ejemplos de prefabs:

- CardPrefab
- PlayerSlotPrefab
- ScorePanelPrefab
- ActionButtonPrefab
- LobbyPlayerPrefab

---

## Logs de depuración

Se podrán usar logs durante el desarrollo para comprobar el funcionamiento del proyecto.

Ejemplos:

- Cambio de fase.
- Acción recibida.
- Acción rechazada.
- Puntuación actualizada.
- Bot activado.
- Jugador desconectado.
- Jugador reconectado.

En versiones más estables se reducirá el exceso de logs para mantener la consola limpia.

---

## Conclusión

Las guías de estilo de Mus TINKO buscan mantener un código limpio, legible y coherente.

Estas normas ayudarán a reducir errores, facilitar el testing y mantener una arquitectura clara durante todo el desarrollo del proyecto.