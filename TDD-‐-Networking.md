# TDD - Networking

## Introducción

El sistema de networking será el encargado de permitir partidas online entre cuatro jugadores. Mus TINKO se plantea como un juego multijugador por salas privadas, donde los jugadores podrán crear una sala, compartir un código e iniciar una partida cuando estén todos los participantes.

El objetivo del networking no será solo conectar jugadores, sino mantener sincronizado el estado de la partida y evitar que cada dispositivo calcule resultados diferentes.

---

## Objetivo del sistema online

El sistema online deberá permitir:

- Crear salas privadas.
- Unirse a una sala mediante código.
- Sincronizar jugadores en el lobby.
- Iniciar una partida cuando se cumplan las condiciones.
- Enviar acciones de jugador.
- Validar acciones antes de aplicarlas.
- Sincronizar fase, turno, puntuación y resultados.
- Gestionar desconexiones.
- Permitir reconexión.
- Activar bots de sustitución si un jugador no vuelve.

---

## Tipo de multijugador

Mus TINKO utilizará un sistema multijugador online por turnos.

Al ser un juego de cartas, no será necesario sincronizar movimiento en tiempo real como en un juego de acción. La información principal a sincronizar serán acciones, turnos, cartas, fases y puntuaciones.

Esto reduce la carga técnica respecto a un juego de acción online, pero exige que el estado de partida sea correcto y consistente.

---

## Salas privadas

El sistema de salas permitirá crear partidas cerradas para jugar con amigos.

Funcionamiento previsto:

1. Un jugador crea una sala.
2. El sistema genera un código.
3. El jugador comparte el código.
4. Otros jugadores introducen el código.
5. Todos entran al lobby.
6. Cuando hay jugadores suficientes, se puede iniciar la partida.

La sala deberá controlar:

- Código de sala.
- Lista de jugadores conectados.
- Estado de preparación.
- Número de jugadores.
- Bots añadidos.
- Estado de la partida.

---

## Lobby online

El lobby será el punto de espera antes de comenzar la partida.

En el lobby se mostrará:

- Código de sala.
- Jugadores conectados.
- Huecos libres.
- Bots añadidos.
- Estado de preparación.
- Botón para comenzar partida.

La partida solo podrá comenzar si hay cuatro participantes, ya sean jugadores reales o bots.

---

## Autoridad lógica de partida

La partida deberá tener una autoridad lógica encargada de controlar el estado real del juego.

Esto significa que las acciones no se aplicarán directamente en cada cliente. Primero deberán enviarse a la autoridad de partida, validarse y después sincronizarse con todos los jugadores.

La autoridad lógica deberá controlar:

- Fase actual.
- Turno actual.
- Cartas repartidas.
- Acciones válidas.
- Envites activos.
- Resultado de lances.
- Puntuación.
- Final de mano.
- Final de partida.

---

## Flujo de acción online

Cuando un jugador realice una acción, el flujo previsto será:

1. El jugador pulsa un botón.
2. La interfaz genera una acción.
3. La acción se envía al sistema online.
4. La autoridad lógica recibe la acción.
5. El motor de reglas valida la acción.
6. Si la acción es válida, se aplica.
7. El nuevo estado se sincroniza con todos los jugadores.
8. Las interfaces se actualizan.

Este flujo evita que un jugador pueda aplicar acciones inválidas desde su propio dispositivo.

---

## Datos que se deben sincronizar

El sistema online deberá sincronizar los datos necesarios para que todos los jugadores vean el mismo estado de partida.

Datos generales:

- Estado de la sala.
- Jugadores conectados.
- Parejas.
- Fase actual.
- Turno actual.
- Puntuación.
- Estado de envites.
- Mensajes de partida.

Datos privados:

- Cartas de cada jugador.

Las cartas propias solo deberán enviarse al jugador correspondiente. Los rivales no deberán recibir la información completa de las cartas ocultas.

---

## Privacidad de cartas

La privacidad de las cartas es una parte importante del sistema online.

Reglas previstas:

- Cada jugador solo verá sus propias cartas.
- Las cartas rivales estarán ocultas.
- El sistema deberá evitar enviar cartas privadas a jugadores que no corresponden.
- Al final de una mano, si es necesario mostrar resultados, se podrán revelar cartas concretas.
- Los bots deberán acceder solo a la información que les corresponda según su rol.

---

## Validación de acciones

Toda acción online deberá validarse antes de ser aceptada.

Ejemplos de validaciones:

- Comprobar que el jugador está en la partida.
- Comprobar que es su turno.
- Comprobar que la acción pertenece a la fase actual.
- Comprobar que el jugador puede realizar esa acción.
- Comprobar si hay un envite pendiente.
- Comprobar si la partida sigue activa.

Si la acción no es válida, el sistema deberá rechazarla y no modificar el estado de la partida.

---

## Gestión de desconexión

Si un jugador pierde conexión, el sistema deberá detectarlo y avisar al resto.

Funcionamiento previsto:

1. Se detecta la desconexión.
2. El jugador pasa a estado desconectado.
3. Se muestra un aviso al resto de jugadores.
4. Se inicia un temporizador de espera.
5. Si el jugador vuelve, recupera su estado.
6. Si no vuelve, un bot puede sustituirlo temporalmente.

---

## Reconexión

La reconexión permitirá que un jugador vuelva a una partida iniciada.

Para ello, el sistema deberá recuperar:

- Identidad del jugador.
- Sala a la que pertenecía.
- Pareja.
- Cartas propias.
- Fase actual.
- Turno actual.
- Puntuación.
- Estado de envites.
- Estado general de la mano.

El objetivo es que el jugador pueda continuar sin reiniciar la partida.

---

## Bots en entorno online

Los bots podrán actuar dentro de partidas online.

Casos de uso:

- Completar una sala si faltan jugadores.
- Sustituir temporalmente a un jugador desconectado.
- Mantener la partida activa mientras un jugador vuelve.

Las acciones de los bots deberán pasar por el mismo sistema de validación que las acciones de jugadores reales.

---

## Riesgos del networking

El sistema online tiene varios riesgos técnicos.

Riesgos principales:

- Desincronización entre jugadores.
- Acciones recibidas fuera de orden.
- Jugadores desconectados en mitad de una acción.
- Información privada enviada a clientes incorrectos.
- Dificultad para probar partidas con varios dispositivos.
- Dependencia de una librería externa de networking.

---

## Soluciones previstas

Para reducir estos riesgos se plantean las siguientes soluciones:

- Usar una autoridad lógica de partida.
- Validar todas las acciones antes de aplicarlas.
- Separar lógica, interfaz y red.
- Sincronizar estados concretos, no toda la escena.
- Crear tests para el motor de reglas antes del online.
- Probar primero el flujo en modo local.
- Integrar el online de forma progresiva.
- Registrar errores y estados para depuración.

---

## Tecnología pendiente de decisión

La tecnología concreta de networking se decidirá durante la fase de investigación técnica.

Opciones posibles:

- Photon.
- Unity Netcode for GameObjects.
- Otra solución compatible con Unity y Android.

La elección dependerá de:

- Facilidad de implementación.
- Compatibilidad con Android.
- Soporte para salas privadas.
- Documentación disponible.
- Tiempo de desarrollo.
- Coste o limitaciones gratuitas.

---

## Conclusión

El networking será uno de los sistemas más importantes y arriesgados de Mus TINKO. Aunque el juego no requiere sincronización en tiempo real compleja, sí necesita una gestión fiable de estado, turnos, acciones, cartas privadas, desconexiones y reconexión.

Por ello, el sistema online se integrará de forma progresiva, empezando por una versión local testeable y añadiendo posteriormente salas, sincronización, reconexión y bots.