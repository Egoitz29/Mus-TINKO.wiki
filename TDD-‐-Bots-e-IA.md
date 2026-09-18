# TDD - Bots e IA

## Introducción

El sistema de bots e IA permitirá que Mus TINKO pueda incluir jugadores controlados por el sistema. Estos bots podrán utilizarse para completar una partida si faltan jugadores o para sustituir temporalmente a un jugador que haya perdido la conexión.

El objetivo no es crear una inteligencia artificial avanzada, sino una IA básica pero funcional, capaz de tomar decisiones coherentes según la fase de la partida.

---

## Objetivo del sistema

El sistema de bots deberá permitir que una partida pueda continuar aunque no haya cuatro jugadores humanos disponibles.

Los bots deberán poder:

- Participar en una partida.
- Leer el estado actual del juego.
- Analizar sus cartas.
- Decidir acciones según la fase.
- Enviar acciones al motor de reglas.
- Sustituir temporalmente a jugadores desconectados.
- Devolver el control al jugador real si se reconecta.

---

## Tipos de bot

Se plantean dos tipos principales de bot:

## 1. Bot de relleno

Este bot se utilizará cuando no haya suficientes jugadores humanos para completar una sala.

Funciones:

- Ocupar un hueco vacío en el lobby.
- Participar en la partida como un jugador normal.
- Tomar decisiones básicas.
- Mantener activa la partida.

## 2. Bot de sustitución

Este bot se activará cuando un jugador pierda conexión durante una partida.

Funciones:

- Tomar el control temporal del jugador desconectado.
- Jugar de forma conservadora.
- Mantener la partida activa.
- Devolver el control si el jugador vuelve a conectarse.

---

## Información que necesita el bot

Antes de tomar una decisión, el bot deberá consultar varios datos de la partida.

Datos necesarios:

- Fase actual.
- Turno actual.
- Cartas propias.
- Puntuación de las parejas.
- Lance actual.
- Envite pendiente.
- Acción anterior del rival.
- Estado de la mano.
- Si está actuando como bot normal o bot de sustitución.

El bot no deberá utilizar información que no tendría un jugador real, como las cartas ocultas de otros jugadores.

---

## Decisiones en fase de Mus

Durante la fase de Mus, el bot deberá decidir si quiere Mus o si corta.

Criterios básicos:

- Si la mano es débil, tenderá a pedir Mus.
- Si la mano es fuerte, tenderá a cortar.
- Si tiene Pares fuertes o buen Juego, tendrá más probabilidad de cortar.
- Si actúa como bot de sustitución, jugará de forma más conservadora.

Acciones posibles:

- Mus.
- No hay Mus.

---

## Decisiones en fase de descarte

Durante la fase de descarte, el bot deberá decidir qué cartas quiere cambiar.

Criterios básicos:

- Mantener cartas útiles para Grande.
- Mantener cartas útiles para Chica si la mano es baja.
- Mantener parejas si tiene Pares.
- Buscar Juego si está cerca de una buena puntuación.
- Descartar cartas que no aporten a ninguna jugada clara.

Acciones posibles:

- Descartar una carta.
- Descartar varias cartas.
- No descartar si la mano es buena.

---

## Decisiones en lances

Durante los lances, el bot deberá tomar decisiones según sus cartas y el estado de la apuesta.

Lances principales:

- Grande.
- Chica.
- Pares.
- Juego.
- Punto.

Acciones posibles:

- Pasar.
- Envidar.
- Querer.
- No querer.
- Reenvidar.
- Lanzar órdago en casos muy concretos.

---

## Comportamiento conservador

El comportamiento inicial del bot será conservador para evitar decisiones demasiado agresivas o poco realistas.

Reglas generales:

- No lanzar órdagos salvo que tenga una jugada muy fuerte.
- No aceptar envites grandes con manos débiles.
- Pasar si la jugada no tiene valor claro.
- Envidar solo si tiene una ventaja razonable.
- Priorizar mantener la partida funcionando correctamente.

---

## Bot de sustitución

El bot de sustitución tendrá un comportamiento todavía más prudente.

Su objetivo principal no será ganar, sino evitar que la partida se bloquee.

Características:

- Tomará decisiones simples.
- Evitará apuestas arriesgadas.
- No lanzará órdagos salvo casos muy evidentes.
- Permitirá que el jugador real recupere el control si vuelve.
- Mantendrá el estado del jugador desconectado.

---

## Flujo de decisión del bot

El proceso de decisión del bot será el siguiente:

1. El sistema detecta que debe actuar un bot.
2. El bot lee el estado actual de la partida.
3. El bot analiza sus cartas.
4. El bot comprueba la fase actual.
5. El bot selecciona una acción posible.
6. La acción se envía al motor de reglas.
7. El motor valida la acción.
8. Si la acción es válida, se aplica.
9. Si la acción no es válida, se solicita otra acción o se usa una acción segura.

---

## Relación con el motor de reglas

Los bots no podrán modificar directamente el estado de la partida.

Todas sus acciones deberán pasar por el motor de reglas, igual que las acciones de un jugador real.

Esto permitirá:

- Evitar acciones ilegales.
- Reutilizar el mismo sistema de validación.
- Probar bots con tests automatizados.
- Mantener una arquitectura limpia.
- Evitar que la IA rompa el flujo de partida.

---

## Relación con el sistema online

En partidas online, el bot podrá actuar dentro de una sala como si fuera un jugador más.

El sistema online deberá poder:

- Añadir un bot a una sala.
- Asignarle una posición.
- Asignarle una pareja.
- Enviar sus acciones a la autoridad de partida.
- Sustituir a un jugador desconectado.
- Devolver el control al jugador si se reconecta.

---

## Clases previstas

Clases principales:

- BotManager
- BotPlayer
- BotDecisionSystem
- BotAction
- BotDifficulty
- BotSubstitutionController

---

## Posibles niveles de bot

Para el prototipo inicial, se plantea un bot básico.

En futuras versiones podrían añadirse niveles:

## Bot básico

- Decisiones simples.
- Comportamiento conservador.
- Útil para pruebas y sustitución.

## Bot intermedio

- Evalúa mejor cada lance.
- Tiene en cuenta la puntuación.
- Apuesta de forma más razonada.

## Bot avanzado

- Analiza patrones de partida.
- Ajusta su comportamiento.
- Simula decisiones más cercanas a un jugador real.

Para el alcance inicial, solo se implementará el bot básico.

---

## Riesgos técnicos

El sistema de bots puede presentar varios riesgos:

- Que el bot tome decisiones incoherentes.
- Que intente realizar acciones inválidas.
- Que use información que no debería conocer.
- Que bloquee la partida si no sabe qué hacer.
- Que complique demasiado el alcance del proyecto.

---

## Soluciones previstas

Para reducir estos riesgos:

- El bot solo podrá elegir entre acciones válidas.
- Todas sus acciones pasarán por el motor de reglas.
- Se limitará el alcance inicial a un bot básico.
- Se crearán tests para comprobar decisiones simples.
- Se evitará que el bot acceda a cartas ocultas de otros jugadores.
- El bot de sustitución tendrá comportamiento conservador.

---

## Testing de bots

Se plantearán pruebas para comprobar que los bots funcionan correctamente.

Tests previstos:

- Bot decide Mus o No hay Mus.
- Bot selecciona cartas para descartar.
- Bot pasa en un lance débil.
- Bot acepta un envite con buena jugada.
- Bot rechaza un envite con mala jugada.
- Bot no realiza acciones fuera de fase.
- Bot de sustitución entra tras desconexión.
- Jugador recupera el control tras reconectarse.

---

## Conclusión

El sistema de bots e IA aportará robustez y complejidad técnica al proyecto. Su objetivo principal será permitir que las partidas puedan continuar aunque falten jugadores o se produzcan desconexiones.

La IA se mantendrá dentro de un alcance controlado, priorizando decisiones simples, validación mediante el motor de reglas y comportamiento conservador.