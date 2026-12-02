---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o dominios concretos del flujo de desarrollo. Un agente se define en Markdown dentro de `.github/agents` y puede incorporar instrucciones, prácticas y patrones reutilizables.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad;
- asignarás una tarea a ese agente.

## Revisa el agente de accesibilidad

1. Abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter con los campos `name` y `description`.
3. Revisa sus responsabilidades principales, prácticas de accesibilidad y ejemplos.

## Crea y asigna una incidencia

1. Abre **Issues** y crea una incidencia titulada `Add high contrast mode to website`.
2. Describe que se necesita un interruptor persistente en el almacenamiento local del navegador.
3. Selecciona **Assign to Copilot**.
4. Elige **Accessibility agent** en la lista de agentes personalizados y selecciona **Assign**.

El agente trabajará en segundo plano y abrirá una solicitud de extracción.

## Próximos pasos

[Supervisa y dirige la sesión][next-lesson].

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
