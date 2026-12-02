---
title: "Lección 5 - Personaliza y utiliza una habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato de su informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo. Ya hemos validado manualmente que el código funciona y hemos utilizado archivos de instrucciones para que siga nuestros estándares. Pero también tenemos pruebas, lint y el resto de las partes de la integración continua (CI).

Las **habilidades de agente** son adecuadas para este tipo de tareas. Una habilidad permite a Copilot comprender cómo ejecutar operaciones repetibles. Las habilidades viven en `.github/skills` o, de forma global, en `~/.copilot/skills`. Una habilidad contiene un archivo `SKILL.md` con frontmatter YAML:

```yaml
---
name: make-contribution
description: All changes to code must follow the guidance documented in the repository. Before any issue is filed, branch is made, commits generated, or pull request (or PR) created, a search must be done to ensure the right steps are followed. Whenever asked to create an issue, commit messages, to push code, or create a PR, use this skill so everything is done correctly.
---
```

Las habilidades también pueden incluir scripts, recursos y material de referencia. La estructura completa se describe en la [especificación de Agent Skills][agent-skills-spec].

> [!TIP]
> Las habilidades se cargan bajo demanda. El agente decide cuál utilizar a partir del campo `description`; una descripción clara y específica marca la diferencia.

[agent-skills-repo]: https://github.com/agentskills/agentskills
[agent-skills-spec]: https://agentskills.io/specification

En esta lección:

- explorarás la habilidad existente `quality-checks`;
- personalizarás el formato de sus resultados;
- recargarás y ejecutarás la habilidad.

## Escenario

## Explora la habilidad

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md`.
2. Lee `name` y `description`.
3. Lee las instrucciones y observa cómo guían las pruebas y el lint.
4. Comprueba que la habilidad todavía no contiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de modificarla

1. Vuelve a la conversación de filtrado en el modo Interactivo.
2. Utiliza la indicación:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el informe final.

## Personaliza el informe

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Añade al final:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. Guarda el archivo.

## Ejecuta la habilidad actualizada

1. Introduce `/skills reload`.
2. Utiliza exactamente la misma indicación:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Compara el nuevo informe con el anterior.

## Resumen y siguientes pasos

Has personalizado y utilizado una habilidad de agente. Ese cambio acompañará al filtrado en la solicitud de extracción de la funcionalidad. A continuación, permitirás que Copilot interactúe con el sitio directamente mediante [el servidor MCP de Playwright][next-lesson].

## Recursos

- [Acerca de las habilidades de agente][about-agent-skills]
- [Especificación de Agent Skills][agent-skills-spec]
- [Repositorio de Agent Skills][agent-skills-repo]
- [Habilidades de agente en awesome-copilot][awesome-copilot-skills]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[about-agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[awesome-copilot-skills]: https://github.com/github/awesome-copilot/tree/main/skills
