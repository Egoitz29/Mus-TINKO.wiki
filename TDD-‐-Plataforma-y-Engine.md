# TDD - Plataforma y Engine

## Introducción

Esta sección define la plataforma objetivo y el motor de desarrollo escogido para Mus TINKO.

El proyecto se desarrollará en Unity y estará orientado principalmente a dispositivos Android. Esta elección responde al tipo de juego, al formato móvil planteado y a la experiencia previa con Unity y C#.

---

## Plataforma objetivo

La plataforma principal será Android.

Mus TINKO se plantea como una aplicación móvil porque el Mus es un juego social y por turnos, adecuado para partidas rápidas entre amigos desde dispositivos personales.

Datos principales:

- Plataforma principal: Android
- Formato de entrega: APK
- Orientación de pantalla: horizontal
- Tipo de control: táctil
- Número de jugadores: 4
- Modo principal: multijugador online por salas privadas

---

## Motor de desarrollo

El motor escogido será Unity.

Unity se utilizará por los siguientes motivos:

- Permite desarrollar para Android de forma directa.
- Utiliza C#, lenguaje conocido y adecuado para la lógica del proyecto.
- Tiene un sistema de UI útil para interfaces móviles.
- Permite separar lógica, interfaz y sistemas de juego.
- Dispone de herramientas para testing.
- Facilita la creación de prototipos jugables.
- Tiene compatibilidad con soluciones de networking.

---

## Lenguaje de programación

El lenguaje principal será C#.

C# se utilizará para implementar:

- Sistema de cartas.
- Motor de reglas.
- Sistema de turnos.
- Sistema de envites.
- Sistema de puntuación.
- Bots.
- Reconexión.
- Networking.
- Interfaz.
- Testing.

---

## Requisitos técnicos mínimos

Los requisitos técnicos mínimos del prototipo serán:

- Dispositivo Android compatible.
- Pantalla táctil.
- Conexión a internet para partidas online.
- Capacidad para ejecutar una aplicación Unity sencilla.
- Espacio suficiente para instalar la APK.

Al tratarse de un juego de cartas, no se espera una carga gráfica elevada.

---

## Requisitos recomendados

Para una mejor experiencia se recomienda:

- Dispositivo Android reciente.
- Conexión estable a internet.
- Pantalla de tamaño medio o grande.
- Sistema operativo Android actualizado.

---

## Justificación de Unity

Unity encaja con el proyecto porque Mus TINKO necesita más trabajo de lógica, interfaz y sistemas que de gráficos avanzados.

El proyecto se centra principalmente en:

- Reglas.
- Turnos.
- Estados de partida.
- Networking.
- Bots.
- Interfaz móvil.
- Testing.

Unity permite trabajar estos sistemas de forma modular y facilita la exportación a Android.

---

## Limitaciones de la plataforma

El desarrollo para Android también presenta algunas limitaciones:

- Tamaño reducido de pantalla.
- Necesidad de botones grandes y claros.
- Dependencia de conexión online.
- Posibles diferencias entre dispositivos.
- Necesidad de probar builds reales, no solo el editor de Unity.

Estas limitaciones se tendrán en cuenta durante el diseño de la interfaz y la planificación de builds.

---

## Conclusión

Mus TINKO se desarrollará en Unity con C# y tendrá Android como plataforma principal.

Esta elección permite crear un prototipo móvil funcional, centrado en lógica de juego, multijugador online, interfaz táctil y testing, manteniendo un alcance realista para el desarrollo del proyecto.