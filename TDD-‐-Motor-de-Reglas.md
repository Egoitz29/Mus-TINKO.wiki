# TDD - Motor de Reglas

## Introducción

El motor de reglas será uno de los sistemas principales de Mus TINKO. Su función será controlar la lógica interna del Mus, validar las acciones de los jugadores, resolver los lances y calcular la puntuación correspondiente.

Este sistema deberá estar separado de la interfaz y del sistema online. La interfaz enviará acciones del jugador, pero será el motor de reglas quien decida si esas acciones son válidas o no.

---

## Objetivo del sistema

El objetivo principal del motor de reglas es garantizar que la partida se desarrolle de forma correcta y coherente.

El sistema deberá encargarse de:

- Validar acciones.
- Controlar fases.
- Controlar turnos.
- Resolver lances.
- Resolver envites.
- Resolver órdagos.
- Calcular puntuaciones.
- Detectar el final de mano.
- Detectar el final de partida.

---

## Separación respecto a la interfaz

El motor de reglas no dependerá directamente de botones, paneles o elementos visuales.

Por ejemplo, el botón "Envidar" no aplicará directamente el envite. El botón enviará una acción al sistema, y el motor de reglas comprobará si esa acción es válida.

Flujo previsto:

1. El jugador pulsa un botón.
2. La interfaz genera una acción.
3. La acción se envía al motor de reglas.
4. El motor comprueba si la acción es válida.
5. Si es válida, se aplica.
6. Si no es válida, se rechaza y se informa al jugador.

Esto permitirá mantener la lógica del juego más limpia, testeable y reutilizable.

---

## Validación de acciones

El motor de reglas deberá comprobar que cada acción se realiza en el momento correcto.

Ejemplos de acciones que se deberán validar:

- Mus.
- No hay Mus.
- Descartar.
- Pasar.
- Envidar.
- Reenvidar.
- Quiero.
- No quiero.
- Órdago.

Ejemplos de acciones inválidas:

- Envidar fuera de un lance.
- Querer si no hay un envite pendiente.
- Descartar fuera de la fase de descarte.
- Actuar cuando no es el turno del jugador.
- Lanzar órdago cuando el lance ya está cerrado.
- Intentar actuar después del final de partida.

---

## Fases controladas por el motor

El motor de reglas deberá conocer la fase actual de la partida para decidir qué acciones son posibles.

Fases previstas:

- Reparto de cartas.
- Fase de Mus.
- Descarte.
- Grande.
- Chica.
- Pares.
- Juego.
- Punto.
- Recuento.
- Final de mano.
- Final de partida.

Cada fase tendrá sus propias acciones válidas.

---

## Reglas de Mus

Durante la fase de Mus, el sistema deberá controlar si los jugadores quieren continuar con Mus o si alguien lo corta.

Reglas principales:

- Cada jugador podrá decir Mus o No hay Mus.
- Si todos dicen Mus, se pasa a la fase de descarte.
- Si un jugador dice No hay Mus, se pasa directamente a los lances.
- El sistema deberá guardar qué jugadores han respondido.
- El sistema deberá avanzar la fase automáticamente cuando se cumpla una condición.

---

## Reglas de descarte

Durante el descarte, el motor deberá validar qué cartas quiere cambiar cada jugador.

Reglas principales:

- Solo se podrá descartar durante la fase de descarte.
- Un jugador podrá descartar una o varias cartas.
- Tras descartar, el jugador deberá volver a tener 4 cartas.
- No se podrán generar cartas duplicadas.
- El sistema deberá esperar a que todos los jugadores completen el descarte.

---

## Resolución de lances

El motor deberá resolver los lances principales del Mus.

Lances previstos:

1. Grande.
2. Chica.
3. Pares.
4. Juego o Punto.

Cada lance tendrá una lógica de comparación propia.

---

## Grande

Grande comparará las cartas más altas de cada jugador.

Objetivo:

- Determinar qué jugador tiene la mejor jugada a Grande.
- Asignar el lance a la pareja correspondiente.

El sistema deberá tener en cuenta el orden de valor de las cartas y aplicar desempates según el orden de mano.

---

## Chica

Chica comparará las cartas más bajas de cada jugador.

Objetivo:

- Determinar qué jugador tiene la mejor jugada a Chica.
- Asignar el lance a la pareja correspondiente.

El sistema deberá aplicar una lógica distinta a Grande, ya que en este caso interesa tener cartas bajas.

---

## Pares

Pares comprobará si los jugadores tienen combinaciones de cartas repetidas.

Tipos de jugada previstos:

- Par.
- Medias.
- Duples.

Objetivo:

- Detectar qué jugadores tienen Pares.
- Comparar la fuerza de las combinaciones.
- Determinar la pareja ganadora del lance.

---

## Juego y Punto

El sistema deberá comprobar si los jugadores tienen Juego.

Si hay Juego, se resolverá el lance de Juego.

Si ningún jugador tiene Juego, se resolverá el lance de Punto.

Objetivo:

- Calcular el valor de la mano.
- Determinar si existe Juego.
- Resolver Juego o Punto según corresponda.
- Asignar los puntos correspondientes a la pareja ganadora.

---

## Sistema de envites

El motor de reglas deberá controlar los envites durante los lances.

Acciones posibles:

- Pasar.
- Envidar.
- Reenvidar.
- Querer.
- No querer.
- Órdago.

El sistema deberá guardar:

- Lance actual.
- Equipo que ha lanzado el envite.
- Equipo que debe responder.
- Cantidad apostada.
- Estado del envite.
- Si el envite está aceptado o rechazado.

---

## Sistema de órdago

El órdago será una apuesta total que puede decidir la partida.

Reglas principales:

- Solo podrá lanzarse durante un lance válido.
- El equipo contrario podrá aceptarlo o rechazarlo.
- Si se rechaza, se aplicará la puntuación correspondiente.
- Si se acepta, el resultado del lance decidirá la partida.
- El sistema deberá terminar la partida si el órdago aceptado se resuelve.

---

## Puntuación

El motor de reglas deberá enviar los resultados al sistema de puntuación.

La puntuación se calculará por parejas, no por jugadores individuales.

El sistema deberá controlar:

- Puntos ganados por lance.
- Puntos de envites aceptados.
- Puntos de envites rechazados.
- Resultado de órdagos.
- Puntuación total de cada pareja.
- Condición de victoria.

La puntuación objetivo inicial será de 40 tantos.

---

## Relación con otros sistemas

El motor de reglas se comunicará con otros módulos del proyecto.

Sistemas relacionados:

- GameFlowController: para cambiar de fase.
- TurnManager: para controlar quién actúa.
- BetManager: para gestionar envites.
- ScoreManager: para sumar puntos.
- BotManager: para validar acciones de bots.
- NetworkGameManager: para validar acciones online.
- UIManager: para mostrar resultados al jugador.
- Tests: para comprobar que las reglas funcionan correctamente.

---

## Clases previstas

Clases principales:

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

---

## Testing del motor de reglas

El motor de reglas deberá poder probarse sin necesidad de interfaz.

Pruebas previstas:

- Comprobar que se crea una mano válida.
- Comprobar que no hay cartas duplicadas.
- Comprobar que Mus avanza correctamente.
- Comprobar que No hay Mus corta la fase.
- Comprobar descartes.
- Comprobar Grande.
- Comprobar Chica.
- Comprobar Pares.
- Comprobar Juego.
- Comprobar Punto.
- Comprobar envites.
- Comprobar órdagos.
- Comprobar acciones inválidas.
- Comprobar final de partida.

---

## Conclusión

El motor de reglas será el núcleo lógico de Mus TINKO. Su correcta implementación será fundamental para que el juego funcione de forma fiable.

Separar este sistema de la interfaz y del online permitirá que el proyecto sea más modular, fácil de probar y preparado para futuras ampliaciones.