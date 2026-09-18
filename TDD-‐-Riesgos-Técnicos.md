# TDD - Riesgos Técnicos

## Introducción

Esta sección recoge los principales riesgos técnicos de Mus TINKO. El objetivo es identificar desde el inicio qué partes del proyecto pueden generar problemas durante el desarrollo y plantear soluciones realistas para reducir esos riesgos.

Mus TINKO combina reglas complejas, multijugador online, bots, reconexión, interfaz móvil y testing, por lo que es importante controlar bien el alcance del proyecto.

---

## Tabla de riesgos técnicos

| Riesgo | Descripción | Impacto | Solución prevista |
|---|---|---|---|
| Complejidad de reglas | El Mus tiene muchas fases, lances, envites, puntuaciones y excepciones | Alto | Crear un motor de reglas separado de la interfaz y probarlo con tests |
| Desincronización online | Los jugadores podrían ver estados diferentes de la partida | Alto | Usar una autoridad lógica de partida y sincronizar estados controlados |
| Reconexión | Un jugador puede perder conexión durante una mano | Alto | Guardar el estado del jugador y activar un bot temporal si no vuelve |
| Bots poco fiables | El bot podría tomar decisiones incorrectas o bloquear la partida | Medio | Mantener una IA básica, conservadora y validada por el motor de reglas |
| UI móvil compleja | El Mus tiene muchas acciones y puede saturar la pantalla | Medio | Usar botones contextuales y mostrar solo acciones válidas |
| Scope demasiado grande | El proyecto puede crecer demasiado si se añaden muchas funciones | Alto | Definir un MVP claro y dejar funciones secundarias fuera del alcance inicial |
| Privacidad de cartas | Las cartas privadas podrían enviarse al jugador incorrecto | Alto | Separar datos públicos y privados en el sistema online |
| Testing insuficiente | Errores en reglas o puntuación podrían aparecer tarde | Alto | Crear pruebas desde las primeras fases del desarrollo |
| Dependencia de librería online | Photon, Unity Netcode u otra solución pueden tener limitaciones | Medio | Investigar antes de elegir y hacer una prueba técnica temprana |
| Builds Android | El juego puede funcionar en editor pero fallar en móvil | Medio | Generar APKs de prueba durante el desarrollo, no solo al final |

---

## Riesgo 1: Complejidad de reglas

### Descripción

El Mus tiene varias fases y reglas que deben resolverse correctamente: Mus, descarte, Grande, Chica, Pares, Juego, Punto, envites, reenvidos, órdagos y puntuación.

Si estas reglas se programan mezcladas con la interfaz, el código puede volverse difícil de mantener.

### Solución prevista

Se creará un motor de reglas independiente encargado de validar acciones, resolver lances y calcular puntuaciones.

Además, se crearán pruebas automatizadas para comprobar los casos principales.

---

## Riesgo 2: Desincronización online

### Descripción

En una partida online, existe el riesgo de que cada jugador vea una fase, puntuación o turno diferente.

Esto puede ocurrir si cada cliente calcula el estado de la partida por separado.

### Solución prevista

Se usará una autoridad lógica de partida. Las acciones de los jugadores no se aplicarán directamente en cada cliente, sino que primero se validarán y después se sincronizará el nuevo estado.

---

## Riesgo 3: Reconexión de jugadores

### Descripción

Un jugador puede perder conexión durante una mano, durante su turno o durante un envite. Si no se gestiona correctamente, la partida puede quedar bloqueada.

### Solución prevista

El sistema guardará el estado del jugador y de la partida. Si el jugador no vuelve dentro de un tiempo determinado, se activará un bot de sustitución.

Si el jugador vuelve más tarde, podrá recuperar el control.

---

## Riesgo 4: Bots poco fiables

### Descripción

Los bots pueden tomar decisiones poco realistas o intentar realizar acciones inválidas.

Esto podría romper el flujo de la partida.

### Solución prevista

Los bots tendrán un comportamiento básico y conservador. Además, todas sus acciones pasarán por el mismo motor de reglas que las acciones de los jugadores reales.

El bot no modificará directamente el estado de partida.

---

## Riesgo 5: Interfaz móvil compleja

### Descripción

El Mus tiene muchas acciones posibles. Mostrar demasiados botones o información en pantalla puede hacer que la experiencia sea confusa.

### Solución prevista

La interfaz será contextual. Solo se mostrarán los botones disponibles en la fase actual.

También se usarán indicadores de fase, turno, puntuación y mensajes breves para guiar al jugador.

---

## Riesgo 6: Scope demasiado grande

### Descripción

El proyecto puede crecer demasiado si se intentan añadir funciones como matchmaking público, cuentas, ranking, chat, tienda cosmética o estadísticas avanzadas.

### Solución prevista

Se definirá un alcance inicial centrado en un vertical slice funcional.

El MVP incluirá:

- Partidas privadas.
- Cuatro jugadores o bots.
- Motor de reglas.
- Lances principales.
- Envites y órdago.
- Puntuación automática.
- Reconexión básica.
- Testing de reglas.
- APK Android.

Quedarán fuera del alcance inicial:

- Ranking global.
- Matchmaking público.
- Chat de voz.
- Tienda.
- Cosméticos.
- Sistema avanzado de cuentas.

---

## Riesgo 7: Privacidad de cartas

### Descripción

En un juego de cartas online, cada jugador solo debe conocer sus propias cartas. Si el sistema envía información privada a todos los clientes, la partida pierde validez.

### Solución prevista

Se separarán los datos públicos y privados.

Datos públicos:

- Fase actual.
- Turno actual.
- Puntuación.
- Envites.
- Jugadores conectados.

Datos privados:

- Cartas de cada jugador.

Las cartas privadas solo se enviarán al jugador correspondiente.

---

## Riesgo 8: Testing insuficiente

### Descripción

Si las reglas se prueban solo jugando manualmente, pueden quedar errores ocultos en casos concretos.

### Solución prevista

Se crearán pruebas automatizadas para los sistemas principales:

- Baraja.
- Reparto.
- Descarte.
- Lances.
- Envites.
- Órdagos.
- Puntuación.
- Acciones inválidas.
- Bots.
- Reconexión.

---

## Riesgo 9: Elección de tecnología online

### Descripción

La elección de la tecnología de networking puede afectar mucho al desarrollo. Algunas soluciones pueden ser difíciles de integrar, tener limitaciones gratuitas o no encajar bien con Android.

### Solución prevista

Antes de desarrollar todo el juego online, se hará una prueba técnica sencilla:

- Crear sala.
- Unirse con otro cliente.
- Enviar una acción.
- Sincronizar un estado simple.
- Probar build en Android.

Después de esa prueba se decidirá si usar Photon, Unity Netcode u otra alternativa.

---

## Riesgo 10: Builds Android

### Descripción

El proyecto puede funcionar correctamente en el editor de Unity, pero presentar errores al generar APK para Android.

### Solución prevista

Se harán builds de prueba durante el desarrollo.

No se dejará la exportación a Android para el final del proyecto.

---

## Priorización de riesgos

Los riesgos más importantes son:

1. Complejidad de reglas.
2. Desincronización online.
3. Reconexión.
4. Scope demasiado grande.
5. Privacidad de cartas.

Estos riesgos deberán tratarse desde las primeras fases del desarrollo.

---

## Conclusión

La identificación de riesgos técnicos permite controlar mejor el desarrollo de Mus TINKO. El proyecto tiene partes complejas, pero pueden gestionarse mediante una arquitectura modular, un motor de reglas independiente, testing automatizado y una integración progresiva del online.

El objetivo será construir primero una base local sólida y después añadir progresivamente networking, bots y reconexión.