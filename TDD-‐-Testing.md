# TDD - Testing

## Introducción

El sistema de testing de Mus TINKO tendrá como objetivo comprobar que los sistemas principales del proyecto funcionan correctamente. Al tratarse de un juego con muchas reglas, fases, turnos, envites y condiciones especiales, las pruebas serán importantes para reducir errores durante el desarrollo.

El testing se centrará especialmente en el motor de reglas, el sistema de cartas, la puntuación, los envites, los bots y la reconexión.

---

## Objetivo del testing

El objetivo principal será validar que la lógica del juego funciona correctamente antes de integrarla con la interfaz y el sistema online.

El testing deberá permitir:

- Comprobar que la baraja se genera correctamente.
- Comprobar que el reparto es válido.
- Verificar que no hay cartas duplicadas.
- Validar las reglas de los lances.
- Comprobar envites y órdagos.
- Validar acciones legales e ilegales.
- Comprobar la puntuación.
- Probar decisiones básicas de bots.
- Comprobar casos de desconexión y reconexión.

---

## Tipos de pruebas

Se plantean tres tipos principales de pruebas:

- Pruebas unitarias.
- Pruebas de integración.
- Pruebas manuales.

---

## Pruebas unitarias

Las pruebas unitarias comprobarán sistemas concretos de forma aislada.

Se usarán principalmente para validar la lógica interna del juego sin depender de la interfaz.

Sistemas a probar:

- Sistema de cartas.
- Motor de reglas.
- Evaluadores de lances.
- Sistema de envites.
- Sistema de puntuación.
- Sistema de bots.

Ejemplos:

- Crear una baraja válida.
- Repartir 4 cartas a cada jugador.
- Comprobar que no existen cartas repetidas.
- Evaluar correctamente Grande.
- Evaluar correctamente Chica.
- Detectar Pares.
- Detectar Juego.
- Resolver Punto cuando no hay Juego.
- Rechazar una acción fuera de fase.

---

## Pruebas de integración

Las pruebas de integración comprobarán que varios sistemas funcionan correctamente juntos.

Sistemas relacionados:

- Motor de reglas + turnos.
- Motor de reglas + puntuación.
- Bots + motor de reglas.
- Networking + estado de partida.
- Reconexión + bots.
- UI + validación de acciones.

Ejemplos:

- Jugar una mano completa en local.
- Resolver todos los lances de una mano.
- Sumar puntos al final de la mano.
- Activar un bot tras desconexión.
- Recuperar el control al reconectarse.
- Sincronizar una acción entre jugadores.

---

## Pruebas manuales

Las pruebas manuales se utilizarán para comprobar la experiencia real de juego.

Se probarán aspectos como:

- Claridad de la interfaz.
- Tamaño de botones en móvil.
- Lectura de cartas.
- Comprensión de mensajes.
- Flujo de partida.
- Creación de salas.
- Unión mediante código.
- Comportamiento del juego en Android.

Estas pruebas serán útiles para detectar problemas que no aparecen en pruebas automatizadas.

---

## Testing del sistema de cartas

El sistema de cartas deberá comprobarse desde el inicio.

Pruebas previstas:

- La baraja contiene 40 cartas.
- No existen ochos ni nueves.
- Se aplica correctamente la modalidad de 8 reyes y 8 ases.
- Cada jugador recibe 4 cartas.
- No hay cartas duplicadas.
- Tras el descarte, el jugador vuelve a tener 4 cartas.
- Las cartas descartadas no vuelven a aparecer inmediatamente en la misma mano.

---

## Testing del motor de reglas

El motor de reglas será el sistema más importante a testear.

Pruebas previstas:

- Validar acción Mus.
- Validar acción No hay Mus.
- Impedir descarte fuera de fase.
- Impedir envidar fuera de lance.
- Impedir querer si no hay envite.
- Impedir actuar fuera de turno.
- Resolver correctamente Grande.
- Resolver correctamente Chica.
- Resolver correctamente Pares.
- Resolver correctamente Juego.
- Resolver correctamente Punto.
- Detectar final de mano.
- Detectar final de partida.

---

## Testing de envites

El sistema de envites deberá probar diferentes situaciones de apuesta.

Pruebas previstas:

- Pasar durante un lance.
- Envidar durante un lance válido.
- Aceptar un envite.
- Rechazar un envite.
- Reenvidar.
- Rechazar un reenvido.
- Aplicar puntos cuando se rechaza un envite.
- Guardar puntos pendientes cuando se acepta un envite.
- Evitar aceptar un envite inexistente.
- Evitar envidar cuando el lance ya está cerrado.

---

## Testing de órdago

El órdago será una acción crítica, por lo que deberá probarse con cuidado.

Pruebas previstas:

- Lanzar órdago en un lance válido.
- Rechazar órdago.
- Aceptar órdago.
- Resolver el lance tras aceptar órdago.
- Terminar la partida si el órdago aceptado se resuelve.
- Impedir órdago fuera de fase.
- Pedir confirmación antes de enviar la acción.

---

## Testing de puntuación

El sistema de puntuación deberá comprobar que los tantos se suman correctamente.

Pruebas previstas:

- Sumar puntos por lance ganado.
- Sumar puntos por envite rechazado.
- Sumar puntos por envite aceptado.
- Sumar puntos tras resolución de mano.
- Comprobar puntuación por parejas.
- Detectar cuando una pareja llega a 40 tantos.
- Terminar la partida al alcanzar la puntuación objetivo.

---

## Testing de bots

Los bots deberán probarse para evitar que bloqueen la partida o realicen acciones inválidas.

Pruebas previstas:

- Bot decide Mus o No hay Mus.
- Bot selecciona cartas para descartar.
- Bot pasa en un lance débil.
- Bot envida con una jugada fuerte.
- Bot acepta o rechaza envites.
- Bot no actúa fuera de turno.
- Bot no realiza acciones fuera de fase.
- Bot de sustitución entra cuando un jugador se desconecta.
- Bot cede el control cuando el jugador vuelve.

---

## Testing de reconexión

La reconexión será un sistema importante en partidas online.

Pruebas previstas:

- Desconectar jugador en lobby.
- Desconectar jugador durante su turno.
- Desconectar jugador durante un lance.
- Mostrar aviso al resto de jugadores.
- Activar temporizador de espera.
- Reconectar jugador antes del límite.
- Activar bot si el jugador no vuelve.
- Devolver control al jugador reconectado.
- Mantener cartas, puntuación y fase actual tras reconexión.

---

## Testing de interfaz

La interfaz deberá comprobarse en pantalla móvil.

Pruebas previstas:

- Los botones son suficientemente grandes.
- Las cartas se leen correctamente.
- La fase actual se muestra con claridad.
- El turno actual se entiende.
- Los botones cambian según la fase.
- Las acciones inválidas no aparecen o están desactivadas.
- Los mensajes de estado se entienden.
- La puntuación se ve correctamente.

---

## Herramientas previstas

Herramientas posibles:

- Unity Test Framework.
- Tests manuales en editor.
- Builds APK para Android.
- Logs de depuración.
- Escenas de prueba.
- Paneles de debug.

---

## Escenas de prueba

Se podrán crear escenas específicas para probar sistemas sin depender de una partida completa.

Escenas posibles:

- Test_Cards
- Test_Rules
- Test_Bots
- Test_Network
- Test_Reconnection
- Test_UI

Estas escenas permitirán probar sistemas de forma rápida durante el desarrollo.

---

## Criterios de éxito

El sistema de testing se considerará correcto si permite comprobar que:

- La baraja funciona correctamente.
- Las reglas principales se resuelven bien.
- Las acciones inválidas se rechazan.
- La puntuación se calcula correctamente.
- Los bots no bloquean la partida.
- La reconexión mantiene el estado de partida.
- La interfaz permite jugar sin confusión.
- El flujo completo de una mano puede completarse sin errores.

---

## Conclusión

El testing será una parte importante del desarrollo de Mus TINKO. Al tratarse de un juego con reglas complejas y multijugador online, probar los sistemas principales permitirá reducir errores y mejorar la estabilidad del prototipo.

La prioridad será validar primero la lógica local del juego y después integrar progresivamente interfaz, bots, reconexión y networking.