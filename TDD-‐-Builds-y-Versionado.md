# TDD - Builds y Versionado

## Introducción

Esta sección define cómo se generarán, organizarán y entregarán las builds de Mus TINKO durante el desarrollo.

El objetivo es no dejar la generación de builds para el final del proyecto, sino crear versiones jugables de forma progresiva para comprobar que el prototipo funciona correctamente en Android.

---

## Objetivo

El sistema de builds y versionado permitirá controlar el avance del proyecto mediante versiones claras.

Cada versión deberá representar un avance concreto del prototipo, permitiendo comprobar qué sistemas están implementados, cuáles están en pruebas y cuáles quedan pendientes.

---

## Plataforma de build

La plataforma objetivo principal será Android.

Datos principales:

- Motor: Unity
- Lenguaje: C#
- Plataforma objetivo: Android
- Formato de build: APK
- Control de versiones: GitHub
- Entrega de documentación: GitHub Wiki
- Entrega de prototipo: APK o build ejecutable según requisitos de la asignatura

---

## Builds de prueba

Durante el desarrollo se generarán builds de prueba para comprobar el funcionamiento del proyecto fuera del editor de Unity.

Las builds de prueba servirán para comprobar:

- Funcionamiento en dispositivo Android.
- Escalado de interfaz.
- Tamaño de botones.
- Lectura de cartas.
- Flujo de menús.
- Flujo de partida.
- Rendimiento básico.
- Errores que no aparecen en el editor.
- Problemas de conexión online.

---

## Frecuencia de builds

Se intentará generar una build en cada milestone importante del proyecto.

Ejemplos de momentos para generar build:

- Cuando funcione el sistema de cartas.
- Cuando funcione el motor de reglas local.
- Cuando exista una mano jugable.
- Cuando se integren bots básicos.
- Cuando se integren salas online.
- Cuando funcione la reconexión.
- Antes de cada entrega importante.
- Antes de la presentación final.

---

## Nomenclatura de builds

Las builds seguirán una nomenclatura clara para poder identificar su versión.

Formato previsto:

MusTINKO_vX.X.apk

Ejemplos:

- MusTINKO_v0.1.apk
- MusTINKO_v0.2.apk
- MusTINKO_v0.3.apk
- MusTINKO_v1.0.apk

Si una build es solo de prueba interna, podrá añadirse una etiqueta:

- MusTINKO_v0.3_test.apk
- MusTINKO_v0.5_android-test.apk

---

## Versionado previsto

El proyecto utilizará un sistema de versiones progresivo.

| Versión | Contenido previsto |
|---|---|
| v0.1 | Sistema básico de cartas y baraja |
| v0.2 | Reparto de cartas y manos de jugador |
| v0.3 | Motor de reglas local |
| v0.4 | Flujo de mano completo en local |
| v0.5 | Sistema de envites y órdago |
| v0.6 | Sistema de bots básicos |
| v0.7 | Interfaz móvil funcional |
| v0.8 | Salas privadas online |
| v0.9 | Reconexión básica y corrección de errores |
| v1.0 | Vertical slice final jugable |

---

## v0.1 - Sistema básico de cartas

Esta versión incluirá:

- Clase Card.
- Baraja española de 40 cartas.
- Modalidad de 8 reyes y 8 ases.
- Barajado básico.
- Pruebas iniciales de creación de baraja.

Objetivo:

Comprobar que la base del sistema de cartas funciona correctamente.

---

## v0.2 - Reparto y manos

Esta versión incluirá:

- Reparto de 4 cartas por jugador.
- Gestión de manos.
- Comprobación de cartas duplicadas.
- Visualización básica de cartas en pantalla.

Objetivo:

Comprobar que los jugadores pueden recibir cartas válidas.

---

## v0.3 - Motor de reglas local

Esta versión incluirá:

- Validación de acciones.
- Control de fases.
- Control de turnos.
- Evaluación inicial de lances.

Objetivo:

Comprobar que la lógica principal del Mus puede funcionar sin networking.

---

## v0.4 - Flujo de mano completo

Esta versión incluirá:

- Fase de Mus.
- Descarte.
- Grande.
- Chica.
- Pares.
- Juego o Punto.
- Recuento básico.

Objetivo:

Conseguir que una mano completa pueda jugarse en local.

---

## v0.5 - Envites y órdago

Esta versión incluirá:

- Pasar.
- Envidar.
- Reenvidar.
- Querer.
- No querer.
- Órdago.
- Resolución de apuestas.

Objetivo:

Implementar las decisiones principales de apuesta dentro de los lances.

---

## v0.6 - Bots básicos

Esta versión incluirá:

- Bot básico.
- Decisión de Mus o No hay Mus.
- Decisión de descarte.
- Decisiones simples en lances.
- Validación de acciones del bot.

Objetivo:

Permitir partidas con jugadores controlados por el sistema.

---

## v0.7 - Interfaz móvil funcional

Esta versión incluirá:

- HUD principal.
- Cartas visibles.
- Botones contextuales.
- Indicador de fase.
- Indicador de turno.
- Puntuación.
- Mensajes de estado.

Objetivo:

Crear una interfaz jugable y comprensible en Android.

---

## v0.8 - Salas privadas online

Esta versión incluirá:

- Creación de sala.
- Unión mediante código.
- Lobby online.
- Sincronización básica de jugadores.
- Envío de acciones.

Objetivo:

Probar el funcionamiento online básico del proyecto.

---

## v0.9 - Reconexión y corrección de errores

Esta versión incluirá:

- Detección de desconexión.
- Temporizador de espera.
- Bot de sustitución.
- Recuperación de control.
- Corrección de errores principales.

Objetivo:

Mejorar la estabilidad del modo online.

---

## v1.0 - Vertical slice final

Esta versión representará la entrega final del prototipo.

Deberá incluir:

- Partida funcional.
- Motor de reglas.
- Interfaz móvil.
- Bots básicos.
- Salas privadas.
- Reconexión básica.
- Testing principal.
- Build Android jugable.

Objetivo:

Entregar una versión representativa y funcional de Mus TINKO.

---

## Entrega de builds

Las builds importantes se guardarán en una carpeta específica del proyecto o se adjuntarán en las entregas correspondientes.

La carpeta prevista será:

- Builds/

Cada build deberá ir acompañada de una breve descripción de cambios.

Ejemplo:

- Versión: v0.5
- Fecha: pendiente
- Contenido: sistema de envites y órdago
- Estado: build de prueba
- Problemas conocidos: pendiente de ajustar UI

---

## Control de cambios

Cada versión tendrá un pequeño registro de cambios.

El registro podrá incluir:

- Sistemas añadidos.
- Sistemas modificados.
- Errores corregidos.
- Problemas conocidos.
- Próximos objetivos.

Ejemplo:

| Versión | Cambios principales | Estado |
|---|---|---|
| v0.1 | Añadido sistema de cartas | Prueba interna |
| v0.3 | Añadido motor de reglas local | En desarrollo |
| v0.7 | Añadida interfaz móvil | Test Android |
| v1.0 | Vertical slice completo | Entrega final |

---

## Relación con Git

Cada versión estable se asociará a un punto concreto del repositorio.

Las versiones importantes podrán etiquetarse en GitHub mediante tags.

Ejemplos:

- v0.1
- v0.5
- v1.0

Esto permitirá recuperar versiones anteriores si aparece un error grave en el proyecto.

---

## Criterios para considerar una build estable

Una build se considerará estable si cumple estas condiciones:

- El proyecto abre correctamente en Unity.
- No hay errores críticos en consola.
- La escena principal carga correctamente.
- El flujo principal funciona.
- Los sistemas incluidos en la versión han sido probados.
- La build se puede ejecutar en Android o en el entorno previsto.
- No existen errores que impidan jugar o probar el prototipo.

---

## Conclusión

El sistema de builds y versionado permitirá controlar el desarrollo de Mus TINKO de forma progresiva.

Dividir el proyecto en versiones ayudará a organizar el trabajo, detectar errores antes y preparar entregas más estables durante el desarrollo.