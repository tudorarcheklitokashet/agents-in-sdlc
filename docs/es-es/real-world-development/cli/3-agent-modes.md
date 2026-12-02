---
title: "Lección 3 - Modos de agente: Plan y Autónomo"
description: "Utiliza Plan para acordar un enfoque, Autónomo para crear el filtrado desde una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Hemos comenzado añadiendo una pequeña funcionalidad al proyecto. Los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está preparado para integrarse con el flujo de trabajo existente de una organización y ayudarnos a construir lo correcto de la manera adecuada.

En esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la funcionalidad en el modo Autónomo;
- revisarás el código;
- validarás la funcionalidad manualmente en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan acotar los juegos por categoría y editor. La incidencia del trabajo pendiente describe la funcionalidad, pero detalles como la combinación de categorías requieren acuerdo antes de programar. Utilizarás el modo Plan para resolver estas decisiones y luego autorizarás una implementación limitada con Autónomo.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactivo**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autónomo**: el agente trabaja de forma autónoma, escribiendo código, ejecutando pruebas y repitiendo el trabajo hasta terminar la tarea.

Comienza en el modo Plan, revisa el plan y utiliza Autónomo para implementarlo.

## Empieza desde la incidencia

1. Vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.
2. Confirma que la solicitud de extracción de las valoraciones está fusionada.
3. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Utiliza las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
8. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

La indicación empezará por `#7` o un número similar. El símbolo `#` permite incorporar una incidencia o solicitud de extracción de GitHub al contexto.

## Planifica la funcionalidad de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa las preguntas que Copilot pueda formular sobre el filtrado y responde según tus preferencias.
4. Pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliar el plan.
5. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Autoriza Autónomo

Con el plan escrito y revisado, llega el momento de implementarlo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción de nombre similar de tu versión instalada.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot continúa el plan, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot indica que faltan dependencias o hay un conflicto de puertos, resuelve el problema antes de dar por superadas las comprobaciones.

## Revisa y comprueba la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactivo.
2. Introduce `/diff` e inspecciona la implementación y las pruebas del filtrado.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los fallos.

## Explora la funcionalidad nueva

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Abrir en el navegador**.
3. Prueba el filtrado por categoría y editor, así como las combinaciones acordadas.
4. Confirma que el restablecimiento y los resultados vacíos coinciden con la incidencia y tus decisiones.
5. Pide a Copilot que detenga el servidor de desarrollo.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad. Ahora profundizarás en las prácticas documentadas mediante las [instrucciones personalizadas][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
