---
title: "Lección 4 - Orienta a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código del filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma determinada, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo qué código quieres, sino cómo debe estructurarse.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos de ámbito de ruta llegan al agente;
- actualizarás el archivo de instrucciones para garantizar el cumplimiento de los estándares de programación;
- comprobarás el impacto de los archivos de instrucciones.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que comprenda mejor tu estilo y requisitos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en todas las solicitudes del repositorio. Debe contener información global del proyecto.
- `.github/instructions/*.instructions.md`, que proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos de instrucciones

1. Vuelve a tu Codespace.
2. Abre `.github/copilot-instructions.md` desde el editor de Codespaces, no desde el terminal.
3. Revisa la descripción del proyecto y las directrices de programación. Estas instrucciones se aplican a todas las interacciones con Copilot en el repositorio.
4. Abre `.github/instructions` y explora los archivos correspondientes a Astro, Drizzle, pruebas y otros componentes.
5. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que determina qué archivos reciben esas instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus referencias a otros archivos y ejemplos del proyecto.

## Actualiza las instrucciones

Modifica `.github/copilot-instructions.md` para exigir comentarios TSDoc en el nuevo código TypeScript.

1. Localiza la sección titulada **Code formatting guidance**, aproximadamente en la línea 35.
2. Añade como último punto:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## Utiliza la orientación actualizada

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique la nueva orientación:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Confirma que los comentarios TSDoc nuevos explican el código con precisión.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu funcionalidad.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para ejecutar de forma coherente el lint y las pruebas.

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
