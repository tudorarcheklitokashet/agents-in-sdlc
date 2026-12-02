---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

El agente en la nube de GitHub Copilot puede realizar tareas en segundo plano, actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de extracción provisional lista para que una persona la revise.

Explorarás:

- cómo personalizar el entorno;
- cómo delimitar las tareas;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir deuda técnica y mejorar el catálogo. Crearás una incidencia para añadir documentación TSDoc y otra para mostrar juegos relacionados.

## Importancia de las instrucciones bien acotadas

No existe una solución automática: las tareas deben describirse con claridad. Consulta las [buenas prácticas del agente en la nube][cloud-agent-best-practices] y trata al agente como a un compañero de programación con tareas por etapas.

## Prepara el entorno

Revisa `.github/copilot-instructions.md` y `.github/instructions/unit-tests.instructions.md` antes de asignar trabajo. El agente encontrará las normas de TypeScript, TSDoc y pruebas.

Cloud agent utiliza GitHub Actions como entorno. El archivo `.github/workflows/copilot-setup-steps.yml` puede preparar Node.js, dependencias, navegadores Playwright y la base de datos.

## Crea una incidencia

1. En tu repositorio, abre **Issues** y selecciona **New issue**.
2. Crea una incidencia titulada `Code lacks documentation`.
3. Describe que se deben añadir comentarios TSDoc a funciones y métodos donde aporten claridad.
4. Selecciona **Assign to Copilot**.
5. Abre la solicitud de extracción creada y espera a que termine la sesión.

[previous-lesson]: ../1-custom-instructions/
[cloud-agent-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks
