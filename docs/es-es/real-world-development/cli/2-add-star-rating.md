---
title: "Lección 2 - Añade valoraciones con estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y fusionarlo como primera solicitud de extracción."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, ha llegado el momento de realizar tu primer cambio en el proyecto. Lo mantendremos pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de juego de la página principal aún no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de extracción.

En esta lección:

- iniciarás una conversación de Copilot centrada en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para confirmar el cambio en un navegador reenviado;
- abrirás y fusionarás tu primera solicitud de extracción.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas y esta ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como calentamiento, harás que el agente muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot con:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Utiliza esta indicación para solicitar el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, localiza los archivos utilizados para mostrar los detalles del juego y crea el código necesario.

## Revisa la diferencia

Todas las modificaciones generadas por IA deben revisarse antes de fusionarlas, incluso las pequeñas.

1. Introduce `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta muestra la valoración numérica cuando está presente y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones ejecutadas por Copilot y pídele que corrija los fallos.
5. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.

> [!NOTE]
> Como todas las herramientas de IA generativa, Copilot es probabilístico, no determinista. Revisa el comportamiento en lugar de esperar una implementación exacta concreta.

## Comprueba los cambios

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Abrir en el navegador**.
3. Comprueba que las tarjetas muestran las valoraciones sobre cinco.
4. Pide a Copilot que detenga el servidor que inició:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y fusiona tu primera solicitud de extracción

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía la confirmación existente y muestra la URL de la solicitud de extracción.
3. Abre la solicitud de extracción y revisa los archivos modificados y las comprobaciones.
4. Cuando esté lista, selecciona **Merge pull request** y confirma la fusión.
5. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
6. Actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

¡Has enviado tu primer cambio con GitHub Copilot CLI! Has iniciado una conversación centrada, realizado un cambio pequeño, revisado la diferencia y abierto tu primera solicitud de extracción.

A continuación, [comenzarás desde la incidencia de filtrado y utilizarás los modos Plan y Autónomo][next-lesson] para crear una funcionalidad más amplia.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
