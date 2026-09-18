# TDD - Git y Ramas

## Introducción

Esta sección define la política de control de versiones de Mus TINKO. El proyecto utilizará Git y GitHub para organizar el desarrollo, guardar el historial de cambios, separar versiones estables de trabajo en progreso y evitar trabajar directamente sobre la versión final del proyecto.

El objetivo es mantener un flujo de trabajo claro, ordenado y fácil de revisar durante todo el desarrollo.

---

## Organización del repositorio

El repositorio contendrá el proyecto de Unity, la documentación básica, builds de prueba y archivos de configuración.

Estructura prevista:

- Assets/
- ProjectSettings/
- Packages/
- Documentation/
- Builds/
- README.md
- .gitignore

La documentación principal del proyecto se organizará en la Wiki de GitHub, mientras que el repositorio contendrá el proyecto técnico en Unity.

---

## Ramas principales

El proyecto utilizará dos ramas principales:

| Rama | Función |
|---|---|
| main | Versión estable del proyecto |
| develop | Versión de desarrollo activa |

---

## Rama main

La rama main contendrá las versiones estables del proyecto.

Solo se subirán a main versiones probadas y funcionales.

Se utilizará para:

- Entregas importantes.
- Builds estables.
- Versiones preparadas para evaluación.
- Milestones del proyecto.

No se trabajará directamente sobre main salvo en casos excepcionales.

---

## Rama develop

La rama develop contendrá la versión activa de desarrollo.

Las nuevas features se integrarán primero en develop. Cuando una versión sea estable, se podrá pasar a main.

Se utilizará para:

- Desarrollo general.
- Integración de sistemas.
- Pruebas de conjunto.
- Preparación de nuevas versiones.

---

## Ramas de features

Cada sistema nuevo se desarrollará en una rama separada.

Las ramas de features saldrán desde develop y volverán a develop cuando estén terminadas y probadas.

Ejemplos:

- feature/card-system
- feature/rules-engine
- feature/turn-manager
- feature/bet-system
- feature/score-system
- feature/bot-ai
- feature/private-rooms
- feature/reconnection
- feature/mobile-ui

---

## Ramas de corrección

Las ramas de corrección se usarán para arreglar errores concretos.

Ejemplos:

- fix/card-duplicate-error
- fix/invalid-turn-action
- fix/score-calculation
- fix/reconnection-state
- fix/lobby-player-count

Estas ramas también saldrán normalmente desde develop.

---

## Ramas de documentación

Las ramas de documentación se podrán usar cuando haya cambios importantes en la Wiki, README o documentos del proyecto.

Ejemplos:

- docs/gdd-update
- docs/tdd-networking
- docs/testing-plan
- docs/git-workflow

---

## Convención de commits

Los commits deberán ser claros y describir qué cambio se ha realizado.

Se intentará escribir mensajes cortos y entendibles.

Ejemplos:

- Add card system
- Add deck shuffle
- Fix duplicate cards after discard
- Add basic rules engine
- Fix turn validation
- Update lobby UI
- Add bot decision system
- Add reconnection state

---

## Prefijos de commits

Para mantener el historial más ordenado, se podrán usar prefijos simples:

| Prefijo | Uso |
|---|---|
| Add | Añadir un sistema o funcionalidad |
| Fix | Corregir un error |
| Update | Modificar o mejorar algo existente |
| Remove | Eliminar código o archivos |
| Refactor | Reorganizar código sin cambiar comportamiento |
| Docs | Cambios de documentación |
| Test | Cambios relacionados con pruebas |

Ejemplos:

- Add rules engine structure
- Fix invalid bet validation
- Update mobile UI layout
- Remove unused test scene
- Refactor score manager
- Docs update TDD networking
- Test add scoring tests

---

## Pull Requests

Los Pull Requests se utilizarán para integrar ramas de trabajo en develop o versiones estables en main.

Cada Pull Request deberá incluir:

- Resumen del cambio.
- Sistemas afectados.
- Pruebas realizadas.
- Problemas conocidos, si existen.

Estructura prevista:

| Sección | Contenido |
|---|---|
| Resumen | Explicación breve del cambio |
| Sistemas afectados | Rules, UI, Network, Bots, etc. |
| Pruebas realizadas | Tests manuales o automáticos |
| Problemas conocidos | Errores pendientes o limitaciones |

---

## Reglas antes de hacer merge

Antes de fusionar una rama, se comprobará:

- Que el proyecto abre correctamente en Unity.
- Que no hay errores importantes en consola.
- Que la feature no rompe sistemas existentes.
- Que el código sigue la organización prevista.
- Que se han realizado pruebas básicas.
- Que la rama está actualizada con develop cuando sea posible.

---

## Flujo de trabajo

El flujo de trabajo general será:

1. Crear una rama desde develop.
2. Desarrollar una feature o corrección concreta.
3. Hacer commits pequeños y claros.
4. Probar el cambio.
5. Crear un Pull Request.
6. Revisar los cambios.
7. Fusionar la rama en develop.
8. Probar la versión integrada.
9. Fusionar en main solo cuando sea una versión estable.

---

## Ejemplo de flujo

Ejemplo para desarrollar el motor de reglas:

1. Crear la rama feature/rules-engine.
2. Implementar la validación básica de acciones.
3. Hacer commits claros.
4. Probar acciones como Mus, No hay Mus, Envidar y Quiero.
5. Crear un Pull Request hacia develop.
6. Comprobar que funciona con el resto del proyecto.
7. Fusionar en develop.
8. Pasar a main cuando la versión sea estable.

---

## Versionado

Las versiones estables se marcarán con números de versión.

| Versión | Contenido previsto |
|---|---|
| v0.1 | Sistema básico de cartas |
| v0.2 | Motor de reglas local |
| v0.3 | Flujo de partida local |
| v0.4 | Bots básicos |
| v0.5 | Salas privadas online |
| v0.6 | Sistema de reconexión |
| v0.7 | Testing y corrección de errores |
| v1.0 | Vertical slice final |

---

## Consideraciones para Unity

Al ser un proyecto de Unity, se utilizará un archivo .gitignore adecuado para evitar subir archivos generados automáticamente.

No se subirán carpetas como:

- Library/
- Temp/
- Logs/
- obj/
- Archivos de caché
- Configuraciones personales del usuario

Sí se subirán carpetas importantes como:

- Assets/
- ProjectSettings/
- Packages/

---

## Seguridad y copias

GitHub también servirá como copia de seguridad del proyecto.

Para reducir riesgos:

- Se harán commits frecuentes.
- Se subirán cambios regularmente.
- Las features importantes se desarrollarán en ramas separadas.
- Las versiones estables se guardarán en main.
- Las builds importantes se asociarán a versiones concretas.

---

## Conclusión

La política de Git y ramas de Mus TINKO permitirá mantener el proyecto organizado durante el desarrollo.

El uso de main, develop, ramas de feature, ramas de fix, commits claros y Pull Requests ayudará a reducir errores, mantener un historial limpio y facilitar la entrega de versiones estables.