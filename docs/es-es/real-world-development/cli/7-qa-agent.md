---
title: "Lección 7 - Crea y utiliza un agente de QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás estas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de aseguramiento de calidad;
- seleccionarás el agente de QA y revisarás sus resultados frente a la incidencia de filtrado.

## Qué es un agente personalizado

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. Aquí definirás un rol de QA en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones utilizadas hasta ahora tienen funciones distintas: las instrucciones del repositorio describen los estándares del equipo, la habilidad `quality-checks` empaqueta comprobaciones repetibles, Playwright MCP proporciona herramientas de navegador y el perfil de QA indica cómo utilizar estas capacidades para evaluar los requisitos y comunicar los resultados.

## Crea el perfil de QA

Antes de abrir la solicitud de extracción de la funcionalidad, pide al agente predeterminado que cree un perfil reutilizable de QA.

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Inspecciona el perfil

Antes de usar el nuevo agente, revisa su perfil para confirmar que Copilot ha capturado el flujo de QA previsto y sus límites.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Revisa el frontmatter. `description` es obligatorio; `name` es opcional, pero ayuda a mostrar un nombre claro.
3. Confirma que QA comienza desde los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que presenta evidencia, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre solicitudes de extracción.

## Ejecuta QA frente a la incidencia

Reanuda la misma conversación de filtrado después de crear el perfil y selecciona QA.

1. Activa el agente con:

   ```plaintext
   /agent QA
   ```

2. Pide al agente de QA que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe que proporciona el agente.

## Resumen y próximos pasos

Has añadido un rol especializado reutilizable al flujo de trabajo y revisado su trabajo. Ahora [reunirás los cambios en una solicitud de extracción de funcionalidad y utilizarás Agent Merge][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
