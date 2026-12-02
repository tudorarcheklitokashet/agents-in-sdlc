---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Revisa el trabajo

Has pedido a Copilot que complete varias mejoras. Ahora revisarás el código generado para la documentación, los juegos relacionados y las funciones de accesibilidad.

## Seguridad

El agente en la nube realiza las tareas de forma asincrónica y cuenta con restricciones de seguridad: solo tiene permiso de escritura sobre la rama que utiliza, se ejecuta en un entorno efímero de GitHub Actions y requiere aprobación humana para determinados flujos de trabajo.

## Revisa la documentación

1. Abre la solicitud de extracción generada por Copilot.
2. Selecciona **Files changed** y revisa los comentarios TSDoc, las convenciones TypeScript y los encabezados.
3. Comprueba si hay flujos de trabajo esperando aprobación y selecciona **Approve and run workflows**.
4. Espera a que terminen las comprobaciones.

## Solicita cambios

Puedes comentar en la solicitud de extracción o incluir comentarios en línea y etiquetar a **@copilot**. Por ejemplo, puedes pedir que:

- se añadan encabezados a los archivos;
- se incorporen comentarios TSDoc;
- se cree un README para describir la estructura de Astro.

Después, selecciona **View Session** para seguir el trabajo. Revisa el nuevo compromiso y continúa iterando hasta estar satisfecho. Convierte la solicitud de extracción de borrador en lista para revisión y luego fusiónala.

[previous-lesson]: ../4-managing-agents/
