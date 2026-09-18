# TDD - Reconexión

## Introducción

El sistema de reconexión permitirá que un jugador pueda volver a una partida después de perder la conexión. Al tratarse de un juego online por turnos, es importante que una desconexión temporal no obligue a cancelar toda la partida.

Este sistema estará conectado con el networking, el estado de partida, el sistema de bots y el motor de reglas.

---

## Objetivo del sistema

El objetivo principal es mantener la continuidad de la partida aunque un jugador pierda conexión.

El sistema deberá permitir:

- Detectar una desconexión.
- Guardar el estado del jugador.
- Avisar al resto de jugadores.
- Esperar durante un tiempo determinado.
- Permitir que el jugador vuelva a la partida.
- Activar un bot temporal si el jugador no vuelve.
- Devolver el control al jugador si se reconecta más tarde.

---

## Datos que se deben conservar

Para que la reconexión sea posible, el sistema deberá conservar la información necesaria del jugador y de la partida.

Datos del jugador:

- Identificador del jugador.
- Nombre o alias.
- Sala a la que pertenece.
- Pareja asignada.
- Posición en la mesa.
- Estado de conexión.

Datos de partida:

- Fase actual.
- Turno actual.
- Cartas del jugador.
- Puntuación de las parejas.
- Envites pendientes.
- Lance actual.
- Estado de la mano.
- Estado general de la partida.

---

## Flujo de desconexión

Cuando un jugador pierda conexión, el flujo será:

1. El sistema detecta la desconexión.
2. El jugador pasa a estado desconectado.
3. Se muestra un aviso al resto de jugadores.
4. Se inicia un temporizador de espera.
5. El sistema bloquea temporalmente el turno si era su turno.
6. Si el jugador vuelve dentro del tiempo límite, recupera su estado.
7. Si no vuelve, se activa un bot de sustitución.

---

## Flujo de reconexión

Cuando el jugador vuelve a conectarse, el sistema deberá:

1. Identificar al jugador.
2. Comprobar si pertenecía a una partida activa.
3. Recuperar su sala.
4. Restaurar sus cartas y datos.
5. Restaurar su pareja y posición.
6. Actualizar su estado a conectado.
7. Devolverle el control si estaba sustituido por un bot.
8. Sincronizar la interfaz con el estado actual de la partida.

---

## Bot de sustitución

Si el jugador no vuelve dentro del tiempo establecido, el sistema podrá activar un bot temporal.

El bot deberá:

- Ocupar el lugar del jugador desconectado.
- Usar las cartas del jugador sustituido.
- Actuar de forma conservadora.
- Enviar sus acciones al motor de reglas.
- Mantener la partida activa.
- Ceder el control si el jugador real vuelve.

---

## Relación con el sistema online

El sistema de reconexión dependerá del networking para detectar cambios en la conexión de los jugadores.

El sistema online deberá informar cuando:

- Un jugador se desconecta.
- Un jugador intenta reconectarse.
- Un jugador vuelve correctamente.
- Un jugador no vuelve dentro del tiempo límite.
- Un bot toma su lugar.
- El jugador recupera el control.

---

## Relación con el motor de reglas

El motor de reglas seguirá validando todas las acciones, incluso si las realiza un bot de sustitución.

Esto evita que el sistema de reconexión pueda romper la lógica de la partida.

Ejemplos:

- Si el bot actúa, su acción debe ser válida.
- Si el jugador vuelve, solo podrá actuar si es su turno.
- Si la fase ha cambiado, la interfaz deberá actualizarse antes de permitir acciones.
- Si la partida ya ha terminado, el jugador no podrá volver a actuar.

---

## Interfaz durante la desconexión

La interfaz deberá informar claramente al resto de jugadores.

Mensajes posibles:

- Jugador desconectado.
- Esperando reconexión.
- Bot activado temporalmente.
- El jugador ha vuelto a la partida.
- El jugador ha recuperado el control.

También se podrá mostrar un temporizador indicando cuánto tiempo queda antes de activar el bot.

---

## Riesgos técnicos

Este sistema presenta varios riesgos:

- El jugador vuelve con un estado incorrecto.
- El bot y el jugador intentan actuar a la vez.
- La partida avanza mientras el jugador está recuperando datos.
- Se pierden cartas o información privada.
- El sistema no identifica correctamente al jugador.
- La reconexión complica demasiado el alcance del proyecto.

---

## Soluciones previstas

Para reducir estos riesgos:

- Guardar el estado de partida de forma centralizada.
- Usar un identificador único por jugador.
- Bloquear el control del bot cuando el jugador vuelva.
- Sincronizar el estado antes de mostrar botones activos.
- Validar todas las acciones mediante el motor de reglas.
- Limitar el sistema a una reconexión básica en el prototipo inicial.

---

## Alcance inicial

Para el prototipo inicial, el sistema de reconexión será básico.

Incluirá:

- Detección de desconexión.
- Aviso al resto de jugadores.
- Temporizador de espera.
- Activación de bot temporal.
- Recuperación del control si el jugador vuelve.

No incluirá inicialmente:

- Reconexión desde otra cuenta.
- Historial avanzado de sesión.
- Guardado permanente en servidor externo.
- Recuperación de partidas cerradas.
- Sistema complejo de perfiles.

---

## Testing de reconexión

Se plantearán pruebas para comprobar el funcionamiento del sistema.

Tests previstos:

- Desconectar jugador durante lobby.
- Desconectar jugador durante su turno.
- Desconectar jugador durante un lance.
- Reconectar jugador antes del tiempo límite.
- Activar bot si no vuelve.
- Devolver control al jugador reconectado.
- Evitar que bot y jugador actúen a la vez.
- Mantener puntuación y cartas tras reconexión.

---

## Conclusión

El sistema de reconexión añadirá robustez al modo online de Mus TINKO. Su objetivo será evitar que una partida se cancele por una desconexión temporal.

Aunque el sistema se mantendrá dentro de un alcance controlado, aportará complejidad técnica suficiente al proyecto al combinar networking, estado de partida, bots, interfaz y validación de reglas.