# GDD - Project Pillars

## Introducción

Los pilares del proyecto definen las ideas principales que guiarán el diseño de Mus TINKO. Cada sistema, mecánica o decisión de interfaz deberá responder a estos pilares para mantener una dirección clara durante el desarrollo.

El proyecto se apoya en cuatro pilares principales:

- Reglas fiables.
- Multijugador estable.
- Interfaz móvil clara.
- Complejidad técnica justificable.

---

## 1. Reglas fiables

Mus TINKO debe respetar las reglas principales del Mus tradicional y aplicarlas de forma automática dentro del sistema.

El jugador no debe encargarse de calcular manualmente puntuaciones, validar turnos o comprobar si una acción es legal. El juego debe encargarse de validar cada acción antes de ejecutarla.

### Objetivo

Garantizar que la partida funcione correctamente y que las reglas se apliquen de manera consistente.

### Aplicación en el diseño

Este pilar afectará a sistemas como:

- Motor de reglas.
- Validación de acciones.
- Sistema de turnos.
- Sistema de envites.
- Sistema de órdago.
- Recuento automático.
- Resolución de lances.

### Ejemplos

El sistema deberá impedir situaciones como:

- Envidar fuera de un lance.
- Aceptar un envite inexistente.
- Descartar cartas fuera de la fase de descarte.
- Actuar cuando no es el turno del jugador.
- Resolver incorrectamente Grande, Chica, Pares o Juego.
- Continuar la partida después de un órdago aceptado.

---

## 2. Multijugador estable

El proyecto se plantea como una experiencia online para cuatro jugadores. Por ello, la estabilidad de la partida y la sincronización entre jugadores son elementos fundamentales.

La partida no debe depender únicamente del estado local de cada dispositivo. El sistema deberá contar con una autoridad lógica que controle el estado real de la partida.

### Objetivo

Mantener una partida sincronizada, evitando errores entre jugadores y permitiendo que todos vean el mismo estado de juego.

### Aplicación en el diseño

Este pilar afectará a sistemas como:

- Creación de salas.
- Unión mediante código.
- Lobby.
- Asignación de jugadores.
- Sincronización de cartas.
- Turnos online.
- Validación de acciones.
- Reconexión.
- Sustitución mediante bots.

### Ejemplos

El sistema deberá controlar:

- Qué jugador tiene el turno.
- Qué cartas tiene cada jugador.
- Qué fase está activa.
- Qué envite está pendiente.
- Qué puntuación tiene cada pareja.
- Qué ocurre si un jugador se desconecta.

---

## 3. Interfaz móvil clara

El Mus tiene muchas fases, decisiones y conceptos. Por ello, la interfaz debe ser clara, simple y adaptada a pantalla táctil.

El jugador debe saber en todo momento qué fase se está jugando, cuándo le toca actuar y qué opciones tiene disponibles.

### Objetivo

Reducir la confusión del jugador y facilitar la toma de decisiones durante la partida.

### Aplicación en el diseño

Este pilar afectará a sistemas como:

- HUD principal.
- Botones contextuales.
- Indicador de turno.
- Indicador de fase.
- Panel de envites.
- Visualización de cartas.
- Mensajes de estado.
- Ayudas básicas.

### Ejemplos

La interfaz deberá mostrar únicamente las acciones disponibles según la fase:

En fase de Mus:

- Mus.
- No hay Mus.

En fase de descarte:

- Seleccionar cartas.
- Confirmar descarte.

En fase de envite:

- Pasar.
- Envidar.
- Quiero.
- No quiero.
- Más.
- Órdago.

---

## 4. Complejidad técnica justificable

El proyecto debe tener suficiente profundidad para justificar su desarrollo dentro de Proyectos IV o TFG. Por ello, Mus TINKO no se plantea únicamente como una aplicación básica de cartas, sino como un sistema completo con arquitectura modular.

### Objetivo

Desarrollar un prototipo que demuestre competencias técnicas en Unity, C#, arquitectura de sistemas, multijugador, IA básica y testing.

### Aplicación en el diseño

Este pilar afectará a sistemas como:

- Motor de reglas modular.
- Sistema online.
- Bots de sustitución.
- Reconexión.
- Testing automatizado.
- Separación entre lógica, interfaz y red.
- Gestión de estados de partida.
- Validación de acciones.

### Ejemplos

El proyecto deberá demostrar complejidad mediante:

- Reglas separadas de la interfaz.
- Tests de lances y puntuación.
- Bots capaces de tomar decisiones básicas.
- Sistema de reconexión.
- Arquitectura preparada para ampliaciones.
- Control de errores y acciones ilegales.

---

## Conclusión

Los pilares de Mus TINKO permiten justificar las decisiones principales del proyecto. La prioridad será construir un prototipo funcional, claro y técnicamente sólido, evitando ampliar el alcance con funciones secundarias que no aporten valor directo al núcleo del proyecto.

Las decisiones de diseño deberán responder siempre a una de estas preguntas:

- ¿Ayuda a aplicar mejor las reglas?
- ¿Mejora la estabilidad online?
- ¿Hace la interfaz más clara?
- ¿Aporta complejidad técnica útil y justificable?