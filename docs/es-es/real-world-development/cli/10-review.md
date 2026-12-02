---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de extracción, las personalizaciones reutilizables y recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo de Tailspin Toys. Has:

- preparado un Codespace e instalado Copilot CLI;
- añadido valoraciones con estrellas y fusionado la primera solicitud de extracción;
- construido el filtrado desde una incidencia con los modos Plan, Autónomo e Interactivo;
- aplicado instrucciones personalizadas y actualizado la habilidad `quality-checks`;
- configurado Playwright MCP y usado un navegador real;
- creado un agente personalizado de QA;
- revisado la solicitud de extracción completa y autorizado Agent Merge;
- explorado comandos de barra para contexto, modelos, sesiones compartidas y delegación.

## Lo que has construido

El taller tiene dos hitos mediante solicitudes de extracción:

1. **Valoraciones con estrellas**: muestra `starRating` y el estado «sin valorar» en las tarjetas.
2. **Flujo de filtrado y calidad**: implementa el filtrado, actualiza las instrucciones, personaliza `quality-checks`, crea un perfil de QA e incluye las pruebas asociadas.

## Distintos tipos de comprobación

Has comprobado el código mediante pruebas automatizadas, inspección en el navegador y la exploración del navegador realizada por Copilot con MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas.

Las pruebas nuevas deben cubrir lagunas reales. Una ejecución de QA que no requiere nuevas pruebas puede ser correcta. Revisa el código y la evidencia antes de autorizar una fusión.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot condicionan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones y ajústalas a las necesidades de tu equipo.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para preparar el enfoque, **Interactivo** para mantener el control sobre cambios concretos y **Autónomo** para tareas bien acotadas.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente qué quieres crear, por qué y cómo cambia significativamente el resultado.

## Próximos pasos

La mejor forma de mejorar con una herramienta es seguir utilizándola. Úsala en código de producción, en proyectos personales y en esa pequeña aplicación que llevas años pensando crear. Comparte lo aprendido con tu equipo y aprende de sus experiencias.

Puedes continuar con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación][app] o el [taller del agente en la nube][cloud].

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
