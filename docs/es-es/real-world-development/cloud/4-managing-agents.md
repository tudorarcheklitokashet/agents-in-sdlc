---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente en la nube puede trabajar de forma asincrónica y autónoma, pero conviene supervisar sus tareas. La [página de agentes][agents-page] permite ver todas las tareas, las operaciones realizadas y las solicitudes de extracción abiertas.

En este ejercicio:

- explorarás la página de agentes;
- dirigirás una sesión activa para solicitar más funcionalidad.

## Revisa las tareas

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas asignadas y sus estados.
3. Selecciona una tarea activa para ver los pasos de configuración y ejecución.
4. Utiliza el panel derecho para revisar la solicitud de extracción y los archivos modificados.

## Dirige una sesión

Cuando el agente esté trabajando en el modo de alto contraste, pide que también añada un modo claro:

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

El agente incorporará la solicitud a su flujo.

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
