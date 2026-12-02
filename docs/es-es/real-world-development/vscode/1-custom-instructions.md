---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

Los [archivos de instrucciones][instruction-files] permiten proporcionar a Copilot contexto, convenciones y estándares de documentación.

En este ejercicio:

- explorarás instrucciones del repositorio y con ámbito de ruta;
- generarás el primer elemento de datos para el filtrado;
- añadirás una nueva norma y observarás su efecto;
- confirmarás el cambio en `main`.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa su campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa sus referencias a otros archivos.

## Añade una norma nueva

Añade debajo de los estándares existentes estas líneas:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda `.github/copilot-instructions.md` y vuelve a ejecutar tu indicación de generación para comprobar que el nuevo código incorpora los comentarios.

## Confirma y fusiona

1. Confirma las actualizaciones de instrucciones y el archivo auxiliar generado.
2. Envía la rama.
3. Crea una solicitud de extracción y fusiónala en `main`.

> [!NOTE]
> Los resultados pueden variar porque Copilot es probabilístico. El objetivo es observar la tendencia después de actualizar las instrucciones.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
