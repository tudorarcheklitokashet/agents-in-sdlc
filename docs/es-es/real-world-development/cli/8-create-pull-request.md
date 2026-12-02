---
title: "Lección 8 - Crea y fusiona la solicitud de extracción"
description: "Revisa el filtrado, las instrucciones, la actualización de habilidad, el perfil de QA y las pruebas, y después crea una solicitud de extracción y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de habilidad, el perfil de aseguramiento de calidad y las pruebas están guardados en una rama. Ahora revisarás todos esos elementos y abrirás una solicitud de extracción. Ya fusionaste manualmente la solicitud de valoración; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la habilidad y el agente de QA en varias solicitudes de extracción. Para simplificar el taller, hemos mantenido todo el flujo en una conversación y una rama.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de extracción. Cuando lo habilitas, Copilot resuelve los elementos que bloquean la solicitud: corrige las comprobaciones de integración continua fallidas, responde a comentarios de revisión y rebasea cuando sea necesario. Después habilita la fusión automática si el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad, pero debes revisar el trabajo y decidir si está listo antes de habilitarlo.

## Utiliza Agent Merge

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud de extracción con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua. Cuando todo termine correctamente, realizará la fusión.
7. Comprueba el mensaje de Copilot, que debe indicar algo parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones necesarias, protección de ramas, colas de fusión, ajustes del repositorio ni permisos ausentes. Si queda bloqueado, lee el motivo y realiza manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora la gestión de solicitudes de extracción.

A continuación, [explorarás comandos de barra útiles de Copilot CLI][next-lesson] para contexto, modelos, sesiones compartidas y delegación opcional a la nube.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
