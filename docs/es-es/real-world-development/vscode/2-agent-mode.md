---
title: "Ejercicio 2 - Añade funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El modo agente permite a Copilot actuar de forma más autónoma dentro del IDE: explora el proyecto, identifica archivos, realiza cambios coordinados, ejecuta tareas y corrige errores detectados.

En este ejercicio:

- utilizarás el modo agente para implementar el filtrado;
- crearás cambios coordinados en la interfaz, los datos y las pruebas;
- revisarás los cambios antes de fusionarlos.

## Escenario

La lista de juegos crece y quieres permitir el filtrado por categoría y editor. Ya creaste el auxiliar de editores en el ejercicio anterior. Ahora Copilot completará el trabajo restante en la capa de datos, la interfaz y las pruebas.

## Ejecuta el sitio

1. Vuelve a tu codespace y confirma que estás en `main`.
2. Crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Abre el servidor local indicado por Astro.

## Implementa el filtrado

Abre Copilot Chat, selecciona **Agent** y pide que complete la funcionalidad de filtrado basándose en la incidencia y en el auxiliar de editores existente.

Revisa los cambios propuestos antes de mantenerlos. Comprueba la capa de datos, la interfaz y las pruebas.

> [!NOTE]
> El modo agente trabaja dentro del IDE y permite ciclos de retroalimentación rápidos. El agente en la nube trabaja de forma asincrónica mediante incidencias y solicitudes de extracción.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
