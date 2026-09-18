# Mus TINKO

## Descripción breve

Mus TINKO es una propuesta de videojuego multijugador online para dispositivos Android basada en el Mus tradicional. El proyecto plantea una versión digital del juego orientada a partidas privadas entre cuatro jugadores, manteniendo las reglas principales del Mus y adaptándolas a una interfaz móvil clara, rápida y accesible.

La propuesta no se limita a crear una aplicación básica para jugar al Mus. El objetivo es desarrollar un sistema multijugador con motor de reglas modular, validación automática de acciones, bots de sustitución, reconexión de jugadores y pruebas automatizadas para comprobar el correcto funcionamiento de las reglas.

## Objetivo del proyecto

El objetivo principal es diseñar e implementar un prototipo funcional de Mus online para Android, capaz de gestionar una partida completa entre cuatro jugadores.

El sistema deberá permitir:

- Crear una sala privada.
- Unirse mediante código.
- Asignar jugadores y parejas.
- Repartir cartas.
- Gestionar la fase de Mus y descarte.
- Resolver los lances de Grande, Chica, Pares y Juego/Punto.
- Gestionar envites, reenvidos y órdagos.
- Calcular la puntuación automáticamente.
- Mantener sincronizada la partida online.
- Permitir reconexión en caso de pérdida de conexión.
- Sustituir temporalmente a jugadores desconectados mediante bots.
- Validar las reglas mediante pruebas automatizadas.

## Enfoque de la propuesta

El proyecto se plantea como una combinación de:

- Juego de cartas tradicional.
- Sistema multijugador online.
- Motor de reglas modular.
- Arquitectura de partida con autoridad lógica.
- IA básica para bots.
- Testing automatizado.
- Interfaz móvil.

La intención es que el proyecto tenga suficiente peso técnico para justificar su desarrollo durante Proyectos IV o TFG, centrándose no solo en el juego final, sino también en la arquitectura, la sincronización online, la validación de reglas y la robustez del sistema.

## Pilares principales

### 1. Reglas fiables

El sistema debe aplicar correctamente las reglas del Mus. Las acciones del jugador se validarán antes de ejecutarse para evitar errores como envidar fuera de fase, aceptar un envite inexistente o descartar cuando no corresponde.

### 2. Multijugador estable

La partida debe mantenerse sincronizada entre todos los jugadores. El estado de la partida será controlado por una autoridad lógica que valide turnos, acciones, cartas, envites y puntuación.

### 3. Interfaz móvil clara

La interfaz debe mostrar solo las acciones disponibles en cada fase de la partida. El objetivo es reducir confusión y facilitar la toma de decisiones en pantalla táctil.

### 4. Complejidad técnica justificable

El proyecto incluirá sistemas técnicos con suficiente profundidad: motor de reglas, networking, bots, reconexión, testing automatizado, gestión de estados y arquitectura modular.

## Plataforma objetivo

- Motor: Unity
- Lenguaje: C#
- Plataforma: Android
- Tipo de proyecto: Prototipo jugable / vertical slice
- Modo de juego: Multijugador online por salas privadas

## Estructura de documentación

La documentación del proyecto se dividirá en dos bloques principales:

### GDD - Game Design Document

Documento centrado en el diseño del juego:

- Overview
- Pilares del proyecto
- Flujo de partida
- Features y sistemas
- Tutorialización y accesibilidad
- Objetivos del usuario
- Controles

### TDD - Technical Design Document

Documento centrado en la implementación técnica:

- Objetivos técnicos
- Arquitectura general
- Motor de reglas
- Networking
- Bots e IA
- Reconexión
- Testing
- Riesgos técnicos
- Organización de código
- Git y ramas
- Builds y versionado
- Plataforma y engine

## Estado actual

La propuesta se encuentra en fase de ideación y documentación. El objetivo de esta fase es definir el alcance inicial, justificar la viabilidad del proyecto y preparar la documentación base antes de comenzar la implementación.
