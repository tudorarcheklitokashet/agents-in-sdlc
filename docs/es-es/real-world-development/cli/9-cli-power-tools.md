---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente tareas a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como toda buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con ella. Estos comandos permiten acceder a funciones avanzadas, información interna y opciones de configuración adicionales. Ya has utilizado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás algunos más.

En esta lección:

- utilizarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- utilizarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto de Copilot CLI

En tareas grandes o complejas puedes alcanzar el límite de contexto del modelo. Copilot CLI compacta automáticamente la conversación y puedes inspeccionarla o compactarla tú mismo.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si aún no está abierto.
2. Introduce `/context`.
3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación con `/compact`.
5. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Utiliza `/compact` para elegir el momento. Usa `/clear` o `/new` cuando cambies a una tarea distinta y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen diferentes puntos fuertes y preferencias. Copilot CLI permite listar y seleccionar el modelo que quieras utilizar.

1. Introduce `/model`.
2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` de tu versión instalada.
2. Si quieres compartir la sesión, elige el destino adecuado, como `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo o publicarlo. Las exportaciones pueden incluir indicaciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no quiera compartir.

## Opcional: amplía el trabajo o delega

El taller principal ya está completo. Copilot CLI también incluye:

- `/fleet`, que divide subtareas independientes entre subagentes y las ejecuta en paralelo;
- `/worktree`, que crea un worktree aislado para una tarea separada;
- `/delegate`, que envía una tarea al agente de Copilot en la nube.

Estos comandos son opcionales porque pueden crear worktrees o trabajo remoto adicional. Antes de probarlos, inicia una tarea nueva y bien definida y revisa el resultado mediante el flujo habitual.

## Resumen y próximos pasos

Has utilizado comandos de barra para configurar Copilot CLI, compartir sesiones y ver qué ocurre internamente. Ahora [cerrarás el recorrido con una revisión][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
