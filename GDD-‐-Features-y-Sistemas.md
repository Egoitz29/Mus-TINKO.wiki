# GDD - Features y Sistemas

## Introducción

Esta sección recoge las principales features y sistemas que formarán parte de Mus TINKO. Cada sistema se plantea con una descripción general, su objetivo dentro del proyecto y las reglas o condiciones principales que deberá cumplir.

El objetivo es definir claramente qué elementos necesita el prototipo para que la experiencia de Mus online sea funcional, comprensible y técnicamente sólida.

---

## 1. Sistema de cartas

### Descripción general

El sistema de cartas será el encargado de crear, barajar, repartir y gestionar las cartas durante la partida.

Mus TINKO utilizará una baraja española de 40 cartas, eliminando ochos y nueves. La versión inicial del proyecto utilizará la modalidad de 8 reyes y 8 ases, donde los treses cuentan como reyes y los doses cuentan como ases.

### Objetivo

Garantizar que el reparto de cartas sea correcto, que no existan cartas duplicadas y que cada jugador solo pueda ver sus propias cartas.

### Reglas principales

- La baraja tendrá 40 cartas.
- Cada jugador recibirá 4 cartas.
- Las cartas rivales permanecerán ocultas.
- Durante el descarte, las cartas descartadas serán sustituidas por nuevas cartas.
- El sistema deberá impedir cartas repetidas dentro de una misma mano.

---

## 2. Sistema de salas privadas

### Descripción general

El sistema de salas permitirá que los jugadores creen partidas privadas y se unan mediante un código.

Este sistema será la entrada principal al modo multijugador online.

### Objetivo

Permitir que cuatro jugadores puedan reunirse en una misma partida de forma sencilla.

### Reglas principales

- Un jugador podrá crear una sala.
- La sala generará un código.
- Otros jugadores podrán introducir ese código para unirse.
- La partida solo comenzará cuando haya cuatro jugadores o cuando se permita completar huecos con bots.
- No se podrá unir un jugador nuevo si la partida ya ha comenzado, salvo en caso de reconexión.

---

## 3. Sistema de lobby

### Descripción general

El lobby será la pantalla previa al inicio de la partida. Mostrará los jugadores conectados y permitirá comprobar si la sala está lista para comenzar.

### Objetivo

Organizar a los jugadores antes de empezar la partida y evitar que la partida comience en un estado incompleto.

### Reglas principales

- Se mostrará el número de jugadores conectados.
- Se mostrará el código de sala.
- Se indicará si la partida está lista para comenzar.
- El anfitrión podrá iniciar la partida cuando se cumplan las condiciones necesarias.
- En futuras versiones se podrá permitir selección manual de parejas.

---

## 4. Sistema de parejas

### Descripción general

El Mus se juega en parejas de dos jugadores. Este sistema se encargará de asignar a los cuatro jugadores en dos equipos.

### Objetivo

Organizar correctamente la partida en dos parejas y mantener la puntuación de cada equipo.

### Reglas principales

- La partida tendrá dos parejas.
- Cada pareja tendrá dos jugadores.
- La puntuación se asignará al equipo, no al jugador individual.
- Las acciones de un jugador podrán beneficiar o perjudicar a su pareja.
- El sistema deberá saber qué jugadores pertenecen a cada equipo.

---

## 5. Motor de reglas

### Descripción general

El motor de reglas será uno de los sistemas principales del proyecto. Se encargará de validar acciones, controlar turnos, resolver lances y calcular puntuaciones.

Este sistema estará separado de la interfaz para que las reglas no dependan directamente de los botones del juego.

### Objetivo

Aplicar correctamente las reglas del Mus y evitar acciones inválidas.

### Reglas principales

El motor de reglas deberá comprobar:

- Si un jugador puede actuar.
- Si una acción pertenece a la fase actual.
- Si existe un envite pendiente.
- Si el jugador puede aceptar o rechazar una apuesta.
- Qué pareja gana cada lance.
- Cuántos puntos se deben sumar.
- Si la partida debe continuar o finalizar.

---

## 6. Sistema de turnos

### Descripción general

El sistema de turnos controlará qué jugador puede actuar en cada momento.

### Objetivo

Evitar que varios jugadores actúen a la vez o que un jugador realice una acción fuera de su turno.

### Reglas principales

- Solo el jugador activo podrá tomar decisiones.
- El turno avanzará según la fase de la partida.
- El sistema deberá actualizar el turno después de cada acción válida.
- Si un jugador se desconecta durante su turno, se activará el sistema de espera, reconexión o bot.

---

## 7. Fase de Mus

### Descripción general

La fase de Mus permite a los jugadores decidir si quieren descartar cartas o cortar el Mus para pasar directamente a los lances.

### Objetivo

Representar correctamente una de las fases más importantes del Mus tradicional.

### Reglas principales

- Cada jugador podrá decidir Mus o No hay Mus.
- Si todos los jugadores quieren Mus, se pasa al descarte.
- Si un jugador corta el Mus, se pasa directamente a los lances.
- El sistema deberá mostrar claramente quién ha hablado y quién falta por decidir.

---

## 8. Sistema de descarte

### Descripción general

El sistema de descarte permitirá que los jugadores seleccionen cartas para cambiarlas por nuevas cartas de la baraja.

### Objetivo

Permitir que el jugador modifique su mano durante la fase de Mus.

### Reglas principales

- El jugador podrá seleccionar una o varias cartas.
- El jugador podrá confirmar el descarte.
- Las cartas descartadas se retirarán de la mano.
- El sistema repartirá nuevas cartas hasta volver a tener 4.
- No se podrá descartar fuera de la fase correspondiente.

---

## 9. Sistema de lances

### Descripción general

Los lances son las fases donde se comparan las jugadas de los jugadores.

El orden inicial será:

1. Grande.
2. Chica.
3. Pares.
4. Juego o Punto.

### Objetivo

Resolver correctamente cada lance y determinar qué pareja gana cada uno.

### Reglas principales

- Grande compara las cartas más altas.
- Chica compara las cartas más bajas.
- Pares comprueba si los jugadores tienen parejas, medias o duples.
- Juego comprueba si los jugadores llegan a la puntuación necesaria.
- Si no hay Juego, se resolverá Punto.
- El sistema deberá aplicar los desempates según el orden de mano.

---

## 10. Sistema de envites

### Descripción general

El sistema de envites gestionará las apuestas realizadas durante los lances.

### Objetivo

Permitir acciones propias del Mus como pasar, envidar, reenvidar, querer o no querer.

### Reglas principales

- Un jugador podrá pasar si no quiere apostar.
- Un jugador podrá envidar durante un lance.
- El equipo rival podrá querer, no querer o reenvidar.
- Si se acepta el envite, los puntos se resolverán al final de la mano.
- Si se rechaza, se sumarán los puntos correspondientes inmediatamente.
- No se podrá aceptar un envite inexistente.

---

## 11. Sistema de órdago

### Descripción general

El órdago será una apuesta total que puede decidir la partida dentro de un lance.

### Objetivo

Implementar una de las mecánicas más importantes y arriesgadas del Mus.

### Reglas principales

- Un jugador podrá lanzar órdago durante un lance.
- El equipo rival podrá aceptar o rechazar.
- Si se rechaza, se aplicará la puntuación correspondiente.
- Si se acepta, el lance decidirá el resultado de la partida.
- El sistema deberá terminar la partida si el órdago aceptado se resuelve.

---

## 12. Sistema de puntuación

### Descripción general

El sistema de puntuación calculará los tantos obtenidos por cada pareja y determinará cuándo termina la partida.

### Objetivo

Automatizar el recuento para evitar errores manuales.

### Reglas principales

- La puntuación pertenecerá a la pareja.
- Los puntos se sumarán tras resolver los lances.
- La partida terminará cuando una pareja alcance la puntuación objetivo.
- La puntuación inicial del prototipo será de 40 tantos.
- El sistema deberá mostrar claramente la puntuación actual.

---

## 13. Sistema de bots

### Descripción general

Los bots serán jugadores controlados por el sistema. Podrán utilizarse para completar partidas o sustituir temporalmente a jugadores desconectados.

### Objetivo

Aumentar la robustez del prototipo y permitir que una partida no se rompa por falta de jugadores.

### Reglas principales

- El bot podrá decidir Mus o No hay Mus.
- El bot podrá seleccionar cartas para descartar.
- El bot podrá pasar, envidar, querer o no querer.
- El bot actuará según la fase actual.
- El bot deberá enviar sus acciones al motor de reglas para que sean validadas.
- Si el jugador desconectado vuelve, podrá recuperar el control.

---

## 14. Sistema de reconexión

### Descripción general

El sistema de reconexión permitirá que un jugador vuelva a la partida después de perder conexión.

### Objetivo

Evitar que una partida online se cancele automáticamente por una desconexión temporal.

### Reglas principales

- Si un jugador se desconecta, se guardará su estado.
- El sistema esperará durante un tiempo determinado.
- Si el jugador vuelve, recuperará su mano, equipo, turno y estado.
- Si no vuelve, un bot podrá jugar temporalmente.
- Si vuelve más tarde, podrá recuperar el control del bot.

---

## 15. Interfaz de partida

### Descripción general

La interfaz de partida mostrará la información necesaria para jugar: cartas, fase actual, turno, puntuación y acciones disponibles.

### Objetivo

Hacer que la experiencia sea clara en pantalla móvil.

### Reglas principales

- El jugador verá sus cartas.
- El jugador verá la puntuación de ambas parejas.
- El jugador verá la fase actual.
- El jugador verá cuándo es su turno.
- Solo aparecerán botones válidos para la fase actual.
- Las acciones bloqueadas no deberán mostrarse o deberán aparecer desactivadas.

---

## 16. Sistema de ayuda básica

### Descripción general

El sistema de ayuda mostrará información breve sobre las reglas principales del Mus.

### Objetivo

Facilitar que el jugador entienda la fase actual y las acciones disponibles.

### Reglas principales

- Se podrán mostrar explicaciones breves de cada lance.
- Se podrá explicar qué significa Mus, envite u órdago.
- Se podrá mostrar ayuda contextual según la fase.
- La ayuda no deberá interrumpir la partida.

---

## 17. Sistema de testing

### Descripción general

El sistema de testing permitirá comprobar que las reglas principales funcionan correctamente.

### Objetivo

Reducir errores en un juego con muchas reglas, condiciones y casos especiales.

### Reglas principales

Se plantearán pruebas para:

- Creación de baraja.
- Reparto.
- Descarte.
- Grande.
- Chica.
- Pares.
- Juego.
- Punto.
- Envites.
- Órdagos.
- Puntuación.
- Acciones inválidas.
- Bots.
- Reconexión.

---

## Conclusión

Los sistemas definidos en esta sección representan el núcleo funcional de Mus TINKO. El proyecto no se basa únicamente en digitalizar un juego de cartas, sino en construir una arquitectura capaz de gestionar reglas, turnos, online, bots, reconexión y validación automática.

Estos sistemas permiten justificar la complejidad del proyecto y ofrecen una base sólida para desarrollar el TDD.