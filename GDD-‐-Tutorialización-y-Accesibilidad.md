# GDD - Tutorialización y Accesibilidad

## Introducción

Mus TINKO es un juego basado en reglas tradicionales que pueden resultar complejas para jugadores con poca experiencia. Por ello, la tutorialización y la accesibilidad serán importantes desde el inicio del diseño.

El objetivo no es crear un tutorial largo o intrusivo, sino ayudar al jugador a entender en qué fase está, qué puede hacer y qué consecuencias tiene cada acción.

---

## Objetivo de la tutorialización

La tutorialización buscará que el jugador pueda aprender el funcionamiento básico del juego mientras juega.

El sistema deberá ayudar a entender:

- Qué fase de la partida está activa.
- A quién le toca actuar.
- Qué acciones están disponibles.
- Qué significa cada acción.
- Qué ocurre después de cada decisión.
- Cómo se gana una mano.
- Cómo se gana la partida.

---

## Tutorialización contextual

La principal forma de enseñar el juego será mediante ayuda contextual.

Esto significa que el juego mostrará información útil según la fase actual.

### Ejemplos

En la fase de Mus:

- Se indicará que los jugadores pueden aceptar Mus o cortar.
- Se explicará que, si todos aceptan Mus, habrá descarte.
- Se explicará que, si alguien corta, se pasa a los lances.

En la fase de descarte:

- Se indicará que el jugador puede seleccionar cartas para cambiarlas.
- Se mostrará un botón de confirmar descarte.
- Se explicará que el jugador volverá a tener 4 cartas después del descarte.

En los lances:

- Se indicará si se está jugando Grande, Chica, Pares, Juego o Punto.
- Se mostrará una explicación breve de qué se compara en cada lance.
- Se mostrarán solo las acciones disponibles.

---

## Indicadores visuales

La interfaz deberá mostrar información clara para reducir la confusión del jugador.

Elementos previstos:

- Indicador de fase actual.
- Indicador de turno.
- Puntuación de cada pareja.
- Cartas propias visibles.
- Botones contextuales.
- Mensajes de estado.
- Avisos de acciones inválidas.
- Resumen de puntos al final de cada mano.

---

## Botones contextuales

Los botones cambiarán según la fase de la partida.

El objetivo es evitar que el jugador vea acciones que no puede realizar en ese momento.

### Fase de Mus

Botones posibles:

- Mus.
- No hay Mus.

### Fase de descarte

Botones posibles:

- Seleccionar carta.
- Confirmar descarte.

### Fase de lance

Botones posibles:

- Pasar.
- Envidar.
- Quiero.
- No quiero.
- Más.
- Órdago.

### Final de mano

Botones posibles:

- Continuar.
- Ver resumen.
- Volver al menú si la partida ha terminado.

---

## Mensajes de estado

El juego mostrará mensajes breves para explicar lo que ocurre durante la partida.

Ejemplos:

- Es tu turno.
- Esperando al resto de jugadores.
- Se ha cortado el Mus.
- Fase de Grande.
- El rival ha envidado.
- Tu pareja ha ganado el lance.
- Se ha aceptado un órdago.
- Jugador desconectado, esperando reconexión.
- Bot activado temporalmente.

---

## Ayuda básica de reglas

El juego incluirá una ayuda sencilla para consultar las reglas principales.

Esta ayuda podrá explicar:

- Qué es Mus.
- Qué es Grande.
- Qué es Chica.
- Qué son Pares.
- Qué es Juego.
- Qué es Punto.
- Qué es un envite.
- Qué significa querer o no querer.
- Qué es un órdago.
- Cómo funciona la puntuación.

La ayuda deberá ser breve y fácil de consultar, sin interrumpir el ritmo de la partida.

---

## Accesibilidad visual

Al estar pensado para dispositivos móviles, la interfaz deberá ser legible y clara.

Se tendrán en cuenta los siguientes aspectos:

- Tamaño de texto suficiente.
- Botones grandes para pantalla táctil.
- Separación clara entre cartas y botones.
- Iconos reconocibles.
- Contraste suficiente entre texto y fondo.
- Mensajes breves y directos.
- Evitar saturar la pantalla con demasiada información.

---

## Prevención de errores

El sistema deberá evitar que el jugador pueda cometer errores por pulsar una opción incorrecta fuera de contexto.

Medidas previstas:

- Mostrar solo acciones disponibles.
- Desactivar botones no válidos.
- Confirmar acciones importantes.
- Pedir confirmación antes de lanzar órdago.
- Avisar si se intenta realizar una acción inválida.
- Validar todas las acciones mediante el motor de reglas.

---

## Accesibilidad en partidas online

Al tratarse de un juego online, también se tendrán en cuenta situaciones relacionadas con conexión y espera.

El sistema deberá informar de forma clara cuando:

- Un jugador se desconecta.
- Se está esperando reconexión.
- Se activa un bot temporal.
- Un jugador vuelve a la partida.
- La sala está esperando jugadores.
- La partida no puede comenzar todavía.

---

## Conclusión

La tutorialización y accesibilidad de Mus TINKO estarán integradas dentro de la propia interfaz. El objetivo es que el jugador entienda la partida sin necesitar explicaciones externas constantes.

El diseño buscará reducir la confusión, evitar errores y hacer que cada fase del Mus sea clara dentro de una pantalla móvil.