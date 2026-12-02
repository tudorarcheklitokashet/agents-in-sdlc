---
title: "Ejercicio 5 - Supervisa y gestiona agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En Copilot Chat puedes supervisar cada llamada a herramientas y cada modificación de archivo. Puedes aceptar o deshacer cambios individuales y dirigir la conversación con nuevas indicaciones.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás las modificaciones propuestas;
- dirigirás la sesión para añadir un modo claro.

## Supervisa el progreso

1. Vuelve a la vista de Copilot Chat.
2. Observa las lecturas de archivos, los comandos y las modificaciones propuestas.
3. Selecciona **Keep** para aceptar un cambio o **Undo** para revertirlo.
4. Si una herramienta solicita permisos, aprueba solo las operaciones que estés dispuesto a autorizar.

## Añade el modo claro

Con el modo de alto contraste implementado, envía la siguiente indicación:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revisa los nuevos cambios y utiliza **Keep** o **Undo** según corresponda.

## Revisa el conjunto de cambios

1. Abre **Source Control** en VS Code.
2. Revisa los archivos modificados.
3. Comprueba los atributos ARIA, la navegación con teclado, el HTML semántico y la persistencia en el almacenamiento local.
4. Cuando estés satisfecho, confirma los cambios.

[previous-lesson]: ../4-custom-agents/
