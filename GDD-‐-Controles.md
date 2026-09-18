# GDD - Controles

## Introducción

Mus TINKO estará diseñado para dispositivos Android, por lo que los controles se basarán en interacción táctil. El objetivo es que el jugador pueda realizar todas las acciones principales de una partida de Mus mediante botones claros, cartas seleccionables y paneles contextuales.

La interfaz deberá mostrar únicamente las acciones disponibles en cada fase de la partida para evitar errores y reducir la confusión del jugador.

---

## Tipo de control

El juego utilizará controles táctiles.

El usuario interactuará mediante:

- Pulsación sobre botones.
- Pulsación sobre cartas.
- Selección de opciones contextuales.
- Confirmación de acciones importantes.
- Navegación por menús simples.

---

## Controles en menú principal

En el menú principal, el jugador podrá acceder a las funciones principales del juego.

### Botones previstos

- Crear sala.
- Unirse a sala.
- Opciones.
- Ayuda.
- Salir.

### Función de cada botón

| Botón | Función |
|---|---|
| Crear sala | Crea una nueva sala privada online |
| Unirse a sala | Permite introducir un código para entrar a una sala |
| Opciones | Abre ajustes básicos del juego |
| Ayuda | Muestra información básica sobre el juego |
| Salir | Cierra la aplicación o vuelve atrás |

---

## Controles en creación de sala

Cuando el jugador crea una sala, el sistema generará un código para compartir con otros jugadores.

### Botones previstos

- Crear sala.
- Copiar código.
- Volver.

### Función de cada botón

| Botón | Función |
|---|---|
| Crear sala | Genera una sala online privada |
| Copiar código | Copia el código de sala para compartirlo |
| Volver | Regresa al menú principal |

---

## Controles para unirse a sala

Cuando el jugador quiera entrar en una sala existente, deberá introducir un código.

### Elementos previstos

- Campo de texto para código.
- Botón Unirse.
- Botón Volver.

### Función de cada elemento

| Elemento | Función |
|---|---|
| Campo de código | Permite escribir el código de la sala |
| Unirse | Intenta conectar al jugador a la sala |
| Volver | Regresa al menú principal |

---

## Controles en lobby

El lobby será la pantalla previa a la partida. Aquí el jugador podrá ver quién está conectado y esperar al inicio de la partida.

### Botones previstos

- Listo.
- Comenzar partida.
- Añadir bot.
- Salir de sala.

### Función de cada botón

| Botón | Función |
|---|---|
| Listo | Marca al jugador como preparado |
| Comenzar partida | Inicia la partida si se cumplen las condiciones |
| Añadir bot | Completa un hueco con un jugador controlado por IA |
| Salir de sala | Abandona la sala actual |

El botón de comenzar partida solo estará disponible si la sala cumple las condiciones necesarias.

---

## Controles durante la partida

Durante la partida, los controles cambiarán según la fase activa.

La pantalla principal deberá mostrar:

- Cartas del jugador.
- Fase actual.
- Turno actual.
- Puntuación de las parejas.
- Botones disponibles.
- Mensajes de estado.

---

## Control de cartas

El jugador podrá tocar sus cartas para seleccionarlas.

### Acciones posibles

- Tocar una carta para seleccionarla.
- Tocar de nuevo para deseleccionarla.
- Confirmar selección durante la fase de descarte.

### Reglas

- Las cartas solo podrán seleccionarse durante la fase de descarte.
- Las cartas seleccionadas deberán resaltarse visualmente.
- El jugador deberá confirmar el descarte antes de enviar la acción.
- No se podrá confirmar una acción inválida.

---

## Controles en fase de Mus

Durante la fase de Mus, el jugador podrá decidir si quiere continuar con Mus o cortar.

### Botones previstos

- Mus.
- No hay Mus.

### Función de cada botón

| Botón | Función |
|---|---|
| Mus | Indica que el jugador quiere continuar a descarte |
| No hay Mus | Corta el Mus y pasa a los lances |

### Reglas

- Solo podrá actuar el jugador correspondiente.
- Si todos dicen Mus, se pasa al descarte.
- Si un jugador dice No hay Mus, se pasa a los lances.
- Los botones solo aparecerán cuando sea el turno del jugador.

---

## Controles en fase de descarte

Durante el descarte, el jugador podrá cambiar una o varias cartas.

### Botones previstos

- Confirmar descarte.
- Cancelar selección.

### Función de cada botón

| Botón | Función |
|---|---|
| Confirmar descarte | Envía las cartas seleccionadas para cambiarlas |
| Cancelar selección | Deselecciona las cartas elegidas |

### Reglas

- El jugador podrá seleccionar las cartas tocándolas.
- Después deberá confirmar la acción.
- El sistema sustituirá las cartas descartadas por nuevas cartas.
- No se podrá descartar fuera de esta fase.

---

## Controles en lances

Durante los lances, el jugador podrá participar en Grande, Chica, Pares y Juego/Punto.

### Botones previstos

- Pasar.
- Envidar.
- Quiero.
- No quiero.
- Más.
- Órdago.

### Función de cada botón

| Botón | Función |
|---|---|
| Pasar | No realiza apuesta en el lance actual |
| Envidar | Lanza una apuesta inicial |
| Quiero | Acepta el envite rival |
| No quiero | Rechaza el envite rival |
| Más | Aumenta el envite actual |
| Órdago | Lanza una apuesta total |

### Reglas

- Solo aparecerán los botones válidos según el estado del lance.
- No se podrá querer si no existe un envite.
- No se podrá envidar si el lance ya está cerrado.
- El órdago requerirá confirmación antes de enviarse.
- Todas las acciones deberán ser validadas por el motor de reglas.

---

## Confirmación de acciones importantes

Algunas acciones tendrán confirmación adicional para evitar errores.

### Acciones con confirmación

- Lanzar órdago.
- Abandonar sala.
- Salir de partida.
- Confirmar descarte.
- Sustituir jugador por bot.

### Ejemplo

Antes de lanzar un órdago, el sistema mostrará un mensaje de confirmación:

"¿Seguro que quieres lanzar órdago?"

Opciones:

- Confirmar.
- Cancelar.

---

## Controles de ayuda

El jugador podrá consultar información básica durante la partida.

### Botones previstos

- Ayuda.
- Reglas.
- Cerrar ayuda.

### Función de cada botón

| Botón | Función |
|---|---|
| Ayuda | Abre una explicación breve de la fase actual |
| Reglas | Muestra información general del Mus |
| Cerrar ayuda | Vuelve a la partida |

La ayuda no deberá bloquear la partida durante demasiado tiempo ni interrumpir el flujo principal del juego.

---

## Controles durante desconexión

Si un jugador pierde conexión, la interfaz deberá informar al resto de jugadores.

### Elementos previstos

- Mensaje de jugador desconectado.
- Temporizador de espera.
- Aviso de bot temporal.
- Aviso de reconexión.

### Posibles mensajes

- Jugador desconectado.
- Esperando reconexión.
- Bot activado temporalmente.
- El jugador ha vuelto a la partida.

---

## Controles al final de la mano

Cuando termina una mano, el jugador podrá revisar el resultado antes de continuar.

### Botones previstos

- Ver resumen.
- Continuar.
- Volver al menú si la partida ha terminado.

### Función de cada botón

| Botón | Función |
|---|---|
| Ver resumen | Muestra los puntos obtenidos en cada lance |
| Continuar | Avanza a la siguiente mano |
| Volver al menú | Sale de la partida cuando ya ha terminado |

---

## Controles al final de la partida

Cuando una pareja gana la partida, el sistema mostrará una pantalla final.

### Botones previstos

- Jugar otra partida.
- Volver al menú.
- Salir.

### Función de cada botón

| Botón | Función |
|---|---|
| Jugar otra partida | Reinicia el flujo desde lobby o nueva sala |
| Volver al menú | Regresa al menú principal |
| Salir | Cierra la aplicación o abandona la sesión |

---

## Conclusión

Los controles de Mus TINKO estarán diseñados para pantalla táctil y se basarán en botones contextuales. El jugador solo verá las acciones que puede realizar en cada fase, reduciendo errores y haciendo que la experiencia sea más clara.

El sistema de controles estará conectado directamente con el motor de reglas, de forma que ninguna acción se ejecutará sin ser validada previamente.