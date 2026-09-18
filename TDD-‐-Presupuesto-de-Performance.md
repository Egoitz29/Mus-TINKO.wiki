# TDD - Presupuesto de Performance

## Introducción

Esta sección define el presupuesto de performance de Mus TINKO. El objetivo es establecer límites y referencias técnicas para que el proyecto funcione correctamente en dispositivos Android.

Al tratarse de un juego de cartas por turnos, Mus TINKO no requiere una carga gráfica elevada. Sin embargo, sí necesita una interfaz fluida, tiempos de carga bajos, estabilidad online y un consumo razonable de recursos.

---

## Objetivo

El presupuesto de performance servirá como guía para tomar decisiones técnicas durante el desarrollo.

Se buscará que el proyecto sea:

- Ligero.
- Estable.
- Fluido en Android.
- Fácil de cargar.
- Cómodo en pantalla móvil.
- Capaz de mantener una partida online sin errores graves.

---

## Rendimiento objetivo

El objetivo inicial será que el juego funcione de forma estable en dispositivos Android de gama media.

Objetivos previstos:

| Elemento | Objetivo |
|---|---|
| FPS objetivo | 30 FPS estables como mínimo |
| FPS recomendado | 60 FPS si el dispositivo lo permite |
| Tiempo de carga inicial | Inferior a 10 segundos |
| Tiempo de cambio de pantalla | Inferior a 3 segundos |
| Peso de APK inicial | Mantenerlo lo más bajo posible |
| Consumo de red | Bajo, al ser un juego por turnos |
| Uso de memoria | Controlado, sin escenas pesadas |

---

## Justificación del rendimiento

Mus TINKO no tendrá escenarios 3D complejos, físicas avanzadas ni grandes cantidades de objetos en movimiento.

La carga principal del proyecto estará en:

- Interfaz.
- Lógica de reglas.
- Sistema online.
- Gestión de estados.
- Bots.
- Sincronización de partida.

Por ello, el rendimiento se centrará más en estabilidad, tiempos de respuesta y claridad de interfaz que en optimización gráfica avanzada.

---

## Interfaz

La interfaz será uno de los elementos más importantes del proyecto.

Objetivos de rendimiento de UI:

- Los botones deben responder sin retraso perceptible.
- Las cartas deben mostrarse correctamente.
- Los cambios de fase deben actualizarse rápido.
- Los paneles no deben bloquear la experiencia.
- La interfaz debe adaptarse bien a pantalla móvil.

Se evitará crear y destruir elementos de UI constantemente si puede resolverse activando, desactivando o reutilizando elementos existentes.

---

## Networking

El sistema online deberá mantener un consumo de red bajo.

Al ser un juego por turnos, no será necesario enviar información cada frame. Solo se enviarán eventos concretos.

Datos enviados normalmente:

- Acción del jugador.
- Cambio de fase.
- Cambio de turno.
- Resultado de lance.
- Actualización de puntuación.
- Estado de conexión.
- Mensajes de sala.

Esto permitirá reducir el tráfico de red y disminuir el riesgo de problemas de sincronización.

---

## Cartas y recursos visuales

Los recursos visuales deberán mantenerse ligeros.

Medidas previstas:

- Usar sprites optimizados.
- Evitar texturas innecesariamente grandes.
- Reutilizar prefabs de cartas.
- Mantener una interfaz simple.
- Evitar animaciones pesadas.
- Comprimir recursos cuando sea necesario.

---

## Escenas

El proyecto tendrá escenas sencillas y separadas según necesidad.

Escenas previstas:

- MainMenu
- Lobby
- GameScene
- Test_Cards
- Test_Rules
- Test_Bots
- Test_Network

Las escenas de prueba se usarán durante el desarrollo, pero no necesariamente formarán parte de la build final.

---

## Carga de datos

Los datos del juego serán ligeros, ya que estarán formados principalmente por cartas, jugadores, puntuación y estados de partida.

Datos principales:

- Lista de cartas.
- Manos de jugadores.
- Estado de partida.
- Fase actual.
- Turno actual.
- Puntuación.
- Estado de envites.
- Estado de conexión.

No se espera una carga elevada de memoria.

---

## Bots

Los bots deberán tomar decisiones simples para evitar cálculos innecesarios.

El bot básico se centrará en:

- Evaluar su mano.
- Comprobar fase actual.
- Elegir una acción válida.
- Enviar la acción al motor de reglas.

No se plantea una IA pesada ni aprendizaje automático dentro del alcance inicial.

---

## Logs y depuración

Durante el desarrollo se usarán logs para comprobar el funcionamiento del proyecto.

Sin embargo, en builds más estables se reducirá el exceso de mensajes para evitar ruido y posibles pérdidas de rendimiento.

Se podrán usar logs para:

- Fases de partida.
- Acciones de jugadores.
- Validación de reglas.
- Decisiones de bots.
- Desconexiones.
- Reconexiones.
- Errores online.

---

## Riesgos de performance

Riesgos principales:

| Riesgo | Impacto | Solución prevista |
|---|---|---|
| UI poco optimizada | Medio | Reutilizar elementos y evitar exceso de paneles activos |
| Exceso de logs | Bajo/Medio | Reducir logs en versiones estables |
| Problemas en Android | Medio | Crear builds durante el desarrollo |
| Errores de red | Alto | Enviar solo eventos necesarios |
| Recursos visuales pesados | Medio | Usar sprites optimizados |
| Escenas mal organizadas | Medio | Separar escenas y limpiar objetos innecesarios |

---

## Pruebas de rendimiento

Se realizarán pruebas para comprobar:

- FPS en Android.
- Tiempo de carga.
- Respuesta de botones.
- Cambio entre pantallas.
- Funcionamiento del lobby.
- Estabilidad durante una partida.
- Consumo básico de red.
- Errores en consola.
- Comportamiento tras desconexión.

---

## Criterios de éxito

El presupuesto de performance se considerará cumplido si:

- El juego funciona de forma fluida en Android.
- La interfaz responde correctamente.
- Las cartas y botones se ven con claridad.
- Las partidas no se bloquean por problemas de rendimiento.
- El consumo de red se mantiene bajo.
- Las builds se ejecutan correctamente fuera del editor.
- No hay errores críticos en consola durante el flujo principal.

---

## Conclusión

El presupuesto de performance de Mus TINKO se centra en estabilidad, claridad y fluidez en Android.

Aunque el proyecto no requiere gráficos avanzados, sí necesita una base técnica sólida para mantener partidas online, gestionar estados, actualizar la interfaz y permitir una experiencia cómoda en dispositivos móviles.