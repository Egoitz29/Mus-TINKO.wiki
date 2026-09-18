# TDD - Objetivos Técnicos

## Introducción

Esta sección define los objetivos técnicos principales de Mus TINKO. Estos objetivos servirán como guía para la implementación del proyecto y ayudarán a tomar decisiones relacionadas con arquitectura, programación, networking, testing y organización del código.

El proyecto no se plantea únicamente como una adaptación digital del Mus, sino como un sistema modular capaz de gestionar reglas complejas, partidas online, bots, reconexión y validación automática de acciones.

---

## Objetivo técnico principal

El objetivo técnico principal de Mus TINKO es desarrollar un prototipo multijugador online en Unity para Android, con una arquitectura modular que permita separar la lógica de juego, la interfaz, el sistema online y las pruebas automatizadas.

El sistema deberá ser capaz de:

- Gestionar partidas privadas de cuatro jugadores.
- Controlar el estado de la partida.
- Validar acciones según la fase actual.
- Resolver las reglas principales del Mus.
- Sincronizar la información entre jugadores.
- Gestionar desconexiones.
- Sustituir jugadores mediante bots.
- Ejecutar pruebas automatizadas sobre las reglas principales.

---

## 1. Arquitectura modular

### Descripción

El proyecto deberá organizarse en módulos separados para evitar que toda la lógica dependa de una única clase o de la interfaz.

La lógica del Mus deberá estar separada de los botones, pantallas y elementos visuales.

### Objetivo

Facilitar el mantenimiento, la depuración, el testing y futuras ampliaciones del proyecto.

### Aplicación técnica

El proyecto se dividirá en sistemas como:

- Sistema de cartas.
- Motor de reglas.
- Sistema de turnos.
- Sistema de envites.
- Sistema de puntuación.
- Sistema de bots.
- Sistema online.
- Sistema de reconexión.
- Interfaz de usuario.
- Testing.

---

## 2. Motor de reglas independiente

### Descripción

El motor de reglas será el núcleo lógico del proyecto. Se encargará de validar acciones, resolver lances y calcular puntuaciones.

Este sistema no deberá depender directamente de la interfaz.

### Objetivo

Permitir que las reglas puedan probarse, modificarse y reutilizarse sin depender de elementos visuales.

### Aplicación técnica

El motor de reglas deberá poder responder preguntas como:

- ¿Puede actuar este jugador?
- ¿Es válida esta acción en la fase actual?
- ¿Puede este jugador envidar?
- ¿Existe un envite pendiente?
- ¿Quién gana Grande?
- ¿Quién gana Chica?
- ¿Quién gana Pares?
- ¿Quién gana Juego o Punto?
- ¿Cuántos tantos se suman?
- ¿La partida debe terminar?

---

## 3. Gestión de estados de partida

### Descripción

Mus TINKO tendrá diferentes fases: menú, lobby, reparto, Mus, descarte, lances, puntuación y final de partida.

Cada fase deberá estar controlada por un sistema de estados.

### Objetivo

Evitar acciones fuera de contexto y mantener un flujo de partida claro y controlado.

### Aplicación técnica

Se definirán estados como:

- MainMenu.
- RoomCreation.
- Lobby.
- TeamAssignment.
- DealCards.
- MusDecision.
- Discard.
- Grande.
- Chica.
- Pares.
- Juego.
- Punto.
- Scoring.
- RoundEnd.
- MatchEnd.
- Disconnected.
- Reconnecting.
- BotSubstitution.

---

## 4. Sistema multijugador online

### Descripción

El proyecto deberá permitir partidas online entre cuatro jugadores mediante salas privadas.

El sistema online deberá sincronizar el estado de la partida entre todos los clientes.

### Objetivo

Permitir que los jugadores puedan jugar desde diferentes dispositivos manteniendo el mismo estado de partida.

### Aplicación técnica

El sistema online deberá gestionar:

- Creación de salas.
- Unión mediante código.
- Lobby.
- Asignación de jugadores.
- Sincronización de turnos.
- Envío de acciones.
- Validación de acciones.
- Actualización de puntuación.
- Gestión de desconexiones.

---

## 5. Autoridad lógica de partida

### Descripción

La partida no debe depender de que cada cliente decida por separado el resultado de las acciones.

Deberá existir una autoridad lógica que controle el estado correcto de la partida.

### Objetivo

Evitar desincronizaciones, acciones ilegales y resultados diferentes entre jugadores.

### Aplicación técnica

La autoridad lógica deberá controlar:

- Reparto de cartas.
- Fase actual.
- Turno actual.
- Acciones permitidas.
- Envites activos.
- Resolución de lances.
- Puntuación.
- Final de partida.

---

## 6. Bots de sustitución

### Descripción

El proyecto incluirá bots básicos capaces de tomar decisiones durante una partida.

Estos bots podrán utilizarse para completar huecos o sustituir temporalmente a jugadores desconectados.

### Objetivo

Aumentar la robustez del prototipo y evitar que una partida se rompa automáticamente si falta un jugador.

### Aplicación técnica

Los bots deberán poder:

- Leer el estado de partida.
- Analizar sus cartas.
- Decidir Mus o No hay Mus.
- Seleccionar cartas para descartar.
- Pasar.
- Envidar.
- Querer.
- No querer.
- Enviar acciones al motor de reglas.

---

## 7. Sistema de reconexión

### Descripción

El sistema deberá permitir que un jugador pueda volver a una partida después de perder conexión.

### Objetivo

Mantener la continuidad de la partida online y reducir el impacto de desconexiones temporales.

### Aplicación técnica

El sistema deberá guardar o reconstruir:

- Identidad del jugador.
- Pareja a la que pertenece.
- Cartas de su mano.
- Fase actual.
- Turno actual.
- Puntuación.
- Envites pendientes.
- Estado de la mano.

Si el jugador no vuelve en un tiempo determinado, un bot podrá sustituirlo temporalmente.

---

## 8. Testing automatizado

### Descripción

El proyecto incluirá pruebas automatizadas para comprobar el funcionamiento de las reglas principales.

### Objetivo

Reducir errores en un juego basado en muchas condiciones, fases y casos especiales.

### Aplicación técnica

Se plantearán tests para:

- Creación de baraja.
- Reparto.
- Descarte.
- Evaluación de Grande.
- Evaluación de Chica.
- Evaluación de Pares.
- Evaluación de Juego.
- Evaluación de Punto.
- Envites.
- Órdagos.
- Puntuación.
- Acciones inválidas.
- Bots.
- Reconexión.

---

## 9. Interfaz móvil funcional

### Descripción

El proyecto estará orientado a Android, por lo que la interfaz deberá estar adaptada a pantalla táctil.

### Objetivo

Crear una interfaz clara, legible y cómoda para jugar desde móvil.

### Aplicación técnica

La interfaz deberá incluir:

- Cartas seleccionables.
- Botones contextuales.
- Indicador de fase.
- Indicador de turno.
- Puntuación de parejas.
- Mensajes de estado.
- Confirmaciones para acciones importantes.
- Panel de ayuda básica.

---

## 10. Organización del código

### Descripción

El código deberá mantenerse organizado para facilitar el desarrollo durante todo el proyecto.

### Objetivo

Evitar una estructura difícil de mantener y permitir que cada sistema tenga responsabilidades claras.

### Aplicación técnica

Se buscará:

- Separar datos, lógica e interfaz.
- Evitar clases demasiado grandes.
- Usar nombres claros.
- Agrupar scripts por carpetas.
- Documentar sistemas importantes.
- Mantener una política de ramas en Git.
- Crear versiones progresivas del prototipo.

---

## Conclusión

Los objetivos técnicos de Mus TINKO se centran en construir un prototipo sólido, modular y testeable.

La complejidad técnica del proyecto se justifica mediante la combinación de motor de reglas, multijugador online, bots, reconexión, validación automática, testing e interfaz móvil.

Estos objetivos servirán como base para las siguientes secciones del TDD, donde se desarrollarán la arquitectura, los riesgos técnicos, la organización del código y las decisiones de implementación.