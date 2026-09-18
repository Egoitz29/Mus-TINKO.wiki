# GDD - Project Flow

## Introducción

El flujo de proyecto define los principales estados por los que pasa Mus TINKO desde que el jugador abre la aplicación hasta que finaliza una partida.

El objetivo de esta sección es representar de forma clara cómo avanza la experiencia del usuario y qué condiciones permiten pasar de un estado a otro.

---

## Flujo general de la experiencia

El flujo principal del juego será el siguiente:

Inicio de la aplicación  
↓  
Menú principal  
↓  
Crear sala / Unirse a sala  
↓  
Lobby de jugadores  
↓  
Asignación de parejas  
↓  
Inicio de partida  
↓  
Reparto de cartas  
↓  
Fase de Mus  
↓  
Descarte  
↓  
Lances  
↓  
Recuento de puntos  
↓  
Nueva mano o final de partida  

---

## Estados principales del juego

Mus TINKO estará dividido en varios estados principales. Cada estado representa una fase concreta de la experiencia.

---

## 1. Main Menu

Pantalla inicial del juego.

Desde aquí el usuario podrá:

- Crear una sala.
- Unirse a una sala existente.
- Acceder a opciones básicas.
- Salir de la aplicación.

---

## 2. Room Creation

Estado en el que un jugador crea una sala privada.

El sistema deberá:

- Crear una sala online.
- Generar un código de sala.
- Asignar al jugador como anfitrión.
- Enviar al jugador al lobby.

---

## 3. Join Room

Estado en el que un jugador introduce un código para unirse a una sala existente.

El sistema deberá comprobar:

- Si el código existe.
- Si la sala tiene hueco.
- Si la partida todavía no ha comenzado.
- Si la conexión es válida.

---

## 4. Lobby

Pantalla previa a la partida.

En este estado se muestran:

- Jugadores conectados.
- Número de jugadores actuales.
- Código de sala.
- Estado de preparación.
- Botón de comenzar partida si se cumplen las condiciones.

La partida solo podrá comenzar cuando haya cuatro jugadores o cuando el sistema permita completar huecos mediante bots.

---

## 5. Team Assignment

Estado encargado de organizar a los cuatro jugadores en dos parejas.

El sistema podrá asignar las parejas de forma automática o permitir una asignación manual en futuras versiones.

---

## 6. Deal Cards

Estado en el que se crea la baraja, se baraja y se reparten las cartas.

El sistema deberá:

- Crear una baraja española de 40 cartas.
- Aplicar la modalidad de 8 reyes y 8 ases.
- Barajar la baraja.
- Repartir 4 cartas a cada jugador.
- Sincronizar la información necesaria con cada cliente.
- Mantener ocultas las cartas privadas de cada jugador.

---

## 7. Mus Decision

Estado en el que los jugadores deciden si hay Mus o si se corta.

Cada jugador podrá elegir:

- Mus.
- No hay Mus.

Si todos los jugadores aceptan Mus, se pasa al descarte.

Si un jugador corta el Mus, se pasa directamente a los lances.

---

## 8. Discard

Estado en el que los jugadores seleccionan las cartas que quieren descartar.

El sistema deberá:

- Permitir seleccionar cartas.
- Confirmar descarte.
- Repartir nuevas cartas.
- Repetir la fase de Mus si corresponde.

---

## 9. Lances

Los lances son las fases principales de resolución de jugadas.

El orden será:

1. Grande.
2. Chica.
3. Pares.
4. Juego o Punto.

En cada lance se podrán producir acciones como:

- Pasar.
- Envidar.
- Reenvidar.
- Querer.
- No querer.
- Lanzar órdago.

---

## 10. Bet Resolution

Estado encargado de resolver envites y respuestas.

El sistema deberá controlar:

- Qué pareja inicia el envite.
- Cuántos tantos están en juego.
- Si el rival acepta o rechaza.
- Si hay reenvido.
- Si hay órdago.
- Qué ocurre al cerrar el lance.

---

## 11. Scoring

Estado en el que se calculan los puntos obtenidos durante la mano.

El sistema deberá:

- Resolver cada lance.
- Determinar la pareja ganadora.
- Sumar los tantos correspondientes.
- Actualizar la puntuación total.
- Comprobar si alguna pareja ha llegado a 40 tantos.

---

## 12. Round End

Estado de cierre de mano.

Desde aquí se decide si:

- Se inicia una nueva mano.
- Se termina la partida.

Si ninguna pareja ha alcanzado la puntuación necesaria, se vuelve al reparto de cartas.

---

## 13. Match End

Estado final de la partida.

Se muestra:

- Pareja ganadora.
- Puntuación final.
- Resumen de la partida.
- Opción de volver al menú.
- Opción de jugar otra partida.

---

## Flujo de reconexión

La reconexión será un sistema importante dentro del proyecto, ya que permitirá que una partida continúe aunque un jugador pierda conexión.

Flujo previsto:

Jugador conectado  
↓  
Pierde conexión  
↓  
Estado desconectado  
↓  
Temporizador de espera  
↓  
Si vuelve, se restaura su estado  
↓  
Si no vuelve, se activa un bot de sustitución  
↓  
Si vuelve más tarde, recupera el control  

---

## Flujo de bots

Los bots podrán utilizarse en dos situaciones:

1. Para completar una partida si faltan jugadores.
2. Para sustituir temporalmente a un jugador desconectado.

El bot deberá:

- Leer el estado de partida.
- Analizar sus cartas.
- Comprobar la fase actual.
- Decidir una acción.
- Enviar la acción al motor de reglas.
- Esperar validación antes de ejecutarla.

Ejemplos de acciones del bot:

- Decidir Mus o No hay Mus.
- Seleccionar cartas para descartar.
- Pasar.
- Envidar.
- Querer.
- No querer.
- Lanzar órdago en situaciones muy concretas.

---

## Condiciones de cambio entre estados

| Estado actual | Condición | Siguiente estado |
|---|---|---|
| Main Menu | Crear sala | Room Creation |
| Main Menu | Introducir código | Join Room |
| Room Creation | Sala creada correctamente | Lobby |
| Join Room | Código válido | Lobby |
| Lobby | Hay 4 jugadores o bots disponibles | Team Assignment |
| Team Assignment | Parejas asignadas | Deal Cards |
| Deal Cards | Cartas repartidas | Mus Decision |
| Mus Decision | Todos quieren Mus | Discard |
| Mus Decision | Alguien corta Mus | Grande |
| Discard | Descartes completados | Deal Cards |
| Grande | Lance resuelto | Chica |
| Chica | Lance resuelto | Pares |
| Pares | Lance resuelto | Juego o Punto |
| Juego/Punto | Lance resuelto | Scoring |
| Scoring | Nadie llega a 40 tantos | Deal Cards |
| Scoring | Una pareja llega a 40 tantos | Match End |
| Cualquier estado online | Jugador pierde conexión | Disconnected |
| Disconnected | Jugador vuelve | Reconnecting |
| Disconnected | No vuelve a tiempo | Bot Substitution |

---

## Objetivo del flow

El flujo del proyecto busca que la experiencia sea clara, ordenada y controlada por estados.

Esta estructura permite:

- Separar cada fase del juego.
- Evitar acciones fuera de contexto.
- Facilitar la validación de reglas.
- Mejorar la sincronización online.
- Permitir reconexión.
- Integrar bots sin romper la partida.
- Facilitar el testing de cada estado por separado.

---

## Conclusión

El flow de Mus TINKO se basa en una estructura de estados clara. Cada fase del juego tiene una responsabilidad concreta y unas condiciones de entrada y salida definidas.

Esto permite que el proyecto sea más fácil de diseñar, programar, testear y ampliar durante el desarrollo.