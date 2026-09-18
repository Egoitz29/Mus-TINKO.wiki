# GDD - Overview

## Descripción general

Mus TINKO es un videojuego multijugador online para dispositivos Android basado en el Mus tradicional. El proyecto está pensado para permitir partidas privadas entre cuatro jugadores, organizados en dos parejas, manteniendo las reglas principales del juego y adaptándolas a una interfaz móvil clara y accesible.

El objetivo del proyecto es crear un prototipo funcional que permita jugar una partida completa de Mus online, desde la creación de la sala hasta el final de la partida. Para ello, el sistema gestionará el reparto de cartas, la fase de Mus, los descartes, los lances, los envites, los órdagos y el recuento automático de puntos.

La propuesta busca mantener la esencia del Mus tradicional, pero trasladándola a un entorno digital con soporte online, validación automática de reglas y herramientas que faciliten la continuidad de la partida en caso de desconexión.

## Tipo de proyecto

- Género: juego de cartas multijugador.
- Subgénero: juego tradicional adaptado a formato digital.
- Plataforma objetivo: Android.
- Motor de desarrollo: Unity.
- Lenguaje de programación: C#.
- Modo de juego principal: multijugador online por salas privadas.
- Número de jugadores: 4 jugadores.
- Organización: 2 parejas de 2 jugadores.

## Experiencia objetivo

El jugador debe poder crear o unirse a una sala privada, esperar al resto de participantes y jugar una partida completa de Mus desde su dispositivo móvil.

La experiencia se centrará en:

- Crear partidas privadas de forma sencilla.
- Mostrar claramente el turno y la fase actual.
- Presentar solo las acciones disponibles en cada momento.
- Resolver automáticamente las reglas y puntuaciones.
- Mantener la partida sincronizada entre todos los jugadores.
- Permitir que una partida continúe aunque un jugador pierda conexión temporalmente.

## Alcance inicial del proyecto

El alcance inicial del proyecto será un vertical slice funcional. No se pretende desarrollar una aplicación comercial completa, sino un prototipo sólido que demuestre los sistemas principales del juego.

El vertical slice incluirá:

- Menú principal básico.
- Creación de sala privada.
- Unión a sala mediante código.
- Lobby de jugadores.
- Asignación de parejas.
- Reparto de cartas.
- Fase de Mus.
- Descarte.
- Lances principales: Grande, Chica, Pares y Juego/Punto.
- Sistema de envites.
- Sistema de órdago.
- Recuento automático.
- Final de partida.
- Bots básicos.
- Sistema de reconexión.
- Testing de reglas principales.

## Fuera de alcance inicial

Para controlar el tamaño del proyecto, algunas funcionalidades quedarán fuera del alcance inicial:

- Ranking global online.
- Sistema de cuentas avanzado.
- Chat de voz.
- Chat de texto libre.
- Tienda cosmética.
- Matchmaking público.
- Sistema competitivo.
- Personalización avanzada de avatar.
- Publicación comercial en Google Play.

Estas funciones podrían plantearse como ampliaciones futuras, pero no forman parte del objetivo principal del prototipo.

## Objetivo de diseño

El objetivo de diseño es trasladar el Mus a una experiencia digital clara y funcional, evitando que la interfaz o la complejidad de las reglas dificulten la partida.

Para ello, el diseño se apoyará en:

- Botones contextuales.
- Indicadores visuales de fase.
- Mensajes de estado.
- Automatización del recuento.
- Validación de acciones.
- Ayuda básica para recordar las reglas principales.

## Objetivo técnico

El objetivo técnico es desarrollar una arquitectura modular que separe la lógica del juego, la interfaz y el sistema online.

Los sistemas principales deberán poder funcionar de forma independiente para facilitar pruebas, mantenimiento y ampliaciones futuras.

Especialmente, el motor de reglas deberá estar separado de la interfaz para poder validar acciones, resolver lances y calcular puntuaciones sin depender directamente de los botones o pantallas del juego.