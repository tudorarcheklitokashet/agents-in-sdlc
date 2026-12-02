---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de extracción y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale al Space Quiz un espacio público desplegándolo con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar el despliegue, pero tú sigues siendo responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección:

- pedirás a Copilot que configure un despliegue de GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de extracción antes de fusionarla;
- seguirás el despliegue y comprobarás el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de un solo archivo con GitHub Pages lo hace accesible desde una URL pública, sin añadir un servidor ni una dependencia de ejecución.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de extracción puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta indicación. Con **Aprobar todo**, no esperes un aviso de confirmación separado.

En la sesión de la aplicación Copilot de `space-quiz`, envía esta indicación:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de extracción

1. Confirma que el README se añade solo si el repositorio aún no tiene uno.
2. Revisa los cambios de la solicitud de extracción, incluidos los pasos de compilación y despliegue del flujo de trabajo, sus activadores y permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una solicitud de extracción sin fusionar.
4. Solicita las correcciones necesarias y revisa la diferencia actualizada. Espera a que superen las comprobaciones necesarias antes de autorizar la fusión.

## Autoriza la fusión y el despliegue

> [!WARNING]
> La siguiente indicación autoriza al agente a fusionar la solicitud de extracción revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de extracción. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de extracción que hayas revisado y envía esta indicación independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de extracción fusionada de space-quiz; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que se carga el Space Quiz.

Si el agente no puede habilitar Pages ni fusionar la solicitud de extracción, sigue las instrucciones específicas que te proporcione. No des por terminada la tarea hasta que el despliegue finalice y el sitio publicado se cargue.

## Resumen y próximos pasos

Tu Space Quiz ya está disponible como sitio activo y has comprobado el despliegue en lugar de confiar únicamente en el informe del agente. Continúa con la [Lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
