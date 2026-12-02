---
title: "Ejercicio 3 - Prueba la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Antes de abrir una solicitud de extracción, confirma que la funcionalidad de filtrado funciona en el navegador. Conectarás el servidor MCP de Playwright y permitirás que Copilot controle un navegador real.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP);
- añadirás el servidor MCP de Playwright al espacio de trabajo;
- pedirás a Copilot que pruebe el filtrado;
- publicarás la rama y abrirás una solicitud de extracción.

## Configura MCP

Abre `.vscode/mcp.json`. El proyecto ya incluye el servidor `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

Añade el servidor `playwright`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo y permite que VS Code inicie la configuración.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia: revisa su código fuente, verifica el editor y considera las implicaciones de seguridad.

## Prueba la funcionalidad

Pide a Copilot que inicie la aplicación y utilice Playwright para probar los filtros y sus combinaciones. Revisa el informe y permite que Copilot corrija fallos reales.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
