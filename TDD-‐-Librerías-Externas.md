# TDD - Librerías Externas

## Introducción

Esta sección define las librerías, herramientas o paquetes externos que podrían utilizarse durante el desarrollo de Mus TINKO.

El objetivo es identificar desde el inicio qué tecnologías externas pueden ayudar a implementar sistemas importantes del proyecto, especialmente networking, testing, interfaz y desarrollo para Android.

---

## Objetivo

El uso de librerías externas deberá estar justificado por una necesidad concreta del proyecto.

Se utilizarán únicamente herramientas que aporten valor real al desarrollo y que ayuden a reducir riesgos técnicos.

Las librerías externas podrán utilizarse para:

- Crear partidas online.
- Gestionar salas privadas.
- Sincronizar acciones entre jugadores.
- Realizar pruebas automatizadas.
- Facilitar builds Android.
- Mejorar la depuración del proyecto.

---

## Networking

El sistema online será una de las partes más importantes del proyecto. Por ello, se estudiará el uso de una solución externa de networking compatible con Unity y Android.

Opciones posibles:

- Photon.
- Unity Netcode for GameObjects.
- Otra solución compatible con salas privadas y partidas por turnos.

La elección final se realizará después de una prueba técnica inicial.

---

## Photon

Photon es una posible opción para implementar el sistema online.

Podría utilizarse para:

- Crear salas privadas.
- Unirse mediante código.
- Sincronizar jugadores.
- Enviar acciones.
- Gestionar conexiones y desconexiones.
- Mantener una sala online activa.

Ventajas:

- Buena integración con Unity.
- Soporte para salas.
- Documentación disponible.
- Adecuado para prototipos online.

Riesgos:

- Puede tener limitaciones en su plan gratuito.
- Requiere aprendizaje previo.
- Puede añadir dependencia externa al proyecto.

---

## Unity Netcode for GameObjects

Unity Netcode for GameObjects es otra posible opción para implementar el multijugador.

Podría utilizarse para:

- Sincronizar objetos.
- Enviar acciones entre cliente y servidor.
- Gestionar estado de red.
- Crear una arquitectura multijugador dentro del ecosistema Unity.

Ventajas:

- Integración oficial con Unity.
- Buena opción para proyectos desarrollados en Unity.
- Permite controlar la arquitectura de red.

Riesgos:

- Puede requerir más configuración inicial.
- El sistema de salas privadas puede necesitar servicios adicionales.
- Puede aumentar la complejidad técnica del proyecto.

---

## Unity Test Framework

Unity Test Framework será la herramienta prevista para realizar pruebas automatizadas dentro del proyecto.

Se utilizará para probar:

- Sistema de cartas.
- Reparto.
- Motor de reglas.
- Lances.
- Envites.
- Órdagos.
- Puntuación.
- Bots.
- Acciones inválidas.

Esta herramienta permitirá comprobar la lógica del juego sin depender siempre de pruebas manuales.

---

## GitHub

GitHub se utilizará como plataforma principal de control de versiones y documentación.

Se utilizará para:

- Guardar el repositorio del proyecto.
- Controlar ramas.
- Registrar commits.
- Gestionar versiones.
- Crear la Wiki del proyecto.
- Documentar GDD y TDD.
- Mantener el historial de desarrollo.

---

## Android Build Support

Android Build Support será necesario para exportar el proyecto desde Unity a dispositivos Android.

Se utilizará para:

- Generar APK.
- Probar el juego en móvil.
- Comprobar la interfaz táctil.
- Validar rendimiento en dispositivo real.

Será importante generar builds Android durante el desarrollo y no dejar esta parte únicamente para el final.

---

## Herramientas de depuración

Se podrán utilizar herramientas internas de Unity para depurar el proyecto.

Herramientas previstas:

- Console de Unity.
- Debug.Log.
- Escenas de prueba.
- Paneles de debug.
- Unity Profiler si fuese necesario.

Estas herramientas ayudarán a detectar errores en reglas, turnos, bots, networking y rendimiento.

---

## Criterios de elección

Antes de usar una librería externa se tendrán en cuenta los siguientes criterios:

- Compatibilidad con Unity.
- Compatibilidad con Android.
- Documentación disponible.
- Facilidad de uso.
- Coste o limitaciones gratuitas.
- Tiempo necesario para integrarla.
- Riesgo de dependencia externa.
- Utilidad real dentro del proyecto.

---

## Librerías descartadas inicialmente

En el alcance inicial no se plantea utilizar librerías externas para sistemas que pueden resolverse con código propio.

No se usarán inicialmente librerías externas para:

- Sistema de cartas.
- Motor de reglas.
- Evaluación de lances.
- Sistema de puntuación.
- Decisiones básicas de bots.
- Interfaz principal.

Estos sistemas se implementarán de forma propia para demostrar la lógica y arquitectura del proyecto.

---

## Riesgos

El uso de librerías externas puede generar algunos riesgos:

- Dependencia de documentación externa.
- Cambios de versión.
- Limitaciones gratuitas.
- Problemas de compatibilidad con Android.
- Tiempo extra de aprendizaje.
- Dificultad para depurar errores externos.

---

## Soluciones previstas

Para reducir estos riesgos:

- Se hará una prueba técnica antes de elegir la solución online definitiva.
- Se evitará añadir librerías innecesarias.
- Se documentará para qué se usa cada herramienta.
- Se mantendrá el motor de reglas independiente del networking.
- Se priorizarán herramientas conocidas o bien documentadas.
- Se comprobará la compatibilidad con Android desde fases tempranas.

---

## Conclusión

Las librerías externas de Mus TINKO se utilizarán únicamente cuando aporten una ventaja clara al proyecto.

La prioridad será mantener una arquitectura propia para las reglas, puntuación, bots e interfaz, utilizando herramientas externas principalmente para networking, testing, control de versiones y exportación a Android.