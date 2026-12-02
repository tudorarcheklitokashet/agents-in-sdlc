---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados definidos en archivos Markdown dentro de `.github/agents`. Cada agente puede incorporar un nombre, una descripción y instrucciones centradas en un dominio.

En este ejercicio:

- revisarás el agente personalizado de accesibilidad;
- utilizarás ese agente en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente

1. Crea una rama nueva para el trabajo de accesibilidad:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Revisa el frontmatter `name` y `description`.
4. Revisa sus responsabilidades principales, mejores prácticas, ejemplos y errores frecuentes.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

## Usa el agente

1. Abre Copilot Chat y selecciona **New Chat**.
2. Selecciona **Accessibility agent** en el selector de agentes.
3. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Revisa cada cambio antes de conservarlo.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
